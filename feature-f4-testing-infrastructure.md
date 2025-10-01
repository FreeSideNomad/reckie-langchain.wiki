# Feature F4: Testing Infrastructure Enhancement

## Document Metadata
```yaml
document_type: feature
feature_id: F4
version: 2.0
created_date: 2025-10-01
last_updated: 2025-10-01
parent_documents:
  - vision.md
status: proposed
owner: engineering_lead
phase: 2
priority: P1
```

## Feature Overview

**Name:** Testing Infrastructure Enhancement - LangChain Provider Adapter Mocking
**Priority:** P1 (High Value)
**Sequence:** 4
**Phase:** Phase 2: Quality & Developer Experience

## Parent Context

**Vision:** AI-Powered Hierarchical Document Management System
**Vision Reference:** vision.md
**Related Features:** Supports all features with fast, reliable, cost-effective testing

## Description

Implement a **LangChain Provider Adapter Mock Pattern** that enables fast, deterministic testing of LLM integrations without API costs. This creates reusable mock adapters implementing LangChain's BaseEmbeddings and BaseChatModel interfaces, using YAML fixtures for deterministic responses.

**Key Innovation**: Mock at the **LangChain ↔ Provider Adapter boundary**, not the HTTP layer. This teaches us how to build real provider adapters for enterprise LLM gateways.

**Scope**:
- Mock adapters for **embeddings** and **chat** only (our current use cases)
- Other methods return `NotImplementedError`
- 5-10 pilot tests demonstrating the pattern
- Reusable infrastructure for future adapter development

## Business Value

### Primary Benefits
- **Zero API Costs in CI/CD**: No OpenAI API calls during test execution
- **Fast Tests**: <1s execution (vs 112s with real API)
- **Developer Experience**: Run tests without API key configuration
- **Provider-Agnostic**: Works with OpenAI, Anthropic, enterprise gateways
- **Learning Tool**: Template for building real provider adapters

### Financial Impact
- **Initial Investment**: $2,000-$2,600 (20-26 hours @ $100/hr)
- **Annual Savings**: ~$4,000 (CI/CD API costs + developer time)
- **ROI**: 150%+ Year 1
- **Break-Even**: ~6 months

### Strategic Value
- **Enterprise Readiness**: Prepares us for custom enterprise gateway adapters
- **Multi-Provider Support**: Foundation for Anthropic, Cohere, etc.
- **Developer Velocity**: Faster test feedback loop

## Dependencies

**Upstream:**
- F3: LangChain Integration (for BaseEmbeddings, BaseChatModel interfaces)
- Python 3.11+ (current: 3.11)
- pytest 8.3.4+ (current: 8.3.4)

**Downstream:** None (supports all features)

**External Dependencies:**
- LangChain core library (BaseEmbeddings, BaseChatModel)
- PyYAML (fixture storage)

## Acceptance Criteria

### AC1: Mock Adapter Implementation
- [ ] `BaseMockEmbeddings` implementing LangChain's `BaseEmbeddings` interface
  - `embed_documents(texts: List[str]) -> List[List[float]]`
  - `embed_query(text: str) -> List[float]`
  - YAML fixture-based response lookup
- [ ] `BaseMockChatModel` implementing LangChain's `BaseChatModel` interface
  - `_call(messages, stop=None, **kwargs) -> str`
  - `_generate(messages, stop=None, **kwargs) -> ChatResult`
  - Support for streaming (optional)
  - YAML fixture-based response lookup
- [ ] Other methods raise `NotImplementedError` with clear message
- [ ] Deterministic responses (fixture lookup by prompt hash or key)

### AC2: YAML Fixture Library
- [ ] Fixture schema documented (prompt/query → response mapping)
- [ ] 5-10 embedding fixtures (common test scenarios)
- [ ] 5-10 chat completion fixtures (common test scenarios)
- [ ] Fixtures stored in `tests/fixtures/mock_adapters/`
- [ ] Easy to add new scenarios (copy-paste template)
- [ ] Total fixture size <100KB (git-friendly)

### AC3: Dependency Injection & Test Infrastructure
- [ ] `get_embeddings_provider()` in `src/api/dependencies.py`
  - Environment-based: `USE_MOCK_ADAPTERS=true` → mock, else real
  - Returns either mock adapter or real OpenAI embeddings
