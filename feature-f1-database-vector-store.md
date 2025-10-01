# Feature F1: Database & Vector Store Setup

## Document Metadata
```yaml
document_type: feature
feature_id: F1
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

**Name:** Database & Vector Store Setup
**Priority:** P0 (Blocker)
**Sequence:** 1
**Phase:** Phase 1: Core Infrastructure

## Parent Context

**Vision:** AI-Powered Hierarchical Document Management System
**Vision Reference:** vision.md
**Related Features:** Foundation for all other features

## Description

Establish the foundational data infrastructure for the system using PostgreSQL with pgvector extension. This includes designing and implementing the database schema for storing documents (markdown + YAML), document relationships (parent-child hierarchy), vector embeddings for RAG, conversation sessions, and document versioning. The setup must support local development via Docker Compose and be production-ready with migration support.

## Business Value

- **Foundation:** Enables all other features to store and retrieve data
- **Scalability:** PostgreSQL handles enterprise-scale document volumes
- **Intelligence:** pgvector enables semantic search and RAG capabilities
- **Developer Experience:** Docker Compose simplifies local development setup
- **Data Integrity:** Proper schema design with constraints and indexes

## Dependencies

**Upstream:** None (foundational feature)
**Downstream:**
- F2: Document Type Configuration System
- F3: LangChain Integration
- F17: RAG-Powered Context Retrieval
- F19: Document Versioning

## Acceptance Criteria

### AC1: Docker Compose Setup
- [ ] Docker Compose file with PostgreSQL 15+ service
- [ ] pgvector extension installed and enabled
- [ ] Environment variables for database credentials
- [ ] Volume mounts for data persistence
- [ ] Health checks configured
- [ ] README with setup instructions

### AC2: Database Schema Design
- [ ] **documents** table: id, user_id, document_type, parent_id, title, content_markdown (TEXT), domain_model (JSONB), metadata (JSONB), version, created_at, updated_at, created_by, updated_by
- [ ] **document_relationships** table: id, parent_id, child_id, relationship_type, created_at
- [ ] **document_embeddings** table: id, document_id, chunk_text, chunk_index, embedding (vector(1536)), metadata (JSONB), created_at
- [ ] **conversations** table: id, user_id, document_id, history (JSONB), state (JSONB), created_at, updated_at
- [ ] **document_types** table: id, type_name, system_prompt (TEXT), workflow_steps (JSONB), parent_types (JSONB), config (JSONB)
- [ ] **users** table: id, username, email, role, created_at
- [ ] Indexes on foreign keys and frequently queried fields
- [ ] Constraints: NOT NULL, foreign keys, unique constraints

### AC3: Database Migrations
- [ ] Alembic configured for migrations
- [ ] Initial migration script creating all tables
- [ ] Migration script for pgvector extension
- [ ] Downgrade migrations for rollback
- [ ] Migration execution in Docker entrypoint

### AC4: Versioning Support
- [ ] version column in documents table
- [ ] **document_versions** table: id, document_id, version, content_markdown, domain_model, changed_by, changed_at
- [ ] Trigger or application logic to create version on update
- [ ] Indexes on document_id and version

### AC5: SQLAlchemy ORM Models
- [ ] Document model with relationships
- [ ] DocumentRelationship model
- [ ] DocumentEmbedding model with vector field
- [ ] Conversation model
- [ ] DocumentType model
- [ ] User model
- [ ] Proper type hints and validations

### AC6: Connection Pooling & Configuration
- [ ] SQLAlchemy engine configuration
- [ ] Connection pooling (pool_size, max_overflow)
- [ ] Environment-based configuration (dev, test, prod)
- [ ] Database session management (context manager)

## User Stories (To Be Decomposed into Epics)

1. As a developer, I need Docker Compose setup so I can run PostgreSQL locally
2. As a developer, I need database schema designed so documents can be stored hierarchically
3. As a developer, I need pgvector extension so embeddings can be stored and queried
4. As a developer, I need migration scripts so schema changes are version-controlled
5. As a developer, I need SQLAlchemy models so I can interact with database from Python
6. As a system, I need versioning support so document history is preserved

## Technical Design

### Database Schema ERD

```
┌─────────────────────────┐
│        users            │
├─────────────────────────┤
│ id (PK)                 │
│ username                │
│ email                   │
│ role                    │
└─────────────────────────┘
            │ 1
            │
            │ *
