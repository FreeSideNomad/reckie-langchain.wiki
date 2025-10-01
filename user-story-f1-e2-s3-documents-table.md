# User Story F1-E2-S3: Documents Table Schema Design

## Document Metadata
```yaml
document_type: user_story
story_id: F1-E2-S3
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
story_points: 3
```

## User Story

**As a** developer
**I want** the documents table schema designed to store all document types with metadata
**So that** the system can persist vision, features, epics, user stories, and all other documents

## Parent Context

**Epic:** F1-E2 - Database Schema Design
**Feature:** F1 - Database & Vector Store Setup
**Vision:** AI-Powered Hierarchical Document Management System

## Acceptance Criteria

### AC1: Table Schema Defined
- [ ] Table named `documents` created
- [ ] Uses UUID as primary key with default generation
- [ ] Foreign keys to users and document_types tables
- [ ] JSONB columns for flexible data storage
- [ ] Status tracking for document lifecycle

### AC2: Required Columns
- [ ] `id` - UUID PRIMARY KEY DEFAULT uuid_generate_v4()
- [ ] `user_id` - UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE
- [ ] `document_type` - VARCHAR(100) NOT NULL REFERENCES document_types(type_name)
- [ ] `title` - VARCHAR(500) NOT NULL
- [ ] `content_markdown` - TEXT (rendered markdown content)
- [ ] `domain_model` - JSONB DEFAULT '{}' (YAML domain model as JSON)
- [ ] `metadata` - JSONB DEFAULT '{}' (tags, status info, etc.)
- [ ] `version` - INTEGER DEFAULT 1
- [ ] `status` - VARCHAR(50) DEFAULT 'draft'
- [ ] `created_at` - TIMESTAMP WITH TIME ZONE DEFAULT NOW()
- [ ] `updated_at` - TIMESTAMP WITH TIME ZONE DEFAULT NOW()
- [ ] `created_by` - UUID REFERENCES users(id)
- [ ] `updated_by` - UUID REFERENCES users(id)

### AC3: Indexes Created
- [ ] Primary key index on `id` (automatic)
- [ ] Index on `user_id` for user's documents
- [ ] Index on `document_type` for type filtering
- [ ] Index on `status` for workflow queries
- [ ] Descending index on `created_at` for recent docs
- [ ] Descending index on `updated_at` for activity
- [ ] GIN index on `metadata` for JSONB queries

### AC4: Foreign Key Constraints
- [ ] `user_id` references `users(id)` ON DELETE CASCADE
- [ ] `document_type` references `document_types(type_name)`
- [ ] `created_by` references `users(id)`
- [ ] `updated_by` references `users(id)`

### AC5: Status Enum Values
- [ ] 'draft' - Initial state, being created
- [ ] 'in_progress' - Actively being worked on
- [ ] 'complete' - Finished and approved
- [ ] 'stale' - Needs review due to parent changes

### AC6: Performance Optimization
- [ ] Most recent documents query optimized
- [ ] User's documents query optimized
- [ ] Document type filtering optimized
- [ ] JSONB metadata queries supported

## Implementation Details

### SQL Schema

