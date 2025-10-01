# Phase 1: Existing LLM API Mocking Solutions for Python

**Research Date:** October 1, 2025
**Research Objective:** Identify and evaluate open-source libraries for mocking HTTP/API calls in Python tests, with focus on OpenAI API (embeddings and chat completions).

---

## Executive Summary

This research identifies **12 distinct solutions** for mocking HTTP requests in Python tests, ranging from general-purpose HTTP mocking libraries to OpenAI-specific testing tools and LangChain's built-in fake models.

### Top Recommendations for Phase 2 Evaluation

Based on maintenance status, GitHub activity, documentation quality, and OpenAI-specific support, the following solutions are recommended for deeper evaluation in Phase 2:

1. **pytest-recording** (546 stars) - VCR.py-powered pytest plugin, actively maintained through May 2025
2. **openai-responses** (27 stars) - OpenAI-specific pytest plugin, latest release March 2025
3. **respx** (722 stars) - Modern HTTPX mocking (OpenAI SDK uses httpx), released December 2024
4. **pytest-httpx** (417 stars) - Alternative HTTPX mocker with excellent pytest integration
5. **LangChain FakeEmbeddings/FakeListChatModel** - Built-in testing utilities for LangChain applications

**Why these 5?**
- **OpenAI Compatibility:** OpenAI SDK uses httpx as HTTP backend → respx/pytest-httpx are direct matches
- **Specific Support:** openai-responses built specifically for OpenAI API testing
- **Record/Replay:** pytest-recording provides VCR pattern for deterministic tests
- **LangChain Integration:** Built-in fakes eliminate external dependencies for LangChain pipelines

---

## Comparison Matrix

| Library | Stars | Forks | Last Update | Async | Pytest | License | Python | Maintenance | OpenAI-Specific |
|---------|-------|-------|-------------|-------|--------|---------|--------|-------------|-----------------|
| **VCR.py** | 2,900 | 414 | Dec 2024 | Partial | Plugin | MIT | 3.9+ | Active | No |
| **pytest-recording** | 546 | N/A | May 2025 | Yes | Native | MIT | 3.9+ | Active | No |
| **responses** | 4,300 | 358 | Mar 2025 | No | Manual | Apache 2.0 | 3.8+ | Active | No |
| **requests-mock** | 462 | 70 | Mar 2024 | No | Native | Apache 2.0 | 3.5+ | Low Activity | No |
| **betamax** | 567 | N/A | 2019 | No | Plugin | Apache 2.0 | 2.7+ | Inactive | No |
| **httpretty** | 2,100 | 268 | N/A | Partial | Manual | MIT | 3.6-3.9 | Unknown | No |
| **aioresponses** | 518 | N/A | Dec 2024 | Yes | Manual | MIT | 3.8+ | Healthy | No |
| **respx** | 722 | 47 | Dec 2024 | Yes | Native | BSD-3 | 3.8+ | Moderate | Indirect |
| **pytest-httpx** | 417 | 33 | Nov 2024 | Yes | Native | MIT | 3.9+ | Active | Indirect |
| **openai-responses** | 27 | N/A | Mar 2025 | Yes | Native | MIT | 3.9+ | Maintenance Mode | **YES** |
| **LangChain Fakes** | N/A | N/A | 2025 | Yes | Manual | MIT | 3.9+ | Active | **YES** |
| **MockAI Server** | N/A | N/A | 2024 | Yes | External | Unknown | 3.8+ | Unknown | **YES** |

**Key:**
- **Async:** Full async/await support
- **Pytest:** Native fixture support
- **OpenAI-Specific:** Built specifically for OpenAI API mocking
- **Indirect:** Works with OpenAI SDK's httpx backend

---

## Detailed Analysis

### 1. VCR.py

**GitHub:** https://github.com/kevin1024/vcrpy
**PyPI:** https://pypi.org/project/vcrpy/
**Stars:** 2,900 | **Forks:** 414 | **Last Release:** v7.0.0 (Dec 31, 2024)

#### Description
VCR.py records HTTP interactions and serializes them to cassette files (YAML by default). On subsequent test runs, VCR.py replays responses from cassettes instead of making real network requests.

