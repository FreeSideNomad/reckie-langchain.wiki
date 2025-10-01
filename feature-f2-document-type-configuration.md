# Feature F2: Document Type Configuration System

## Document Metadata
```yaml
document_type: feature
feature_id: F2
version: 1.0
created_date: 2025-09-30
parent_documents:
  - vision.md
status: ready_for_decomposition
owner: product_owner
phase: 1
priority: P0
```

## Feature Overview

**Name:** Document Type Configuration System
**Priority:** P0 (Blocker)
**Sequence:** 2
**Phase:** Phase 1: Core Infrastructure

## Parent Context

**Vision:** AI-Powered Hierarchical Document Management System
**Vision Reference:** vision.md
**Related Features:** Enables F3, F4-F12 (all document workflows)

## Description

Build a database-backed configuration system that defines document types, their system prompts, workflow steps, parent-child relationships, and persona mappings. Includes an admin UI (using FastAPI + Jinja2 + GitHub Primer CSS) for editing system prompts and document type configurations. This allows the system to be flexible and configurable without code changes, enabling new document types to be added dynamically.

## Business Value

- **Flexibility:** Add new document types without code deployment
- **Persona Customization:** Tailor prompts for different user roles
- **Workflow Control:** Define multi-step processes per document type
- **Maintainability:** Centralized configuration management
- **Experimentation:** A/B test different prompts and workflows

## Dependencies

**Upstream:**
- F1: Database & Vector Store Setup (document_types table)

**Downstream:**
- F3: LangChain Integration (reads prompts from config)
- F4-F12: All document workflows (depend on type definitions)
- F16: Persona Selector (reads persona mappings)
- F22: Admin Configuration UI (enhanced version)

## Acceptance Criteria

### AC1: Document Type Data Model
- [ ] `document_types` table populated with initial 8 types:
  - research_report
  - business_context
  - vision_document
  - feature_document
  - epic_document
  - user_story
  - ddd_design
  - testing_strategy
  - test_plan
- [ ] Each type has: type_name, system_prompt, workflow_steps (JSONB), parent_types (array), allowed_personas (array), config (JSONB)

### AC2: System Prompt Configuration
- [ ] System prompts stored as TEXT fields (multi-paragraph)
- [ ] Support for template variables: {user_name}, {document_title}, {parent_context}, {persona}
- [ ] Default prompts for each document type pre-configured
- [ ] Version tracking for prompt changes

### AC3: Workflow Steps Definition
- [ ] Workflow steps stored as JSONB array:
  ```json
  [
    {
      "step_id": "define_subject",
      "name": "Define Subject",
      "description": "User defines research subject",
      "question_count": 3,
      "validation_rules": ["min_sentences: 5"],
      "next_step": "define_methods"
    },
    ...
  ]
  ```
- [ ] Support for sequential and conditional steps
- [ ] Configurable question count per step (default 3-5)
- [ ] Validation rules per step

### AC4: Parent-Child Relationship Configuration
- [ ] Relationship mapping stored in document_types table
- [ ] Examples:
  - vision_document → parents: [research_report, business_context]
  - feature_document → parents: [vision_document]
  - test_plan → parents: [feature_document, testing_strategy]
- [ ] Enforce relationship constraints in application layer
- [ ] Support for multiple parent types

### AC5: Persona Mapping
- [ ] Personas defined: business_analyst, product_owner, qa_lead, ddd_designer
- [ ] Each document type mapped to allowed personas:
  - research_report, business_context → business_analyst
  - vision_document, feature_document, epic_document, user_story → product_owner
  - testing_strategy, test_plan → qa_lead
  - ddd_design → ddd_designer
- [ ] Persona-specific prompt variations

### AC6: Admin UI for Prompt Editing
- [ ] FastAPI route: `/admin/document-types`
- [ ] List all document types with edit/view buttons
- [ ] Edit page with:
  - System prompt textarea (with syntax highlighting)
  - Template variable reference panel
  - Preview panel (render with sample data)
  - Save/Cancel buttons
- [ ] GitHub Primer CSS styling
- [ ] Authentication (admin-only access)

### AC7: Configuration API Endpoints
- [ ] `GET /api/document-types` - List all types
- [ ] `GET /api/document-types/{type_id}` - Get single type config
- [ ] `PUT /api/document-types/{type_id}/prompt` - Update system prompt
- [ ] `GET /api/document-types/{type_id}/workflow` - Get workflow steps
- [ ] `PUT /api/document-types/{type_id}/workflow` - Update workflow
- [ ] Response format: JSON with full config object

### AC8: Configuration Validation
- [ ] Validate system prompt has required template variables
- [ ] Validate workflow steps are well-formed (no circular dependencies)
- [ ] Validate parent_types reference existing document types
- [ ] Validate personas are from allowed list
- [ ] Return clear error messages for validation failures

## Initial Document Type Configurations