```sql
-- ==========================================
-- Documents Table
-- ==========================================
-- Purpose: Store all documents (vision, features, epics, user stories, etc.)
-- Central table: Referenced by relationships, embeddings, conversations, versions
-- ==========================================

CREATE TABLE documents (
    -- Primary identifier using UUID v4
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),

    -- Document owner (who created/owns this document)
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,

    -- Document type (vision_document, feature_document, user_story, etc.)
    -- References type configuration from document_types table
    document_type VARCHAR(100) NOT NULL REFERENCES document_types(type_name),

    -- Document title (user-friendly display name)
    title VARCHAR(500) NOT NULL,

    -- Rendered markdown content (final output)
    -- Generated from AI conversations
    content_markdown TEXT,

    -- YAML domain model stored as JSON
    -- Contains structured data: objectives, features, acceptance_criteria, etc.
    domain_model JSONB DEFAULT '{}',

    -- Additional metadata as JSONB
    -- Format: {tags: [], priority: "P0", story_points: 3, sprint: "Sprint 1", etc.}
    metadata JSONB DEFAULT '{}',

    -- Document version number (incremented on major changes)
    version INTEGER DEFAULT 1,

    -- Document lifecycle status
    -- Values: 'draft', 'in_progress', 'complete', 'stale'
    status VARCHAR(50) DEFAULT 'draft',

    -- Audit timestamps
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

    -- Audit user references
    created_by UUID REFERENCES users(id),
    updated_by UUID REFERENCES users(id)
);

-- ==========================================
-- Indexes
-- ==========================================

-- Fast lookup by document owner
CREATE INDEX idx_documents_user_id ON documents(user_id);

-- Fast filtering by document type
CREATE INDEX idx_documents_document_type ON documents(document_type);

-- Fast filtering by status (draft, in_progress, complete, stale)
CREATE INDEX idx_documents_status ON documents(status);

-- Recent documents query (descending order)
CREATE INDEX idx_documents_created_at ON documents(created_at DESC);

-- Recently updated documents (descending order)
CREATE INDEX idx_documents_updated_at ON documents(updated_at DESC);

-- JSONB metadata queries (tags, priority, etc.)
CREATE INDEX idx_documents_metadata_gin ON documents USING GIN(metadata);

-- ==========================================
-- Comments
-- ==========================================

COMMENT ON TABLE documents IS 'All document types: vision, features, epics, user stories, DDD designs, test plans';
COMMENT ON COLUMN documents.id IS 'UUID primary key generated on insert';
COMMENT ON COLUMN documents.user_id IS 'Document owner (foreign key to users)';
COMMENT ON COLUMN documents.document_type IS 'Type: vision_document, feature_document, user_story, etc.';
COMMENT ON COLUMN documents.title IS 'User-friendly document title';
COMMENT ON COLUMN documents.content_markdown IS 'Rendered markdown content (AI-generated)';
COMMENT ON COLUMN documents.domain_model IS 'YAML domain model as JSONB (structured data)';
COMMENT ON COLUMN documents.metadata IS 'JSONB metadata: tags, priority, story_points, sprint, etc.';
COMMENT ON COLUMN documents.version IS 'Version number (incremented on changes)';
COMMENT ON COLUMN documents.status IS 'Lifecycle: draft, in_progress, complete, stale';
COMMENT ON COLUMN documents.created_at IS 'Creation timestamp (UTC)';
COMMENT ON COLUMN documents.updated_at IS 'Last update timestamp (UTC, auto-updated by trigger)';
COMMENT ON COLUMN documents.created_by IS 'User who created document';
COMMENT ON COLUMN documents.updated_by IS 'User who last updated document';
```

### Example Document Structures

#### Vision Document
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "user_id": "user-uuid-here",
  "document_type": "vision_document",
  "title": "AI-Powered Document Management System Vision",
  "content_markdown": "# Vision\n\nCreate an AI-powered...",
  "domain_model": {
    "vision_statement": "Enable teams to create documentation faster",
    "objectives": ["Reduce documentation time by 60%", "Ensure 100% traceability"],
    "success_metrics": {
      "documentation_speed": "60% reduction",
      "user_satisfaction": "4.5/5 rating"
    },
    "features": ["F1", "F2", "F3"]
  },
  "metadata": {
    "tags": ["core", "mvp"],
    "priority": "P0",
    "phase": 1,
    "estimated_weeks": 20
  },
  "version": 1,
  "status": "complete",
  "created_at": "2025-01-15T10:00:00Z"
}
```

#### User Story
```json
{
  "id": "story-uuid-here",
  "user_id": "user-uuid-here",
  "document_type": "user_story",
  "title": "[US-F1-E1-S1] Docker Compose File Creation",
  "content_markdown": "# User Story\n\n**As a** developer...",
  "domain_model": {
    "story_id": "F1-E1-S1",
    "as_a": "developer",
    "i_want": "docker-compose.yml file",
    "so_that": "I can start database with one command",
    "acceptance_criteria": [
      "AC1: Docker Compose file exists",
      "AC2: PostgreSQL service configured"
    ],
    "parent_epic": "F1-E1",
    "parent_feature": "F1"
  },
  "metadata": {
    "tags": ["infrastructure", "database"],
    "priority": "P0",
    "story_points": 2,
    "sprint": "Sprint 1",
    "assignee": "john_doe"
  },
  "version": 1,
  "status": "complete"
}
```

## Testing Checklist

### Schema Validation
- [ ] Create table without errors
- [ ] Verify all columns exist with correct types
- [ ] Verify foreign keys created
- [ ] Verify indexes created
- [ ] Check constraints enforced

### Insert Tests
```sql
-- Test 1: Insert vision document (successful)
INSERT INTO documents (user_id, document_type, title, content_markdown, domain_model, metadata)
VALUES (
    '550e8400-e29b-41d4-a716-446655440000',  -- existing user UUID
    'vision_document',
    'Test Vision',
    '# Vision Document\n\nTest content',
    '{"vision_statement": "Test vision", "objectives": ["Obj 1"]}'::jsonb,
    '{"tags": ["test"], "priority": "P1"}'::jsonb
)
RETURNING id, title, status, created_at;
-- Expected: Success, status='draft', created_at populated