#### Key Features
- Records and replays HTTP interactions (VCR pattern)
- Supports multiple HTTP libraries (requests, httplib2, urllib3, httpx, aiohttp)
- Configurable cassette storage formats (YAML, JSON)
- Multiple record modes: `once`, `new_episodes`, `none`, `all`
- Request matching strategies (URI, method, headers, body)
- Filter sensitive data (API keys, tokens)

#### Pros
- **Widely adopted:** 2,900+ stars, proven in production
- **Multi-library support:** Works with httpx (OpenAI SDK backend)
- **High-fidelity testing:** Captures real API responses
- **Python 3.13 support:** Latest Python versions supported
- **Active maintenance:** Released v7.0.0 in December 2024

#### Cons
- **Manual cassette management:** Developers must handle cassette files
- **Git repository bloat:** YAML cassettes can be large
- **Partial async support:** Not as seamless as dedicated async libraries
- **Learning curve:** VCR pattern requires understanding record modes
- **No OpenAI-specific helpers:** Generic HTTP recording

#### Python Support
3.9, 3.10, 3.11, 3.12, 3.13

#### Documentation Quality
**Excellent** - Comprehensive docs at https://vcrpy.readthedocs.io/

#### Example Usage
```python
import vcr
import requests

@vcr.use_cassette('fixtures/vcr_cassettes/synopsis.yaml')
def test_example():
    response = requests.get('https://api.openai.com/v1/embeddings')
    assert response.status_code == 200
```

#### Recommendation for Phase 2
**Include** - Strong candidate for record/replay pattern with OpenAI APIs.

---

### 2. pytest-recording

**GitHub:** https://github.com/kiwicom/pytest-recording
**PyPI:** https://pypi.org/project/pytest-recording/
**Stars:** 546 | **Last Update:** v0.13.4 (May 8, 2025)

#### Description
pytest-recording is a pytest plugin powered by VCR.py, designed to make HTTP recording/replay seamless in pytest test suites.

#### Key Features
- Pytest decorator: `@pytest.mark.vcr`
- Combines multiple VCR cassettes
- Network access blocking
- Rewrite recording mode (cassette regeneration)
- Integrates VCR.py with pytest workflow

#### Pros
- **Active maintenance:** Released May 2025
- **Pytest-native:** Decorator-based, minimal boilerplate
- **VCR.py benefits:** Inherits all VCR.py features
- **Network blocking:** Prevents accidental live API calls in CI/CD
- **Rewrite mode:** Easy cassette regeneration

#### Cons
- **Incompatible with pytest-vcr:** Must uninstall pytest-vcr first
- **Cassette management:** Still requires handling YAML files
- **No OpenAI-specific helpers:** Generic VCR wrapper

#### Python Support
3.9+

#### Documentation Quality
**Good** - Clear README and examples

#### Example Usage
```python
import pytest
import httpx

@pytest.mark.vcr
def test_openai_embedding():
    client = httpx.Client()
    response = client.post(
        "https://api.openai.com/v1/embeddings",
        json={"input": "test", "model": "text-embedding-3-small"}
    )
    assert response.status_code == 200
```

Run with:
```bash
pytest --record-mode=once  # First run: record
pytest                      # Subsequent runs: replay
```

#### Recommendation for Phase 2
**Include** - Top choice for VCR pattern with pytest integration.

---

### 3. responses

**GitHub:** https://github.com/getsentry/responses
**PyPI:** https://pypi.org/project/responses/
**Stars:** 4,300 | **Forks:** 358 | **Last Release:** v0.25.8 (Mar 2025)

#### Description
A utility library by Sentry for mocking the Python `requests` library. Intercepts HTTP requests made via `requests` and returns predefined responses.

#### Key Features
- Mocks `requests` library calls
- Decorator and context manager APIs
- Regex URL matching
- Response callbacks (dynamic responses)
- Request history inspection

#### Pros
- **Highly popular:** 4,300+ stars, industry standard
- **Well-maintained:** Sentry-backed, released March 2025
- **Simple API:** Easy to mock specific endpoints
- **Great documentation:** Comprehensive examples
- **Pytest integration:** Works well with pytest (manual fixture)

#### Cons
- **requests-only:** Does NOT work with httpx (OpenAI SDK uses httpx)
- **No async support:** Synchronous only
- **No recording:** Must manually define mock responses
- **Not OpenAI-specific:** Generic mocking

#### Python Support
3.8+

#### Documentation Quality
**Excellent** - https://github.com/getsentry/responses