┌─────────────────────────┐         ┌──────────────────────────┐
│      documents          │ 1     * │  document_embeddings     │
├─────────────────────────┤─────────├──────────────────────────┤
│ id (PK)                 │         │ id (PK)                  │
│ user_id (FK)            │         │ document_id (FK)         │
│ document_type           │         │ chunk_text               │
│ parent_id (FK self)     │         │ chunk_index              │
│ title                   │         │ embedding vector(1536)   │
│ content_markdown        │         │ metadata (JSONB)         │
│ domain_model (JSONB)    │         └──────────────────────────┘
│ metadata (JSONB)        │
│ version                 │
│ created_at              │
│ updated_at              │
└─────────────────────────┘
     │ 1          │ *
     │            └──────────────┐
     │ *                         │
┌─────────────────────────┐     │ 1
│ document_relationships  │     │
├─────────────────────────┤     │
│ id (PK)                 │     │
│ parent_id (FK)          │     │
│ child_id (FK)           │     │
│ relationship_type       │     │
└─────────────────────────┘     │
                                │
                         ┌──────────────────────┐
                         │   conversations      │
                         ├──────────────────────┤
                         │ id (PK)              │
                         │ user_id (FK)         │
                         │ document_id (FK)     │
                         │ history (JSONB)      │
                         │ state (JSONB)        │
                         │ created_at           │
                         └──────────────────────┘

┌─────────────────────────┐
│   document_types        │
├─────────────────────────┤
│ id (PK)                 │
│ type_name (unique)      │
│ system_prompt (TEXT)    │
│ workflow_steps (JSONB)  │
│ parent_types (JSONB)    │
│ config (JSONB)          │
└─────────────────────────┘

┌─────────────────────────┐
│   document_versions     │
├─────────────────────────┤
│ id (PK)                 │
│ document_id (FK)        │
│ version                 │
│ content_markdown        │
│ domain_model (JSONB)    │
│ changed_by (FK)         │
│ changed_at              │
└─────────────────────────┘
```

### Technology Stack

- **PostgreSQL:** 15.x or higher
- **pgvector:** Latest version for vector embeddings
- **SQLAlchemy:** 2.x ORM
- **Alembic:** Database migrations
- **Docker Compose:** Local development orchestration
- **Pydantic:** Data validation for JSONB fields

### File Structure

```
langchain-demo/
├── docker-compose.yml
├── .env.example
├── alembic/
│   ├── versions/
│   │   └── 001_initial_schema.py
│   ├── env.py
│   └── alembic.ini
├── src/
│   ├── database/
│   │   ├── __init__.py
│   │   ├── connection.py       # DB engine, session management
│   │   ├── models.py            # SQLAlchemy ORM models
│   │   └── base.py              # Base model class
│   └── config.py                # Environment config
└── scripts/
    └── init_db.sh               # Database initialization script
```

## Non-Functional Requirements

### Performance
- Database queries < 100ms for single document retrieval
- Vector similarity search < 500ms for top-10 results
- Connection pool supports 20 concurrent connections

### Security
- Database credentials via environment variables (not hardcoded)
- SSL connections in production
- Least-privilege database user roles

### Scalability
- Schema supports 100K+ documents
- Embeddings table partitioned by document_id if needed
- Indexes optimized for common query patterns

### Maintainability
- All schema changes via migrations (no manual SQL)
- Clear migration naming convention
- Comprehensive migration documentation

## Testing Strategy

### Unit Tests
- SQLAlchemy model validation
- Connection pooling behavior
- Configuration loading

### Integration Tests
- Full CRUD operations on each table
- Relationship traversal (parent-child)
- Vector similarity queries
- Transaction rollback scenarios

### Performance Tests
- Bulk insert 10K documents
- Vector search with 100K embeddings
- Concurrent connection stress test

## Risks & Mitigations

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| pgvector extension compatibility issues | High | Low | Test on PostgreSQL 15+, use official Docker image |
| Migration failures in production | High | Medium | Comprehensive testing, backup before migration, rollback scripts |
| Vector storage grows too large | Medium | High | Implement chunking strategy, archive old embeddings, partitioning |
| Connection pool exhaustion | Medium | Medium | Monitor connections, configure pool limits, add circuit breaker |

## Open Questions

1. Should we use PostgreSQL partitioning for documents table from the start?
2. What is the expected document volume in Year 1? (affects indexing strategy)
3. Do we need audit logging at database level (triggers) or application level?
4. Should embeddings be stored in separate table or as array in documents table?

## Success Metrics

- [ ] Docker Compose starts PostgreSQL in < 30 seconds
- [ ] All tables created successfully via migrations
- [ ] pgvector queries return results in < 500ms
- [ ] Zero data loss during version upgrades
- [ ] 100% test coverage for database models

## Next Steps

1. Decompose into epics
2. Decompose epics into user stories
3. Estimate effort for each story
4. Begin implementation with Epic 1 (Docker Setup)

---

**Status:** Ready for Epic Decomposition
**Pending Epics:** ~4-6 epics estimated