-- Test 2: Insert without required fields (should fail)
INSERT INTO documents (user_id, title)
VALUES ('550e8400-e29b-41d4-a716-446655440000', 'Incomplete Doc');
-- Expected: ERROR - null value in column "document_type"

-- Test 3: Invalid document_type (should fail)
INSERT INTO documents (user_id, document_type, title)
VALUES ('550e8400-e29b-41d4-a716-446655440000', 'invalid_type', 'Test');
-- Expected: ERROR - foreign key violation (document_type not in document_types)

-- Test 4: Invalid user_id (should fail)
INSERT INTO documents (user_id, document_type, title)
VALUES ('00000000-0000-0000-0000-000000000000', 'vision_document', 'Test');
-- Expected: ERROR - foreign key violation (user does not exist)

-- Test 5: Cascade delete test
-- Create user, create document, delete user -> document should be deleted
DELETE FROM users WHERE id = '550e8400-e29b-41d4-a716-446655440000';
-- Expected: All documents owned by this user are also deleted
```

### Query Tests
```sql
-- Test 1: Get user's documents
SELECT id, title, document_type, status, created_at
FROM documents
WHERE user_id = '550e8400-e29b-41d4-a716-446655440000'
ORDER BY created_at DESC;
-- Expected: Should use idx_documents_user_id (verify with EXPLAIN)

-- Test 2: Filter by document type
SELECT id, title, status
FROM documents
WHERE document_type = 'user_story'
ORDER BY created_at DESC;
-- Expected: Should use idx_documents_document_type

-- Test 3: Get draft documents
SELECT id, title, document_type, created_at
FROM documents
WHERE status = 'draft'
ORDER BY updated_at DESC;
-- Expected: Should use idx_documents_status

-- Test 4: Recent documents (last 10)
SELECT id, title, document_type, created_at
FROM documents
ORDER BY created_at DESC
LIMIT 10;
-- Expected: Should use idx_documents_created_at

-- Test 5: JSONB metadata query (find high priority docs)
SELECT id, title, metadata->>'priority' as priority
FROM documents
WHERE metadata @> '{"priority": "P0"}'::jsonb;
-- Expected: Should use idx_documents_metadata_gin (verify with EXPLAIN)

-- Test 6: JSONB array query (find docs with specific tag)
SELECT id, title, metadata->'tags' as tags
FROM documents
WHERE metadata->'tags' ? 'infrastructure';
-- Expected: Returns documents tagged with 'infrastructure'

