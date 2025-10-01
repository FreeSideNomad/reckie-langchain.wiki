# Epic F1-E7: REST API Layer & E2E Testing

## Document Metadata
```yaml
document_type: epic
epic_id: F1-E7
parent_feature: F1
version: 1.0
created_date: 2025-10-01
status: ready_for_user_stories
owner: product_owner
story_points: 8
priority: P0
sprint: Sprint 4
```

## Epic Overview

**Name:** REST API Layer & E2E Testing Infrastructure
**Feature:** F1 - Core Document Management
**Story Points:** 8
**Priority:** P0 (Foundation for all API consumers)
**Dependencies:**
- F1-E4 (SQLAlchemy ORM Models)
- F1-E5 (Document Relationships)

## Parent Context

**Feature:** Core Document Management
**Vision:** AI-Powered Hierarchical Document Management System

This epic implements the REST API layer using FastAPI and establishes E2E testing infrastructure with Testcontainers. Provides HTTP endpoints for all document and relationship operations, enabling external consumers (UI, CLI, integrations) to interact with the system.

## Business Value

- **API Access:** External systems can interact with document management
- **E2E Validation:** Test full stack (PostgreSQL + pgvector) before production
- **Realistic Testing:** Catch integration issues SQLite tests miss
- **Developer Experience:** Clear API contracts for UI/frontend development
- **Documentation:** Auto-generated OpenAPI/Swagger docs
- **Performance Baseline:** E2E tests establish performance expectations

## Testing Strategy (Pyramid)

Following the testing pyramid principle:

```
      /\
     /E2E\      ~10 tests  - Critical user journeys only
    /------\
   /Integr-\   ~50 tests  - Service layer + DB (current SQLite tests)
  /----------\
 /   Unit    \ ~200 tests - Business logic, validation, utilities
/-------------\
```

### E2E Tests Scope (Minimal, High-Value)
**~10 tests covering critical paths only:**
1. Create document hierarchy (Vision → Feature → Epic → Story)
2. Update parent document → verify ripple effect marks descendants
3. Get breadcrumb for deeply nested document
4. Search documents by type and status
5. Delete relationship → verify cascade behavior
6. Concurrent document updates (race conditions)
7. Large document with embeddings (performance)
8. Authentication + authorization flow
9. Parent context aggregation for RAG
10. Relationship validation (circular dependency, invalid parent)

### Integration Tests (Existing, Keep as SQLite)
- All current tests in `tests/test_*.py`
- Fast, isolated, comprehensive
- Cover all service methods
- Continue using SQLite for speed

### Unit Tests (Future)
- Pure functions, validators, utilities
- No database dependencies
- Microsecond execution time

## Detailed Acceptance Criteria

### AC1: FastAPI Application Setup
- [ ] Create FastAPI app with proper project structure
- [ ] Health check endpoint: `GET /health`
- [ ] Database dependency injection with `get_db()`
- [ ] CORS middleware configuration
- [ ] Exception handlers for consistent error responses
- [ ] Request/response logging middleware
- [ ] OpenAPI documentation at `/docs`

### AC2: Document CRUD Endpoints
- [ ] `POST /api/v1/documents` - Create document
- [ ] `GET /api/v1/documents/{id}` - Get document by ID
- [ ] `GET /api/v1/documents` - List documents (with filters)
- [ ] `PUT /api/v1/documents/{id}` - Update document
- [ ] `DELETE /api/v1/documents/{id}` - Delete document
- [ ] `GET /api/v1/documents/{id}/versions` - Get version history
- [ ] Pydantic models for request/response validation
- [ ] HTTP status codes (200, 201, 404, 400, 500)

### AC3: Relationship Endpoints
- [ ] `POST /api/v1/relationships` - Create relationship
- [ ] `GET /api/v1/relationships/{id}` - Get relationship
- [ ] `DELETE /api/v1/relationships/{id}` - Delete relationship
- [ ] `GET /api/v1/documents/{id}/ancestors` - Get ancestors
- [ ] `GET /api/v1/documents/{id}/descendants` - Get descendants
- [ ] `GET /api/v1/documents/{id}/breadcrumb` - Get breadcrumb
- [ ] `GET /api/v1/documents/{id}/context` - Get parent context
- [ ] `POST /api/v1/documents/{id}/mark-descendants` - Trigger ripple effect

### AC4: Testcontainers E2E Infrastructure
- [ ] Install testcontainers-python
- [ ] PostgreSQL container fixture with pgvector
- [ ] Run migrations on container startup
- [ ] FastAPI TestClient with container DB
- [ ] Container lifecycle management (session-scoped)
- [ ] Environment variable configuration
- [ ] Cleanup after test suite

