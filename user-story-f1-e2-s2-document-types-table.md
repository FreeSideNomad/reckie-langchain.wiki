# User Story F1-E2-S2: Document Types Table Schema Design

## Document Metadata
```yaml
document_type: user_story
story_id: F1-E2-S2
version: 1.0
created_date: 2025-10-01
parent_documents:
  - epic-f1-e2-database-schema-design.md
  - feature-f1-database-vector-store.md
  - vision.md
references:
  ddd_design: null
status: ready_for_implementation
owner: product_owner
assigned_to: null
sprint: Sprint 1
story_points: 2
```

## User Story

**As a** developer
**I want** the document_types table schema designed with configuration storage
**So that** the system can dynamically configure workflows for all 9 document types

## Parent Context

**Epic:** F1-E2 - Database Schema Design
**Feature:** F1 - Database & Vector Store Setup
**Vision:** AI-Powered Hierarchical Document Management System

## Acceptance Criteria

### AC1: Table Schema Defined
- [ ] Table named `document_types` created
- [ ] Uses SERIAL as primary key
- [ ] All columns have appropriate data types
- [ ] JSONB columns for flexible configuration
- [ ] UNIQUE constraint on type_name

### AC2: Required Columns
- [ ] `id` - SERIAL PRIMARY KEY
- [ ] `type_name` - VARCHAR(100) UNIQUE NOT NULL
- [ ] `system_prompt` - TEXT NOT NULL
- [ ] `workflow_steps` - JSONB NOT NULL DEFAULT '[]'
- [ ] `parent_types` - JSONB DEFAULT '[]'
- [ ] `allowed_personas` - JSONB DEFAULT '["business_analyst"]'
- [ ] `config` - JSONB DEFAULT '{}'
- [ ] `created_at` - TIMESTAMP WITH TIME ZONE DEFAULT NOW()
- [ ] `updated_at` - TIMESTAMP WITH TIME ZONE DEFAULT NOW()

### AC3: Indexes Created
- [ ] Primary key index on `id` (automatic)
- [ ] UNIQUE index on `type_name`

### AC4: Initial Data Seeded
- [ ] 9 document types seeded from config/document_prompts.yaml
- [ ] All type_name values match system expectations
- [ ] All system_prompts populated
- [ ] Workflow_steps configured per type

### AC5: JSONB Structure Validated
- [ ] `workflow_steps` is array of step objects
- [ ] `parent_types` is array of strings
- [ ] `allowed_personas` is array of strings
- [ ] `config` is valid JSON object

## Implementation Details

### SQL Schema

```sql
-- ==========================================
-- Document Types Table
-- ==========================================
-- Purpose: Configure all 9 document types with prompts and workflows
-- Used by: Documents table references this for type validation
-- ==========================================

CREATE TABLE document_types (
    -- Auto-incrementing primary key
    id SERIAL PRIMARY KEY,

    -- Document type name (e.g., 'vision_document', 'user_story')
    -- Must match application code expectations
    type_name VARCHAR(100) UNIQUE NOT NULL,

    -- System prompt for AI conversations
    -- Loaded from config/document_prompts.yaml
    system_prompt TEXT NOT NULL,

    -- Workflow steps as JSONB array
    -- Format: [{step_id, question_count, validation_rules}, ...]
    workflow_steps JSONB NOT NULL DEFAULT '[]',

    -- Allowed parent document types (hierarchical validation)
    -- Format: ["vision_document", "feature_document"]
    parent_types JSONB DEFAULT '[]',

    -- Personas allowed to create this document type
    -- Format: ["business_analyst", "product_owner", "qa_lead", "ddd_designer"]
    allowed_personas JSONB DEFAULT '["business_analyst"]',

    -- Additional configuration (flexible for future needs)
    -- Format: {min_sections, max_sections, required_fields, etc.}
    config JSONB DEFAULT '{}',

    -- Audit timestamps
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- ==========================================
-- Indexes
-- ==========================================

-- Fast lookup by type name (primary access pattern)
CREATE INDEX idx_document_types_type_name ON document_types(type_name);

-- ==========================================
-- Comments
-- ==========================================

COMMENT ON TABLE document_types IS 'Configuration for all 9 document types with AI prompts and workflows';
COMMENT ON COLUMN document_types.type_name IS 'Unique document type identifier (e.g., vision_document)';
COMMENT ON COLUMN document_types.system_prompt IS 'AI system prompt loaded from YAML config';
COMMENT ON COLUMN document_types.workflow_steps IS 'JSONB array of workflow step configurations';
COMMENT ON COLUMN document_types.parent_types IS 'JSONB array of allowed parent document type names';
COMMENT ON COLUMN document_types.allowed_personas IS 'JSONB array of personas who can create this type';
COMMENT ON COLUMN document_types.config IS 'JSONB object for additional type-specific configuration';
```

