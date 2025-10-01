# Epic F1-E4: SQLAlchemy ORM Models

## Document Metadata
```yaml
document_type: epic
epic_id: F1-E4
parent_feature: F1
version: 1.0
created_date: 2025-10-01
status: ready_for_user_stories
owner: product_owner
story_points: 8
priority: P0
sprint: Sprint 3
```

## Epic Overview

**Name:** SQLAlchemy ORM Models
**Feature:** F1 - Database & Vector Store Setup
**Story Points:** 8
**Priority:** P0 (Blocker)
**Dependencies:** F1-E2 (Database Schema Design)

## Parent Context

**Feature:** Database & Vector Store Setup
**Vision:** AI-Powered Hierarchical Document Management System

This epic implements Python SQLAlchemy 2.x ORM models for all database tables created in Epic F1-E2. The models provide a type-safe, Pythonic interface for database operations, including proper relationships, validators, and hybrid properties.

## Business Value

- **Developer Experience:** Type-safe database operations with IDE autocomplete
- **Data Validation:** Pydantic validators ensure data integrity before database insertion
- **Relationships:** Easy traversal of parent-child document hierarchies
- **Maintainability:** Centralized schema definition in Python code
- **Testing:** Mock-friendly models for unit testing

## Detailed Acceptance Criteria

### AC1: Base Model Class
- [ ] Create `Base` declarative base class
- [ ] Add common columns: created_at, updated_at
- [ ] Implement `to_dict()` method for JSON serialization
- [ ] Add `__repr__()` for debugging

### AC2: User Model
- [ ] SQLAlchemy model for `users` table
- [ ] Columns: id (UUID), username, email, password_hash, role, created_at, updated_at
- [ ] Relationships: documents (one-to-many)
- [ ] Validators: email format, role in allowed list
- [ ] Indexes: username, email

### AC3: DocumentType Model
- [ ] SQLAlchemy model for `document_types` table
- [ ] Columns: id, type_name, system_prompt, workflow_steps (JSONB), parent_types (JSONB), allowed_personas (JSONB), config (JSONB)
- [ ] Hybrid property to parse workflow_steps JSON
- [ ] Validator for workflow_steps structure
- [ ] Unique constraint on type_name

### AC4: Document Model
- [ ] SQLAlchemy model for `documents` table
- [ ] Columns: id (UUID), user_id, document_type, title, content_markdown, domain_model (JSONB), metadata (JSONB), version, status, created_at, updated_at, created_by, updated_by
- [ ] Relationships:
  - user (many-to-one)
  - document_type (many-to-one)
  - parent_relationships (one-to-many)
  - child_relationships (one-to-many)
  - embeddings (one-to-many)
  - conversations (one-to-many)
- [ ] Hybrid properties for status enum
- [ ] Validators: status in ['draft', 'in_progress', 'complete', 'stale']

### AC5: DocumentRelationship Model
- [ ] SQLAlchemy model for `document_relationships` table
- [ ] Columns: id, parent_id, child_id, relationship_type, created_at
- [ ] Relationships: parent (many-to-one), child (many-to-one)
- [ ] Validator: prevent self-referencing relationships
- [ ] Unique constraint on (parent_id, child_id)

### AC6: DocumentEmbedding Model
- [ ] SQLAlchemy model for `document_embeddings` table
- [ ] Columns: id, document_id, chunk_text, chunk_index, embedding (vector type), metadata (JSONB), created_at
- [ ] Relationship: document (many-to-one)
- [ ] Custom type for pgvector `vector(1536)`
- [ ] Index on embedding column (for similarity search)

### AC7: Conversation Model
- [ ] SQLAlchemy model for `conversations` table
- [ ] Columns: id, user_id, document_id, history (JSONB), state (JSONB), created_at, updated_at
- [ ] Relationships: user (many-to-one), document (many-to-one)
- [ ] Hybrid property to parse conversation history
- [ ] Method to append message to history

### AC8: DocumentVersion Model
- [ ] SQLAlchemy model for `document_versions` table
- [ ] Columns: id, document_id, version, content_markdown, domain_model (JSONB), changed_by, changed_at
- [ ] Relationship: document (many-to-one)
- [ ] Index on (document_id, version)

### AC9: Database Session Management
- [ ] Create `get_db()` context manager
- [ ] Configure session factory with proper pool settings
- [ ] Implement transaction management with rollback on errors
- [ ] Add session scoping for request lifecycle

### AC10: Model Mixins
- [ ] TimestampMixin: created_at, updated_at
- [ ] SoftDeleteMixin: deleted_at, is_deleted
- [ ] SerializeMixin: to_dict(), from_dict()