-- Test 7: Complex query (user's in-progress user stories in current sprint)
SELECT d.id, d.title, d.metadata->>'story_points' as points
FROM documents d
WHERE d.user_id = '550e8400-e29b-41d4-a716-446655440000'
  AND d.document_type = 'user_story'
  AND d.status = 'in_progress'
  AND d.metadata @> '{"sprint": "Sprint 1"}'::jsonb
ORDER BY d.updated_at DESC;
-- Expected: Returns matching user stories
```

### Performance Tests
```sql
-- Test 1: Explain plan for recent documents
EXPLAIN ANALYZE
SELECT id, title FROM documents
ORDER BY created_at DESC LIMIT 10;
-- Expected: Index Scan on idx_documents_created_at

-- Test 2: Explain plan for user's documents
EXPLAIN ANALYZE
SELECT id, title FROM documents
WHERE user_id = '550e8400-e29b-41d4-a716-446655440000';
-- Expected: Index Scan on idx_documents_user_id

-- Test 3: Explain plan for JSONB query
EXPLAIN ANALYZE
SELECT id FROM documents
WHERE metadata @> '{"priority": "P0"}'::jsonb;
-- Expected: Bitmap Index Scan on idx_documents_metadata_gin
```

## Definition of Done

- [ ] SQL CREATE TABLE statement written
- [ ] All columns defined with correct types
- [ ] All foreign keys created and validated
- [ ] All indexes created (7 indexes total)
- [ ] ON DELETE CASCADE tested
- [ ] Test data inserted successfully
- [ ] All query patterns tested
- [ ] EXPLAIN ANALYZE confirms index usage
- [ ] JSONB queries working correctly
- [ ] Documentation complete in schema.md
- [ ] Code committed to migration file

## Technical Notes

### Why TEXT for content_markdown?
- Markdown content can be lengthy (10K+ characters for complex docs)
- TEXT has no length limit (vs VARCHAR which is limited)
- PostgreSQL handles TEXT efficiently

### Why JSONB for domain_model?
- **Flexibility**: Each document type has different structure
  - Vision has vision_statement, objectives, features
  - User Story has as_a, i_want, so_that, acceptance_criteria
- **Queryability**: JSONB is indexed and searchable
- **No migrations**: Structure can evolve without schema changes
- **Validation**: Application-layer validation with Pydantic

### JSONB vs JSON
- **JSONB** (binary JSON) is always preferred over JSON
- Faster queries (indexed)
- Supports all JSONB operators
- Slightly slower inserts (negligible)

### Metadata Examples
Common metadata fields:
- `tags`: Array of strings (["database", "backend"])
- `priority`: P0, P1, P2, P3
- `story_points`: 1, 2, 3, 5, 8, 13
- `sprint`: "Sprint 1", "Sprint 2"
- `assignee`: username string
- `estimated_hours`: number
- `phase`: number (1-6)

### ON DELETE CASCADE Rationale
When a user is deleted, their documents should also be deleted. This is appropriate because:
- Documents are user-owned content
- No orphaned documents in the system
- Simpler cleanup logic

Alternative: ON DELETE SET NULL (keep documents but unassign owner) - not chosen because ownership is essential.

### Status Lifecycle
```
draft → in_progress → complete
                       ↓
                     stale (when parent changes)
```

## Dependencies

**Blocked By:**
- US-F1-E2-S1: Users Table (user_id foreign key)
- US-F1-E2-S2: Document Types Table (document_type foreign key)

**Blocks:**
- US-F1-E2-S4: Document Relationships Table (references documents.id)
- US-F1-E2-S5: Document Embeddings Table (references documents.id)
- US-F1-E2-S6: Conversations Table (references documents.id)
- US-F1-E2-S7: Document Versions Table (references documents.id)

## Estimation

**Story Points:** 3
**Estimated Hours:** 3-4 hours
**Complexity:** Medium-High (multiple foreign keys, JSONB, indexes)

## Sub-Tasks

- [ ] Write CREATE TABLE SQL statement
- [ ] Add all column definitions
- [ ] Add foreign key constraints
- [ ] Create all 7 indexes
- [ ] Test ON DELETE CASCADE
- [ ] Test JSONB queries
- [ ] Test all query patterns
- [ ] Verify index usage with EXPLAIN
- [ ] Document JSONB structures
- [ ] Add example queries to schema.md
- [ ] Add to Alembic migration
- [ ] Commit and push changes

## Related Documentation

- PostgreSQL JSONB: https://www.postgresql.org/docs/current/datatype-json.html
- JSONB operators: https://www.postgresql.org/docs/current/functions-json.html
- GIN indexes: https://www.postgresql.org/docs/current/gin-intro.html

---

**Status:** Ready for Implementation
**Assigned To:** TBD
**Sprint:** Sprint 1
**Estimated Effort:** 3-4 hours
