# Epic F4-E1: LangChain Provider Adapter Mock Pattern

## Document Metadata
```yaml
document_type: epic
epic_id: F4-E1
version: 1.0
created_date: 2025-10-01
parent_documents:
  - feature-f4-testing-infrastructure.md
  - vision.md
status: proposed
owner: engineering_lead
sprint: Sprint 8
story_points: 15
effort_hours: 30
priority: P1
risk_level: LOW
```

## Epic Overview

**Name:** LangChain Provider Adapter Mock Pattern
**Feature:** F4 - Testing Infrastructure Enhancement
**Priority:** P1 (High Value)
**Sprint:** Sprint 8
**Estimated Story Points:** 15 SP (~30 hours)

## Parent Context

**Feature:** Testing Infrastructure Enhancement - LangChain Provider Adapter Mocking
**Feature Reference:** feature-f4-testing-infrastructure.md
**Vision Reference:** vision.md

## Description

Implement a **LangChain Provider Adapter Mock Pattern** that enables fast, deterministic testing of LLM integrations without API costs. This creates reusable mock adapters implementing LangChain's `BaseEmbeddings` and `BaseChatModel` interfaces, using YAML fixtures for deterministic responses.

**Key Innovation**: Mock at the **LangChain ↔ Provider Adapter boundary**, not the HTTP layer. This teaches us how to build real provider adapters for enterprise LLM gateways.

**Scope**:
- Mock adapters for **embeddings** and **chat** only (our current use cases)
- Other methods return `NotImplementedError`
- 5-10 pilot tests demonstrating the pattern
- Reusable infrastructure for future adapter development
- Foundation for enterprise gateway adapters

**This is NOT a full test migration** - this is infrastructure setup with pilot validation.

## Business Value

### Primary Benefits
- **Zero API Costs in CI/CD**: No OpenAI API calls during test execution
- **Fast Tests**: <1s execution (vs 112s with real API)
- **Developer Experience**: Run tests without API key configuration
- **Provider-Agnostic**: Works with OpenAI, Anthropic, enterprise gateways
- **Learning Tool**: Template for building real provider adapters

### Financial Impact
- **Initial Investment**: $2,600 (26 hours @ $100/hr)
- **Annual Savings**: ~$4,000 (CI/CD API costs + developer time)
- **ROI**: 150%+ Year 1
- **Break-Even**: ~6 months

### Strategic Value
- **Enterprise Readiness**: Prepares us for custom enterprise gateway adapters
- **Multi-Provider Support**: Foundation for Anthropic, Cohere, etc.
- **Developer Velocity**: Faster test feedback loop
- **Reusable Pattern**: Template for all future provider integrations

## Problem Statement

**Current State:**
- Tests make real OpenAI API calls → costs, slow execution, flaky
- No way to test without API keys
- Difficult to simulate error scenarios
- Can't test with enterprise LLM gateways

**Desired State:**
- Mock adapters return deterministic responses
- Zero API costs in CI/CD
- Tests run in <1s
- Easy to add new test scenarios
- Template for real provider adapters

**Gap:**
- No mocking infrastructure at LangChain adapter layer
- No fixture library for common test scenarios
- No dependency injection pattern for provider switching

## Proposed Solution

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Application Layer                        │
│                     (FastAPI Endpoints)                      │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    Dependency Injection                      │
│          get_embeddings_provider() / get_chat_provider()     │
│                                                              │
│    if USE_MOCK_ADAPTERS=true:                               │
│        return MockEmbeddings / MockChatModel                │
│    else:                                                     │
│        return OpenAIEmbeddings / ChatOpenAI                 │
└──────────────────────────┬──────────────────────────────────┘
                           │
           ┌───────────────┴────────────────┐
           ▼                                ▼
┌──────────────────────┐      ┌──────────────────────┐
│   Mock Adapters      │      │   Real Adapters      │
│                      │      │                      │
│  MockEmbeddings      │      │  OpenAIEmbeddings    │
│  MockChatModel       │      │  ChatOpenAI          │
│                      │      │                      │
│  ↓                   │      │  ↓                   │
│  YAML Fixtures       │      │  OpenAI API          │
└──────────────────────┘      └──────────────────────┘
```

### Core Components

**1. Mock Adapter Classes**

```python
# src/testing/mock_adapters/embeddings.py
from langchain.embeddings.base import Embeddings
from typing import List
import yaml