## User Stories

1. **US-F1-E4-S1: Base Model and Session Management** (2 points)
   - Create Base class, database connection, session factory

2. **US-F1-E4-S2: Core Models (Users, DocumentTypes, Documents)** (3 points)
   - Implement User, DocumentType, Document models with relationships

3. **US-F1-E4-S3: Relationship and Conversation Models** (2 points)
   - Implement DocumentRelationship, Conversation, DocumentVersion models

4. **US-F1-E4-S4: Vector Embedding Model** (1 point)
   - Implement DocumentEmbedding model with pgvector integration

## Technical Design

### File Structure
```
src/
├── database/
│   ├── __init__.py
│   ├── base.py              # Base declarative class
│   ├── connection.py        # Session factory, get_db()
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── document_type.py
│   │   ├── document.py
│   │   ├── document_relationship.py
│   │   ├── document_embedding.py
│   │   ├── conversation.py
│   │   └── document_version.py
│   └── mixins.py            # Reusable mixins
```

### Example Model Implementation

```python
# src/database/models/document.py

from sqlalchemy import Column, String, Text, Integer, ForeignKey, TIMESTAMP
from sqlalchemy.dialects.postgresql import UUID, JSONB
from sqlalchemy.orm import relationship
from sqlalchemy.sql import func
from src.database.base import Base
import uuid

class Document(Base):
    __tablename__ = 'documents'

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    user_id = Column(UUID(as_uuid=True), ForeignKey('users.id', ondelete='CASCADE'), nullable=False)
    document_type = Column(String(100), ForeignKey('document_types.type_name'), nullable=False)
    title = Column(String(500), nullable=False)
    content_markdown = Column(Text)
    domain_model = Column(JSONB, default={})
    metadata = Column(JSONB, default={})
    version = Column(Integer, default=1)
    status = Column(String(50), default='draft')
    created_at = Column(TIMESTAMP(timezone=True), server_default=func.now())
    updated_at = Column(TIMESTAMP(timezone=True), server_default=func.now(), onupdate=func.now())
    created_by = Column(UUID(as_uuid=True), ForeignKey('users.id'))
    updated_by = Column(UUID(as_uuid=True), ForeignKey('users.id'))

    # Relationships
    user = relationship('User', foreign_keys=[user_id], back_populates='documents')
    type = relationship('DocumentType', back_populates='documents')
    embeddings = relationship('DocumentEmbedding', back_populates='document', cascade='all, delete-orphan')
    conversations = relationship('Conversation', back_populates='document')
    parent_relationships = relationship('DocumentRelationship', foreign_keys='DocumentRelationship.child_id', back_populates='child')
    child_relationships = relationship('DocumentRelationship', foreign_keys='DocumentRelationship.parent_id', back_populates='parent')

    def to_dict(self):
        return {
            'id': str(self.id),
            'title': self.title,
            'document_type': self.document_type,
            'status': self.status,
            'version': self.version,
            'created_at': self.created_at.isoformat() if self.created_at else None
        }
```

## Dependencies

**Blockers:**
- F1-E2: Database Schema Design (tables must exist)

**Parallel Work:**
- Can start while F1-E3 (Alembic migrations) is in progress

**Enables:**
- F2: Document Type Configuration System (uses models)
- F3: LangChain Integration (uses models for persistence)
- All document workflows

## Testing Strategy

### Unit Tests
- Model instantiation and field validation
- Relationship traversal
- to_dict() serialization
- JSONB field parsing

### Integration Tests
- CRUD operations on all models
- Cascade deletes (user deleted → documents deleted)
- Foreign key constraints enforced
- Relationship queries (get all child documents)

### Test Coverage Target
- 90% coverage for all model files

## Definition of Done

- [ ] All models implemented with proper types
- [ ] Relationships configured and tested
- [ ] Session management context manager working
- [ ] Unit tests passing with 90% coverage
- [ ] Integration tests passing with real database
- [ ] Type hints verified with mypy
- [ ] Documentation for each model class
- [ ] Code reviewed and approved
- [ ] Merged to main branch

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| pgvector type not supported in SQLAlchemy | High | Use custom type adapter, test thoroughly |
| JSONB validation errors | Medium | Comprehensive Pydantic validators |
| Circular import issues with relationships | Medium | Use string references for forward declarations |

---

**Status:** Ready for User Story Breakdown
**Estimated Duration:** 1 sprint (2 weeks)
**Next Action:** Create user stories for US-F1-E4-S1 through US-F1-E4-S4
