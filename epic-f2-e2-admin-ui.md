# Epic F2-E2: Admin UI for Document Type Management

## Document Metadata
```yaml
document_type: epic
epic_id: F2-E2
parent_feature: F2
version: 1.0
created_date: 2025-10-01
status: ready_for_user_stories
owner: product_owner
story_points: 8
priority: P1
sprint: Sprint 4
```

## Epic Overview

**Name:** Admin UI for Document Type Management
**Feature:** F2 - Document Type Configuration System
**Story Points:** 8
**Priority:** P1 (High)
**Dependencies:** F2-E1 (Configuration Service & API)

## Parent Context

**Feature:** Document Type Configuration System
**Vision:** AI-Powered Hierarchical Document Management System

This epic implements the admin web interface for viewing and editing document type configurations. Built with FastAPI + Jinja2 templates + GitHub Primer CSS, it provides a user-friendly UI for managing system prompts, workflow steps, and document type settings.

## Business Value

- **Self-Service:** Admins can edit prompts without developer intervention
- **Experimentation:** A/B test different prompts and workflows
- **Maintainability:** Centralized UI for all document type configs
- **Preview:** See rendered prompts before saving
- **Auditability:** Track who changed what and when

## Detailed Acceptance Criteria

### AC1: Document Type List Page
- [ ] Route: `GET /admin/document-types`
- [ ] Display all document types in a table
- [ ] Columns: Type Name, Allowed Personas, Workflow Steps Count, Actions
- [ ] Actions: View, Edit buttons
- [ ] Styled with GitHub Primer CSS
- [ ] Responsive layout (mobile-friendly)
- [ ] Search/filter functionality

### AC2: Document Type View Page
- [ ] Route: `GET /admin/document-types/{type_name}`
- [ ] Display full configuration read-only
- [ ] Sections:
  - System Prompt (formatted with line breaks)
  - Workflow Steps (expandable list)
  - Parent Types (tags)
  - Allowed Personas (tags)
  - Additional Config (JSON viewer)
- [ ] "Edit" button to go to edit page
- [ ] Breadcrumb navigation: Admin > Document Types > {type_name}

### AC3: Document Type Edit Page
- [ ] Route: `GET /admin/document-types/{type_name}/edit`
- [ ] Form with fields:
  - System Prompt (textarea with 20 rows, monospace font)
  - Template Variable Reference Panel (sidebar showing available vars)
  - Workflow Steps (JSON editor or structured form)
  - Parent Types (multi-select dropdown)
  - Allowed Personas (multi-select dropdown)
  - Config (JSON editor)
- [ ] Save and Cancel buttons
- [ ] Client-side validation (required fields)
- [ ] Unsaved changes warning

### AC4: Prompt Preview Feature
- [ ] "Preview" button on edit page
- [ ] Modal showing rendered prompt with sample context
- [ ] Sample context fields (user-provided):
  - user_name: "John Doe"
  - document_title: "Sample Document"
  - parent_context: "Parent content..."
  - persona: "product_owner"
- [ ] Live preview updates as prompt is edited
- [ ] Highlight template variables in rendered output

### AC5: Workflow Step Editor
- [ ] Structured form for each workflow step:
  - Step ID (text input)
  - Name (text input)
  - Description (textarea)
  - Question Count (number input)
  - Validation Rules (tags input)
  - Next Step (dropdown of other steps)
  - Repeat Until (text input)
  - Action (dropdown: create_children, etc.)
- [ ] Add Step / Remove Step buttons
- [ ] Drag-and-drop reordering
- [ ] Validate no circular dependencies

### AC6: Save Functionality
- [ ] POST to `/admin/document-types/{type_name}` on save
- [ ] Server-side validation before saving
- [ ] Success message with toast notification
- [ ] Error message if validation fails
- [ ] Redirect to view page on success
- [ ] Track who made the change (created_by, updated_at)

### AC7: Admin Authentication
- [ ] Only users with role='admin' can access /admin routes
- [ ] Middleware to check authentication
- [ ] Redirect to login if not authenticated
- [ ] Redirect to 403 Forbidden if not admin
- [ ] Session-based auth (FastAPI session middleware)

