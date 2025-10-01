# Phase 2: Architectural Patterns for LLM API Mocking in FastAPI + pytest

**Research Date:** 2025-10-01
**Project:** langchain-demo
**Context:** FastAPI + pytest + SQLAlchemy + OpenAI API integration

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Dependency Injection Deep Dive](#dependency-injection-deep-dive)
3. [Request Matching Analysis](#request-matching-analysis)
4. [Storage Format Comparison](#storage-format-comparison)
5. [FastAPI Integration Architecture](#fastapi-integration-architecture)
6. [pytest Fixture Architecture](#pytest-fixture-architecture)
7. [Error Simulation Patterns](#error-simulation-patterns)
8. [Cassette Management Strategy](#cassette-management-strategy)
9. [Async Testing Patterns](#async-testing-patterns)
10. [Best Practices for This Project](#best-practices-for-this-project)
11. [Anti-Patterns to Avoid](#anti-patterns-to-avoid)
12. [Recommended Implementation Plan](#recommended-implementation-plan)

---

## Executive Summary

### Key Findings

After analyzing the top 5 LLM mocking libraries and their integration patterns with FastAPI + pytest, the following architectural approach is recommended:

**Primary Recommendation:**
- **Library:** `pytest-recording` (VCR.py) with `respx` for fine-grained control
- **Dependency Injection:** FastAPI `app.dependency_overrides` pattern with factory functions
- **Storage Format:** YAML for cassettes (human-readable, git-friendly)
- **Request Matching:** Fuzzy matching with custom matchers (ignore timestamps, request IDs)
- **Error Simulation:** `respx` side effects for simulating rate limits, timeouts, etc.

**Architecture Overview:**

```
┌─────────────────────────────────────────────────────────────────┐
│                         Test Layer                              │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  pytest Tests (test_*.py)                                 │  │
│  │  - Uses fixtures from conftest.py                         │  │
│  │  - Calls FastAPI endpoints via TestClient                 │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Fixture Layer (conftest.py)                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Mock OpenAI Client Factory                               │  │
│  │  - Creates mock OpenAI client                             │  │
│  │  - Overrides app.dependency_overrides[get_openai_client] │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  VCR.py / pytest-recording                                │  │
│  │  - Intercepts HTTP requests                               │  │
│  │  - Records/replays from cassettes                         │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  respx (optional, for error simulation)                   │  │
│  │  - Mocks specific error scenarios                         │  │
│  │  - Rate limits, timeouts, malformed responses             │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                FastAPI Application Layer                        │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  API Endpoints (src/api/v1/routes/*.py)                   │  │
│  │  - Depends(get_openai_client)                             │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Dependencies (src/api/dependencies.py)                   │  │
│  │  - get_openai_client() factory                            │  │
│  │  - Can be overridden in tests                             │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   OpenAI API (Real or Mock)                     │
│  - Real: Production OpenAI API                                  │
│  - Mock: VCR.py cassettes or respx mocks                        │
└─────────────────────────────────────────────────────────────────┘
```

---

## 1. Dependency Injection Deep Dive

### 1.1 Factory Pattern for OpenAI Client

**Pattern:** Create a factory function that returns OpenAI client instances, allowing tests to inject mock clients.

**Implementation in `src/api/dependencies.py`:**

```python
"""FastAPI dependency injection functions."""

from typing import Generator

from openai import OpenAI, AsyncOpenAI
from sqlalchemy.orm import Session

from src.database.connection import SessionLocal
from src.config import settings


def get_db() -> Generator[Session, None, None]:
    """
    Database session dependency for FastAPI.

    Yields:
        Session: SQLAlchemy database session
    """
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()


def get_openai_client() -> OpenAI:
    """
    OpenAI client dependency for FastAPI.

    Returns OpenAI client configured with API key from settings.
    Can be overridden in tests using app.dependency_overrides.

    Returns:
        OpenAI: Configured OpenAI client instance

    Example:
        @app.post("/generate")
        def generate(
            prompt: str,
            client: OpenAI = Depends(get_openai_client)
        ):
            response = client.chat.completions.create(
                model="gpt-4",
                messages=[{"role": "user", "content": prompt}]
            )
            return response
    """
    return OpenAI(api_key=settings.OPENAI_API_KEY)


def get_async_openai_client() -> AsyncOpenAI:
    """
    Async OpenAI client dependency for FastAPI.

    Returns:
        AsyncOpenAI: Configured async OpenAI client instance
    """
    return AsyncOpenAI(api_key=settings.OPENAI_API_KEY)
```

**Pros:**
- ✅ Clean separation of concerns
- ✅ Easy to override in tests
- ✅ Type-safe (mypy friendly)
- ✅ Follows FastAPI best practices
- ✅ Works with both sync and async endpoints

**Cons:**
- ❌ Requires careful cleanup of `app.dependency_overrides`
- ❌ Client created per-request (could be cached if needed)

---

### 1.2 pytest Fixture-Based Injection

**Pattern:** Use pytest fixtures to provide mock OpenAI clients and override FastAPI dependencies.

**Implementation in `tests/conftest.py`:**

```python
"""Global pytest configuration for integration and unit tests."""

import pytest
from unittest.mock import Mock
from openai import OpenAI
from openai.types.chat import ChatCompletion, ChatCompletionMessage
from openai.types.chat.chat_completion import Choice

from src.api.dependencies import get_openai_client
from src.api.main import app


@pytest.fixture
def mock_openai_client():
    """
    Create a mock OpenAI client for testing.

    Returns a Mock object that mimics the OpenAI client API.
    Tests can customize behavior by setting return values.

    Returns:
        Mock: Mock OpenAI client

    Example:
        def test_generate(mock_openai_client, api_client):
            # Customize mock response
            mock_openai_client.chat.completions.create.return_value = ChatCompletion(
                id="test-id",
                choices=[
                    Choice(
                        finish_reason="stop",
                        index=0,
                        message=ChatCompletionMessage(
                            content="Test response",
                            role="assistant"
                        )
                    )
                ],
                created=1234567890,
                model="gpt-4",
                object="chat.completion"
            )

            # Make API request
            response = api_client.post("/generate", json={"prompt": "Test"})
            assert response.status_code == 200
    """
    mock_client = Mock(spec=OpenAI)

    # Create default mock response
    default_completion = ChatCompletion(
        id="mock-completion-id",
        choices=[
            Choice(
                finish_reason="stop",
                index=0,
                message=ChatCompletionMessage(
                    content="This is a mock response from OpenAI.",
                    role="assistant",
                ),
            )
        ],
        created=1234567890,
        model="gpt-4",
        object="chat.completion",
    )

    # Set default behavior
    mock_client.chat.completions.create.return_value = default_completion

    return mock_client


@pytest.fixture
def api_client_with_mock_openai(mock_openai_client):
    """
    Create FastAPI test client with mock OpenAI client.

    This fixture automatically overrides the get_openai_client dependency
    with a mock client, preventing actual API calls during tests.

    Args:
        mock_openai_client: Mock OpenAI client fixture

    Yields:
        TestClient: FastAPI test client with mock OpenAI

    Example:
        def test_endpoint(api_client_with_mock_openai):
            response = api_client_with_mock_openai.post("/generate", json={...})
            assert response.status_code == 200
    """
    from fastapi.testclient import TestClient

    # Override dependency
    def override_get_openai_client():
        return mock_openai_client

    app.dependency_overrides[get_openai_client] = override_get_openai_client

    yield TestClient(app)

    # Cleanup: Remove override after test
    app.dependency_overrides.clear()
```

**Pros:**
- ✅ Automatic dependency override in fixtures
- ✅ Clean test code (no manual override setup)
- ✅ Proper cleanup via `app.dependency_overrides.clear()`
- ✅ Reusable across multiple tests

**Cons:**
- ❌ Must be careful about fixture scope to avoid test contamination
- ❌ Requires explicit cleanup to prevent cross-test interference

---

### 1.3 Environment Variable-Based Client Selection

**Pattern:** Use environment variables to switch between real and mock clients.

**Implementation in `src/api/dependencies.py`:**

```python
import os
from openai import OpenAI

def get_openai_client() -> OpenAI:
    """
    Get OpenAI client based on environment.

    In test environment (TESTING=true), returns a client configured
    to use local mock server or with recording enabled.

    Returns:
        OpenAI: Configured OpenAI client
    """
    api_key = os.getenv("OPENAI_API_KEY", "sk-test-key")

    # In testing mode, use mock base URL or recording
    if os.getenv("TESTING") == "true":
        # Option 1: Use local mock server
        return OpenAI(
            api_key=api_key,
            base_url="http://localhost:8080/v1"  # Mock server URL
        )

    # Production: Real OpenAI API
    return OpenAI(api_key=api_key)
```

**Test Configuration in `conftest.py`:**

```python
import pytest
import os

@pytest.fixture(scope="session", autouse=True)
def setup_test_environment():
    """Set environment variables for testing."""
    os.environ["TESTING"] = "true"
    yield
    os.environ.pop("TESTING", None)
```

**Pros:**
- ✅ Simple conditional logic
- ✅ Easy to configure per environment
- ✅ Works well with CI/CD

**Cons:**
- ❌ Less flexible than dependency injection
- ❌ Requires mock server infrastructure
- ❌ Harder to test different scenarios in same test suite

---

### 1.4 Comparison: Which Pattern to Use?

| Pattern | Use Case | Pros | Cons | Recommendation |
|---------|----------|------|------|----------------|
| **Factory Pattern** | FastAPI apps with dependency injection | Type-safe, explicit, FastAPI-native | Requires cleanup | ✅ **Primary** |
| **Fixture-Based** | pytest test suites | Clean test code, automatic setup/teardown | Scope management complexity | ✅ **Primary** |
| **Environment Variable** | CI/CD, multi-environment setups | Simple, configuration-driven | Less flexible, needs mock server | ⚠️ **Supplementary** |
| **Conditional Instantiation** | Small projects, prototypes | Minimal code changes | Tight coupling, hard to test variations | ❌ Avoid |

**Recommended Approach for This Project:**

Combine **Factory Pattern** + **Fixture-Based Injection**:

1. Use factory functions (`get_openai_client()`) in `src/api/dependencies.py`
2. Override in tests using pytest fixtures with `app.dependency_overrides`
3. Use environment variables only for CI/CD configuration flags

---

## 2. Request Matching Analysis

Request matching determines which recorded cassette to replay when a test makes an HTTP request. Different strategies balance between precision and flexibility.

### 2.1 Exact Match (Request Fingerprinting)

**Strategy:** Match requests based on a hash/fingerprint of the entire request (URL, method, headers, body).

**VCR.py Implementation:**

```python
# conftest.py
import pytest

@pytest.fixture(scope="module")
def vcr_config():
    """Configure VCR request matching."""
    return {
        # Match on method, scheme, host, port, path, query, body
        "match_on": ["method", "scheme", "host", "port", "path", "query", "body"],
    }
```

**Example Cassette (YAML):**

```yaml
interactions:
- request:
    body: '{"model": "gpt-4", "messages": [{"role": "user", "content": "Hello"}]}'
    headers:
      Content-Type:
      - application/json
      Authorization:
      - Bearer sk-test-key
    method: POST
    uri: https://api.openai.com/v1/chat/completions
  response:
    body:
      string: '{"id": "chatcmpl-123", "choices": [{"message": {"content": "Hi!"}}]}'
    status:
      code: 200
```

**Pros:**
- ✅ Deterministic - same request always replays same response
- ✅ Catches unintended request changes
- ✅ No false positives

**Cons:**
- ❌ Brittle - minor changes (timestamp, request ID) break matching
- ❌ Requires re-recording frequently
- ❌ Hard to test with dynamic inputs

**Use Case:** API contract testing, regression testing

---

### 2.2 Fuzzy Match (Ignore Non-Deterministic Fields)

**Strategy:** Match on core fields (URL, method, key body fields) but ignore timestamps, request IDs, etc.

**VCR.py Custom Matcher:**

```python
# conftest.py
import json
import pytest


def ignore_timestamps_matcher(r1, r2):
    """
    Custom matcher that ignores timestamp fields in requests.

    Matches requests based on URL, method, and core body fields,
    but ignores dynamic fields like timestamps, request IDs, etc.
    """
    # Match URL and method
    if r1.uri != r2.uri or r1.method != r2.method:
        return False

    # Parse request bodies
    try:
        body1 = json.loads(r1.body) if r1.body else {}
        body2 = json.loads(r2.body) if r2.body else {}
    except (json.JSONDecodeError, TypeError):
        # If bodies aren't JSON, do exact match
        return r1.body == r2.body

    # Ignore specific fields
    ignored_fields = ["timestamp", "request_id", "trace_id", "created_at"]
    for field in ignored_fields:
        body1.pop(field, None)
        body2.pop(field, None)

    # Compare remaining fields
    return body1 == body2


def pytest_recording_configure(config, vcr):
    """Register custom matchers with VCR."""
    vcr.register_matcher("ignore_timestamps", ignore_timestamps_matcher)


@pytest.fixture(scope="module")
def vcr_config():
    """Configure VCR to use custom matcher."""
    return {
        "match_on": ["ignore_timestamps"],
        "record_mode": "once",  # Record once, then replay
    }
```

**Test Usage:**

```python
@pytest.mark.vcr
def test_generate_with_dynamic_timestamp(api_client):
    """Test that works even with changing timestamps."""
    response = api_client.post("/generate", json={
        "model": "gpt-4",
        "messages": [{"role": "user", "content": "Hello"}],
        "timestamp": "2025-10-01T12:34:56Z"  # This changes every run
    })
    assert response.status_code == 200
```

**Pros:**
- ✅ More flexible than exact matching
- ✅ Works with dynamic inputs (timestamps, UUIDs)
- ✅ Reduces cassette re-recording frequency

**Cons:**
- ❌ Requires custom matcher implementation
- ❌ May miss unintended changes in ignored fields
- ❌ More complex to debug matching failures

**Use Case:** Integration testing with dynamic inputs, RAG pipelines with variable metadata

---

### 2.3 Semantic Match (Content-Based)

**Strategy:** Match requests based on semantic similarity of prompts, not exact text.

**Custom Implementation:**

```python
# conftest.py
import json
from difflib import SequenceMatcher


def semantic_prompt_matcher(r1, r2):
    """
    Match requests based on semantic similarity of prompts.

    Uses string similarity for prompt content, ignoring exact wording.
    Useful for testing RAG systems where prompts are dynamically generated.
    """
    if r1.uri != r2.uri or r1.method != r2.method:
        return False

    try:
        body1 = json.loads(r1.body)
        body2 = json.loads(r2.body)

        # Extract prompt content
        prompt1 = body1.get("messages", [{}])[0].get("content", "")
        prompt2 = body2.get("messages", [{}])[0].get("content", "")

        # Calculate similarity ratio
        similarity = SequenceMatcher(None, prompt1, prompt2).ratio()

        # Match if >80% similar
        return similarity > 0.8

    except (json.JSONDecodeError, TypeError, IndexError):
        return False


def pytest_recording_configure(config, vcr):
    """Register semantic matcher."""
    vcr.register_matcher("semantic", semantic_prompt_matcher)
```

**Pros:**
- ✅ Extremely flexible
- ✅ Perfect for RAG/LLM pipelines with dynamic prompts
- ✅ Tests behavior, not exact implementation

**Cons:**
- ❌ Non-deterministic - may match wrong cassettes
- ❌ Complex to implement and debug
- ❌ Can hide real bugs if similarity threshold is too high

**Use Case:** RAG systems, chatbots with variable prompts, summarization pipelines

---

### 2.4 Deterministic vs Non-Deterministic Approaches

| Approach | Determinism | Flexibility | Use Case |
|----------|-------------|-------------|----------|
| **Exact Match** | High | Low | API contract tests, regression tests |
| **Fuzzy Match** | Medium | Medium | Integration tests with dynamic inputs |
| **Semantic Match** | Low | High | RAG pipelines, chatbots, summarization |
| **Body-Only Match** | Medium | Medium | Tests with varying headers |
| **Query-Ignore Match** | High | Low | Tests with optional query params |

---

### 2.5 Recommended Matching Strategy

For this project (document management + RAG):

```python
# conftest.py
import json
import pytest


def document_rag_matcher(r1, r2):
    """
    Custom matcher for document RAG system.

    Matches on:
    - URL and method (exact)
    - Model name (exact)
    - Core prompt structure (fuzzy)

    Ignores:
    - Timestamps
    - Request IDs
    - Trace IDs
    - Document metadata (created_at, updated_at)
    """
    # Exact match on URL and method
    if r1.uri != r2.uri or r1.method != r2.method:
        return False

    try:
        body1 = json.loads(r1.body)
        body2 = json.loads(r2.body)

        # Exact match on model
        if body1.get("model") != body2.get("model"):
            return False

        # Fuzzy match on messages content
        messages1 = body1.get("messages", [])
        messages2 = body2.get("messages", [])

        if len(messages1) != len(messages2):
            return False

        for msg1, msg2 in zip(messages1, messages2):
            # Match role exactly
            if msg1.get("role") != msg2.get("role"):
                return False

            # Match content structure (ignore metadata)
            content1 = msg1.get("content", "")
            content2 = msg2.get("content", "")

            # Remove document IDs (UUIDs) before comparing
            import re
            uuid_pattern = r"[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}"
            content1_clean = re.sub(uuid_pattern, "UUID", content1)
            content2_clean = re.sub(uuid_pattern, "UUID", content2)

            if content1_clean != content2_clean:
                return False

        return True

    except (json.JSONDecodeError, TypeError):
        return r1.body == r2.body


def pytest_recording_configure(config, vcr):
    """Register custom matcher."""
    vcr.register_matcher("document_rag", document_rag_matcher)


@pytest.fixture(scope="module")
def vcr_config():
    """Default VCR configuration for tests."""
    return {
        "match_on": ["document_rag"],
        "record_mode": "once",
        "filter_headers": ["authorization"],  # Redact API keys
        "decode_compressed_response": True,
    }
```

---

## 3. Storage Format Comparison

Cassette files store recorded HTTP interactions. The format affects readability, git diff-ability, size, and query-ability.

### 3.1 Format Comparison Table

| Format | Readability | Git Diff | Size | Query-ability | Edit-ability | Recommendation |
|--------|-------------|----------|------|---------------|--------------|----------------|
| **YAML** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ✅ **Primary** |
| **JSON** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⚠️ Alternative |
| **SQLite** | ⭐ | ⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐ | ❌ Not recommended |
| **Custom Binary** | ⭐ | ⭐ | ⭐⭐⭐⭐⭐ | ⭐ | ⭐ | ❌ Not recommended |

---

### 3.2 YAML Format (Recommended)

**Example Cassette: `tests/cassettes/test_generate_document_summary.yaml`**

```yaml
version: 1
interactions:
- request:
    body:
      encoding: utf-8
      string: |
        {
          "model": "gpt-4",
          "messages": [
            {
              "role": "system",
              "content": "You are a helpful assistant that summarizes documents."
            },
            {
              "role": "user",
              "content": "Summarize this document:\n\n# Document Title\n\nContent here..."
            }
          ],
          "temperature": 0.7,
          "max_tokens": 500
        }
    headers:
      Accept:
      - application/json
      Authorization:
      - Bearer ***REDACTED***
      Content-Type:
      - application/json
      User-Agent:
      - OpenAI/Python 1.0.0
    method: POST
    uri: https://api.openai.com/v1/chat/completions
  response:
    body:
      encoding: utf-8
      string: |
        {
          "id": "chatcmpl-8abc123",
          "object": "chat.completion",
          "created": 1234567890,
          "model": "gpt-4-0613",
          "choices": [
            {
              "index": 0,
              "message": {
                "role": "assistant",
                "content": "This document discusses..."
              },
              "finish_reason": "stop"
            }
          ],
          "usage": {
            "prompt_tokens": 150,
            "completion_tokens": 50,
            "total_tokens": 200
          }
        }
    headers:
      Content-Type:
      - application/json
      Date:
      - Wed, 01 Oct 2025 12:00:00 GMT
    status:
      code: 200
      message: OK
```

**Pros:**
- ✅ Human-readable - easy to inspect and debug
- ✅ Git-friendly - clean diffs show what changed
- ✅ Supports comments for documentation
- ✅ Easy to manually edit for test customization
- ✅ Standard format, widely supported

**Cons:**
- ❌ Slightly larger file size than JSON
- ❌ YAML parsing can be slower than JSON
- ❌ YAML indentation can be finicky

**Configuration:**

```python
# conftest.py
@pytest.fixture(scope="module")
def vcr_config():
    """VCR configuration with YAML format."""
    return {
        "serializer": "yaml",  # Default, can be omitted
        "match_on": ["method", "uri", "body"],
        "record_mode": "once",
        "filter_headers": ["authorization"],
        "decode_compressed_response": True,
    }
```

---

### 3.3 JSON Format (Alternative)

**Example Cassette: `tests/cassettes/test_generate_document_summary.json`**

```json
{
  "version": 1,
  "interactions": [
    {
      "request": {
        "method": "POST",
        "uri": "https://api.openai.com/v1/chat/completions",
        "body": {
          "encoding": "utf-8",
          "string": "{\"model\": \"gpt-4\", \"messages\": [{\"role\": \"user\", \"content\": \"Hello\"}]}"
        },
        "headers": {
          "Content-Type": ["application/json"],
          "Authorization": ["Bearer ***REDACTED***"]
        }
      },
      "response": {
        "status": {
          "code": 200,
          "message": "OK"
        },
        "headers": {
          "Content-Type": ["application/json"]
        },
        "body": {
          "encoding": "utf-8",
          "string": "{\"id\": \"chatcmpl-123\", \"choices\": [{\"message\": {\"content\": \"Hi!\"}}]}"
        }
      }
    }
  ]
}
```

**Pros:**
- ✅ Widely supported, standard format
- ✅ Faster parsing than YAML
- ✅ JSON tools available everywhere
- ✅ Compatible with jq for querying

**Cons:**
- ❌ No comments support
- ❌ Less readable than YAML (more verbose)
- ❌ Larger file size due to quotes

**Configuration:**

```python
# conftest.py
@pytest.fixture(scope="module")
def vcr_config():
    """VCR configuration with JSON format."""
    return {
        "serializer": "json",
        "match_on": ["method", "uri", "body"],
        "record_mode": "once",
    }
```

---

### 3.4 SQLite Format (Not Recommended for This Project)

**Use Case:** High volume of cassettes (1000+ interactions), need to query recorded data.

**Example Schema:**

```sql
CREATE TABLE cassettes (
    id INTEGER PRIMARY KEY,
    test_name TEXT,
    request_method TEXT,
    request_uri TEXT,
    request_body TEXT,
    response_status INTEGER,
    response_body TEXT,
    recorded_at TIMESTAMP
);

CREATE INDEX idx_test_name ON cassettes(test_name);
CREATE INDEX idx_uri ON cassettes(request_uri);
```

**Pros:**
- ✅ Compact storage
- ✅ Query-able with SQL
- ✅ Good for analytics on recorded interactions

**Cons:**
- ❌ Not human-readable
- ❌ Git diffs are opaque (binary)
- ❌ Requires SQLite setup and management
- ❌ Harder to manually edit for test customization

**Recommendation:** Only use if you have 1000+ cassettes and need to analyze patterns. For most projects, YAML is better.

---

### 3.5 Recommended Storage Strategy

**For This Project:**

1. **Primary Format:** YAML
   - Cassettes stored in `tests/cassettes/` directory
   - Organized by test module (see section 8)
   - Committed to git (with redacted API keys)

2. **Cassette Naming Convention:**
   ```
   tests/cassettes/
   ├── integration/
   │   ├── test_document_service/
   │   │   ├── test_generate_summary.yaml
   │   │   └── test_generate_embedding.yaml
   │   └── test_rag_pipeline/
   │       ├── test_retrieve_context.yaml
   │       └── test_generate_response.yaml
   └── e2e/
       └── test_e2e_workflows/
           └── test_full_document_flow.yaml
   ```

3. **Cassette Size Management:**
   - Keep cassettes small (< 1MB each)
   - Use `vcr_config` to truncate large responses
   - Consider Git LFS for cassettes > 1MB

**Configuration:**

```python
# conftest.py
import pytest
import os


@pytest.fixture(scope="module")
def vcr_cassette_dir(request):
    """
    Custom cassette directory based on test module.

    Organizes cassettes by test file for better structure.
    Example: tests/test_foo.py → tests/cassettes/test_foo/
    """
    # Get test module name
    test_file = os.path.basename(request.module.__file__)
    test_name = os.path.splitext(test_file)[0]

    # Determine cassette directory
    if "e2e" in request.module.__file__:
        cassette_dir = f"tests/cassettes/e2e/{test_name}"
    else:
        cassette_dir = f"tests/cassettes/integration/{test_name}"

    # Create directory if it doesn't exist
    os.makedirs(cassette_dir, exist_ok=True)

    return cassette_dir


@pytest.fixture(scope="module")
def vcr_config():
    """Default VCR configuration."""
    return {
        "serializer": "yaml",
        "match_on": ["method", "uri", "body"],
        "record_mode": "once",
        "filter_headers": ["authorization"],  # Redact API keys
        "filter_post_data_parameters": ["api_key"],  # Redact API keys in body
        "decode_compressed_response": True,
        "preserve_exact_body_bytes": False,  # Pretty-print JSON bodies
    }
```

---

## 4. FastAPI Integration Architecture

### 4.1 Project Structure

```
src/
├── api/
│   ├── __init__.py
│   ├── main.py                      # FastAPI app
│   ├── dependencies.py              # Dependency injection (get_db, get_openai_client)
│   └── v1/
│       ├── __init__.py
│       ├── models/
│       │   ├── __init__.py
│       │   ├── document.py          # Pydantic request/response models
│       │   └── llm.py               # LLM request/response models
│       └── routes/
│           ├── __init__.py
│           ├── documents.py         # Document CRUD endpoints
│           ├── relationships.py     # Relationship endpoints
│           └── llm.py               # LLM endpoints (summarize, embed, RAG)
├── services/
│   ├── __init__.py
│   ├── document_service.py          # Business logic
│   ├── relationship_service.py
│   └── llm_service.py               # OpenAI integration
└── config.py                        # Settings (Pydantic BaseSettings)

tests/
├── conftest.py                      # Global pytest fixtures
├── unit/                            # Pure function tests (no I/O)
│   ├── test_validators.py
│   └── test_formatters.py
├── integration/                     # Service layer tests (SQLite)
│   ├── conftest.py                  # Integration fixtures
│   ├── test_document_service.py
│   ├── test_relationship_service.py
│   └── test_llm_service.py         # Tests with VCR.py
└── e2e/                            # Full stack tests (Testcontainers)
    ├── conftest.py                  # E2E fixtures
    ├── test_e2e_workflows.py
    └── test_e2e_llm_integration.py  # E2E with real API (or VCR)

tests/cassettes/                     # VCR.py cassettes
├── integration/
│   └── test_llm_service/
│       ├── test_generate_summary.yaml
│       └── test_generate_embedding.yaml
└── e2e/
    └── test_e2e_workflows/
        └── test_full_document_flow.yaml
```

---

### 4.2 Implementation: LLM Service Layer

**File: `src/services/llm_service.py`**

```python
"""LLM service for document summarization, embedding, and RAG."""

from typing import List, Optional
from openai import OpenAI
from openai.types.chat import ChatCompletion

from src.database.models import Document


class LLMService:
    """
    Service for LLM operations using OpenAI API.

    Handles document summarization, embedding generation,
    and RAG-based question answering.
    """

    def __init__(self, openai_client: OpenAI):
        """
        Initialize LLM service with OpenAI client.

        Args:
            openai_client: Configured OpenAI client instance
        """
        self.client = openai_client

    def generate_summary(
        self,
        document: Document,
        max_tokens: int = 150,
        temperature: float = 0.7,
    ) -> str:
        """
        Generate a summary for a document using GPT-4.

        Args:
            document: Document to summarize
            max_tokens: Maximum tokens in summary
            temperature: Sampling temperature (0-1)

        Returns:
            str: Generated summary text

        Example:
            >>> service = LLMService(openai_client)
            >>> summary = service.generate_summary(document)
            >>> print(summary)
            "This document discusses..."
        """
        prompt = f"Summarize this document:\n\n# {document.title}\n\n{document.content_markdown}"

        response: ChatCompletion = self.client.chat.completions.create(
            model="gpt-4",
            messages=[
                {
                    "role": "system",
                    "content": "You are a helpful assistant that summarizes documents concisely.",
                },
                {"role": "user", "content": prompt},
            ],
            max_tokens=max_tokens,
            temperature=temperature,
        )

        return response.choices[0].message.content or ""

    def generate_embedding(self, text: str) -> List[float]:
        """
        Generate embedding vector for text using OpenAI embeddings API.

        Args:
            text: Text to embed

        Returns:
            List[float]: Embedding vector (1536 dimensions for text-embedding-ada-002)
        """
        response = self.client.embeddings.create(
            model="text-embedding-ada-002",
            input=text,
        )

        return response.data[0].embedding

    def generate_rag_response(
        self,
        question: str,
        context_documents: List[Document],
        max_tokens: int = 500,
    ) -> str:
        """
        Generate RAG-based response using context documents.

        Args:
            question: User question
            context_documents: Retrieved context documents
            max_tokens: Maximum tokens in response

        Returns:
            str: Generated answer based on context
        """
        # Build context from documents
        context = "\n\n".join(
            [
                f"# {doc.title}\n{doc.content_markdown}"
                for doc in context_documents
            ]
        )

        prompt = f"""Answer the following question based on the provided context documents.
If the answer is not in the context, say "I don't have enough information to answer this."

CONTEXT:
{context}

QUESTION:
{question}
"""

        response: ChatCompletion = self.client.chat.completions.create(
            model="gpt-4",
            messages=[
                {
                    "role": "system",
                    "content": "You are a helpful assistant that answers questions based on provided context.",
                },
                {"role": "user", "content": prompt},
            ],
            max_tokens=max_tokens,
            temperature=0.3,  # Lower temperature for factual answers
        )

        return response.choices[0].message.content or ""
```

---

### 4.3 Implementation: FastAPI Endpoint

**File: `src/api/v1/routes/llm.py`**

```python
"""LLM endpoints for document AI operations."""

from typing import List
from uuid import UUID

from fastapi import APIRouter, Depends, HTTPException, status
from openai import OpenAI
from sqlalchemy.orm import Session

from src.api.dependencies import get_db, get_openai_client
from src.api.v1.models.llm import (
    SummarizeRequest,
    SummarizeResponse,
    EmbeddingRequest,
    EmbeddingResponse,
    RAGRequest,
    RAGResponse,
)
from src.services.document_service import DocumentService
from src.services.llm_service import LLMService

router = APIRouter(prefix="/llm", tags=["llm"])


@router.post(
    "/summarize",
    response_model=SummarizeResponse,
    status_code=status.HTTP_200_OK,
)
def summarize_document(
    request: SummarizeRequest,
    db: Session = Depends(get_db),
    openai_client: OpenAI = Depends(get_openai_client),
):
    """
    Generate a summary for a document using GPT-4.

    Args:
        request: Summarization request with document_id
        db: Database session
        openai_client: OpenAI client

    Returns:
        SummarizeResponse: Generated summary

    Raises:
        HTTPException: If document not found (404)
    """
    # Get document from database
    doc_service = DocumentService(db)
    document = doc_service.get_document(request.document_id)

    if not document:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Document {request.document_id} not found",
        )

    # Generate summary using LLM service
    llm_service = LLMService(openai_client)
    summary = llm_service.generate_summary(
        document,
        max_tokens=request.max_tokens,
        temperature=request.temperature,
    )

    return SummarizeResponse(
        document_id=request.document_id,
        summary=summary,
    )


@router.post(
    "/embed",
    response_model=EmbeddingResponse,
    status_code=status.HTTP_200_OK,
)
def generate_embedding(
    request: EmbeddingRequest,
    openai_client: OpenAI = Depends(get_openai_client),
):
    """
    Generate embedding vector for text.

    Args:
        request: Embedding request with text
        openai_client: OpenAI client

    Returns:
        EmbeddingResponse: Embedding vector
    """
    llm_service = LLMService(openai_client)
    embedding = llm_service.generate_embedding(request.text)

    return EmbeddingResponse(
        text=request.text,
        embedding=embedding,
        model="text-embedding-ada-002",
    )


@router.post(
    "/rag",
    response_model=RAGResponse,
    status_code=status.HTTP_200_OK,
)
def answer_question(
    request: RAGRequest,
    db: Session = Depends(get_db),
    openai_client: OpenAI = Depends(get_openai_client),
):
    """
    Answer a question using RAG (Retrieval-Augmented Generation).

    Retrieves relevant documents and generates an answer based on them.

    Args:
        request: RAG request with question and document IDs
        db: Database session
        openai_client: OpenAI client

    Returns:
        RAGResponse: Generated answer with sources
    """
    # Get context documents
    doc_service = DocumentService(db)
    context_documents = [
        doc_service.get_document(doc_id)
        for doc_id in request.context_document_ids
    ]

    # Filter out None (documents not found)
    context_documents = [doc for doc in context_documents if doc is not None]

    if not context_documents:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="No valid context documents found",
        )

    # Generate RAG response
    llm_service = LLMService(openai_client)
    answer = llm_service.generate_rag_response(
        question=request.question,
        context_documents=context_documents,
        max_tokens=request.max_tokens,
    )

    return RAGResponse(
        question=request.question,
        answer=answer,
        context_document_ids=request.context_document_ids,
    )
```

**Pydantic Models (`src/api/v1/models/llm.py`):**

```python
"""Pydantic models for LLM API requests/responses."""

from typing import List
from uuid import UUID
from pydantic import BaseModel, Field


class SummarizeRequest(BaseModel):
    """Request to summarize a document."""

    document_id: UUID
    max_tokens: int = Field(default=150, ge=50, le=1000)
    temperature: float = Field(default=0.7, ge=0.0, le=1.0)


class SummarizeResponse(BaseModel):
    """Response with generated summary."""

    document_id: UUID
    summary: str


class EmbeddingRequest(BaseModel):
    """Request to generate embedding for text."""

    text: str = Field(..., min_length=1, max_length=8000)


class EmbeddingResponse(BaseModel):
    """Response with embedding vector."""

    text: str
    embedding: List[float]
    model: str


class RAGRequest(BaseModel):
    """Request for RAG-based question answering."""

    question: str = Field(..., min_length=1, max_length=1000)
    context_document_ids: List[UUID] = Field(..., min_items=1, max_items=10)
    max_tokens: int = Field(default=500, ge=100, le=2000)


class RAGResponse(BaseModel):
    """Response with RAG-generated answer."""

    question: str
    answer: str
    context_document_ids: List[UUID]
```

---

### 4.4 Dependency Injection Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                   Test Environment                          │
│                                                             │
│  conftest.py:                                               │
│  ┌────────────────────────────────────────────────────┐    │
│  │ @pytest.fixture                                     │    │
│  │ def mock_openai_client():                           │    │
│  │     mock = Mock(spec=OpenAI)                        │    │
│  │     mock.chat.completions.create.return_value = ... │    │
│  │     return mock                                     │    │
│  └────────────────────────────────────────────────────┘    │
│                         │                                   │
│                         ▼                                   │
│  ┌────────────────────────────────────────────────────┐    │
│  │ app.dependency_overrides[get_openai_client]        │    │
│  │     = lambda: mock_openai_client                   │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                FastAPI Application                          │
│                                                             │
│  src/api/v1/routes/llm.py:                                  │
│  ┌────────────────────────────────────────────────────┐    │
│  │ @router.post("/summarize")                          │    │
│  │ def summarize_document(                             │    │
│  │     db: Session = Depends(get_db),                  │    │
│  │     openai_client: OpenAI = Depends(get_openai_client) │
│  │ ):                                                  │    │
│  │     llm_service = LLMService(openai_client)         │    │
│  │     summary = llm_service.generate_summary(...)     │    │
│  └────────────────────────────────────────────────────┘    │
│                         │                                   │
│                         ▼                                   │
│  src/api/dependencies.py:                                   │
│  ┌────────────────────────────────────────────────────┐    │
│  │ def get_openai_client() -> OpenAI:                  │    │
│  │     return OpenAI(api_key=settings.OPENAI_API_KEY)  │    │
│  └────────────────────────────────────────────────────┘    │
│              ▲                                              │
│              │                                              │
│              │ (overridden in tests)                        │
│              │                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │ Mock OpenAI Client (from test fixture)              │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. pytest Fixture Architecture

### 5.1 Three-Tier Fixture Strategy

```
┌──────────────────────────────────────────────────────────────┐
│                  Global Fixtures (tests/conftest.py)         │
│  - Available to ALL tests                                    │
│  - Mock OpenAI client                                        │
│  - Test client factory                                       │
│  - VCR configuration                                         │
└──────────────────────────────────────────────────────────────┘
                          │
         ┌────────────────┼────────────────┐
         ▼                ▼                ▼
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   Unit       │  │ Integration │  │     E2E     │
│   Tests      │  │    Tests    │  │    Tests    │
│              │  │             │  │             │
│ No fixtures  │  │ conftest.py │  │ conftest.py │
│ (pure logic) │  │ - SQLite DB │  │ - Postgres  │
│              │  │ - Mock LLM  │  │ - Real/VCR  │
└─────────────┘  └─────────────┘  └─────────────┘
```

---

### 5.2 Global Fixtures (`tests/conftest.py`)

```python
"""Global pytest configuration for all tests."""

import os
import pytest
from unittest.mock import Mock
from openai import OpenAI
from openai.types.chat import ChatCompletion, ChatCompletionMessage
from openai.types.chat.chat_completion import Choice

from src.api.dependencies import get_openai_client
from src.api.main import app


# ============================================================================
# Environment Setup
# ============================================================================


@pytest.fixture(scope="session", autouse=True)
def setup_test_environment():
    """Set environment variables for testing."""
    os.environ["TESTING"] = "true"
    yield
    os.environ.pop("TESTING", None)


# ============================================================================
# Mock OpenAI Client Fixtures
# ============================================================================


@pytest.fixture
def mock_openai_response():
    """
    Create a default mock ChatCompletion response.

    Returns:
        ChatCompletion: Mock response object
    """
    return ChatCompletion(
        id="mock-completion-id",
        choices=[
            Choice(
                finish_reason="stop",
                index=0,
                message=ChatCompletionMessage(
                    content="This is a mock response from OpenAI.",
                    role="assistant",
                ),
            )
        ],
        created=1234567890,
        model="gpt-4",
        object="chat.completion",
    )


@pytest.fixture
def mock_openai_client(mock_openai_response):
    """
    Create a mock OpenAI client for testing.

    Returns a Mock object that mimics the OpenAI client API.
    Tests can customize behavior by setting return values.

    Args:
        mock_openai_response: Default mock response

    Returns:
        Mock: Mock OpenAI client

    Example:
        def test_summarize(mock_openai_client, api_client):
            # Customize response
            custom_response = ChatCompletion(...)
            mock_openai_client.chat.completions.create.return_value = custom_response

            response = api_client.post("/llm/summarize", json={...})
            assert response.status_code == 200
    """
    mock_client = Mock(spec=OpenAI)
    mock_client.chat.completions.create.return_value = mock_openai_response

    # Mock embeddings API
    mock_client.embeddings.create.return_value = Mock(
        data=[Mock(embedding=[0.1] * 1536)]  # Mock 1536-dim embedding
    )

    return mock_client


@pytest.fixture
def api_client_with_mock_openai(mock_openai_client):
    """
    Create FastAPI test client with mock OpenAI client.

    Automatically overrides the get_openai_client dependency
    with a mock client, preventing actual API calls during tests.

    Args:
        mock_openai_client: Mock OpenAI client fixture

    Yields:
        TestClient: FastAPI test client with mock OpenAI
    """
    from fastapi.testclient import TestClient

    # Override dependency
    def override_get_openai_client():
        return mock_openai_client

    app.dependency_overrides[get_openai_client] = override_get_openai_client

    yield TestClient(app)

    # Cleanup: Remove override after test
    app.dependency_overrides.clear()


# ============================================================================
# VCR.py Configuration
# ============================================================================


def pytest_recording_configure(config, vcr):
    """
    Configure VCR.py for pytest-recording.

    Registers custom matchers for flexible request matching.
    """
    import json

    def ignore_dynamic_fields_matcher(r1, r2):
        """Match requests ignoring timestamps and UUIDs."""
        if r1.uri != r2.uri or r1.method != r2.method:
            return False

        try:
            body1 = json.loads(r1.body) if r1.body else {}
            body2 = json.loads(r2.body) if r2.body else {}

            # Remove dynamic fields
            for field in ["timestamp", "request_id", "trace_id", "created_at"]:
                body1.pop(field, None)
                body2.pop(field, None)

            return body1 == body2
        except (json.JSONDecodeError, TypeError):
            return r1.body == r2.body

    # Register custom matcher
    vcr.register_matcher("ignore_dynamic_fields", ignore_dynamic_fields_matcher)


@pytest.fixture(scope="module")
def vcr_cassette_dir(request):
    """
    Custom cassette directory based on test module.

    Organizes cassettes by test file for better structure.
    Example: tests/test_foo.py → tests/cassettes/test_foo/
    """
    test_file = os.path.basename(request.module.__file__)
    test_name = os.path.splitext(test_file)[0]

    # Determine cassette directory based on test location
    if "e2e" in request.module.__file__:
        cassette_dir = f"tests/cassettes/e2e/{test_name}"
    elif "integration" in request.module.__file__:
        cassette_dir = f"tests/cassettes/integration/{test_name}"
    else:
        cassette_dir = f"tests/cassettes/{test_name}"

    os.makedirs(cassette_dir, exist_ok=True)
    return cassette_dir


@pytest.fixture(scope="module")
def vcr_config():
    """
    Default VCR configuration for all tests.

    Returns:
        dict: VCR configuration options
    """
    return {
        "serializer": "yaml",
        "match_on": ["ignore_dynamic_fields"],
        "record_mode": "once",  # Record once, replay thereafter
        "filter_headers": ["authorization"],  # Redact API keys
        "filter_post_data_parameters": ["api_key"],
        "decode_compressed_response": True,
        "preserve_exact_body_bytes": False,  # Pretty-print JSON
    }
```

---

### 5.3 Integration Test Fixtures (`tests/integration/conftest.py`)

```python
"""Fixtures for integration tests with SQLite."""

import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

from src.database.base import Base


@pytest.fixture(scope="function")
def test_db():
    """
    Create in-memory SQLite database for integration tests.

    Each test gets a fresh database that's automatically cleaned up.

    Yields:
        Session: SQLAlchemy session
    """
    # Create in-memory SQLite database
    engine = create_engine("sqlite:///:memory:")

    # Create all tables
    Base.metadata.create_all(engine)

    # Create session
    SessionLocal = sessionmaker(bind=engine, autocommit=False, autoflush=False)
    db = SessionLocal()

    try:
        yield db
    finally:
        db.close()
        Base.metadata.drop_all(engine)


@pytest.fixture
def api_client_integration(test_db, mock_openai_client):
    """
    FastAPI test client for integration tests.

    Overrides both database and OpenAI client dependencies.

    Args:
        test_db: SQLite test database
        mock_openai_client: Mock OpenAI client

    Yields:
        TestClient: Configured test client
    """
    from fastapi.testclient import TestClient
    from src.api.dependencies import get_db, get_openai_client
    from src.api.main import app

    # Override dependencies
    def override_get_db():
        try:
            yield test_db
        finally:
            pass

    def override_get_openai_client():
        return mock_openai_client

    app.dependency_overrides[get_db] = override_get_db
    app.dependency_overrides[get_openai_client] = override_get_openai_client

    yield TestClient(app)

    # Cleanup
    app.dependency_overrides.clear()
```

---

### 5.4 E2E Test Fixtures (`tests/e2e/conftest.py`)

**Already exists in your project - augment with LLM mocking:**

```python
"""E2E test configuration with Testcontainers."""

import docker
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine, text
from sqlalchemy.orm import sessionmaker
from testcontainers.postgres import PostgresContainer

from src.api.dependencies import get_db, get_openai_client
from src.api.main import app
from src.database.base import Base


def is_docker_available():
    """Check if Docker is available and running."""
    try:
        client = docker.from_env()
        client.ping()
        return True
    except Exception:
        return False


@pytest.fixture(scope="session")
def postgres_container():
    """Start PostgreSQL + pgvector container for entire test session."""
    if not is_docker_available():
        pytest.skip("Docker is not available - E2E tests require Docker")

    with PostgresContainer("pgvector/pgvector:pg15") as postgres:
        postgres.get_connection_url()  # Wait for ready

        # Enable pgvector extension
        engine = create_engine(postgres.get_connection_url())
        with engine.connect() as conn:
            conn.execute(text("CREATE EXTENSION IF NOT EXISTS vector"))
            conn.commit()

        # Run migrations
        Base.metadata.create_all(engine)
        engine.dispose()

        yield postgres


@pytest.fixture(autouse=True)
def truncate_tables(postgres_container):
    """Truncate all tables before each test."""
    engine = create_engine(postgres_container.get_connection_url())

    with engine.connect() as conn:
        conn.execute(text("SET session_replication_role = 'replica'"))

        tables_result = conn.execute(
            text("SELECT tablename FROM pg_tables WHERE schemaname = 'public'")
        )
        tables = [row[0] for row in tables_result]

        for table in tables:
            conn.execute(text(f"TRUNCATE TABLE {table} CASCADE"))

        conn.execute(text("SET session_replication_role = 'origin'"))
        conn.commit()

    yield


@pytest.fixture
def test_db(postgres_container):
    """Create database session for each test."""
    engine = create_engine(postgres_container.get_connection_url())
    SessionLocal = sessionmaker(bind=engine, autocommit=False, autoflush=False)
    db = SessionLocal()

    try:
        yield db
    finally:
        db.close()


@pytest.fixture
def api_client(test_db):
    """
    Create FastAPI test client with test database.

    Note: This uses REAL OpenAI API unless VCR is enabled.
    Use @pytest.mark.vcr decorator for cassette recording/replay.
    """

    def override_get_db():
        try:
            yield test_db
        finally:
            pass

    app.dependency_overrides[get_db] = override_get_db

    yield TestClient(app)

    app.dependency_overrides.clear()


@pytest.fixture
def api_client_with_mock_llm(test_db, mock_openai_client):
    """
    E2E test client with mock OpenAI client.

    Use this fixture for E2E tests that shouldn't hit real OpenAI API.
    """

    def override_get_db():
        try:
            yield test_db
        finally:
            pass

    def override_get_openai_client():
        return mock_openai_client

    app.dependency_overrides[get_db] = override_get_db
    app.dependency_overrides[get_openai_client] = override_get_openai_client

    yield TestClient(app)

    app.dependency_overrides.clear()
```

---

### 5.5 Fixture Scope Best Practices

| Fixture | Scope | Reason |
|---------|-------|--------|
| `setup_test_environment` | `session` | Set once per test session |
| `postgres_container` | `session` | Expensive, reuse across tests |
| `truncate_tables` | `function` | Ensure test isolation |
| `test_db` | `function` | Fresh DB per test |
| `mock_openai_client` | `function` | Allow per-test customization |
| `api_client` | `function` | Clean state per test |
| `vcr_config` | `module` | Shared config per test file |
| `vcr_cassette_dir` | `module` | One dir per test file |

---

## 6. Error Simulation Patterns

### 6.1 Rate Limit Errors (HTTP 429)

**Using respx:**

```python
"""Test rate limit handling."""

import pytest
import httpx
import respx
from openai import OpenAI, RateLimitError


@respx.mock
def test_rate_limit_handling():
    """Test that rate limit errors are handled gracefully."""

    # Mock 429 response with Retry-After header
    respx.post("https://api.openai.com/v1/chat/completions").mock(
        return_value=httpx.Response(
            status_code=429,
            headers={"Retry-After": "60"},
            json={
                "error": {
                    "message": "Rate limit exceeded",
                    "type": "rate_limit_error",
                    "code": "rate_limit_exceeded",
                }
            },
        )
    )

    # Test that OpenAI client raises RateLimitError
    client = OpenAI(api_key="sk-test")

    with pytest.raises(RateLimitError) as exc_info:
        client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": "Hello"}],
        )

    assert exc_info.value.status_code == 429


@pytest.mark.vcr
def test_rate_limit_retry_logic(api_client_with_mock_openai, mock_openai_client):
    """Test that application retries on rate limit errors."""
    from openai import RateLimitError

    # Configure mock to fail twice, then succeed
    mock_openai_client.chat.completions.create.side_effect = [
        RateLimitError(
            response=Mock(status_code=429, headers={"Retry-After": "1"}),
            body={"error": {"message": "Rate limit exceeded"}},
        ),
        RateLimitError(
            response=Mock(status_code=429, headers={"Retry-After": "1"}),
            body={"error": {"message": "Rate limit exceeded"}},
        ),
        ChatCompletion(
            id="success",
            choices=[
                Choice(
                    finish_reason="stop",
                    index=0,
                    message=ChatCompletionMessage(
                        content="Success after retries",
                        role="assistant",
                    ),
                )
            ],
            created=1234567890,
            model="gpt-4",
            object="chat.completion",
        ),
    ]

    # Make API request (application should retry)
    response = api_client_with_mock_openai.post(
        "/llm/summarize",
        json={"document_id": str(uuid.uuid4()), "max_tokens": 100},
    )

    # Should succeed after retries
    assert response.status_code == 200
    assert "Success after retries" in response.json()["summary"]

    # Verify retry attempts
    assert mock_openai_client.chat.completions.create.call_count == 3
```

**VCR Cassette for 429 Error:**

```yaml
# tests/cassettes/integration/test_llm_service/test_rate_limit_error.yaml
version: 1
interactions:
- request:
    body:
      string: '{"model": "gpt-4", "messages": [{"role": "user", "content": "Hello"}]}'
    headers:
      Authorization:
      - Bearer ***REDACTED***
      Content-Type:
      - application/json
    method: POST
    uri: https://api.openai.com/v1/chat/completions
  response:
    body:
      string: |
        {
          "error": {
            "message": "Rate limit exceeded. Please try again in 60 seconds.",
            "type": "rate_limit_error",
            "code": "rate_limit_exceeded"
          }
        }
    headers:
      Content-Type:
      - application/json
      Retry-After:
      - "60"
    status:
      code: 429
      message: Too Many Requests
```

---

### 6.2 Authentication Errors (HTTP 401)

```python
"""Test authentication error handling."""

import pytest
import respx
import httpx
from openai import OpenAI, AuthenticationError


@respx.mock
def test_invalid_api_key():
    """Test handling of invalid API key."""

    # Mock 401 response
    respx.post("https://api.openai.com/v1/chat/completions").mock(
        return_value=httpx.Response(
            status_code=401,
            json={
                "error": {
                    "message": "Invalid API key provided",
                    "type": "invalid_request_error",
                    "code": "invalid_api_key",
                }
            },
        )
    )

    client = OpenAI(api_key="sk-invalid")

    with pytest.raises(AuthenticationError) as exc_info:
        client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": "Hello"}],
        )

    assert exc_info.value.status_code == 401
    assert "Invalid API key" in str(exc_info.value)


def test_missing_api_key_in_endpoint(api_client):
    """Test endpoint behavior when OpenAI client is misconfigured."""
    from src.api.dependencies import get_openai_client
    from openai import AuthenticationError

    # Override with client that has invalid key
    def override_get_openai_client():
        return OpenAI(api_key="sk-invalid")

    app.dependency_overrides[get_openai_client] = override_get_openai_client

    # Make request - should return 500 or custom error
    response = api_client.post(
        "/llm/summarize",
        json={"document_id": str(uuid.uuid4())},
    )

    assert response.status_code == 500
    assert "authentication" in response.json()["detail"].lower()
```

---

### 6.3 Network Timeouts

```python
"""Test timeout handling."""

import pytest
import httpx
import respx
from openai import OpenAI, APITimeoutError


@respx.mock
def test_request_timeout():
    """Test handling of request timeouts."""

    # Mock timeout (no response)
    route = respx.post("https://api.openai.com/v1/chat/completions")
    route.side_effect = httpx.TimeoutException("Request timed out")

    client = OpenAI(api_key="sk-test", timeout=5.0)

    with pytest.raises(APITimeoutError):
        client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": "Hello"}],
        )


def test_endpoint_timeout_handling(api_client_with_mock_openai, mock_openai_client):
    """Test that endpoint handles timeouts gracefully."""
    from openai import APITimeoutError

    # Configure mock to raise timeout
    mock_openai_client.chat.completions.create.side_effect = APITimeoutError(
        request="POST /v1/chat/completions"
    )

    response = api_client_with_mock_openai.post(
        "/llm/summarize",
        json={"document_id": str(uuid.uuid4())},
    )

    # Should return error response (not crash)
    assert response.status_code in [500, 504]
    assert "timeout" in response.json()["detail"].lower()
```

---

### 6.4 Malformed API Responses

```python
"""Test handling of malformed responses."""

import pytest
import httpx
import respx
from openai import OpenAI, APIResponseValidationError


@respx.mock
def test_malformed_json_response():
    """Test handling of malformed JSON responses."""

    # Mock response with invalid JSON
    respx.post("https://api.openai.com/v1/chat/completions").mock(
        return_value=httpx.Response(
            status_code=200,
            content=b"This is not JSON",
            headers={"Content-Type": "application/json"},
        )
    )

    client = OpenAI(api_key="sk-test")

    with pytest.raises(Exception):  # Could be various error types
        client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": "Hello"}],
        )


def test_incomplete_response_structure(api_client_with_mock_openai, mock_openai_client):
    """Test handling of responses missing expected fields."""

    # Mock response with missing fields
    incomplete_response = ChatCompletion(
        id="test",
        choices=[],  # Empty choices
        created=1234567890,
        model="gpt-4",
        object="chat.completion",
    )
    mock_openai_client.chat.completions.create.return_value = incomplete_response

    response = api_client_with_mock_openai.post(
        "/llm/summarize",
        json={"document_id": str(uuid.uuid4())},
    )

    # Should handle gracefully
    assert response.status_code in [500, 422]
```

---

### 6.5 Token Limit Exceeded

```python
"""Test token limit handling."""

import pytest
import httpx
import respx
from openai import OpenAI, BadRequestError


@respx.mock
def test_token_limit_exceeded():
    """Test handling of token limit exceeded errors."""

    # Mock 400 response with token limit error
    respx.post("https://api.openai.com/v1/chat/completions").mock(
        return_value=httpx.Response(
            status_code=400,
            json={
                "error": {
                    "message": "This model's maximum context length is 8192 tokens",
                    "type": "invalid_request_error",
                    "code": "context_length_exceeded",
                }
            },
        )
    )

    client = OpenAI(api_key="sk-test")

    with pytest.raises(BadRequestError) as exc_info:
        client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": "x" * 100000}],  # Too long
        )

    assert exc_info.value.status_code == 400
    assert "context length" in str(exc_info.value).lower()
```

---

## 7. Cassette Management Strategy

### 7.1 Directory Structure

```
tests/
├── cassettes/
│   ├── integration/                    # Integration test cassettes
│   │   ├── test_llm_service/
│   │   │   ├── test_generate_summary.yaml
│   │   │   ├── test_generate_summary_long_doc.yaml
│   │   │   ├── test_generate_embedding.yaml
│   │   │   ├── test_rate_limit_error.yaml
│   │   │   └── test_authentication_error.yaml
│   │   ├── test_rag_pipeline/
│   │   │   ├── test_retrieve_context.yaml
│   │   │   ├── test_generate_rag_response.yaml
│   │   │   └── test_rag_with_multiple_docs.yaml
│   │   └── test_document_summarization/
│   │       ├── test_summarize_vision.yaml
│   │       ├── test_summarize_feature.yaml
│   │       └── test_summarize_epic.yaml
│   └── e2e/                            # E2E test cassettes
│       ├── test_e2e_workflows/
│       │   ├── test_full_document_flow.yaml
│       │   └── test_rag_end_to_end.yaml
│       └── test_e2e_llm_integration/
│           └── test_summarize_real_document.yaml
├── integration/
│   ├── conftest.py
│   ├── test_llm_service.py
│   ├── test_rag_pipeline.py
│   └── test_document_summarization.py
└── e2e/
    ├── conftest.py
    ├── test_e2e_workflows.py
    └── test_e2e_llm_integration.py
```

---

### 7.2 Naming Conventions

**Pattern:** `test_{feature}_{scenario}.yaml`

**Examples:**

| Test Function | Cassette Name |
|---------------|---------------|
| `test_generate_summary()` | `test_generate_summary.yaml` |
| `test_generate_summary_long_document()` | `test_generate_summary_long_document.yaml` |
| `test_rate_limit_error()` | `test_rate_limit_error.yaml` |
| `test_rag_with_multiple_context_docs()` | `test_rag_with_multiple_context_docs.yaml` |

**Custom Names:**

```python
@pytest.mark.default_cassette("custom_name.yaml")
@pytest.mark.vcr
def test_special_case():
    """Use custom cassette name."""
    pass
```

---

### 7.3 Versioning Strategy

**Problem:** OpenAI API changes over time. Cassettes may become outdated.

**Solution:** Version cassettes by API version.

```
tests/cassettes/
├── v1/                                 # OpenAI API v1 cassettes
│   ├── integration/
│   │   └── test_llm_service/
│   │       └── test_generate_summary.yaml
└── v2/                                 # Future API version
    ├── integration/
    │   └── test_llm_service/
    │       └── test_generate_summary.yaml
```

**Implementation:**

```python
# conftest.py
import os

@pytest.fixture(scope="module")
def vcr_cassette_dir(request):
    """Cassette directory with API versioning."""
    test_file = os.path.basename(request.module.__file__)
    test_name = os.path.splitext(test_file)[0]

    # Get API version from environment or default to v1
    api_version = os.getenv("OPENAI_API_VERSION", "v1")

    if "e2e" in request.module.__file__:
        cassette_dir = f"tests/cassettes/{api_version}/e2e/{test_name}"
    elif "integration" in request.module.__file__:
        cassette_dir = f"tests/cassettes/{api_version}/integration/{test_name}"
    else:
        cassette_dir = f"tests/cassettes/{api_version}/{test_name}"

    os.makedirs(cassette_dir, exist_ok=True)
    return cassette_dir
```

---

### 7.4 Updating Workflow (Re-recording)

**When to re-record cassettes:**

1. OpenAI API changes (new fields, deprecated fields)
2. Test logic changes (different prompts)
3. Model upgrades (gpt-4 → gpt-4-turbo)
4. Cassette corruption or manual edits gone wrong

**How to re-record:**

```bash
# Delete old cassettes
rm -rf tests/cassettes/integration/test_llm_service/

# Re-run tests in record mode
pytest tests/integration/test_llm_service.py --vcr-record=all

# Review changes
git diff tests/cassettes/

# Commit new cassettes
git add tests/cassettes/
git commit -m "Update OpenAI API cassettes for gpt-4-turbo"
```

**Automated Re-recording (CI/CD):**

```yaml
# .github/workflows/update-cassettes.yml
name: Update VCR Cassettes

on:
  workflow_dispatch:  # Manual trigger
  schedule:
    - cron: '0 0 1 * *'  # Monthly

jobs:
  update-cassettes:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: pip install -r requirements-dev.txt

      - name: Delete old cassettes
        run: rm -rf tests/cassettes/

      - name: Re-record cassettes
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: pytest --vcr-record=all

      - name: Create Pull Request
        uses: peter-evans/create-pull-request@v5
        with:
          commit-message: "Update VCR cassettes"
          title: "Update OpenAI API cassettes"
          body: "Automated cassette update from scheduled workflow"
          branch: update-cassettes
```

---

### 7.5 Git LFS Considerations

**When to use Git LFS:**

- Cassettes > 1MB (rare for text-based APIs)
- Binary cassette formats (SQLite)
- Large embedding vectors in responses

**Setup:**

```bash
# Install Git LFS
brew install git-lfs  # macOS
# apt-get install git-lfs  # Ubuntu

# Initialize Git LFS
git lfs install

# Track large cassettes
git lfs track "tests/cassettes/**/*.yaml"

# Commit .gitattributes
git add .gitattributes
git commit -m "Enable Git LFS for cassettes"
```

**.gitattributes:**

```
# Track cassettes with Git LFS if > 1MB
tests/cassettes/**/*.yaml filter=lfs diff=lfs merge=lfs -text
tests/cassettes/**/*.json filter=lfs diff=lfs merge=lfs -text
```

**Recommendation:** For this project, Git LFS is likely **not needed** unless storing many large cassettes (100+ files).

---

## 8. Async Testing Patterns

### 8.1 Async OpenAI Client

**Service Layer with Async:**

```python
# src/services/llm_service.py
from openai import AsyncOpenAI
from typing import List


class AsyncLLMService:
    """Async LLM service for concurrent operations."""

    def __init__(self, openai_client: AsyncOpenAI):
        self.client = openai_client

    async def generate_summary(self, document: Document) -> str:
        """Generate summary asynchronously."""
        response = await self.client.chat.completions.create(
            model="gpt-4",
            messages=[
                {"role": "system", "content": "Summarize documents."},
                {"role": "user", "content": f"{document.title}\n{document.content_markdown}"},
            ],
        )
        return response.choices[0].message.content or ""

    async def generate_embeddings_batch(self, texts: List[str]) -> List[List[float]]:
        """Generate embeddings for multiple texts concurrently."""
        import asyncio

        async def embed_one(text: str) -> List[float]:
            response = await self.client.embeddings.create(
                model="text-embedding-ada-002",
                input=text,
            )
            return response.data[0].embedding

        embeddings = await asyncio.gather(*[embed_one(text) for text in texts])
        return embeddings
```

---

### 8.2 Async FastAPI Endpoint

```python
# src/api/v1/routes/llm.py
from fastapi import APIRouter, Depends
from openai import AsyncOpenAI

router = APIRouter(prefix="/llm", tags=["llm"])


@router.post("/summarize-async")
async def summarize_document_async(
    request: SummarizeRequest,
    db: Session = Depends(get_db),
    openai_client: AsyncOpenAI = Depends(get_async_openai_client),
):
    """Async version of summarize endpoint."""
    doc_service = DocumentService(db)
    document = doc_service.get_document(request.document_id)

    if not document:
        raise HTTPException(status_code=404, detail="Document not found")

    llm_service = AsyncLLMService(openai_client)
    summary = await llm_service.generate_summary(document)

    return SummarizeResponse(document_id=request.document_id, summary=summary)
```

---

### 8.3 Async Test Fixtures

```python
# tests/conftest.py
import pytest
from unittest.mock import AsyncMock
from openai import AsyncOpenAI
from openai.types.chat import ChatCompletion


@pytest.fixture
def mock_async_openai_client():
    """Mock async OpenAI client."""
    mock_client = AsyncMock(spec=AsyncOpenAI)

    # Mock async chat completions
    async def mock_create(*args, **kwargs):
        return ChatCompletion(
            id="mock-id",
            choices=[
                Choice(
                    finish_reason="stop",
                    index=0,
                    message=ChatCompletionMessage(
                        content="Mock async response",
                        role="assistant",
                    ),
                )
            ],
            created=1234567890,
            model="gpt-4",
            object="chat.completion",
        )

    mock_client.chat.completions.create = mock_create

    return mock_client
```

---

### 8.4 Async Tests with pytest-asyncio

```python
# tests/integration/test_async_llm_service.py
import pytest
from openai import AsyncOpenAI


@pytest.mark.asyncio
async def test_async_generate_summary(mock_async_openai_client, test_db):
    """Test async summary generation."""
    from src.services.llm_service import AsyncLLMService
    from src.database.models import Document

    # Create test document
    doc = Document(
        user_id=uuid.uuid4(),
        document_type="feature_document",
        title="Test Feature",
        content_markdown="This is a test feature document.",
    )
    test_db.add(doc)
    test_db.commit()

    # Generate summary
    llm_service = AsyncLLMService(mock_async_openai_client)
    summary = await llm_service.generate_summary(doc)

    assert summary == "Mock async response"
    mock_async_openai_client.chat.completions.create.assert_called_once()


@pytest.mark.asyncio
async def test_async_batch_embeddings(mock_async_openai_client):
    """Test concurrent embedding generation."""
    from src.services.llm_service import AsyncLLMService

    texts = ["Text 1", "Text 2", "Text 3"]

    # Mock embeddings API
    async def mock_embed_create(*args, **kwargs):
        return Mock(data=[Mock(embedding=[0.1] * 1536)])

    mock_async_openai_client.embeddings.create = mock_embed_create

    llm_service = AsyncLLMService(mock_async_openai_client)
    embeddings = await llm_service.generate_embeddings_batch(texts)

    assert len(embeddings) == 3
    assert all(len(emb) == 1536 for emb in embeddings)
```

---

### 8.5 Async Tests with httpx and respx

```python
# tests/integration/test_async_llm_service.py
import pytest
import httpx
import respx
from openai import AsyncOpenAI


@pytest.mark.asyncio
@respx.mock
async def test_async_rate_limit_handling():
    """Test async handling of rate limits."""

    # Mock 429 then 200 response
    route = respx.post("https://api.openai.com/v1/chat/completions")
    route.side_effect = [
        httpx.Response(
            status_code=429,
            headers={"Retry-After": "1"},
            json={"error": {"message": "Rate limit exceeded"}},
        ),
        httpx.Response(
            status_code=200,
            json={
                "id": "success",
                "choices": [{"message": {"content": "Success"}}],
                "created": 123,
                "model": "gpt-4",
                "object": "chat.completion",
            },
        ),
    ]

    # Test with retry logic
    client = AsyncOpenAI(api_key="sk-test")

    # First call should fail
    with pytest.raises(Exception):
        await client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": "Hello"}],
        )

    # Second call should succeed
    response = await client.chat.completions.create(
        model="gpt-4",
        messages=[{"role": "user", "content": "Hello"}],
    )

    assert response.choices[0].message.content == "Success"
```

---

## 9. Best Practices for This Project

### 9.1 Testing Strategy

**Pyramid Distribution:**

```
         /\
        /E2E\      ~10 tests  - Full stack + real OpenAI (or VCR)
       /------\
      /Integr-\   ~90 tests  - Service layer + mock OpenAI
     /----------\
    /   Unit    \ ~200 tests - Pure logic, no I/O
   /-------------\
```

**LLM Mocking Strategy:**

| Test Type | Database | OpenAI Client | Use Case |
|-----------|----------|---------------|----------|
| **Unit** | None | None | Validators, formatters, pure logic |
| **Integration** | SQLite | Mock (pytest fixtures) | Service layer business logic |
| **Integration (VCR)** | SQLite | Real (VCR cassettes) | API integration, response parsing |
| **E2E** | Postgres | Mock (for speed) | Full workflows without LLM cost |
| **E2E (VCR)** | Postgres | Real (VCR cassettes) | Critical paths with real API |

---

### 9.2 When to Use Each Mocking Approach

| Scenario | Approach | Rationale |
|----------|----------|-----------|
| Testing business logic | Mock with pytest fixtures | Fast, deterministic |
| Testing API integration | VCR.py cassettes | Real API responses, no cost per run |
| Testing error handling | respx or Mock side_effects | Simulate rare errors (rate limits) |
| Testing RAG pipelines | VCR.py with semantic matcher | Real embeddings, but cached |
| CI/CD tests | VCR.py in record=none mode | No API calls, fast builds |
| Local development | Mock by default, VCR on demand | Fast feedback loop |

---

### 9.3 Recommended Workflow

**Daily Development:**

1. Write unit tests with no mocking (pure functions)
2. Write integration tests with mock OpenAI client
3. Run tests: `pytest tests/integration/ -v` (fast, no API calls)
4. Periodically record/update cassettes: `pytest --vcr-record=new_episodes`

**Before PR:**

1. Run full test suite: `pytest --vcr-record=none`
2. Check cassettes are committed: `git status tests/cassettes/`
3. Run E2E tests: `pytest tests/e2e/`

**CI/CD:**

1. Run integration tests with VCR (record=none)
2. Run E2E tests with VCR (record=none)
3. Fail if cassettes missing: `--vcr-record=none` enforces this

**Monthly Maintenance:**

1. Re-record cassettes: `pytest --vcr-record=all`
2. Review diffs: `git diff tests/cassettes/`
3. Update if OpenAI API changed

---

### 9.4 Code Quality Checklist

**Before Committing:**

- [ ] All tests pass with `--vcr-record=none`
- [ ] API keys redacted in cassettes (`filter_headers: [authorization]`)
- [ ] Cassettes are readable (YAML format)
- [ ] Test coverage ≥85%
- [ ] No hardcoded test data (use fixtures)
- [ ] Async tests use `@pytest.mark.asyncio`
- [ ] Fixture scopes are appropriate
- [ ] `app.dependency_overrides` cleaned up after tests

---

## 10. Anti-Patterns to Avoid

### 10.1 ❌ Not Cleaning Up `app.dependency_overrides`

**Problem:**

```python
def test_foo(api_client):
    app.dependency_overrides[get_openai_client] = lambda: mock_client
    # ... test logic ...
    # ❌ Forgot to clean up!

def test_bar(api_client):
    # ❌ Still using mock_client from previous test!
    pass
```

**Solution:**

```python
@pytest.fixture
def api_client_with_mock(mock_openai_client):
    app.dependency_overrides[get_openai_client] = lambda: mock_openai_client
    yield TestClient(app)
    # ✅ Always clean up
    app.dependency_overrides.clear()
```

---

### 10.2 ❌ Committing API Keys in Cassettes

**Problem:**

```yaml
# tests/cassettes/test_foo.yaml
interactions:
- request:
    headers:
      Authorization:
      - Bearer sk-proj-REAL_API_KEY_HERE  # ❌ Exposed!
```

**Solution:**

```python
# conftest.py
@pytest.fixture(scope="module")
def vcr_config():
    return {
        "filter_headers": ["authorization"],  # ✅ Redact API keys
        "filter_post_data_parameters": ["api_key"],
    }
```

**Result:**

```yaml
interactions:
- request:
    headers:
      Authorization:
      - Bearer ***REDACTED***  # ✅ Safe
```

---

### 10.3 ❌ Using Wrong Fixture Scope

**Problem:**

```python
@pytest.fixture(scope="session")  # ❌ Too broad!
def mock_openai_client():
    mock = Mock(spec=OpenAI)
    mock.chat.completions.create.return_value = default_response
    return mock
```

**Why Bad:** Tests may need different mock responses. Session-scoped fixture is shared, causing test pollution.

**Solution:**

```python
@pytest.fixture(scope="function")  # ✅ Fresh per test
def mock_openai_client():
    mock = Mock(spec=OpenAI)
    mock.chat.completions.create.return_value = default_response
    return mock
```

---

### 10.4 ❌ Hardcoding Test Data

**Problem:**

```python
def test_summarize():
    # ❌ Hardcoded UUIDs, dates, etc.
    response = client.post("/llm/summarize", json={
        "document_id": "123e4567-e89b-12d3-a456-426614174000",
        "timestamp": "2025-10-01T12:00:00Z"
    })
```

**Solution:**

```python
def test_summarize(test_document):  # ✅ Use fixtures
    response = client.post("/llm/summarize", json={
        "document_id": str(test_document.id),
        "timestamp": datetime.utcnow().isoformat()
    })
```

---

### 10.5 ❌ Not Testing Error Cases

**Problem:**

```python
def test_summarize_success():
    # ✅ Tests happy path
    response = client.post("/llm/summarize", json={...})
    assert response.status_code == 200

# ❌ Missing error tests!
```

**Solution:**

```python
def test_summarize_success():
    # Happy path
    pass

def test_summarize_document_not_found():
    # 404 error
    pass

def test_summarize_rate_limit():
    # 429 error
    pass

def test_summarize_timeout():
    # Timeout handling
    pass
```

---

### 10.6 ❌ Overly Broad Request Matching

**Problem:**

```python
def semantic_matcher(r1, r2):
    # ❌ Matches any request to same URL!
    return r1.uri == r2.uri
```

**Why Bad:** May replay wrong cassette if multiple tests hit same endpoint with different inputs.

**Solution:**

```python
def semantic_matcher(r1, r2):
    # ✅ Match on URL + method + key body fields
    if r1.uri != r2.uri or r1.method != r2.method:
        return False

    body1 = json.loads(r1.body)
    body2 = json.loads(r2.body)

    # Match on important fields only
    return body1.get("model") == body2.get("model") and \
           body1.get("messages") == body2.get("messages")
```

---

### 10.7 ❌ Not Using Type Hints with Mocks

**Problem:**

```python
def test_foo(mock_openai_client):
    # ❌ mypy can't check this
    result = mock_openai_client.chat.completions.create(...)
```

**Solution:**

```python
def test_foo(mock_openai_client: Mock):  # ✅ Type hint
    result = mock_openai_client.chat.completions.create(...)
    assert isinstance(result, ChatCompletion)
```

---

## 11. Recommended Implementation Plan

### Phase 1: Setup Infrastructure (Week 1)

**Tasks:**

1. **Install Dependencies**
   ```bash
   pip install pytest-recording respx openai pytest-asyncio
   ```

2. **Create Global Fixtures** (`tests/conftest.py`)
   - `mock_openai_client`
   - `mock_async_openai_client`
   - `api_client_with_mock_openai`
   - VCR configuration

3. **Update `src/api/dependencies.py`**
   - Add `get_openai_client()` factory
   - Add `get_async_openai_client()` factory

4. **Create Cassette Directory Structure**
   ```bash
   mkdir -p tests/cassettes/integration
   mkdir -p tests/cassettes/e2e
   ```

**Deliverables:**
- ✅ All fixtures working
- ✅ VCR.py configured
- ✅ Sample test passes with mock

---

### Phase 2: LLM Service Layer (Week 2)

**Tasks:**

1. **Create `src/services/llm_service.py`**
   - `LLMService.generate_summary()`
   - `LLMService.generate_embedding()`
   - `LLMService.generate_rag_response()`

2. **Create Integration Tests** (`tests/integration/test_llm_service.py`)
   - Test with mock OpenAI client
   - Test error handling (rate limits, timeouts)
   - Use `@pytest.mark.vcr` for selected tests

3. **Record First Cassettes**
   ```bash
   pytest tests/integration/test_llm_service.py --vcr-record=new_episodes
   ```

**Deliverables:**
- ✅ LLM service implemented
- ✅ Integration tests passing
- ✅ 5-10 cassettes recorded

---

### Phase 3: FastAPI Endpoints (Week 3)

**Tasks:**

1. **Create `src/api/v1/routes/llm.py`**
   - `/llm/summarize` endpoint
   - `/llm/embed` endpoint
   - `/llm/rag` endpoint

2. **Create Pydantic Models** (`src/api/v1/models/llm.py`)
   - Request/response models

3. **Create E2E Tests** (`tests/e2e/test_e2e_llm_integration.py`)
   - Test full stack (FastAPI → service → OpenAI)
   - Use VCR for real API responses

**Deliverables:**
- ✅ All endpoints working
- ✅ E2E tests passing
- ✅ 10+ cassettes recorded

---

### Phase 4: Error Simulation (Week 4)

**Tasks:**

1. **Create Error Simulation Tests**
   - Rate limit (429)
   - Authentication (401)
   - Timeout
   - Token limit exceeded

2. **Implement Retry Logic** (if not using Tenacity)
   - Exponential backoff
   - Max retries

3. **Create Error Cassettes**
   ```bash
   pytest tests/integration/test_llm_errors.py --vcr-record=new_episodes
   ```

**Deliverables:**
- ✅ All error scenarios tested
- ✅ Retry logic working
- ✅ Error cassettes recorded

---

### Phase 5: CI/CD Integration (Week 5)

**Tasks:**

1. **Update `.github/workflows/ci.yml`**
   - Run tests with `--vcr-record=none` (enforce cassettes)
   - Fail if cassettes missing

2. **Create Cassette Update Workflow** (`update-cassettes.yml`)
   - Monthly scheduled re-recording
   - Manual trigger option

3. **Document Workflow in README**

**Deliverables:**
- ✅ CI/CD passing with VCR
- ✅ Automated cassette updates
- ✅ Documentation complete

---

## 12. Summary and Next Steps

### Key Takeaways

1. **Use Factory Pattern + Fixture Injection** for dependency management
2. **VCR.py (pytest-recording)** for recording/replaying real API calls
3. **respx** for simulating errors and edge cases
4. **YAML format** for cassettes (human-readable, git-friendly)
5. **Fuzzy matching** for dynamic inputs (timestamps, UUIDs)
6. **Clean up `app.dependency_overrides`** after every test
7. **Redact API keys** in cassettes (`filter_headers: [authorization]`)

### Quick Start Commands

```bash
# Install dependencies
pip install pytest-recording respx openai pytest-asyncio

# Run tests with mocks (fast)
pytest tests/integration/ -v

# Record new cassettes (hits real API)
pytest tests/integration/ --vcr-record=new_episodes

# Run tests with cassettes only (no API calls)
pytest tests/integration/ --vcr-record=none

# Re-record all cassettes
pytest tests/integration/ --vcr-record=all
```

### References

- **pytest-recording**: https://github.com/kiwicom/pytest-recording
- **VCR.py**: https://vcrpy.readthedocs.io/
- **respx**: https://lundberg.github.io/respx/
- **FastAPI Testing**: https://fastapi.tiangolo.com/tutorial/testing/
- **pytest-asyncio**: https://pytest-asyncio.readthedocs.io/

---

**End of Phase 2 Research Document**