#### Example Usage
```python
import responses
import requests

@responses.activate
def test_openai_mock():
    responses.add(
        responses.POST,
        'https://api.openai.com/v1/embeddings',
        json={'data': [{'embedding': [0.1, 0.2, 0.3]}]},
        status=200
    )

    resp = requests.post('https://api.openai.com/v1/embeddings')
    assert resp.status_code == 200
```

#### Recommendation for Phase 2
**Exclude** - OpenAI SDK uses httpx, not requests. Not compatible.

---

### 4. requests-mock

**GitHub:** https://github.com/jamielennox/requests-mock
**PyPI:** https://pypi.org/project/requests-mock/
**Stars:** 462 | **Forks:** 70 | **Last Release:** Mar 2024

#### Description
Creates a custom `requests` adapter for mocking HTTP responses. Integrates with pytest as a native fixture.

#### Key Features
- Native pytest fixture: `requests_mock`
- URI and regex matching
- Response callbacks
- Request history

#### Pros
- **Pytest fixture:** Zero boilerplate
- **Simple API:** Straightforward usage
- **Stable:** Mature project

#### Cons
- **requests-only:** Does NOT work with httpx (OpenAI SDK)
- **Low maintenance:** No releases in past 12 months
- **No async support**
- **Not OpenAI-specific**

#### Python Support
3.5+

#### Documentation Quality
**Good** - https://requests-mock.readthedocs.io/

#### Example Usage
```python
def test_url(requests_mock):
    requests_mock.get('http://test.com', text='data')
    assert 'data' == requests.get('http://test.com').text
```

#### Recommendation for Phase 2
**Exclude** - OpenAI SDK uses httpx, not requests. Not compatible.

---

### 5. betamax

**GitHub:** https://github.com/betamaxpy/betamax
**PyPI:** https://pypi.org/project/betamax/
**Stars:** 567 | **Last Release:** April 2019

#### Description
VCR imitation designed specifically for `python-requests`. Records HTTP interactions to cassettes.

#### Key Features
- VCR pattern for requests library
- Record modes: `once`, `all`, `none`, `new_episodes`
- Cassette library management
- pytest and unittest integrations

#### Pros
- **Mature API:** Well-designed VCR pattern
- **Good documentation:** Comprehensive
- **Cassette-based:** Deterministic testing

#### Cons
- **Inactive:** Last release April 2019 (6+ years old)
- **requests-only:** Does NOT work with httpx
- **No async support**
- **Maintenance status: INACTIVE**

#### Python Support
2.7, 3.x (outdated)

#### Documentation Quality
**Excellent** - https://betamax.readthedocs.io/

#### Recommendation for Phase 2
**Exclude** - Inactive project, incompatible with OpenAI SDK.

---

### 6. httpretty

**GitHub:** https://github.com/gabrielfalcao/HTTPretty
**Stars:** 2,100 | **Forks:** 268

#### Description
HTTP client mocking at the socket level. Monkey-patches Python's socket module to intercept HTTP requests.

#### Key Features
- Socket-level interception
- Works with multiple HTTP libraries
- Decorator and context manager APIs
- URI matching

#### Pros
- **Multi-library support:** Can mock httpx, requests, urllib
- **Socket-level:** Catches HTTP from any source
- **Mature project:** 2,100+ stars

#### Cons
- **Socket patching:** Can cause unexpected side effects
- **Maintenance unclear:** Last update date not confirmed
- **Python version support:** Only 3.6-3.9 documented
- **No OpenAI-specific helpers**
- **Complex debugging:** Socket-level mocking is opaque

#### Python Support
3.6, 3.7, 3.8, 3.9 (3.10+ unclear)

#### Documentation Quality
**Good** - https://httpretty.readthedocs.io/

#### Example Usage
```python
import httpretty
import httpx

@httpretty.activate
def test_example():
    httpretty.register_uri(
        httpretty.POST,
        "https://api.openai.com/v1/embeddings",
        body='{"data": [{"embedding": [0.1, 0.2]}]}'
    )

    response = httpx.post("https://api.openai.com/v1/embeddings")
    assert response.status_code == 200
```

#### Recommendation for Phase 2
**Exclude** - Socket-level mocking is too invasive; unclear maintenance status.

---

### 7. aioresponses