class MockEmbeddings(Embeddings):
    """Mock LangChain embeddings adapter using YAML fixtures."""

    def __init__(self, fixture_path: str = "tests/fixtures/mock_adapters/embeddings.yaml"):
        self.fixtures = self._load_fixtures(fixture_path)

    def embed_documents(self, texts: List[str]) -> List[List[float]]:
        """Return mock embeddings from fixture."""
        return [self._get_embedding(text) for text in texts]

    def embed_query(self, text: str) -> List[float]:
        """Return mock embedding for single query."""
        return self._get_embedding(text)

    def _get_embedding(self, text: str) -> List[float]:
        """Lookup embedding from fixtures by text hash or key."""
        # Implementation: hash text → lookup fixture → return vector
        pass

    def _load_fixtures(self, path: str) -> dict:
        """Load YAML fixtures from file."""
        with open(path, 'r') as f:
            return yaml.safe_load(f)
```

```python
# src/testing/mock_adapters/chat.py
from langchain.chat_models.base import BaseChatModel
from langchain.schema import ChatResult, ChatGeneration, AIMessage
from typing import List, Any

class MockChatModel(BaseChatModel):
    """Mock LangChain chat model using YAML fixtures."""

    def __init__(self, fixture_path: str = "tests/fixtures/mock_adapters/chat.yaml"):
        self.fixtures = self._load_fixtures(fixture_path)

    def _call(self, messages: List[Any], stop: List[str] = None, **kwargs) -> str:
        """Return mock response from fixture."""
        return self._get_response(messages)

    def _generate(self, messages: List[Any], stop: List[str] = None, **kwargs) -> ChatResult:
        """Return mock ChatResult."""
        response = self._call(messages, stop, **kwargs)
        return ChatResult(
            generations=[ChatGeneration(message=AIMessage(content=response))]
        )

    def _get_response(self, messages: List[Any]) -> str:
        """Lookup response from fixtures by message hash or key."""
        # Implementation: hash messages → lookup fixture → return response
        pass

    def _load_fixtures(self, path: str) -> dict:
        """Load YAML fixtures from file."""
        with open(path, 'r') as f:
            return yaml.safe_load(f)

    @property
    def _llm_type(self) -> str:
        return "mock_chat_model"
```

**2. YAML Fixture Format**

```yaml
# tests/fixtures/mock_adapters/embeddings.yaml
embeddings:
  - key: "simple_text"
    text: "This is a test document"
    vector: [0.1, 0.2, 0.3, ..., 0.5]  # 1536 dimensions

  - key: "product_vision"
    text: "Our vision is to build an AI-powered document system"
    vector: [0.2, 0.3, 0.4, ..., 0.6]

  - key: "technical_spec"
    text: "The system uses PostgreSQL with pgvector extension"
    vector: [0.15, 0.25, 0.35, ..., 0.55]
```

```yaml
# tests/fixtures/mock_adapters/chat.yaml
completions:
  - key: "simple_greeting"
    prompt: "Say hello"
    response: "Hello! How can I help you today?"

  - key: "vision_summary"
    prompt: "Summarize the product vision"
    response: "The product vision focuses on hierarchical document management with AI-powered semantic search and relationship tracking."

  - key: "technical_question"
    prompt: "What database does this project use?"
    response: "This project uses PostgreSQL 15+ with the pgvector extension for vector storage."
```

**3. Dependency Injection Pattern**

```python
# src/api/dependencies.py
import os
from langchain.embeddings import OpenAIEmbeddings
from langchain.chat_models import ChatOpenAI

def get_embeddings_provider():
    """Return embeddings provider (mock or real based on env)."""
    if os.getenv("USE_MOCK_ADAPTERS", "false").lower() == "true":
        from src.testing.mock_adapters.embeddings import MockEmbeddings
        return MockEmbeddings()
    else:
        return OpenAIEmbeddings()

def get_chat_provider():
    """Return chat provider (mock or real based on env)."""
    if os.getenv("USE_MOCK_ADAPTERS", "false").lower() == "true":
        from src.testing.mock_adapters.chat import MockChatModel
        return MockChatModel()
    else:
        return ChatOpenAI()