- [ ] `get_chat_provider()` in `src/api/dependencies.py`
  - Same pattern as embeddings
- [ ] pytest fixtures in `tests/conftest.py`
  - `mock_embeddings_adapter` - Returns configured mock
  - `mock_chat_adapter` - Returns configured mock
  - `api_client_with_mock_adapters` - FastAPI client with mocks injected

### AC4: Pilot Tests & Documentation
- [ ] 5-10 example tests demonstrating the pattern
  - 3 embedding tests (simple, batch, edge case)
  - 3 chat tests (simple, multi-turn, streaming)
  - 2 error scenario tests (NotImplementedError, invalid fixture)
- [ ] All pilot tests pass in <1s total
- [ ] Developer guide: "How to Add Test Scenarios" (CLAUDE.md)
- [ ] Template: "Building a Real Provider Adapter" (wiki)
- [ ] Troubleshooting guide for common issues

### AC5: CI/CD Integration
- [ ] GitHub Actions uses mock adapters by default (`USE_MOCK_ADAPTERS=true`)
- [ ] Zero API calls during CI test runs
- [ ] Optional weekly smoke test with real API (validates adapters still work)
- [ ] Smoke test cost <$1/month

### AC6: Code Quality
- [ ] Type hints on all mock adapter methods
- [ ] 85% test coverage maintained
- [ ] Linting passes (black, isort, mypy)
- [ ] Documentation strings on all public methods

## Epics

- [ ] #TBD: Epic F4-E1: LangChain Provider Adapter Mock Pattern (15 SP)

**Total Story Points**: 15 SP (~30 hours)

## Success Metrics

Track for 30 days post-implementation:

| KPI | Baseline | Target | Measurement |
|-----|----------|--------|-------------|
| **Test Execution Time** | 112s | <1s | `pytest --durations=10` (pilot tests) |
| **API Costs (CI/CD)** | $50/month | $0/month | OpenAI dashboard |
| **Test Reliability** | 90-95% | 100% | CI success rate (deterministic fixtures) |
| **Developer Adoption** | 0% | 100% | % of new tests using mock adapters |
| **Fixture Library Size** | 0 | 10-20 scenarios | Count YAML files |

## Technical Architecture

### Mock Adapter Classes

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
        # Lookup by text hash or key
        return [self._get_embedding(text) for text in texts]

    def embed_query(self, text: str) -> List[float]:
        """Return mock embedding for single query."""
        return self._get_embedding(text)
```

```python
# src/testing/mock_adapters/chat.py
from langchain.chat_models.base import BaseChatModel
from langchain.schema import ChatResult, ChatGeneration, AIMessage

class MockChatModel(BaseChatModel):
    """Mock LangChain chat model using YAML fixtures."""

    def __init__(self, fixture_path: str = "tests/fixtures/mock_adapters/chat.yaml"):
        self.fixtures = self._load_fixtures(fixture_path)

    def _call(self, messages, stop=None, **kwargs) -> str:
        """Return mock response from fixture."""
        # Lookup by message hash or key
        return self._get_response(messages)

    def _generate(self, messages, stop=None, **kwargs) -> ChatResult:
        """Return mock ChatResult."""
        response = self._call(messages, stop, **kwargs)
        return ChatResult(generations=[ChatGeneration(message=AIMessage(content=response))])
```

### YAML Fixture Format

```yaml
# tests/fixtures/mock_adapters/embeddings.yaml
embeddings:
  - key: "simple_text"
    text: "This is a test document"
    vector: [0.1, 0.2, 0.3, ..., 0.5]  # 1536 dimensions

  - key: "product_vision"
    text: "Our vision is to build..."
    vector: [0.2, 0.3, 0.4, ..., 0.6]
```

```yaml
# tests/fixtures/mock_adapters/chat.yaml
completions:
  - key: "simple_greeting"
    prompt: "Say hello"
    response: "Hello! How can I help you today?"

  - key: "vision_summary"
    prompt: "Summarize the product vision"
    response: "The product vision focuses on..."
```

### Dependency Injection Pattern

```python
# src/api/dependencies.py
import os
from langchain.embeddings import OpenAIEmbeddings
from src.testing.mock_adapters.embeddings import MockEmbeddings