**GitHub:** https://github.com/pnuckowski/aioresponses
**PyPI:** https://pypi.org/project/aioresponses/
**Stars:** 518 | **Last Update:** Dec 2024

#### Description
Helper for mocking async HTTP requests in `aiohttp` package.

#### Key Features
- Async/await support (aiohttp)
- Decorator and context manager APIs
- JSON payload mocking
- Supported methods: GET, POST, PUT, PATCH, DELETE, OPTIONS

#### Pros
- **Async-first:** Designed for async workflows
- **Active maintenance:** Updated December 2024
- **Simple API:** Similar to responses library
- **Good for aiohttp users**

#### Cons
- **aiohttp-only:** Does NOT work with httpx (OpenAI SDK uses httpx)
- **Not OpenAI-specific**
- **Maintenance classified as "Healthy" but low PR activity**

#### Python Support
3.8+

#### Documentation Quality
**Good** - Clear README with examples

#### Example Usage
```python
import aiohttp
import asyncio
from aioresponses import aioresponses

@aioresponses()
def test_request(mocked):
    mocked.get('http://example.com', status=200, body='test')

    async def fetch():
        session = aiohttp.ClientSession()
        resp = await session.get('http://example.com')
        return await resp.text()

    loop = asyncio.get_event_loop()
    result = loop.run_until_complete(fetch())
    assert result == 'test'
```

#### Recommendation for Phase 2
**Exclude** - OpenAI SDK uses httpx, not aiohttp.

---

### 8. respx

**GitHub:** https://github.com/lundberg/respx
**PyPI:** https://pypi.org/project/respx/
**Stars:** 722 | **Forks:** 47 | **Last Release:** v0.22.0 (Dec 19, 2024)

#### Description
Mock HTTPX with awesome request patterns and response side effects. Recommended by OpenAI for mocking their SDK.

#### Key Features
- Mocks HTTPX (sync and async)
- Native pytest fixture: `respx_mock`
- Pattern-based request matching (regex, params, headers)
- Response callbacks for dynamic responses
- Built-in pytest marker: `@pytest.mark.respx`

#### Pros
- **HTTPX-native:** Perfect match for OpenAI SDK
- **Async support:** Full async/await
- **Pytest integration:** Native fixture and marker
- **Pattern matching:** Powerful request matching
- **OpenAI recommended:** Mentioned in OpenAI testing docs

#### Cons
- **Maintenance status:** Classified as "Inactive" (low PR activity)
- **No recording:** Must manually define responses
- **Not OpenAI-specific:** Generic HTTPX mocker

#### Python Support
3.8+ (dropped 3.7 in v0.22.0)

#### Documentation Quality
**Excellent** - https://lundberg.github.io/respx/

#### Example Usage
```python
import respx
import httpx
from httpx import Response

@respx.mock
def test_openai_embedding():
    respx.post("https://api.openai.com/v1/embeddings").mock(
        return_value=Response(200, json={
            "data": [{"embedding": [0.1, 0.2, 0.3]}]
        })
    )

    client = httpx.Client()
    response = client.post("https://api.openai.com/v1/embeddings")
    assert response.status_code == 200
```

#### Recommendation for Phase 2
**Include** - Top choice for OpenAI SDK testing (httpx-based).

---

### 9. pytest-httpx

**GitHub:** https://github.com/Colin-b/pytest_httpx
**PyPI:** https://pypi.org/project/pytest-httpx/
**Stars:** 417 | **Forks:** 33 | **Last Release:** v0.35.0 (Nov 28, 2024)

#### Description
pytest fixture to mock HTTPX requests. Alternative to respx with different API design.

#### Key Features
- Native pytest fixture: `httpx_mock`
- Automatic request interception
- Match on URL, headers, params, body, files, extensions
- Dynamic callbacks
- Python 3.13 support

#### Pros
- **HTTPX-native:** Works with OpenAI SDK
- **Active maintenance:** Released November 2024
- **Pytest fixture:** Zero boilerplate
- **Partial matching:** unittest.mock.ANY support
- **Excellent error messages**

#### Cons
- **No recording:** Manual response definition
- **Not OpenAI-specific**
- **Smaller community** than respx

#### Python Support
3.9+

#### Documentation Quality
**Excellent** - https://colin-b.github.io/pytest_httpx/