```

**4. pytest Fixtures**

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient
from src.api.main import app
from src.api.dependencies import get_embeddings_provider, get_chat_provider
from src.testing.mock_adapters.embeddings import MockEmbeddings
from src.testing.mock_adapters.chat import MockChatModel

@pytest.fixture
def mock_embeddings_adapter():
    """Return configured mock embeddings adapter."""
    return MockEmbeddings()

@pytest.fixture
def mock_chat_adapter():
    """Return configured mock chat model."""
    return MockChatModel()

@pytest.fixture
def api_client_with_mock_adapters(mock_embeddings_adapter, mock_chat_adapter):
    """FastAPI test client with mock adapters injected."""
    app.dependency_overrides[get_embeddings_provider] = lambda: mock_embeddings_adapter
    app.dependency_overrides[get_chat_provider] = lambda: mock_chat_adapter

    client = TestClient(app)
    yield client

    # Cleanup
    app.dependency_overrides.clear()
```

**5. Test Example**

```python
# tests/pilot/test_mock_embeddings.py
import pytest

def test_embedding_simple_text(api_client_with_mock_adapters):
    """Test embedding generation using mock adapter."""
    response = api_client_with_mock_adapters.post(
        "/api/v1/embeddings",
        json={"text": "This is a test document"}
    )

    assert response.status_code == 200
    embedding = response.json()["embedding"]
    assert len(embedding) == 1536
    assert embedding[0] == 0.1  # From fixture
    # Deterministic: same input always returns same output
```

## Acceptance Criteria

### AC1: Mock Adapter Classes Implemented
- [ ] `MockEmbeddings` class implementing `BaseEmbeddings` interface
  - `embed_documents(texts: List[str]) -> List[List[float]]`
  - `embed_query(text: str) -> List[float]`
  - YAML fixture-based response lookup (hash-based or key-based)
  - Other methods raise `NotImplementedError`
- [ ] `MockChatModel` class implementing `BaseChatModel` interface
  - `_call(messages, stop=None, **kwargs) -> str`
  - `_generate(messages, stop=None, **kwargs) -> ChatResult`
  - YAML fixture-based response lookup
  - Other methods raise `NotImplementedError`
- [ ] Type hints on all methods
- [ ] Docstrings on all public methods
- [ ] Unit tests for mock adapter classes (≥85% coverage)

### AC2: YAML Fixture Library Created
- [ ] Fixture schema documented (prompt/query → response mapping)
- [ ] 5-10 embedding fixtures (common test scenarios)
  - Simple text
  - Product vision
  - Technical documentation
  - Long document (>1000 chars)
  - Empty string (edge case)
- [ ] 5-10 chat completion fixtures (common test scenarios)
  - Simple greeting
  - Summary request
  - Question answering
  - Multi-turn conversation
  - Error scenario
- [ ] Fixtures stored in `tests/fixtures/mock_adapters/`
- [ ] Easy to add new scenarios (copy-paste template)
- [ ] Total fixture size <100KB (git-friendly)
- [ ] README explaining fixture format

### AC3: Dependency Injection Implemented
- [ ] `get_embeddings_provider()` in `src/api/dependencies.py`
  - Environment-based: `USE_MOCK_ADAPTERS=true` → mock, else real
  - Returns either mock adapter or real OpenAI embeddings
- [ ] `get_chat_provider()` in `src/api/dependencies.py`
  - Same pattern as embeddings
- [ ] pytest fixtures in `tests/conftest.py`
  - `mock_embeddings_adapter` - Returns configured mock
  - `mock_chat_adapter` - Returns configured mock
  - `api_client_with_mock_adapters` - FastAPI client with mocks injected
- [ ] Environment variable handling tested

### AC4: Pilot Tests Created (5-10 Tests)
- [ ] 3 embedding tests demonstrating the pattern
  - Simple embedding test
  - Batch embedding test
  - Edge case test (empty string, long text)
- [ ] 3 chat tests demonstrating the pattern
  - Simple chat response test
  - Multi-turn conversation test
  - Streaming test (optional, may raise NotImplementedError)
