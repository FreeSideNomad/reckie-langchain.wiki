# Epic F1-E2: Database Schema Design

## Document Metadata
```yaml
document_type: epic
epic_id: F1-E2
version: 1.0
created_date: 2025-09-30
parent_documents:
  - feature-f1-database-vector-store.md
  - vision.md
status: ready_for_decomposition
owner: product_owner
sprint: Sprint 1
story_points: 8
```

## Epic Overview

**Name:** Database Schema Design
**Feature:** F1 - Database & Vector Store Setup
**Priority:** P0
**Sprint:** Sprint 1
**Estimated Story Points:** 8

## Parent Context

**Feature:** Database & Vector Store Setup
**Feature Reference:** feature-f1-database-vector-store.md

## Description

Design comprehensive PostgreSQL schema for all tables: documents, document_relationships, document_embeddings, conversations, document_types, users, and document_versions. Define columns, data types, constraints, foreign keys, indexes, and relationships. Create ERD diagrams and schema documentation. Ensure schema supports hierarchical document storage, vector embeddings, conversation history, and versioning.

## Business Value

- **Data Integrity:** Proper constraints prevent invalid data
- **Performance:** Indexes optimize query speed
- **Scalability:** Schema designed for 100K+ documents
- **Flexibility:** JSONB fields allow schema evolution
- **Traceability:** Foreign keys maintain referential integrity

## Acceptance Criteria

### AC1: Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,  -- for future auth
    role VARCHAR(50) NOT NULL DEFAULT 'user',  -- user, admin
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email ON users(email);
```

### AC2: Document Types Table
```sql
CREATE TABLE document_types (
    id SERIAL PRIMARY KEY,
    type_name VARCHAR(100) UNIQUE NOT NULL,  -- research_report, vision_document, etc.
    system_prompt TEXT NOT NULL,
    workflow_steps JSONB NOT NULL DEFAULT '[]',
    parent_types JSONB DEFAULT '[]',  -- array of allowed parent type names
    allowed_personas JSONB DEFAULT '["business_analyst"]',
    config JSONB DEFAULT '{}',  -- additional configuration
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_document_types_type_name ON document_types(type_name);
```

### AC3: Documents Table
```sql
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    document_type VARCHAR(100) NOT NULL REFERENCES document_types(type_name),
    title VARCHAR(500) NOT NULL,
    content_markdown TEXT,  -- rendered markdown content
    domain_model JSONB DEFAULT '{}',  -- YAML domain model as JSON
    metadata JSONB DEFAULT '{}',  -- tags, status, etc.
    version INTEGER DEFAULT 1,
    status VARCHAR(50) DEFAULT 'draft',  -- draft, in_progress, complete, stale
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    created_by UUID REFERENCES users(id),
    updated_by UUID REFERENCES users(id)
);

CREATE INDEX idx_documents_user_id ON documents(user_id);
CREATE INDEX idx_documents_document_type ON documents(document_type);
CREATE INDEX idx_documents_status ON documents(status);
CREATE INDEX idx_documents_created_at ON documents(created_at DESC);
CREATE INDEX idx_documents_updated_at ON documents(updated_at DESC);
CREATE INDEX idx_documents_metadata_gin ON documents USING GIN(metadata);
```

### AC4: Document Relationships Table
```sql
CREATE TABLE document_relationships (
    id SERIAL PRIMARY KEY,
    parent_id UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    child_id UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    relationship_type VARCHAR(100) DEFAULT 'parent_child',  -- parent_child, reference, dependency
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    CONSTRAINT unique_parent_child UNIQUE(parent_id, child_id),
    CONSTRAINT no_self_reference CHECK (parent_id != child_id)
);

CREATE INDEX idx_doc_rel_parent ON document_relationships(parent_id);
CREATE INDEX idx_doc_rel_child ON document_relationships(child_id);
```

### AC5: Document Embeddings Table
```sql
CREATE TABLE document_embeddings (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    document_id UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    chunk_text TEXT NOT NULL,
    chunk_index INTEGER NOT NULL,  -- order within document
    embedding vector(1536),  -- OpenAI text-embedding-3-small dimension
    metadata JSONB DEFAULT '{}',  -- chunk position, section, etc.
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    CONSTRAINT unique_doc_chunk UNIQUE(document_id, chunk_index)
);

CREATE INDEX idx_embeddings_document_id ON document_embeddings(document_id);
-- Vector similarity search index (HNSW for fast approximate nearest neighbor)
CREATE INDEX idx_embeddings_vector ON document_embeddings USING ivfflat(embedding vector_cosine_ops);
```

### AC6: Conversations Table
```sql
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    document_id UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    history JSONB DEFAULT '[]',  -- array of {role, content, timestamp}
    state JSONB DEFAULT '{}',  -- workflow state, current_step, iteration_count, etc.
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    CONSTRAINT unique_user_document UNIQUE(user_id, document_id)
);

CREATE INDEX idx_conversations_user_id ON conversations(user_id);
CREATE INDEX idx_conversations_document_id ON conversations(document_id);
```

### AC7: Document Versions Table
```sql
CREATE TABLE document_versions (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    document_id UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    version INTEGER NOT NULL,
    content_markdown TEXT,
    domain_model JSONB,
    changed_by UUID REFERENCES users(id),
    change_description TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    CONSTRAINT unique_doc_version UNIQUE(document_id, version)
);

CREATE INDEX idx_doc_versions_document_id ON document_versions(document_id);
CREATE INDEX idx_doc_versions_version ON document_versions(document_id, version DESC);
```

### AC8: Audit Triggers (Optional Enhancement)
```sql
-- Trigger to auto-update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_documents_updated_at BEFORE UPDATE ON documents
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_conversations_updated_at BEFORE UPDATE ON conversations
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