#### Example Usage
```python
import httpx

def test_openai(httpx_mock):
    httpx_mock.add_response(
        url="https://api.openai.com/v1/embeddings",
        json={"data": [{"embedding": [0.1, 0.2, 0.3]}]}
    )

    client = httpx.Client()
    response = client.post("https://api.openai.com/v1/embeddings")
    assert response.status_code == 200
```

#### Recommendation for Phase 2
**Include** - Strong alternative to respx for OpenAI SDK testing.

---

### 10. openai-responses

**GitHub:** https://github.com/mharrisb1/openai-responses-python
**PyPI:** https://pypi.org/project/openai-responses/
**Stars:** 27 | **Last Release:** v0.12.0 (Mar 17, 2025)

#### Description
Pytest plugin for automatically mocking OpenAI requests. Built on top of respx.

#### Key Features
- **OpenAI-specific:** Automatically generates realistic OpenAI responses
- Decorator: `@openai_responses.mock()`
- Supports: Chat, Embeddings, Files, Models, Moderations, Assistants, Threads, Messages
- Streaming support (added v0.4)
- Powered by respx (httpx mocking)

#### Pros
- **OpenAI-native:** Built specifically for OpenAI API
- **Realistic responses:** Auto-generates valid OpenAI response structures
- **Recent release:** March 2025
- **Pytest integration:** Decorator-based
- **Streaming support:** Handles async streaming responses

#### Cons
- **Maintenance mode:** Creator states project in maintenance unless community interest
- **Small community:** Only 27 stars
- **respx dependency:** Requires understanding respx internals
- **Limited documentation:** Basic examples only

#### Python Support
3.9+

#### Documentation Quality
**Good** - https://mharrisb1.github.io/openai-responses-python/

#### Example Usage
```python
import openai
import openai_responses

@openai_responses.mock()
def test_create_embedding():
    client = openai.Client(api_key="sk-fake123")

    # Auto-generates realistic response
    response = client.embeddings.create(
        model="text-embedding-3-small",
        input="Hello world"
    )

    assert response.model == "text-embedding-3-small"
    assert len(response.data[0].embedding) > 0
```

#### Recommendation for Phase 2
**Include** - Best OpenAI-specific solution, but verify maintenance trajectory.

---

### 11. LangChain FakeEmbeddings & FakeListChatModel

**Documentation:**
- https://python.langchain.com/docs/integrations/text_embedding/fake/
- https://python.langchain.com/api_reference/core/language_models/langchain_core.language_models.fake_chat_models.FakeListChatModel.html

#### Description
Built-in fake models provided by LangChain for testing LangChain applications without making actual API calls.

#### Key Features

**FakeEmbeddings:**
- Generates embeddings by sampling from normal distribution
- Configurable embedding size
- Designed for unit testing LangChain pipelines

**FakeListChatModel:**
- Returns predefined list of responses
- Cycles through responses in order
- Supports streaming simulation
- No external API calls

#### Pros
- **LangChain-native:** Zero configuration for LangChain apps
- **No external dependencies:** Built into LangChain core
- **Deterministic:** Predefined responses for reproducible tests
- **Active maintenance:** Updated with LangChain releases
- **Fast:** No network latency

#### Cons
- **LangChain-specific:** Only works within LangChain ecosystem
- **Not real responses:** Generated data may not reflect real API behavior
- **Limited flexibility:** Fixed response patterns
- **No recording:** Cannot capture real API responses

#### Python Support
3.9+ (LangChain requirement)

#### Documentation Quality
**Excellent** - Part of official LangChain docs

#### Example Usage

**FakeEmbeddings:**
```python
from langchain_core.embeddings import FakeEmbeddings

embeddings = FakeEmbeddings(size=1536)
embedded_query = embeddings.embed_query("test text")

assert len(embedded_query) == 1536
```

**FakeListChatModel:**
```python
from langchain_core.language_models import FakeListChatModel

responses = ["Response 1", "Response 2", "Response 3"]
llm = FakeListChatModel(responses=responses)

# Cycles through responses
output1 = llm.invoke("question 1")  # "Response 1"
output2 = llm.invoke("question 2")  # "Response 2"
output3 = llm.invoke("question 3")  # "Response 3"
output4 = llm.invoke("question 4")  # "Response 1" (cycles)
```

#### Recommendation for Phase 2
**Include** - Essential for LangChain testing, simple and effective.