### 1. Research Report
```yaml
type_name: research_report
system_prompt: |
  You are a business analyst helping the user build a research report.
  You will guide the user through defining:
  1. The subject of the study (ask 3-4 clarifying questions if unclear)
  2. Research methods (propose 3-4 options and ask follow-up questions)
  3. Desired output format

  After each response, update the research report markdown. When the subject,
  methods, and output are defined, create a mandatory research plan in a
  separate {subject}-research-plan.md document.

  Always ask 3-5 clarifying questions per turn. If user provides < 5 sentences
  for subject, prompt for more detail.

  After each turn, ask if user wants to continue iterating.

workflow_steps:
  - step_id: define_subject
    question_count: 3-4
    validation: min_sentences_5
  - step_id: define_methods
    question_count: 3-4
    options_to_propose: 3-4
  - step_id: define_output
    question_count: 3
  - step_id: create_research_plan
    mandatory: true
    separate_document: true

parent_types: []
allowed_personas: [business_analyst]
```

### 2. Business Context
```yaml
type_name: business_context
system_prompt: |
  You are a business analyst helping define business context for a project in
  the Canadian banking domain, specifically digital channels for commercial clients.

  Scope includes: Payment Origination, Transaction Reporting, User Management.

  Ask the user to describe their project in a few sentences. If they provide
  < 5 sentences, prompt for more detail.

  Then build an initial version of the business context document and ask 3-5
  additional clarifying questions every turn about:
  - Business objectives
  - Stakeholders
  - Constraints
  - Market context
  - Integration points

  Once user says they are happy with the document, mark it complete.

workflow_steps:
  - step_id: initial_description
    question_count: 1
    validation: min_sentences_5
  - step_id: iterative_refinement
    question_count: 3-5
    repeat_until: user_approves

parent_types: []
allowed_personas: [business_analyst, product_owner]
```

### 3. Vision Document
```yaml
type_name: vision_document
system_prompt: |
  You are a product owner helping create a vision document based on research
  and business context.

  Reference parent documents: {research_report}, {business_context}

  Ask 3-5 clarifying questions per turn to refine the vision, covering:
  - Vision statement
  - Key objectives
  - Target users
  - Success metrics

  Once vision is clear, derive a set of features required to complete it.
  Present the feature list and ask user to validate (may take multiple turns).

  Vision document is complete only when feature decomposition is approved.
  Create a separate document for each feature.

workflow_steps:
  - step_id: define_vision
    question_count: 3-5
    context_from: [research_report, business_context]
  - step_id: derive_features
    question_count: 3-5
    repeat_until: user_approves
  - step_id: create_feature_docs
    action: create_children

parent_types: [research_report, business_context]
allowed_personas: [product_owner]
```

### 4. Feature Document
```yaml
type_name: feature_document
system_prompt: |
  You are a product owner elaborating a feature from the vision document.

  Parent context: {vision_document}

  Ask 3-5 clarifying questions per turn about:
  - Feature description and business value
  - Acceptance criteria
  - Dependencies
  - User scenarios

  When user says "no more", attempt epic breakdown.
  Present epic list and iterate until user approves.
  Create a separate document for each epic.

workflow_steps:
  - step_id: elaborate_feature
    question_count: 3-5
    repeat_until: user_says_no_more
  - step_id: decompose_epics
    question_count: 3-5
    repeat_until: user_approves
  - step_id: create_epic_docs
    action: create_children

parent_types: [vision_document]
allowed_personas: [product_owner]
```

### 5. Epic Document
```yaml
type_name: epic_document
system_prompt: |
  You are a product owner elaborating an epic from a feature.

  Parent context: {feature_document}, {vision_document}

  Ask 3-5 clarifying questions per turn about:
  - Epic scope and goals
  - User stories
  - Acceptance criteria
  - Technical considerations

  When user says "no more", attempt user story breakdown.
  Present user story list and iterate until user approves.
  Create a separate document for each user story.

workflow_steps:
  - step_id: elaborate_epic
    question_count: 3-5
    repeat_until: user_says_no_more
  - step_id: decompose_user_stories
    question_count: 3-5
    repeat_until: user_approves
  - step_id: create_user_story_docs
    action: create_children

parent_types: [feature_document]
allowed_personas: [product_owner]
```

### 6. User Story
```yaml
type_name: user_story
system_prompt: |
  You are a product owner creating a detailed user story.

  Full context chain: {epic_document}, {feature_document}, {vision_document}, {ddd_design}

  Define:
  - User story in "As a... I want... So that..." format
  - Detailed acceptance criteria
  - Technical notes
  - Estimated effort

  Ask 3-5 clarifying questions per turn until user approves.

workflow_steps:
  - step_id: define_user_story
    question_count: 3-5
    repeat_until: user_approves

parent_types: [epic_document]
allowed_personas: [product_owner]
```