### Initial Data Seed

```sql
-- ==========================================
-- Seed Document Types
-- ==========================================
-- Insert all 9 document types with configurations

-- 1. Research Report
INSERT INTO document_types (type_name, system_prompt, workflow_steps, parent_types, allowed_personas, config)
VALUES (
    'research_report',
    'You are a business analyst helping create a research report...',
    '[
        {"step_id": "define_research_questions", "question_count": 3},
        {"step_id": "gather_findings", "question_count": 4},
        {"step_id": "analysis", "question_count": 3},
        {"step_id": "recommendations", "question_count": 2}
    ]'::jsonb,
    '[]'::jsonb,  -- No parent types (top-level document)
    '["business_analyst"]'::jsonb,
    '{
        "min_sections": 4,
        "required_fields": ["research_questions", "findings", "recommendations"]
    }'::jsonb
);

-- 2. Business Context
INSERT INTO document_types (type_name, system_prompt, workflow_steps, parent_types, allowed_personas, config)
VALUES (
    'business_context',
    'You are a business analyst helping establish business context...',
    '[
        {"step_id": "define_domain", "question_count": 3},
        {"step_id": "identify_stakeholders", "question_count": 4},
        {"step_id": "business_rules", "question_count": 3}
    ]'::jsonb,
    '[]'::jsonb,  -- No parent types (top-level document)
    '["business_analyst", "product_owner"]'::jsonb,
    '{
        "domain": "Canadian Banking",
        "required_fields": ["domain_description", "stakeholders", "business_rules"]
    }'::jsonb
);

-- 3. Vision Document
INSERT INTO document_types (type_name, system_prompt, workflow_steps, parent_types, allowed_personas, config)
VALUES (
    'vision_document',
    'You are a product owner helping create a product vision document...',
    '[
        {"step_id": "vision_statement", "question_count": 3},
        {"step_id": "objectives", "question_count": 4},
        {"step_id": "success_metrics", "question_count": 3},
        {"step_id": "derive_features", "question_count": 5}
    ]'::jsonb,
    '["research_report", "business_context"]'::jsonb,
    '["product_owner"]'::jsonb,
    '{
        "min_features": 10,
        "max_features": 30,
        "required_fields": ["vision_statement", "objectives", "success_metrics", "features"]
    }'::jsonb
);

-- 4. Feature Document
INSERT INTO document_types (type_name, system_prompt, workflow_steps, parent_types, allowed_personas, config)
VALUES (
    'feature_document',
    'You are a product owner elaborating a feature from the vision...',
    '[
        {"step_id": "feature_description", "question_count": 3},
        {"step_id": "business_value", "question_count": 3},
        {"step_id": "acceptance_criteria", "question_count": 5},
        {"step_id": "technical_design", "question_count": 4},
        {"step_id": "derive_epics", "question_count": 4}
    ]'::jsonb,
    '["vision_document"]'::jsonb,
    '["product_owner"]'::jsonb,
    '{
        "min_epics": 2,
        "max_epics": 10,
        "required_fields": ["description", "business_value", "epics"]
    }'::jsonb
);

-- 5. Epic Document
INSERT INTO document_types (type_name, system_prompt, workflow_steps, parent_types, allowed_personas, config)
VALUES (
    'epic_document',
    'You are a product owner breaking down an epic into user stories...',
    '[
        {"step_id": "epic_description", "question_count": 3},
        {"step_id": "acceptance_criteria", "question_count": 4},
        {"step_id": "derive_stories", "question_count": 5}
    ]'::jsonb,
    '["feature_document"]'::jsonb,
    '["product_owner"]'::jsonb,
    '{
        "min_stories": 3,
        "max_stories": 15,
        "required_fields": ["description", "acceptance_criteria", "user_stories"]
    }'::jsonb
);

-- 6. User Story
INSERT INTO document_types (type_name, system_prompt, workflow_steps, parent_types, allowed_personas, config)
VALUES (
    'user_story',
    'You are a product owner creating detailed user story specifications...',
    '[
        {"step_id": "story_statement", "question_count": 2},
        {"step_id": "acceptance_criteria", "question_count": 5},
        {"step_id": "implementation_details", "question_count": 6},
        {"step_id": "testing_checklist", "question_count": 3}
    ]'::jsonb,
    '["epic_document"]'::jsonb,
    '["product_owner"]'::jsonb,
    '{
        "story_point_range": [1, 13],
        "required_fields": ["as_a", "i_want", "so_that", "acceptance_criteria"]
    }'::jsonb
);

-- 7. DDD Design Document
INSERT INTO document_types (type_name, system_prompt, workflow_steps, parent_types, allowed_personas, config)
VALUES (
    'ddd_design',
    'You are a DDD designer creating domain models...',
    '[
        {"step_id": "identify_aggregates", "question_count": 4},
        {"step_id": "define_entities", "question_count": 5},
        {"step_id": "value_objects", "question_count": 4},
        {"step_id": "domain_events", "question_count": 3}
    ]'::jsonb,
    '["feature_document", "epic_document"]'::jsonb,
    '["ddd_designer"]'::jsonb,
    '{
        "required_fields": ["aggregates", "entities", "value_objects", "bounded_context"]
    }'::jsonb
);

-- 8. Testing Strategy
INSERT INTO document_types (type_name, system_prompt, workflow_steps, parent_types, allowed_personas, config)
VALUES (
    'testing_strategy',
    'You are a QA lead defining the overall testing approach...',
    '[
        {"step_id": "test_levels", "question_count": 4},
        {"step_id": "test_types", "question_count": 4},
        {"step_id": "automation_strategy", "question_count": 3},
        {"step_id": "quality_metrics", "question_count": 3}
    ]'::jsonb,
    '["vision_document"]'::jsonb,
    '["qa_lead"]'::jsonb,
    '{
        "required_fields": ["test_levels", "test_types", "automation", "metrics"]
    }'::jsonb
);

-- 9. Test Plan
INSERT INTO document_types (type_name, system_prompt, workflow_steps, parent_types, allowed_personas, config)
VALUES (
    'test_plan',
    'You are a QA lead creating a feature-specific test plan...',
    '[
        {"step_id": "test_scope", "question_count": 3},
        {"step_id": "test_cases", "question_count": 6},
        {"step_id": "test_data", "question_count": 3},
        {"step_id": "entry_exit_criteria", "question_count": 2}
    ]'::jsonb,
    '["feature_document", "epic_document"]'::jsonb,
    '["qa_lead"]'::jsonb,
    '{
        "min_test_cases": 5,
        "required_fields": ["scope", "test_cases", "test_data"]
    }'::jsonb
);
```

