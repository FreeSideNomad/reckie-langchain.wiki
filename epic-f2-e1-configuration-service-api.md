# Epic F2-E1: Configuration Service & API

## Document Metadata
```yaml
document_type: epic
epic_id: F2-E1
parent_feature: F2
version: 1.0
created_date: 2025-10-01
status: ready_for_user_stories
owner: product_owner
story_points: 5
priority: P0
sprint: Sprint 3
```

## Epic Overview

**Name:** Configuration Service & API
**Feature:** F2 - Document Type Configuration System
**Story Points:** 5
**Priority:** P0 (Blocker)
**Dependencies:** F1-E2 (Database Schema - document_types table)

## Parent Context

**Feature:** Document Type Configuration System
**Vision:** AI-Powered Hierarchical Document Management System

This epic implements the backend service layer and REST API for managing document type configurations. Includes CRUD operations, template variable rendering, relationship validation, and configuration caching for performance.

## Business Value

- **Configuration Access:** API for loading document type configs in workflows
- **Validation:** Ensure configurations are valid before saving
- **Performance:** Caching reduces database load
- **Flexibility:** Support for dynamic configuration without code changes
- **Developer Experience:** Clean API for consuming configs

## Detailed Acceptance Criteria

### AC1: DocumentTypeService Implementation
- [ ] Service class with dependency injection (database session)
- [ ] `get_document_type(type_name)` - retrieve single config
- [ ] `get_all_document_types()` - retrieve all configs
- [ ] `get_system_prompt(type_name, context)` - render prompt with variables
- [ ] `get_workflow_steps(type_name)` - parse and return workflow steps
- [ ] `validate_parent_relationship(parent_type, child_type)` - check if relationship allowed
- [ ] `get_allowed_personas(type_name)` - return persona list

### AC2: REST API Endpoints
- [ ] `GET /api/document-types` - list all types with summary
- [ ] `GET /api/document-types/{type_name}` - get full config
- [ ] `GET /api/document-types/{type_name}/prompt` - get system prompt
- [ ] `POST /api/document-types/{type_name}/prompt/render` - render prompt with context variables
- [ ] `GET /api/document-types/{type_name}/workflow` - get workflow steps
- [ ] `GET /api/document-types/validate-relationship` - validate parent-child relationship
- [ ] All endpoints return JSON with proper status codes

### AC3: Prompt Template Rendering
- [ ] Support template variables:
  - `{user_name}` - current user's name
  - `{document_title}` - document title
  - `{document_type}` - type of document
  - `{parent_context}` - parent document content
  - `{persona}` - user's persona
  - `{workflow_state}` - current workflow state
- [ ] Use Jinja2 for template rendering
- [ ] Validate all required variables present before rendering
- [ ] Return error if missing required variables
- [ ] Escape user-provided variables to prevent injection

### AC4: Workflow Step Parsing
- [ ] Parse JSONB workflow_steps into typed objects
- [ ] WorkflowStep model with fields: step_id, name, description, question_count, validation_rules, next_step
- [ ] Support conditional steps (e.g., "if user says 'no more', go to step X")
- [ ] Validate step structure on retrieval
- [ ] Return list of WorkflowStep objects

### AC5: Relationship Validation Logic
- [ ] Load parent_types array from child document type
- [ ] Check if proposed parent type is in allowed list
- [ ] Return boolean + error message if invalid
- [ ] Example: feature_document can only have vision_document as parent
- [ ] Cache validation rules for performance

### AC6: Configuration Caching
- [ ] In-memory cache for document type configs (TTL: 5 minutes)
- [ ] Cache key: type_name
- [ ] Invalidate cache on config update (future: via event)
- [ ] Cache hit/miss logging for monitoring
- [ ] Fallback to database if cache miss

### AC7: Error Handling
- [ ] Return 404 if document type not found
- [ ] Return 400 for invalid requests (missing params, bad format)
- [ ] Return 500 for server errors with error ID for tracking
- [ ] Log all errors with context (user_id, type_name, timestamp)
- [ ] User-friendly error messages in API responses