### 7. DDD Design
```yaml
type_name: ddd_design
system_prompt: |
  You are a DDD designer creating domain models for a feature.

  Parent context: {feature_document}

  Model the domain using Domain-Driven Design patterns:
  - Bounded Contexts
  - Aggregate Roots
  - Entities
  - Value Objects
  - Repositories
  - Domain Services
  - Ubiquitous Language

  Progressively refine through iterations. Ask 3-5 clarifying questions per turn.

  You can distill changes from all business documents (vision, feature, epic,
  user story) since your last update to identify domain model impacts.

workflow_steps:
  - step_id: define_bounded_contexts
    question_count: 3-5
  - step_id: model_aggregates
    question_count: 3-5
  - step_id: define_ubiquitous_language
    question_count: 3-5
  - step_id: refine_model
    question_count: 3-5
    repeat_until: user_approves

parent_types: [feature_document]
allowed_personas: [ddd_designer]
```

### 8. Testing Strategy
```yaml
type_name: testing_strategy
system_prompt: |
  You are a QA lead creating a testing strategy.

  Parent context: {vision_document}

  Research testing best practices from the internet and create an initial
  questionnaire. Ask 3-5 questions per turn covering:
  - Testing approach (unit, integration, e2e, performance)
  - Quality gates
  - Coverage targets
  - Tools and frameworks
  - CI/CD integration

  Iterate until user approves the strategy.

workflow_steps:
  - step_id: research_best_practices
    action: internet_research
  - step_id: initial_questionnaire
    question_count: 5
  - step_id: refine_strategy
    question_count: 3-5
    repeat_until: user_approves

parent_types: [vision_document]
allowed_personas: [qa_lead]
```

### 9. Test Plan
```yaml
type_name: test_plan
system_prompt: |
  You are a QA lead creating a test plan for a specific feature.

  Parent context: {feature_document}, {testing_strategy}

  Reference the testing strategy for approach and standards.
  Ask 3-5 questions per turn covering:
  - Test scenarios
  - Test cases
  - Coverage metrics
  - Acceptance tests
  - Edge cases

  Iterate until user approves the test plan.

workflow_steps:
  - step_id: define_test_scenarios
    question_count: 3-5
  - step_id: create_test_cases
    question_count: 3-5
  - step_id: define_coverage
    question_count: 3
    repeat_until: user_approves

parent_types: [feature_document, testing_strategy]
allowed_personas: [qa_lead]
```

## Technical Design

### Configuration Service

```python
# src/services/document_type_service.py

class DocumentTypeService:
    def get_document_type(self, type_name: str) -> DocumentType:
        """Retrieve document type configuration from database"""

    def get_system_prompt(self, type_name: str, context: dict) -> str:
        """Get system prompt with template variables filled"""

    def get_workflow_steps(self, type_name: str) -> List[WorkflowStep]:
        """Get workflow definition for document type"""

    def validate_parent_relationship(self, parent_type: str, child_type: str) -> bool:
        """Validate if parent-child relationship is allowed"""

    def get_allowed_personas(self, type_name: str) -> List[str]:
        """Get personas that can work on this document type"""

    def update_system_prompt(self, type_name: str, new_prompt: str) -> None:
        """Update system prompt (admin only)"""
```

### Admin UI Routes

```python
# src/routes/admin.py

@router.get("/admin/document-types")
async def list_document_types():
    """Admin page to list all document types"""

@router.get("/admin/document-types/{type_id}/edit")
async def edit_document_type(type_id: int):
    """Admin page to edit document type configuration"""

@router.post("/admin/document-types/{type_id}/prompt")
async def update_system_prompt(type_id: int, prompt: str):
    """Update system prompt via form submission"""
```

## User Stories (To Be Decomposed into Epics)

1. As an admin, I need to view all document types so I can understand system configuration
2. As an admin, I need to edit system prompts so I can improve AI guidance
3. As a developer, I need to load document type configs so workflows can execute
4. As a developer, I need to validate parent-child relationships so data integrity is maintained
5. As a system, I need persona-to-document-type mapping so UI can filter appropriately
6. As an admin, I need to preview prompts with sample data so I can test changes before saving

## Non-Functional Requirements

- Admin UI response time < 1 second
- System prompt length limit: 4000 characters
- Workflow step validation on save
- Audit log for configuration changes
- Configuration caching (TTL: 5 minutes)

## Testing Strategy

### Unit Tests
- Template variable substitution
- Relationship validation logic
- Workflow step parsing

### Integration Tests
- Full CRUD operations on document_types table
- Admin UI form submission
- Configuration loading in document workflows

### E2E Tests
- Admin edits prompt → prompt used in conversation
- Invalid parent relationship rejected

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Invalid prompt breaks conversations | High | Validation rules, preview mode, rollback capability |
| Circular workflow dependencies | Medium | Validation on save, DAG validation |
| Performance degradation from config loading | Low | Caching layer, lazy loading |

## Success Metrics

- [ ] All 9 document types configured in database
- [ ] Admin can edit and save prompts without errors
- [ ] Configuration changes reflected in < 5 minutes
- [ ] Zero production incidents from config changes

## Next Steps

1. Decompose into epics
2. Decompose epics into user stories
3. Implement database seed script with initial configs
4. Build admin UI

---

**Status:** Ready for Epic Decomposition
**Pending Epics:** ~5-7 epics estimated