## Testing Checklist

### Schema Validation
- [ ] Create table without errors
- [ ] Verify all columns exist with correct types
- [ ] Verify JSONB columns accept valid JSON
- [ ] Check UNIQUE constraint on type_name

### Insert Tests
```sql
-- Test 1: Insert valid document type
INSERT INTO document_types (type_name, system_prompt, workflow_steps)
VALUES ('test_type', 'Test prompt', '[]'::jsonb)
RETURNING id, type_name;
-- Expected: Success

-- Test 2: Duplicate type_name (should fail)
INSERT INTO document_types (type_name, system_prompt, workflow_steps)
VALUES ('test_type', 'Another prompt', '[]'::jsonb);
-- Expected: ERROR - duplicate key value violates unique constraint

-- Test 3: Invalid JSONB (should fail)
INSERT INTO document_types (type_name, system_prompt, workflow_steps)
VALUES ('invalid_type', 'Test prompt', 'not valid json');
-- Expected: ERROR - invalid input syntax for type json

-- Test 4: Missing required field (should fail)
INSERT INTO document_types (type_name, workflow_steps)
VALUES ('missing_prompt', '[]'::jsonb);
-- Expected: ERROR - null value in column "system_prompt"
```

### Query Tests
```sql
-- Test 1: Lookup by type_name
SELECT * FROM document_types WHERE type_name = 'vision_document';
-- Expected: Returns vision document configuration

-- Test 2: List all types
SELECT type_name, jsonb_array_length(allowed_personas) as persona_count
FROM document_types
ORDER BY type_name;
-- Expected: All 9 types listed with persona counts

-- Test 3: Query JSONB field
SELECT type_name, system_prompt
FROM document_types
WHERE allowed_personas ? 'product_owner';
-- Expected: Returns all types where product_owner can create
```

