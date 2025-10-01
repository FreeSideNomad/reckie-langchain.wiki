# LLM API Mocking Research: Test Harness for OpenAI Embeddings & Chat

**Date:** 2025-10-01
**Author:** Claude Code (LLM Agent)
**Status:** Research Planning - Awaiting Approval

---

## Problem Statement

We need to integrate OpenAI APIs (embeddings and chat) into our document management system, but we face cost constraints on token usage during development and testing. We require a repeatable, cost-effective testing strategy that:

1. **Minimizes API costs** during development and CI/CD
2. **Provides deterministic test results** (same input → same output)
3. **Enables offline development** without API access
4. **Captures real API behavior** for realistic testing
5. **Supports both embeddings and chat/completion endpoints**

---

## Requirements

### Functional Requirements

**FR1: Record & Replay**
- Record real API requests/responses during initial test suite creation
- Replay recorded responses for subsequent test runs
- Support for both OpenAI embeddings API and chat/completions API

**FR2: Test Harness Capabilities**
- Execute controlled number of API calls (<100 total for initial suite)
- Store request/response pairs in version-controlled format
- Deterministic matching of requests to responses
- Handle API errors and edge cases

**FR3: Mock Integration**
- Drop-in replacement for OpenAI client in tests
- Transparent to application code (dependency injection)
- Configurable modes: live API, replay, or error simulation

**FR4: Developer Experience**
- Simple configuration (environment variable or flag)
- Clear error messages when mock data missing
- Easy to update recordings when API changes
- CI/CD compatible (no API key required)

### Non-Functional Requirements

**NFR1: Cost Efficiency**
- Initial recording budget: **$5.00 USD maximum**
- Zero ongoing API costs for test execution
- Minimal storage overhead for recordings
- Cost tracking during recording phase

**NFR2: Maintainability**
- Human-readable recording format (JSON/YAML)
- Git-friendly diffs when recordings change
- Clear documentation for updating recordings

**NFR3: Flexibility**
- Support multiple API versions
- Easy to add new endpoints
- Extensible to other LLM providers (Anthropic, etc.)

---

## Constraints

1. **Budget:** Up to **$5.00 USD** worth of OpenAI API calls for initial test suite creation
   - **Embeddings:** `text-embedding-3-small` @ $0.020 per 1M tokens (~250,000 tokens = $0.005)
   - **Chat:** `gpt-3.5-turbo` @ $0.50 per 1M input tokens, $1.50 per 1M output tokens
   - **Estimated capacity:** ~3,000+ embedding calls OR ~100-200 chat completions OR mixed usage
2. **OpenAI Key:** Available in `OPENAI_API_KEY` environment variable
3. **Approval Required:** No API calls until research plan approved
4. **Scope:** Must support both:
   - `text-embedding-3-small` (embeddings API)
   - `gpt-4` or `gpt-3.5-turbo` (chat/completions API)

---

## Research Methodology

### Multi-Phase Research Approach

The research will be conducted in **independent phases**, each producing a separate findings document:

#### **Phase 1: Existing Solutions Survey**
**Output:** `research/phase1-existing-solutions.md`

**Objectives:**
- Identify open-source libraries for HTTP/API mocking
- Evaluate OpenAI-specific mocking tools
- Assess LangChain testing utilities
- Survey VCR (Video Cassette Recorder) pattern libraries

**Research Areas:**
- Python HTTP mocking: `responses`, `vcrpy`, `pytest-vcr`, `betamax`
- OpenAI-specific: `openai-responses`, `openai-mock`
- LangChain testing: LangSmith, `langchain-test-utils`
- General patterns: Cassette recording, fixture-based mocking

**Deliverables:**
- Library comparison matrix
- Pros/cons analysis
- Community adoption metrics
- License compatibility check

---

#### **Phase 2: Architecture Patterns Analysis**
**Output:** `research/phase2-architecture-patterns.md`

**Objectives:**
- Analyze architectural patterns for LLM mocking
- Evaluate integration points in our codebase
- Design dependency injection strategy
- Compare fixture storage formats