### AC8: Audit Logging
- [ ] Log all configuration changes to audit table
- [ ] Audit entry includes:
  - user_id (who made the change)
  - document_type_name
  - field_changed (system_prompt, workflow_steps, etc.)
  - old_value (truncated if large)
  - new_value (truncated if large)
  - timestamp
- [ ] Admin can view audit log per document type

### AC9: GitHub Primer CSS Styling
- [ ] Use Primer CSS framework for consistent styling
- [ ] Components:
  - Buttons (btn, btn-primary, btn-danger)
  - Forms (form-control, form-group)
  - Tables (table)
  - Modals (Dialog component)
  - Flash messages (flash, flash-success, flash-error)
- [ ] Responsive layout with Primer grid
- [ ] Accessible (ARIA labels, keyboard navigation)

## User Stories

1. **US-F2-E2-S1: Admin List & View Pages** (2 points)
   - Implement list and view templates with Primer CSS

2. **US-F2-E2-S2: Edit Form with Preview** (3 points)
   - Implement edit page with prompt preview modal

3. **US-F2-E2-S3: Workflow Step Editor** (2 points)
   - Implement structured workflow step editing

4. **US-F2-E2-S4: Admin Auth & Audit Logging** (1 point)
   - Add admin authentication and change tracking

## Technical Design

### Template Structure

```
templates/
├── admin/
│   ├── base.html                    # Base template with Primer CSS
│   ├── document_types/
│   │   ├── list.html               # Document type list page
│   │   ├── view.html               # Read-only view page
│   │   ├── edit.html               # Edit form page
│   │   └── components/
│   │       ├── workflow_step_form.html
│   │       └── preview_modal.html
```

### FastAPI Routes

```python
# src/routes/admin.py

from fastapi import APIRouter, Depends, Request, Form, HTTPException
from fastapi.templating import Jinja2Templates
from fastapi.responses import HTMLResponse, RedirectResponse
from sqlalchemy.orm import Session
from src.database.connection import get_db
from src.services.document_type_service import DocumentTypeService
from src.auth.middleware import require_admin

router = APIRouter(prefix="/admin", tags=["Admin"])
templates = Jinja2Templates(directory="templates")

@router.get("/document-types", response_class=HTMLResponse)
async def list_document_types(
    request: Request,
    db: Session = Depends(get_db),
    user = Depends(require_admin)
):
    """Admin page to list all document types"""
    service = DocumentTypeService(db)
    doc_types = service.get_all_document_types()
    return templates.TemplateResponse("admin/document_types/list.html", {
        "request": request,
        "document_types": doc_types,
        "user": user
    })

@router.get("/document-types/{type_name}", response_class=HTMLResponse)
async def view_document_type(
    request: Request,
    type_name: str,
    db: Session = Depends(get_db),
    user = Depends(require_admin)
):
    """View document type configuration"""
    service = DocumentTypeService(db)
    doc_type = service.get_document_type(type_name)
    if not doc_type:
        raise HTTPException(status_code=404, detail="Document type not found")

    return templates.TemplateResponse("admin/document_types/view.html", {
        "request": request,
        "doc_type": doc_type,
        "user": user
    })

@router.get("/document-types/{type_name}/edit", response_class=HTMLResponse)
async def edit_document_type_form(
    request: Request,
    type_name: str,
    db: Session = Depends(get_db),
    user = Depends(require_admin)
):
    """Edit document type configuration form"""
    service = DocumentTypeService(db)
    doc_type = service.get_document_type(type_name)
    if not doc_type:
        raise HTTPException(status_code=404, detail="Document type not found")

    # Get all document types for parent types dropdown
    all_types = service.get_all_document_types()
    personas = ["business_analyst", "product_owner", "qa_lead", "ddd_designer"]

    return templates.TemplateResponse("admin/document_types/edit.html", {
        "request": request,
        "doc_type": doc_type,
        "all_types": all_types,
        "personas": personas,
        "user": user
    })

@router.post("/document-types/{type_name}")
async def update_document_type(
    type_name: str,
    system_prompt: str = Form(...),
    workflow_steps: str = Form(...),  # JSON string
    parent_types: str = Form(...),     # JSON string
    allowed_personas: str = Form(...), # JSON string
    db: Session = Depends(get_db),
    user = Depends(require_admin)
):
    """Save document type configuration changes"""
    service = DocumentTypeService(db)

    try:
        # Parse JSON fields
        import json
        workflow_steps_data = json.loads(workflow_steps)
        parent_types_data = json.loads(parent_types)
        allowed_personas_data = json.loads(allowed_personas)

        # Update document type
        service.update_document_type(
            type_name,
            system_prompt=system_prompt,
            workflow_steps=workflow_steps_data,
            parent_types=parent_types_data,
            allowed_personas=allowed_personas_data,
            updated_by=user.id
        )

        # Log audit entry
        # ... audit logging code ...

        # Redirect with success message
        return RedirectResponse(
            url=f"/admin/document-types/{type_name}?message=saved",
            status_code=303
        )
    except Exception as e:
        # Return to form with error
        return RedirectResponse(
            url=f"/admin/document-types/{type_name}/edit?error={str(e)}",
            status_code=303
        )

@router.post("/document-types/{type_name}/preview")
async def preview_prompt(
    type_name: str,
    system_prompt: str = Form(...),
    context: dict = Form(...),  # Sample context
    db: Session = Depends(get_db)
):
    """Render prompt preview with sample context"""
    from jinja2 import Template
    template = Template(system_prompt)
    rendered = template.render(**context)
    return {"rendered_prompt": rendered}
```