### AC9: ERD Documentation
- [ ] Entity-Relationship Diagram created (Mermaid or dbdiagram.io)
- [ ] Diagram shows all tables and relationships
- [ ] Foreign keys clearly marked
- [ ] Cardinality indicated (1:1, 1:N, N:M)
- [ ] Saved as `docs/schema/database-erd.md`

### AC10: Schema Documentation
- [ ] `docs/schema/schema.md` with:
  - Table purposes
  - Column descriptions
  - Index rationale
  - Constraint explanations
  - Query patterns and optimizations
  - Example queries

## User Stories

1. **US-F1-E2-S1:** As a developer, I need users table designed so user authentication can be implemented
2. **US-F1-E2-S2:** As a developer, I need document_types table so configurations can be stored
3. **US-F1-E2-S3:** As a developer, I need documents table so all document content is stored
4. **US-F1-E2-S4:** As a developer, I need document_relationships table so hierarchy is maintained
5. **US-F1-E2-S5:** As a developer, I need document_embeddings table so RAG can be implemented
6. **US-F1-E2-S6:** As a developer, I need conversations table so chat history persists
7. **US-F1-E2-S7:** As a developer, I need document_versions table so change history is tracked
8. **US-F1-E2-S8:** As a developer, I need indexes defined so queries are fast
9. **US-F1-E2-S9:** As a developer, I need ERD documentation so schema is visualized
10. **US-F1-E2-S10:** As a developer, I need schema documentation so tables are well-understood

## Technical Design

### ERD (Mermaid Syntax)

```mermaid
erDiagram
    users ||--o{ documents : creates
    users ||--o{ conversations : has
    users ||--o{ document_versions : modifies

    document_types ||--o{ documents : defines

    documents ||--o{ document_relationships : "is parent"
    documents ||--o{ document_relationships : "is child"
    documents ||--o{ document_embeddings : contains
    documents ||--o{ conversations : about
    documents ||--o{ document_versions : versions

    users {
        uuid id PK
        varchar username UK
        varchar email UK
        varchar password_hash
        varchar role
        timestamp created_at
    }

    document_types {
        serial id PK
        varchar type_name UK
        text system_prompt
        jsonb workflow_steps
        jsonb parent_types
        jsonb allowed_personas
    }

    documents {
        uuid id PK
        uuid user_id FK
        varchar document_type FK
        varchar title
        text content_markdown
        jsonb domain_model
        jsonb metadata
        integer version
        varchar status
    }

    document_relationships {
        serial id PK
        uuid parent_id FK
        uuid child_id FK
        varchar relationship_type
    }

    document_embeddings {
        uuid id PK
        uuid document_id FK
        text chunk_text
        integer chunk_index
        vector(1536) embedding
    }

    conversations {
        uuid id PK
        uuid user_id FK
        uuid document_id FK
        jsonb history
        jsonb state
    }

    document_versions {
        uuid id PK
        uuid document_id FK
        integer version
        text content_markdown
        uuid changed_by FK
    }
```

### Query Patterns

```sql
-- Get document with all parent documents
WITH RECURSIVE doc_hierarchy AS (
    SELECT id, title, document_type, 0 AS level
    FROM documents WHERE id = :document_id
    UNION ALL
    SELECT d.id, d.title, d.document_type, dh.level + 1
    FROM documents d
    JOIN document_relationships dr ON d.id = dr.parent_id
    JOIN doc_hierarchy dh ON dr.child_id = dh.id
)
SELECT * FROM doc_hierarchy ORDER BY level DESC;

-- Vector similarity search
SELECT d.id, d.title, de.chunk_text,
       1 - (de.embedding <=> :query_embedding) AS similarity
FROM document_embeddings de
JOIN documents d ON de.document_id = d.id
WHERE 1 - (de.embedding <=> :query_embedding) > 0.7
ORDER BY de.embedding <=> :query_embedding
LIMIT 10;

-- Get all child documents
SELECT d.* FROM documents d
JOIN document_relationships dr ON d.id = dr.child_id
WHERE dr.parent_id = :parent_id;
```

## Dependencies

**Upstream:**
- Epic F1-E1: Docker & PostgreSQL Setup

**Downstream:**
- Epic F1-E3: Database Migrations with Alembic
- Epic F1-E4: SQLAlchemy ORM Models

## Testing Strategy

### Schema Validation
- [ ] All tables created without errors
- [ ] Foreign key constraints enforced
- [ ] Unique constraints work
- [ ] Check constraints prevent invalid data
- [ ] Indexes created successfully

### Data Integrity Tests
- [ ] Insert parent document, verify child references work
- [ ] Delete parent, verify cascading delete
- [ ] Try to insert duplicate username, verify unique constraint
- [ ] Try to create self-referencing relationship, verify check constraint

## Definition of Done

- [ ] All 7 tables defined with complete schema
- [ ] All indexes created
- [ ] ERD documented
- [ ] Schema documentation complete
- [ ] Schema validated with test data
- [ ] No foreign key violations

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Schema changes needed after implementation starts | High | Thorough review, prototype queries, Alembic for changes |
| Vector index performance issues at scale | Medium | Monitor query performance, adjust index parameters |
| JSONB schema flexibility causes data inconsistency | Medium | Application-layer validation with Pydantic |

## Notes

- Use UUIDs for primary keys to enable distributed systems in future
- JSONB allows schema evolution without migrations
- pgvector ivfflat index requires tuning `lists` parameter based on data size
- Consider partitioning document_embeddings by document_id if > 1M rows

---

**Status:** Ready for User Story Decomposition
**Estimated Stories:** 10
**Estimated Effort:** 12-16 hours