### AC8: API Response Format
- [ ] Standard response envelope:
  ```json
  {
    "success": true,
    "data": { ... },
    "error": null,
    "timestamp": "2025-10-01T12:00:00Z"
  }
  ```
- [ ] Pagination for list endpoints (page, page_size, total)
- [ ] Include metadata: version, cached (true/false)

## User Stories

1. **US-F2-E1-S1: DocumentTypeService Core Methods** (2 points)
   - Implement service class with CRUD methods

2. **US-F2-E1-S2: REST API Endpoints** (2 points)
   - Implement FastAPI routes for document type operations

3. **US-F2-E1-S3: Caching & Performance Optimization** (1 point)
   - Add in-memory caching with TTL

## Technical Design

### Service Layer

```python
# src/services/document_type_service.py

from typing import List, Dict, Optional
from sqlalchemy.orm import Session
from jinja2 import Template
from cachetools import TTLCache
from src.database.models import DocumentType
from src.schemas.workflow import WorkflowStep

class DocumentTypeService:
    def __init__(self, db: Session):
        self.db = db
        self.cache = TTLCache(maxsize=100, ttl=300)  # 5 minutes

    def get_document_type(self, type_name: str) -> Optional[DocumentType]:
        """Retrieve document type configuration with caching"""
        # Check cache first
        if type_name in self.cache:
            return self.cache[type_name]

        # Load from database
        doc_type = self.db.query(DocumentType).filter_by(type_name=type_name).first()
        if doc_type:
            self.cache[type_name] = doc_type
        return doc_type

    def get_system_prompt(self, type_name: str, context: Dict) -> str:
        """Get system prompt with template variables rendered"""
        doc_type = self.get_document_type(type_name)
        if not doc_type:
            raise ValueError(f"Document type '{type_name}' not found")

        # Render template with Jinja2
        template = Template(doc_type.system_prompt)
        try:
            rendered = template.render(**context)
            return rendered
        except Exception as e:
            raise ValueError(f"Failed to render prompt: {e}")

    def get_workflow_steps(self, type_name: str) -> List[WorkflowStep]:
        """Parse workflow steps from JSONB"""
        doc_type = self.get_document_type(type_name)
        if not doc_type:
            raise ValueError(f"Document type '{type_name}' not found")

        # Parse JSONB into WorkflowStep objects
        steps = []
        for step_data in doc_type.workflow_steps:
            steps.append(WorkflowStep(**step_data))
        return steps

    def validate_parent_relationship(self, parent_type: str, child_type: str) -> tuple[bool, str]:
        """Validate if parent-child relationship is allowed"""
        child_doc_type = self.get_document_type(child_type)
        if not child_doc_type:
            return False, f"Child document type '{child_type}' not found"

        # Check if parent type is in allowed parent types
        allowed_parents = child_doc_type.parent_types or []
        if parent_type not in allowed_parents:
            return False, f"{child_type} cannot have {parent_type} as parent. Allowed: {allowed_parents}"

        return True, "Relationship is valid"

    def get_allowed_personas(self, type_name: str) -> List[str]:
        """Get list of personas allowed to work on this document type"""
        doc_type = self.get_document_type(type_name)
        if not doc_type:
            raise ValueError(f"Document type '{type_name}' not found")
        return doc_type.allowed_personas or []
```

### API Routes