**Research Areas:**
- Dependency injection patterns (DI container, factory pattern, pytest fixtures)
- Request matching strategies (exact match, fuzzy match, semantic match)
- Storage formats (JSON, YAML, SQLite, pickle)
- Error simulation techniques

**Deliverables:**
- Architecture diagrams
- Integration points in our FastAPI app
- Fixture management strategies
- Testing pyramid integration

---

#### **Phase 3: Cost-Benefit Analysis**
**Output:** `research/phase3-cost-benefit-analysis.md`

**Objectives:**
- Calculate actual API costs for test suite
- Estimate maintenance overhead
- Analyze time-to-implement for each approach
- Evaluate long-term sustainability

**Research Areas:**
- Token usage estimation per test type
- OpenAI pricing tiers and models
- Developer time vs API cost tradeoff
- CI/CD execution time impact

**Deliverables:**
- Cost model spreadsheet
- ROI analysis
- Maintenance effort estimates
- Total Cost of Ownership (TCO) comparison

---

#### **Phase 4: Implementation Feasibility Study**
**Output:** `research/phase4-implementation-feasibility.md`

**Objectives:**
- Prototype key integration points
- Test library compatibility with our stack
- Validate recording/replay workflows
- Identify technical risks

**Research Areas:**
- pytest integration with selected libraries
- FastAPI dependency overrides compatibility
- Async/await support in mocking libraries
- Docker/CI compatibility

**Deliverables:**
- Proof-of-concept code snippets
- Integration complexity assessment
- Risk matrix
- Migration path from current tests

---

#### **Phase 5: Synthesis & Proposal Generation**
**Output:** `research/phase5-synthesis-proposals.md`

**Objectives:**
- Synthesize findings from all phases
- Generate 3 distinct proposals
- Provide recommendation with rationale

**Each Proposal Includes:**
- Architecture overview
- Technology stack
- Implementation effort (story points)
- Cost analysis (API calls, maintenance)
- Pros/cons
- Risk assessment
- User stories breakdown

**Deliverables:**
- **Proposal A:** Lightweight approach (minimal dependencies)
- **Proposal B:** Full-featured approach (comprehensive tooling)
- **Proposal C:** Hybrid approach (balance of features/complexity)
- Final recommendation with justification

---

## Research Execution Plan

### Timeline

| Phase | Duration | Deliverable | Status |
|-------|----------|-------------|--------|
| Phase 1 | 2-3 hours | `phase1-existing-solutions.md` | Pending Approval |
| Phase 2 | 2-3 hours | `phase2-architecture-patterns.md` | Pending Approval |
| Phase 3 | 1-2 hours | `phase3-cost-benefit-analysis.md` | Pending Approval |
| Phase 4 | 2-3 hours | `phase4-implementation-feasibility.md` | Pending Approval |
| Phase 5 | 2-3 hours | `phase5-synthesis-proposals.md` | Pending Approval |
| **Total** | **10-15 hours** | **5 documents + final proposals** | - |

### Directory Structure

```
research/
├── llm-mock-research.md              # This file (master plan)
├── phase1-existing-solutions.md      # Survey of libraries
├── phase2-architecture-patterns.md   # Design patterns
├── phase3-cost-benefit-analysis.md   # Financial analysis
├── phase4-implementation-feasibility.md  # Technical POC
└── phase5-synthesis-proposals.md     # Final 3 proposals
```

---

## Success Criteria

**Research Phase Success:**
- ✅ All 5 phase documents completed
- ✅ At least 10 candidate libraries evaluated
- ✅ 3 distinct proposals with clear tradeoffs
- ✅ Cost model utilizes ≤$5.00 initial recording budget effectively
- ✅ POC demonstrates feasibility with our stack

**Implementation Phase Success** (after proposal approval):
- ✅ Record <100 API calls for initial test suite
- ✅ Zero API calls during CI/CD test runs
- ✅ Deterministic test results (repeatable)
- ✅ No changes to existing test pass rate
- ✅ Documentation for recording updates