### Example Jinja2 Template

```html
<!-- templates/admin/document_types/edit.html -->

{% extends "admin/base.html" %}

{% block title %}Edit {{ doc_type.type_name }}{% endblock %}

{% block content %}
<div class="container-lg">
  <nav aria-label="Breadcrumb">
    <ol>
      <li><a href="/admin">Admin</a></li>
      <li><a href="/admin/document-types">Document Types</a></li>
      <li>{{ doc_type.type_name }}</li>
    </ol>
  </nav>

  <h1>Edit {{ doc_type.type_name }}</h1>

  <form method="POST" action="/admin/document-types/{{ doc_type.type_name }}">
    <div class="form-group">
      <label for="system_prompt">System Prompt</label>
      <textarea name="system_prompt" id="system_prompt" class="form-control" rows="20" required>{{ doc_type.system_prompt }}</textarea>
      <p class="note">Available variables: {user_name}, {document_title}, {parent_context}, {persona}</p>
    </div>

    <div class="form-group">
      <label for="parent_types">Parent Types</label>
      <select name="parent_types" id="parent_types" class="form-control" multiple>
        {% for type in all_types %}
          <option value="{{ type.type_name }}" {% if type.type_name in doc_type.parent_types %}selected{% endif %}>
            {{ type.type_name }}
          </option>
        {% endfor %}
      </select>
    </div>

    <div class="form-group">
      <button type="button" class="btn" onclick="previewPrompt()">Preview</button>
      <button type="submit" class="btn btn-primary">Save</button>
      <a href="/admin/document-types/{{ doc_type.type_name }}" class="btn">Cancel</a>
    </div>
  </form>
</div>

<script>
  function previewPrompt() {
    // Open modal with prompt preview
    // ... implementation ...
  }
</script>
{% endblock %}
```

## Dependencies

**Blockers:**
- F2-E1: Configuration Service & API (uses service methods)

**Enables:**
- Admins can customize document workflows without code changes

## Testing Strategy

### Unit Tests
- Template rendering with test data
- Form validation logic

### Integration Tests
- Full admin workflow: view list → edit → save → view changes
- Authentication middleware
- Audit logging verification

### E2E Tests
- Admin logs in → edits system prompt → previews → saves → verifies change

### Manual Testing
- Test all UI interactions
- Verify responsive layout on mobile
- Test accessibility with screen reader

## Definition of Done

- [ ] All admin pages implemented and styled
- [ ] Edit form functional with validation
- [ ] Preview modal working
- [ ] Workflow step editor functional
- [ ] Admin authentication enforced
- [ ] Audit logging implemented
- [ ] Integration tests passing
- [ ] E2E tests passing
- [ ] Code reviewed and approved
- [ ] Merged to main branch

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| XSS vulnerabilities | High | Jinja2 autoescape, CSP headers |
| Broken configs break system | High | Server-side validation, preview before save |
| Poor UX on mobile | Medium | Responsive design, test on devices |

---

**Status:** Ready for User Story Breakdown
**Estimated Duration:** 1.5 sprints (3 weeks)
**Next Action:** Create user stories US-F2-E2-S1 through US-F2-E2-S4