### JSONB Validation
```sql
-- Test 1: Verify workflow_steps structure
SELECT type_name,
       jsonb_array_length(workflow_steps) as step_count,
       workflow_steps->0->>'step_id' as first_step
FROM document_types
WHERE type_name = 'vision_document';
-- Expected: Returns step count and first step ID

-- Test 2: Query parent types
SELECT type_name, parent_types
FROM document_types
WHERE parent_types @> '["vision_document"]'::jsonb;
-- Expected: Returns feature_document, testing_strategy
```

## Definition of Done

- [ ] SQL CREATE TABLE statement written and tested
- [ ] All 9 document types seeded successfully
- [ ] UNIQUE constraint on type_name validated
- [ ] JSONB columns accept valid JSON structures
- [ ] JSONB queries tested and working
- [ ] Indexes created and verified
- [ ] Documentation complete in schema.md
- [ ] Code committed to migration file

## Technical Notes

### Why SERIAL Instead of UUID?
- Document types are system-defined (not user-created)
- Limited number of types (9 total)
- SERIAL is simpler and more efficient for small reference tables
- No need for distributed generation

### Why JSONB for Configuration?
- **Flexibility**: Each document type may need different config
- **Performance**: JSONB is indexed and queryable
- **Schema evolution**: No migrations needed to add config fields
- **Type-specific needs**: Vision needs min_features, User Story needs story_point_range

### JSONB Query Operators
- `->` - Get JSON object field (returns JSON)
- `->>` - Get JSON object field (returns text)
- `?` - Does JSON contain key?
- `@>` - Does JSON contain JSON value?
- `jsonb_array_length()` - Get array length

### System Prompt Loading
System prompts should be loaded from `config/document_prompts.yaml` to keep them version-controlled and editable without database changes.

## Dependencies

**Blocked By:**
- US-F1-E1-S2: pgvector Extension Installation (completed)

**Blocks:**
- US-F1-E2-S3: Documents Table (references document_types.type_name)

## Estimation

**Story Points:** 2
**Estimated Hours:** 2-3 hours
**Complexity:** Medium (JSONB structure and seeding required)

## Sub-Tasks

- [ ] Write CREATE TABLE SQL statement
- [ ] Define JSONB structure for workflow_steps
- [ ] Define JSONB structure for parent_types
- [ ] Define JSONB structure for allowed_personas
- [ ] Write seed data for all 9 document types
- [ ] Extract system prompts from document_prompts.yaml
- [ ] Test UNIQUE constraint on type_name
- [ ] Test JSONB queries
- [ ] Verify all types seeded correctly
- [ ] Document JSONB structure in schema.md
- [ ] Add to Alembic migration
- [ ] Commit and push changes

---

**Status:** Ready for Implementation
**Assigned To:** TBD
**Sprint:** Sprint 1
**Estimated Effort:** 2-3 hours