---

### 12. MockAI Server

**GitHub:** https://github.com/polly3d/mockai

#### Description
Mock server for OpenAI's API. Allows simulation of Chat Completions API responses for development and testing.

#### Key Features
- Standalone mock server
- Simulates OpenAI Chat Completions API
- Development and testing purposes

#### Pros
- **OpenAI-specific:** Built for OpenAI API
- **Standalone:** No code changes required
- **Development-friendly:** Can be used in local dev environment

#### Cons
- **External server:** Requires running separate process
- **Limited documentation:** Minimal examples
- **Maintenance unclear:** Unknown activity level
- **Chat-only:** May not support embeddings (unclear)
- **Additional complexity:** Network overhead for tests

#### Python Support
3.8+ (assumed)

#### Documentation Quality
**Poor** - Minimal README

#### Recommendation for Phase 2
**Exclude** - External server adds complexity; better alternatives exist.

---

## OpenAI-Specific Solutions Summary

### Direct OpenAI API Mocking

| Solution | Type | Status | Pros | Cons |
|----------|------|--------|------|------|
| **openai-responses** | Pytest plugin | Maintenance mode | Auto-generates OpenAI responses | Small community |
| **MockAI Server** | Mock server | Unknown | Standalone process | Limited docs, external dependency |

### Indirect (via HTTPX - OpenAI SDK Backend)

| Solution | Type | Status | Pros | Cons |
|----------|------|--------|------|------|
| **respx** | HTTPX mocker | Moderate | OpenAI-recommended, powerful patterns | No recording |
| **pytest-httpx** | HTTPX mocker | Active | Pytest-native, excellent docs | Manual response definition |

### LangChain-Specific

| Solution | Type | Status | Pros | Cons |
|----------|------|--------|------|------|
| **FakeEmbeddings** | Built-in fake | Active | Zero config for LangChain | Only works in LangChain |
| **FakeListChatModel** | Built-in fake | Active | Deterministic, fast | Fixed response patterns |

---

## LangChain Testing Utilities

### LangSmith Integration

**Documentation:** https://docs.smith.langchain.com/

LangSmith provides tracing, debugging, and evaluation for LangChain applications.

#### Key Features for Testing

1. **Tracing Control:**
   - Enable: `LANGCHAIN_TRACING_V2="true"`
   - Disable in tests: `ls.tracing_context(enabled=False)`

2. **Test Caching:**
   - Set `LANGSMITH_TEST_CACHE=path/to/cache`
   - Cache LLM responses for faster CI/CD

3. **Unit Test Decorator:**
   - `@traceable` decorator for pytest test cases
   - Captures trace data during tests

#### Pros
- **Observability:** Full trace visibility for debugging
- **Caching:** Speed up tests with cached LLM responses
- **Evaluation:** Run evaluations with pytest

#### Cons
- **External service:** Requires LangSmith account
- **Not mocking:** Tracing tool, not a mock framework
- **Cost:** May incur LangSmith costs

#### Recommendation for Phase 2
**Exclude** - Tracing tool, not a mocking solution. Useful for debugging, not unit testing.

---

## Recommendations for Phase 2

### Tier 1: High Priority Evaluation

These solutions should be implemented and tested in Phase 2:

#### 1. **pytest-recording** (VCR Pattern)
- **Why:** Record real OpenAI API responses, replay in tests
- **Use Case:** High-fidelity testing with real API response structures
- **Best For:** Integration tests, API behavior validation
- **Implementation Effort:** Medium (cassette management)

#### 2. **openai-responses** (OpenAI-Specific)
- **Why:** Built specifically for OpenAI API, auto-generates realistic responses
- **Use Case:** Unit tests for OpenAI integrations
- **Best For:** Fast unit tests, predictable responses
- **Implementation Effort:** Low (decorator-based)
- **Risk:** Maintenance mode, verify community support

#### 3. **respx** (HTTPX Mocking)
- **Why:** OpenAI SDK uses httpx, respx is recommended by OpenAI
- **Use Case:** Fine-grained control over mock responses
- **Best For:** Unit tests, custom response scenarios
- **Implementation Effort:** Low (pytest fixture)