---

## Out of Scope

1. **Production API mocking** - Only for testing/development
2. **Performance testing** - Not simulating API latency
3. **Multi-provider support** - Focus on OpenAI (extensible later)
4. **Advanced features** - Streaming, function calling (future enhancements)

---

## Approval Checklist

Before proceeding with research execution, confirm:

- [ ] **Budget approved:** Up to $5.00 USD for initial recording
- [ ] **Scope approved:** Embeddings + Chat APIs
- [ ] **Timeline approved:** 10-15 hours for research phases
- [ ] **Deliverables approved:** 5 phase documents + 3 proposals
- [ ] **Research methodology approved:** Independent phases with separate .md outputs
- [ ] **No API usage:** Confirmed that no API calls will be made during research phases

## Budget Breakdown ($5.00 USD)

### Estimated API Costs

**Embeddings API (`text-embedding-3-small`)**
- **Cost:** $0.020 per 1M tokens
- **Token estimation:** ~200 tokens per document chunk
- **$5.00 capacity:** ~250,000 tokens = ~1,250 document chunks
- **Realistic test suite:** 50-100 embedding calls (~$0.20-$0.40)

**Chat API (`gpt-3.5-turbo`)**
- **Input cost:** $0.50 per 1M tokens
- **Output cost:** $1.50 per 1M tokens
- **Typical prompt:** ~500 input tokens + ~1,000 output tokens = ~$0.0015 per call
- **$5.00 capacity:** ~3,300 chat completion calls (unrealistic, will use far less)
- **Realistic test suite:** 50-100 chat calls (~$0.08-$0.15)

**Alternative: `gpt-4-turbo`**
- **Input cost:** $10 per 1M tokens
- **Output cost:** $30 per 1M tokens
- **$5.00 capacity:** ~120-150 calls
- **Realistic test suite:** 20-30 calls (~$0.30-$0.45)

### Recommended Allocation

| Use Case | Calls | Estimated Cost | Notes |
|----------|-------|----------------|-------|
| Embeddings (basic) | 50 | $0.20 | Core document embedding scenarios |
| Embeddings (edge cases) | 30 | $0.12 | Long docs, errors, empty content |
| Chat completions (gpt-3.5) | 50 | $0.08 | Common prompts, variations |
| Chat completions (gpt-4) | 20 | $0.30 | Complex scenarios requiring GPT-4 |
| Error scenarios | 20 | $0.10 | Rate limits, invalid inputs, timeouts |
| Buffer (unexpected) | - | $4.20 | Reserved for additional test cases |
| **Total Estimated** | **170** | **$0.80** | Well within $5.00 budget |

### Cost Tracking Strategy

During recording phase:
1. Log each API call with token counts
2. Calculate running total cost
3. Alert when approaching budget thresholds
4. Generate cost report after recording complete

---

## Questions for Clarification

1. **Test Suite Scope:** How many embedding test cases do you anticipate? (e.g., 10 documents × 5 chunks = 50 embeddings)
2. **Chat API Usage:** How many chat completion tests? (e.g., 20 prompts × 1 response = 20 completions)
3. **Error Cases:** Should we record API error scenarios (rate limits, invalid inputs)?
4. **Recording Format Preference:** JSON, YAML, or let research recommend?
5. **Existing Tests:** Should mock integrate with existing 184 tests or separate suite?

---

## Next Steps (Awaiting Approval)

1. **Review this document** and provide feedback
2. **Approve research plan** or request modifications
3. **Answer clarification questions** (optional)
4. **Confirm API key availability** for recording phase (post-research)
5. **Begin Phase 1:** Existing Solutions Survey

---

## Notes

- All research will be conducted using web search, documentation review, and code analysis
- No API calls will be made during research phases (Phases 1-5)
- API calls will only occur after:
  1. Research complete
  2. Proposal selected
  3. Implementation plan approved
  4. Explicit permission granted

---

**Status:** 🟡 **AWAITING APPROVAL** - No work will begin until this plan is reviewed and approved.