- [ ] 2 error scenario tests
  - NotImplementedError for unsupported methods
  - Invalid fixture lookup
- [ ] All pilot tests pass in <1s total
- [ ] Tests demonstrate deterministic behavior (same input → same output)
- [ ] Test documentation (comments, docstrings)

### AC5: CI/CD Integration
- [ ] GitHub Actions uses mock adapters by default (`USE_MOCK_ADAPTERS=true`)
- [ ] Zero API calls during CI test runs (verified in workflow logs)
- [ ] CI/CD workflow updated in `.github/workflows/ci.yml`
- [ ] Optional weekly smoke test with real API documented (not implemented yet)

### AC6: Documentation & Developer Guide
- [ ] Developer guide: "How to Add Test Scenarios" (CLAUDE.md)
  - How to add new embedding fixtures
  - How to add new chat fixtures
  - How to create tests with mock adapters
- [ ] Template: "Building a Real Provider Adapter" (wiki)
  - Architecture overview
  - Interface requirements
  - Example: Anthropic adapter template
  - Example: Enterprise gateway adapter template
- [ ] Troubleshooting guide for common issues
  - Fixture not found error
  - Hash collision handling
  - Mock adapter not injected in test
- [ ] Code quality maintained (85% coverage, linting passes)

## User Stories

### User Story Breakdown (5 Stories, 15 SP Total)

- [ ] #TBD: **US-F4-E1-S1: Mock Adapter Classes** (5 SP, 10 hours)
  - Implement MockEmbeddings and MockChatModel classes
  - YAML fixture loader with hash-based lookup
  - Unit tests for adapter classes
  - Files: `src/testing/mock_adapters/embeddings.py`, `src/testing/mock_adapters/chat.py`

- [ ] #TBD: **US-F4-E1-S2: YAML Fixture Library** (3 SP, 6 hours)
  - Create fixture schema documentation
  - 5-10 embedding fixtures
  - 5-10 chat completion fixtures
  - Fixture validation (correct dimensions, format)
  - Files: `tests/fixtures/mock_adapters/embeddings.yaml`, `tests/fixtures/mock_adapters/chat.yaml`

- [ ] #TBD: **US-F4-E1-S3: Dependency Injection & Test Fixtures** (3 SP, 6 hours)
  - Add `get_embeddings_provider()` and `get_chat_provider()` to dependencies.py
  - Environment variable handling: `USE_MOCK_ADAPTERS`
  - pytest fixtures: `mock_embeddings_adapter`, `mock_chat_adapter`, `api_client_with_mock_adapters`
  - Files: `src/api/dependencies.py`, `tests/conftest.py`

- [ ] #TBD: **US-F4-E1-S4: Pilot Tests & Examples** (2 SP, 4 hours)
  - 3 embedding pilot tests (simple, batch, edge case)
  - 3 chat pilot tests (simple, multi-turn, error)
  - All tests pass in <1s total
  - Test documentation (comments, docstrings)
  - Files: `tests/pilot/test_mock_embeddings.py`, `tests/pilot/test_mock_chat.py`

- [ ] #TBD: **US-F4-E1-S5: CI/CD Integration & Documentation** (2 SP, 4 hours)
  - Update `.github/workflows/ci.yml` (USE_MOCK_ADAPTERS=true)
  - Verify zero API calls in CI
  - Developer guide in CLAUDE.md ("How to Add Test Scenarios")
  - Template: "Building a Real Provider Adapter" (wiki)
  - Troubleshooting guide
  - Files: `.github/workflows/ci.yml`, `CLAUDE.md`, `wiki/adapter-template.md`

## Implementation Roadmap

### 4-Week Phased Rollout (30 hours total)

**Week 1: Mock Adapter Foundation (10 hours)**
- Design MockEmbeddings and MockChatModel classes
- Implement YAML fixture loader
- Create 5 initial fixtures (3 embeddings, 2 chat)
- Unit tests for mock adapters
- **Deliverable**: Working mock adapter classes with basic fixtures

**Week 2: Integration & Dependency Injection (8 hours)**
- Add `get_embeddings_provider()`, `get_chat_provider()`
- Create pytest fixtures
- FastAPI dependency override pattern
- Integration tests (5 pilot tests)
- **Deliverable**: Full integration with test framework