#### 4. **pytest-httpx** (Alternative HTTPX Mocker)
- **Why:** Active maintenance, excellent pytest integration
- **Use Case:** Alternative to respx with simpler API
- **Best For:** Unit tests, developers preferring fixture-based API
- **Implementation Effort:** Low (pytest fixture)

#### 5. **LangChain FakeEmbeddings/FakeListChatModel** (LangChain-Native)
- **Why:** Built into LangChain, zero external dependencies
- **Use Case:** Testing LangChain pipelines without OpenAI calls
- **Best For:** Unit tests of LangChain logic
- **Implementation Effort:** Very Low (import and use)

### Tier 2: Situational Use

Consider these for specific scenarios:

- **VCR.py** - If pytest-recording is insufficient, use VCR.py directly
- **responses** - If any part of codebase uses `requests` library

### Tier 3: Not Recommended

Exclude these from Phase 2:

- **betamax** - Inactive (last release 2019)
- **httpretty** - Socket-level mocking too invasive
- **aioresponses** - aiohttp-specific, not compatible
- **requests-mock** - requests-specific, not compatible
- **MockAI Server** - Adds unnecessary complexity

---

## Phase 2 Evaluation Criteria

For each Tier 1 solution, evaluate:

### 1. Implementation Complexity
- Time to first working test
- Boilerplate required
- Learning curve for team

### 2. Developer Experience
- API clarity
- Error messages
- Debugging support

### 3. Test Reliability
- Flakiness
- Edge case handling
- CI/CD performance

### 4. Maintenance Burden
- Cassette/fixture management
- Version compatibility
- Breaking changes

### 5. OpenAI Compatibility
- Embeddings API support
- Chat Completions API support
- Streaming support
- Error response handling

### 6. LangChain Integration
- Compatibility with LangChain components
- RAG pipeline testing
- Agent testing

---

## Implementation Strategy Recommendation

### Hybrid Approach

Based on this research, a **hybrid mocking strategy** is recommended:

```
┌─────────────────────────────────────────────────────────────┐
│                     Testing Strategy                         │
├─────────────────────────────────────────────────────────────┤
│ Layer 1: Unit Tests (Fast, Isolated)                        │
│   - LangChain FakeEmbeddings/FakeListChatModel              │
│   - openai-responses (predictable mock responses)           │
│   - respx/pytest-httpx (custom scenarios)                   │
│                                                              │
│ Layer 2: Integration Tests (Realistic, Recorded)            │
│   - pytest-recording (VCR cassettes from real API)          │
│   - First run: Record real OpenAI responses                 │
│   - Subsequent runs: Replay cassettes                       │
│                                                              │
│ Layer 3: E2E Tests (Real API, Rate-Limited)                 │
│   - Real OpenAI API calls                                   │
│   - Run nightly or on release branches                      │
│   - LangSmith tracing for debugging                         │
└─────────────────────────────────────────────────────────────┘
```

### Why Hybrid?

1. **Speed:** FakeEmbeddings/openai-responses for fast unit tests (< 100ms)
2. **Realism:** pytest-recording for integration tests with real API responses
3. **Flexibility:** respx/pytest-httpx for edge cases and error scenarios
4. **Cost:** Minimize OpenAI API calls in CI/CD

---

## Conclusion

This research identified **12 distinct solutions** across 4 categories:

1. **General HTTP Mocking:** VCR.py, pytest-recording, responses, requests-mock, betamax, httpretty
2. **Async HTTP Mocking:** aioresponses, respx, pytest-httpx
3. **OpenAI-Specific:** openai-responses, MockAI Server
4. **LangChain Built-ins:** FakeEmbeddings, FakeListChatModel

**Top 5 Recommendations for Phase 2:**

1. **pytest-recording** - Record/replay pattern with VCR.py
2. **openai-responses** - OpenAI-specific, auto-generates responses
3. **respx** - HTTPX mocking, OpenAI-recommended
4. **pytest-httpx** - Alternative HTTPX mocker, active maintenance
5. **LangChain Fakes** - Built-in, zero config for LangChain

**Next Steps:**

- **Phase 2:** Implement proof-of-concept tests with each Tier 1 solution
- **Phase 3:** Compare developer experience and test reliability
- **Phase 4:** Document final mocking strategy and best practices

---

**Research Completed:** October 1, 2025
**Researcher:** Claude Code (LLM Agent)
**Sources:** GitHub, PyPI, official documentation, web search results