```python
# src/routes/document_types.py

from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from src.database.connection import get_db
from src.services.document_type_service import DocumentTypeService
from src.schemas.api import APIResponse

router = APIRouter(prefix="/api/document-types", tags=["Document Types"])

@router.get("")
async def list_document_types(db: Session = Depends(get_db)):
    """List all document types"""
    service = DocumentTypeService(db)
    doc_types = service.get_all_document_types()
    return APIResponse(
        success=True,
        data=[{"type_name": dt.type_name, "allowed_personas": dt.allowed_personas} for dt in doc_types]
    )

@router.get("/{type_name}")
async def get_document_type(type_name: str, db: Session = Depends(get_db)):
    """Get full configuration for a document type"""
    service = DocumentTypeService(db)
    doc_type = service.get_document_type(type_name)
    if not doc_type:
        raise HTTPException(status_code=404, detail=f"Document type '{type_name}' not found")

    return APIResponse(
        success=True,
        data={
            "type_name": doc_type.type_name,
            "system_prompt": doc_type.system_prompt,
            "workflow_steps": doc_type.workflow_steps,
            "parent_types": doc_type.parent_types,
            "allowed_personas": doc_type.allowed_personas,
            "config": doc_type.config
        }
    )

@router.post("/{type_name}/prompt/render")
async def render_prompt(
    type_name: str,
    context: dict,
    db: Session = Depends(get_db)
):
    """Render system prompt with context variables"""
    service = DocumentTypeService(db)
    try:
        rendered_prompt = service.get_system_prompt(type_name, context)
        return APIResponse(success=True, data={"rendered_prompt": rendered_prompt})
    except ValueError as e:
        raise HTTPException(status_code=400, detail=str(e))

@router.get("/validate-relationship")
async def validate_relationship(
    parent_type: str,
    child_type: str,
    db: Session = Depends(get_db)
):
    """Validate if parent-child relationship is allowed"""
    service = DocumentTypeService(db)
    is_valid, message = service.validate_parent_relationship(parent_type, child_type)
    return APIResponse(
        success=is_valid,
        data={"valid": is_valid, "message": message}
    )
```

### Pydantic Schemas

```python
# src/schemas/workflow.py

from pydantic import BaseModel
from typing import List, Optional

class WorkflowStep(BaseModel):
    step_id: str
    name: str
    description: str
    question_count: int
    validation_rules: Optional[List[str]] = []
    next_step: Optional[str] = None
    repeat_until: Optional[str] = None
    action: Optional[str] = None

# src/schemas/api.py

from pydantic import BaseModel
from typing import Any, Optional
from datetime import datetime

class APIResponse(BaseModel):
    success: bool
    data: Optional[Any] = None
    error: Optional[str] = None
    timestamp: datetime = datetime.utcnow()
```

## Dependencies

**Blockers:**
- F1-E2: Database Schema Design (document_types table must be populated)

**Enables:**
- F2-E2: Admin UI for Document Type Management
- F3: LangChain Integration (uses configuration service)
- All document workflows

## Testing Strategy

### Unit Tests
- Service methods with mock database
- Template rendering with various contexts
- Relationship validation logic
- Cache hit/miss behavior

### Integration Tests
- Full API request/response cycle
- Database queries with real data
- Error handling for invalid requests

### API Tests
- Test all endpoints with Postman/curl
- Verify response formats
- Test error cases (404, 400, 500)

### Test Coverage Target
- 90% coverage for service layer
- 85% coverage for API routes

## Definition of Done

- [ ] DocumentTypeService implemented with all methods
- [ ] All API endpoints functional
- [ ] Prompt template rendering working
- [ ] Relationship validation functional
- [ ] Caching implemented and tested
- [ ] Error handling comprehensive
- [ ] Unit tests passing with 90% coverage
- [ ] Integration tests passing
- [ ] API documentation (OpenAPI/Swagger)
- [ ] Code reviewed and approved
- [ ] Merged to main branch

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Cache invalidation issues | Medium | Short TTL (5 min), manual invalidation endpoint |
| Template rendering security | High | Jinja2 autoescape, input validation |
| Performance with many document types | Low | Caching, pagination |

---

**Status:** Ready for User Story Breakdown
**Estimated Duration:** 1 sprint (2 weeks)
**Next Action:** Create user stories US-F2-E1-S1 through US-F2-E1-S3