### AC5: E2E Test Implementation (~10 tests)
- [ ] `test_e2e_create_document_hierarchy` - Full CRUD flow
- [ ] `test_e2e_ripple_effect_propagation` - Update parent, verify descendants
- [ ] `test_e2e_breadcrumb_navigation` - Deep hierarchy breadcrumb
- [ ] `test_e2e_relationship_validation` - Circular dependency prevention
- [ ] `test_e2e_parent_context_aggregation` - RAG context retrieval
- [ ] `test_e2e_concurrent_updates` - Race condition handling
- [ ] `test_e2e_large_document_performance` - Performance baseline
- [ ] `test_e2e_cascade_delete` - Relationship deletion
- [ ] `test_e2e_search_filters` - Document search
- [ ] `test_e2e_full_workflow` - Vision → Feature → Epic → Story

### AC6: CI/CD Integration
- [ ] Update GitHub Actions workflow for E2E tests
- [ ] Docker-in-Docker support for Testcontainers
- [ ] Separate E2E job (runs after unit/integration)
- [ ] E2E test results reporting
- [ ] Performance metrics tracking
- [ ] Skip E2E on draft PRs (optional flag)

### AC7: API Documentation
- [ ] OpenAPI spec auto-generation
- [ ] Swagger UI at `/docs`
- [ ] ReDoc at `/redoc`
- [ ] Request/response examples
- [ ] Authentication documentation (future)
- [ ] Rate limiting documentation (future)

## User Stories Breakdown

1. **US-F1-E7-S1: FastAPI Foundation & Health Check** (1 point)
   - Basic FastAPI app structure
   - Health check endpoint
   - Database connection management
   - CORS and middleware

2. **US-F1-E7-S2: Document CRUD Endpoints** (2 points)
   - All document CRUD operations
   - Pydantic models
   - Error handling
   - OpenAPI docs

3. **US-F1-E7-S3: Relationship Endpoints** (2 points)
   - Relationship CRUD
   - Hierarchy traversal endpoints
   - Breadcrumb and context endpoints
   - Ripple effect trigger endpoint

4. **US-F1-E7-S4: Testcontainers E2E Infrastructure** (1 point)
   - Testcontainers setup
   - PostgreSQL + pgvector container
   - Migration runner
   - Fixture architecture

5. **US-F1-E7-S5: E2E Test Suite (~10 tests)** (2 points)
   - Implement 10 critical E2E tests
   - Focus on integration points
   - Performance baselines
   - CI/CD integration

## Technical Design

### Project Structure

```
src/
├── api/
│   ├── __init__.py
│   ├── main.py                 # FastAPI app
│   ├── dependencies.py         # Dependency injection
│   └── v1/
│       ├── __init__.py
│       ├── documents.py        # Document endpoints
│       ├── relationships.py    # Relationship endpoints
│       └── models/
│           ├── __init__.py
│           ├── document.py     # Pydantic request/response models
│           └── relationship.py
├── services/                   # Existing service layer
└── database/                   # Existing models

tests/
├── unit/                       # Fast, isolated (future)
├── integration/                # Service + SQLite (current tests)
│   ├── test_relationship_service.py
│   ├── test_hierarchy_traversal.py
│   └── ...
└── e2e/                        # Full stack + Testcontainers
    ├── conftest.py            # Container fixtures
    ├── test_e2e_documents.py
    ├── test_e2e_relationships.py
    └── test_e2e_workflows.py
```

### FastAPI Endpoint Example

```python
# src/api/v1/documents.py
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from src.api.dependencies import get_db
from src.services.document_service import DocumentService
from src.api.v1.models.document import DocumentCreate, DocumentResponse

router = APIRouter(prefix="/api/v1/documents", tags=["documents"])

@router.post("/", response_model=DocumentResponse, status_code=201)
def create_document(
    document: DocumentCreate,
    db: Session = Depends(get_db)
):
    service = DocumentService(db)
    doc = service.create_document(
        user_id=document.user_id,
        document_type=document.document_type,
        title=document.title,
        content_markdown=document.content_markdown
    )
    return doc
```

### Testcontainers E2E Setup

```python
# tests/e2e/conftest.py
import pytest
from testcontainers.postgres import PostgresContainer
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from src.api.main import app
from src.api.dependencies import get_db
from src.database.base import Base

@pytest.fixture(scope="session")
def postgres_container():
    """Start PostgreSQL + pgvector container for entire test session."""
    with PostgresContainer("pgvector/pgvector:pg15") as postgres:
        # Run migrations
        engine = create_engine(postgres.get_connection_url())
        Base.metadata.create_all(engine)
        yield postgres

@pytest.fixture
def test_db(postgres_container):
    """Create database session for each test."""
    engine = create_engine(postgres_container.get_connection_url())
    SessionLocal = sessionmaker(bind=engine)
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@pytest.fixture
def api_client(test_db):
    """Create FastAPI test client with test database."""
    def override_get_db():
        try:
            yield test_db
        finally:
            pass

    app.dependency_overrides[get_db] = override_get_db
    return TestClient(app)
```