**Week 3: CI/CD & Documentation (6 hours)**
- Update GitHub Actions workflow
- Developer guide (CLAUDE.md)
- Template for real adapter development
- Troubleshooting guide
- **Deliverable**: Complete documentation and CI/CD integration

**Week 4: Validation & Polish (6 hours)**
- Team review and feedback
- Address edge cases
- Performance benchmarking
- Optional: Weekly smoke test setup
- **Deliverable**: Production-ready infrastructure

### Gate Criteria (Go/No-Go at Each Phase)

| Phase | Success Criteria | Go/No-Go |
|-------|-----------------|----------|
| **Week 1** | Mock adapters pass unit tests, fixtures load correctly | Proceed to Week 2 |
| **Week 2** | 5 pilot tests pass with mock adapters, <1s execution | Proceed to Week 3 |
| **Week 3** | CI/CD passes with zero API calls, documentation complete | Proceed to Week 4 |
| **Week 4** | Team review approved, edge cases handled | COMPLETE |

## Financial Analysis

### Initial Investment
- **Implementation Labor**: $2,600 (26 hours @ $100/hr)
- **API Recording Cost**: $0 (no recording needed, manual fixture creation)
- **Total Initial Investment**: $2,600

### Annual Costs
- **Maintenance**: ~$400/year (4 hours @ $100/hr)
  - Quarterly fixture review
  - LangChain interface updates
- **Total Annual Costs**: $400

### Annual Savings
- **API Costs (CI/CD)**: ~$600/year (eliminated)
- **Developer Productivity**: ~$3,400/year
  - Faster test execution: 5 devs × 10 runs/week × 111s saved × $100/hr = $3,800/year
  - Reduced debugging time: ~$400/year (fewer flaky tests)
  - Less onboarding friction: ~$200/year (no API key setup)
- **Total Annual Savings**: ~$4,000

### ROI Calculation
- **Year 1**:
  - Costs: $2,600 + $400 = $3,000
  - Benefits: $4,000
  - Net Benefit: $1,000
  - ROI: 33% ($1,000 ÷ $3,000)

- **3-Year Projection**:

| Year | Costs | Benefits | Net Benefit | Cumulative |
|------|-------|----------|-------------|------------|
| Year 1 | $3,000 | $4,000 | $1,000 | $1,000 |
| Year 2 | $400 | $4,000 | $3,600 | $4,600 |
| Year 3 | $400 | $4,000 | $3,600 | $8,200 |
| **Total** | **$3,800** | **$12,000** | **$8,200** | - |

- **3-Year ROI**: 216% ($8,200 ÷ $3,800)
- **Break-Even**: ~9 months

### Sensitivity Analysis

| Scenario | Initial Investment | Year 1 Net | 3-Year Net | Break-Even | ROI (Year 1) |
|----------|-------------------|------------|------------|------------|--------------|
| **Worst Case** | $3,000 | $500 | $4,500 | 12 months | 17% |
| **Expected Case** | $3,000 | $1,000 | $8,200 | 9 months | 33% |
| **Best Case** | $2,600 | $2,400 | $11,600 | 6 months | 92% |

## Technical Details

### File Structure

```
langchain-demo/
├── src/
│   ├── testing/
│   │   └── mock_adapters/
│   │       ├── __init__.py
│   │       ├── embeddings.py      # MockEmbeddings class
│   │       └── chat.py             # MockChatModel class
│   └── api/
│       └── dependencies.py         # get_embeddings_provider(), get_chat_provider()
├── tests/
│   ├── fixtures/
│   │   └── mock_adapters/
│   │       ├── embeddings.yaml     # Embedding fixtures
│   │       ├── chat.yaml           # Chat completion fixtures
│   │       └── README.md           # Fixture format documentation
│   ├── pilot/
│   │   ├── test_mock_embeddings.py # 3 embedding tests
│   │   └── test_mock_chat.py       # 3 chat tests
│   ├── unit/
│   │   └── test_mock_adapters.py   # Unit tests for mock adapters
│   └── conftest.py                 # pytest fixtures
├── wiki/
│   └── adapter-template.md         # Template for real adapter development
├── CLAUDE.md                       # Developer guide (updated)
└── .github/
    └── workflows/
        └── ci.yml                  # CI/CD configuration (updated)
```