def get_embeddings_provider():
    """Return embeddings provider (mock or real based on env)."""
    if os.getenv("USE_MOCK_ADAPTERS", "false").lower() == "true":
        return MockEmbeddings()
    else:
        return OpenAIEmbeddings()
```

### Test Example

```python
# tests/integration/test_mock_adapter_embeddings.py
import pytest

def test_embedding_with_mock_adapter(api_client_with_mock_adapters):
    """Test embedding generation using mock adapter."""
    response = api_client_with_mock_adapters.post(
        "/api/v1/embeddings",
        json={"text": "This is a test document"}
    )

    assert response.status_code == 200
    assert len(response.json()["embedding"]) == 1536
    assert response.json()["embedding"][0] == 0.1  # From fixture
```

## Risk Assessment

### Risk Level: 🟢 LOW

| Risk | Severity | Likelihood | Mitigation |
|------|----------|------------|------------|
| **LangChain interface changes** | Medium | Low | Pin LangChain version, monitor releases |
| **Fixture maintenance** | Low | Medium | Template-based, easy to add scenarios |
| **Mock drift from real API** | Medium | Medium | Weekly smoke test validates real API still works |
| **Incomplete coverage** | Low | Medium | Start with pilot scope, expand incrementally |
| **Team adoption** | Low | Low | Clear documentation, examples, training |

## Implementation Timeline

**4-Week Phased Rollout** (26 hours total):

### Week 1: Mock Adapter Foundation (10 hours)
- Design MockEmbeddings, MockChatModel classes
- Implement YAML fixture loader
- Create 5 initial fixtures (3 embeddings, 2 chat)
- Unit tests for mock adapters

### Week 2: Integration & Dependency Injection (8 hours)
- Add `get_embeddings_provider()`, `get_chat_provider()`
- Create pytest fixtures
- FastAPI dependency override pattern
- Integration tests (5 pilot tests)

### Week 3: CI/CD & Documentation (6 hours)
- Update GitHub Actions workflow
- Developer guide (CLAUDE.md)
- Template for real adapter development
- Troubleshooting guide

### Week 4: Validation & Polish (2 hours)
- Team review and feedback
- Address edge cases
- Performance benchmarking
- Optional: Weekly smoke test setup

## Research Foundation

This feature leverages insights from 5-phase research study:
- **Phase 1**: Evaluated 12 mocking libraries → Chose custom adapter approach
- **Phase 2**: Dependency injection patterns → Applied to provider switching
- **Phase 3**: ROI analysis → Validated cost savings
- **Phase 4**: Feasibility study → Confirmed low-risk implementation
- **Phase 5**: Synthesis → Selected "lightweight infrastructure" approach

**Research Location**: `wiki/llm-mock/` (5 phase documents, 264 KB)

**Key Pivot**: Changed from "pytest-recording + VCR" to "custom LangChain adapters" based on enterprise gateway requirements.

## Future Extensions

**After successful pilot**:
- Add more fixture scenarios as needed
- Support for other LangChain methods (streaming, callbacks)
- Template for Anthropic adapter
- Template for enterprise gateway adapter
- Fixture generator tool (record real API → generate YAML)

## Rollback Strategy

If implementation fails:
1. **Remove dependency injection** (revert `dependencies.py` changes)
2. **Delete mock adapter code** (`src/testing/mock_adapters/`)
3. **Keep fixtures** (useful for manual testing)
4. **Fallback to real API** (original behavior)

**Rollback Time**: <1 hour (simple revert)

## Team

- **Product Owner**: TBD
- **Tech Lead**: TBD
- **Developer**: TBD (mid-level, 26 hours)
- **QA**: TBD (validation, 2 hours)

## References

- **Epic**: `wiki/epic-f4-e1-adapter-mock-pattern.md`
- **Research**: `wiki/llm-mock/` (all 5 phases)
- **LangChain Base Classes**: https://python.langchain.com/docs/modules/model_io/
- **Enterprise Gateway Use Case**: Internal architecture docs

---

**Version History**:
- v1.0 (2025-10-01): Initial version - Full test harness with VCR
- v2.0 (2025-10-01): Pivoted to LangChain adapter mock pattern (enterprise gateway focus)

**Created**: 2025-10-01
**Last Updated**: 2025-10-01
**Status**: 📋 Proposed (awaiting approval)