### E2E Test Example (Critical Path Only)

```python
# tests/e2e/test_e2e_workflows.py
def test_e2e_create_document_hierarchy(api_client, test_db):
    """
    E2E: Create full hierarchy and verify all relationships.

    This is a CRITICAL PATH test covering:
    - Document creation
    - Relationship creation
    - Breadcrumb generation
    - Parent context aggregation
    """
    # Create Vision
    vision_response = api_client.post("/api/v1/documents", json={
        "user_id": str(uuid.uuid4()),
        "document_type": "vision_document",
        "title": "Product Vision 2024",
        "content_markdown": "Our vision is to..."
    })
    assert vision_response.status_code == 201
    vision_id = vision_response.json()["id"]

    # Create Feature under Vision
    feature_response = api_client.post("/api/v1/documents", json={
        "user_id": str(uuid.uuid4()),
        "document_type": "feature_document",
        "title": "User Authentication",
        "content_markdown": "This feature provides..."
    })
    feature_id = feature_response.json()["id"]

    # Create relationship
    rel_response = api_client.post("/api/v1/relationships", json={
        "parent_id": vision_id,
        "child_id": feature_id
    })
    assert rel_response.status_code == 201

    # Verify breadcrumb
    breadcrumb = api_client.get(f"/api/v1/documents/{feature_id}/breadcrumb")
    assert "Product Vision 2024" in breadcrumb.json()["breadcrumb"]
    assert "User Authentication" in breadcrumb.json()["breadcrumb"]

    # Verify parent context (for RAG)
    context = api_client.get(f"/api/v1/documents/{feature_id}/context")
    assert "Our vision is to" in context.json()["context"]
```

## Dependencies

**Blockers:**
- F1-E4: SQLAlchemy ORM Models (completed)
- F1-E5: Document Relationships (completed)

**Enables:**
- F2-E2: Admin UI (needs API endpoints)
- F3: LangChain Integration (needs API for external access)
- All document workflow epics (F6-F12)

## Testing Strategy

### Unit Tests (Future)
- Pure Python functions
- No external dependencies
- Validators, formatters, utilities

### Integration Tests (Current - Keep)
- Service layer + SQLite
- Fast execution (~2-3 seconds for 62 tests)
- Comprehensive coverage of business logic
- Continue expanding as we add features

### E2E Tests (New - Minimal)
- **Only ~10 tests** covering critical user journeys
- Full stack: FastAPI + PostgreSQL + pgvector
- Slower execution (~30-60 seconds total)
- Focus on integration points and realistic scenarios
- Run in CI after unit/integration tests pass

### Testing Pyramid Distribution

```
Total Tests Target: ~300
├── Unit:        ~200 (67%) - Fast, isolated
├── Integration:   ~90 (30%) - Service layer + SQLite
└── E2E:          ~10 (3%)  - Full stack, critical paths only
```

## Performance Tests

E2E tests establish performance baselines:
- Document creation: < 100ms
- Hierarchy traversal (10 levels): < 200ms
- Parent context aggregation: < 300ms
- Breadcrumb generation: < 50ms
- Full workflow (Vision → Story): < 1s

## Definition of Done

- [ ] FastAPI application structure implemented
- [ ] All document CRUD endpoints working
- [ ] All relationship endpoints working
- [ ] Testcontainers infrastructure setup
- [ ] ~10 E2E tests implemented and passing
- [ ] CI/CD runs E2E tests with PostgreSQL
- [ ] OpenAPI documentation generated
- [ ] Performance baselines established
- [ ] Integration tests continue using SQLite
- [ ] Code reviewed and approved
- [ ] Merged to main branch

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| E2E tests too slow | Medium | Keep E2E count minimal (~10), parallel execution |
| Testcontainers resource usage | Medium | Session-scoped fixtures, cleanup after tests |
| CI/CD Docker-in-Docker issues | High | Test locally first, use GitHub Actions docker service |
| Test flakiness | High | Proper wait strategies, transaction rollback |
| PostgreSQL version mismatch | Medium | Pin pgvector image version, document requirements |

---

**Status:** Ready for User Story Breakdown
**Estimated Duration:** 1 sprint (1 week with focus)
**Next Action:** Create user stories US-F1-E7-S1 through US-F1-E7-S5