### Design Decisions

**1. Why YAML Fixtures vs HTTP Recording?**
- **Simpler**: No HTTP interception complexity
- **Explicit**: Clear mapping of inputs → outputs
- **Maintainable**: Easy to edit by hand
- **Git-friendly**: Human-readable diffs
- **Portable**: Not tied to specific HTTP library

**2. Why Hash-Based Lookup?**
- **Deterministic**: Same input always returns same output
- **Flexible**: Works with any text input
- **Simple**: No complex matching logic
- **Fast**: O(1) lookup time

**3. Why Environment Variable Switching?**
- **Clean**: No code changes needed
- **CI/CD Friendly**: Easy to configure in GitHub Actions
- **Developer Friendly**: Easy to toggle locally
- **FastAPI Native**: Works with dependency injection

**4. Why LangChain Interfaces?**
- **Future-Proof**: Easy to add real provider adapters later
- **Provider-Agnostic**: Works with any LangChain provider
- **Enterprise Ready**: Template for custom gateway adapters
- **Standard**: Follows LangChain best practices

## Dependencies

**Upstream:**
- Feature F3: LangChain Integration (for BaseEmbeddings, BaseChatModel interfaces)
- Python 3.11+ (current: 3.11)
- pytest 8.3.4+ (current: 8.3.4)
- PyYAML (for fixture storage)

**Downstream:** None (supports all features)

**External Dependencies:**
- LangChain core library (`langchain-core>=0.1.0`)
- PyYAML (`pyyaml>=6.0`)

**No Blocking Dependencies**: Can start immediately

## Risk Assessment

### Risk Level: 🟢 **LOW**

| Risk | Severity | Likelihood | Mitigation |
|------|----------|------------|------------|
| **LangChain interface changes** | Medium | Low | Pin LangChain version, monitor releases, update adapters as needed |
| **Fixture maintenance burden** | Low | Medium | Template-based, easy to add scenarios, documentation provided |
| **Mock drift from real API** | Medium | Medium | Weekly smoke test validates real API still works (future enhancement) |
| **Incomplete fixture coverage** | Low | Medium | Start with pilot scope, expand incrementally as needed |
| **Team adoption resistance** | Low | Low | Clear documentation, examples, training, simple pattern to learn |
| **Hash collision in fixture lookup** | Low | Low | Use SHA-256 hash, provide manual key override option |
| **Performance issues with large fixtures** | Low | Low | Fixtures are small (<100KB), loaded once at startup |

**Overall Risk**: 🟢 **LOW** (all risks mitigated)

## Testing Strategy

### Unit Tests (Mock Adapter Classes)
- Test MockEmbeddings.embed_documents()
- Test MockEmbeddings.embed_query()
- Test MockChatModel._call()
- Test MockChatModel._generate()
- Test fixture loading (valid YAML)
- Test fixture lookup (hash-based, key-based)
- Test error handling (fixture not found, invalid YAML)
- **Coverage Target**: ≥85%

### Integration Tests (Pilot Tests)
- 3 embedding tests (simple, batch, edge case)
- 3 chat tests (simple, multi-turn, error)
- 2 error scenario tests (NotImplementedError, invalid fixture)
- **Execution Time Target**: <1s total

### E2E Tests (CI/CD Validation)
- GitHub Actions workflow runs with `USE_MOCK_ADAPTERS=true`
- Verify zero API calls in CI logs
- Verify all tests pass
- **Success Criteria**: Green build, zero API costs

### Manual Testing
- [ ] Run tests locally with mock adapters
- [ ] Run tests locally with real API (sanity check)
- [ ] Verify fixture lookup works correctly
- [ ] Verify dependency injection switches correctly
- [ ] Performance test: <1s for pilot tests

## Success Metrics

Track for 30 days post-implementation:

| KPI | Baseline | Target | Measurement |
|-----|----------|--------|-------------|
| **Test Execution Time** | 112s | <1s | `pytest tests/pilot/ --durations=10` (pilot tests only) |
| **API Costs (CI/CD)** | $50/month | $0/month | OpenAI dashboard |
| **Test Reliability** | 90-95% | 100% | CI success rate (deterministic fixtures) |
| **Developer Adoption** | 0% | 100% | % of new tests using mock adapters |
| **Fixture Library Size** | 0 | 10-20 scenarios | Count YAML entries |
| **Team Satisfaction** | N/A | ≥4/5 | Developer survey (ease of use) |

## Future Extensions

**After successful pilot**:
- Expand fixture library (20-50 scenarios)
- Support for streaming chat responses
- Fixture generator tool (record real API → generate YAML)
- Template for Anthropic adapter (claude-3-5-sonnet)
- Template for enterprise gateway adapter (Azure OpenAI, AWS Bedrock)
- Advanced fixture matching (fuzzy matching, semantic similarity)
- Weekly smoke test with real API (validates adapters still work)

## Rollback Strategy

If implementation fails or doesn't meet expectations:

1. **Remove dependency injection** (revert `dependencies.py` changes)
   - Rollback time: <30 minutes
   - Impact: Tests revert to real API calls

2. **Delete mock adapter code** (`src/testing/mock_adapters/`)
   - Rollback time: <15 minutes
   - Impact: No mock adapter classes available

3. **Keep fixtures** (useful for manual testing)
   - No rollback needed
   - Impact: YAML fixtures remain for reference

4. **Fallback to real API** (original behavior)
   - Rollback time: <1 hour total
   - Impact: Back to original state, no breaking changes

**Rollback Trigger**:
- Pilot tests fail >50% of the time
- Execution time >5s
- Team feedback <3/5 satisfaction score
- Fixture maintenance burden exceeds 2 hours/month

## Definition of Done

- [ ] All acceptance criteria met (AC1-AC6)
- [ ] All user stories completed (US-F4-E1-S1 through US-F4-E1-S5)
- [ ] 85% test coverage maintained
- [ ] All linting checks pass (black, isort, mypy)
- [ ] Documentation reviewed and clear
- [ ] Team training completed
- [ ] CI/CD integration verified (zero API calls)
- [ ] Pilot tests pass in <1s
- [ ] Code reviewed and merged to main
- [ ] No blockers for future expansion

## Team

- **Product Owner**: TBD
- **Tech Lead**: TBD
- **Developer**: TBD (mid-level, 30 hours)
- **QA**: TBD (validation, 2 hours)

## Research Foundation

This epic leverages insights from comprehensive 5-phase research study:
- **Phase 1**: Evaluated 12 mocking libraries
- **Phase 2**: Dependency injection patterns
- **Phase 3**: ROI analysis
- **Phase 4**: Feasibility study
- **Phase 5**: Synthesis → Selected "lightweight infrastructure" approach

**Research Location**: `wiki/llm-mock/` (5 phase documents, 264 KB)

**Key Pivot**: Changed from "pytest-recording + VCR" (HTTP interception) to "custom LangChain adapters" (provider boundary) based on:
1. Enterprise gateway requirements (need adapter template)
2. Simpler fixture management (YAML vs HTTP cassettes)
3. Provider-agnostic design (not tied to OpenAI)
4. Learning opportunity (how to build real adapters)

## References

- **Feature Document**: `wiki/feature-f4-testing-infrastructure.md`
- **Research Phase 5**: `wiki/llm-mock/phase5-synthesis-proposals.md`
- **LangChain Base Classes**: https://python.langchain.com/docs/modules/model_io/
- **Enterprise Gateway Use Case**: Internal architecture docs
- **Adapter Pattern**: https://en.wikipedia.org/wiki/Adapter_pattern

## Notes

- This is **NOT a full test migration** - focus is on infrastructure + pilot validation
- Future epics will handle broader test migration (if desired)
- Mock adapters serve dual purpose: testing tool + learning template
- Consider this a "teaching epic" - shows how to build provider adapters
- Potential to publish as open-source LangChain pattern

---

**Status:** 📋 Proposed (awaiting approval)
**Next Steps:**
1. Approve $2,600 budget
2. Create 5 user story issues (#TBD links above)
3. Assign mid-level developer
4. Begin Week 1: Mock Adapter Foundation

**Created**: 2025-10-01
**Last Updated**: 2025-10-01
**Version**: 1.0
