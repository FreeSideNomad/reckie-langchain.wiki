# Epic F1-E5: Document Relationships & Hierarchy

## Document Metadata
```yaml
document_type: epic
epic_id: F1-E5
parent_feature: F1
version: 1.0
created_date: 2025-10-01
status: ready_for_user_stories
owner: product_owner
story_points: 5
priority: P1
sprint: Sprint 4
```

## Epic Overview

**Name:** Document Relationships & Hierarchy
**Feature:** F1 - Database & Vector Store Setup
**Story Points:** 5
**Priority:** P1 (High)
**Dependencies:** F1-E2 (Database Schema), F1-E4 (ORM Models)

## Parent Context

**Feature:** Database & Vector Store Setup
**Vision:** AI-Powered Hierarchical Document Management System

This epic implements services and utilities for managing hierarchical relationships between documents (Vision → Features → Epics → User Stories). Includes relationship creation, validation, traversal, and ripple effect detection when parent documents change.

## Business Value

- **Traceability:** Track dependencies from vision to implementation
- **Navigation:** Easy traversal of document hierarchy
- **Change Impact:** Identify affected documents when parents change
- **Data Integrity:** Prevent invalid relationships (circular dependencies, wrong types)
- **Context Awareness:** AI can load full parent context chain

## Detailed Acceptance Criteria

### AC1: Relationship Creation Service
- [ ] `create_relationship(parent_id, child_id, relationship_type)` method
- [ ] Validate parent and child exist
- [ ] Validate relationship is allowed per document type configuration
- [ ] Prevent duplicate relationships
- [ ] Support relationship types: 'parent_child', 'reference', 'derived_from'
- [ ] Return relationship object with metadata

### AC2: Relationship Validation
- [ ] Validate parent document type is in child's allowed parent types
- [ ] Example: feature_document can only have vision_document as parent
- [ ] Prevent circular dependencies (A → B → A)
- [ ] Prevent self-referencing (A → A)
- [ ] Validate relationship type is in allowed list
- [ ] Return clear error messages on validation failure

### AC3: Hierarchy Traversal - Get Ancestors
- [ ] `get_ancestors(document_id)` returns list of parent documents
- [ ] Ordered from immediate parent to root
- [ ] Example: User Story → Epic → Feature → Vision → Research
- [ ] Include relationship type in result
- [ ] Handle documents with multiple parents (e.g., Test Plan has Feature + Testing Strategy)
- [ ] Performance: Single query with recursive CTE

### AC4: Hierarchy Traversal - Get Descendants
- [ ] `get_descendants(document_id)` returns list of child documents
- [ ] Support depth parameter (e.g., depth=1 for immediate children)
- [ ] Example: Vision → [F1, F2, F3, ...] → [F1-E1, F1-E2, ...]
- [ ] Include relationship type in result
- [ ] Return as tree structure or flat list (configurable)
- [ ] Performance: Single query with recursive CTE

### AC5: Breadcrumb Generation
- [ ] `get_breadcrumb(document_id)` returns navigation path
- [ ] Format: "Vision > Feature F1 > Epic F1-E1 > US-F1-E1-S1"
- [ ] Include document IDs for linking
- [ ] Handle multiple parent paths (choose primary path)
- [ ] Cache results for performance

### AC6: Ripple Effect Detection
- [ ] Detect when parent document changes (updated_at timestamp)
- [ ] Mark all descendants as "needs_review"
- [ ] Add metadata: `{parent_changed: true, parent_id: ..., changed_at: ...}`
- [ ] Trigger notifications (future: email/Slack)
- [ ] Batch processing for large hierarchies

### AC7: Parent Context Aggregation
- [ ] `get_parent_context(document_id)` returns formatted parent content
- [ ] Include all ancestors up to root
- [ ] Format as markdown with sections per parent
- [ ] Truncate large parents (keep first 2000 chars + summary)
- [ ] Cache aggregated context (TTL: 5 minutes)

### AC8: Relationship Deletion
- [ ] `delete_relationship(relationship_id)` removes relationship
- [ ] Soft delete option (set deleted_at instead of hard delete)
- [ ] Cascade delete if parent document deleted
- [ ] Update child document metadata
- [ ] Prevent deletion if child has no other parents (configurable)

### AC9: Bulk Relationship Creation
- [ ] `create_bulk_relationships(relationships)` for batch creation
- [ ] Use case: Vision document creates 10 feature documents
- [ ] Validate all relationships before inserting
- [ ] Transaction-based (all or nothing)
- [ ] Return list of created relationship IDs

### AC10: Relationship Reporting
- [ ] `get_orphaned_documents()` returns documents with no parents (except root types)
- [ ] `get_leaf_documents()` returns documents with no children
- [ ] `get_relationship_stats()` returns counts by type
- [ ] `validate_all_relationships()` checks integrity

## User Stories

1. **US-F1-E5-S1: Relationship CRUD Service** (2 points)
   - Implement create, read, update, delete for relationships

2. **US-F1-E5-S2: Hierarchy Traversal & Breadcrumbs** (2 points)
   - Implement ancestor/descendant traversal with recursive queries

3. **US-F1-E5-S3: Ripple Effect & Parent Context** (1 point)
   - Implement change detection and context aggregation

## Technical Design

### Recursive CTE for Ancestors

```sql
WITH RECURSIVE ancestors AS (
  -- Base case: immediate parents
  SELECT parent_id, child_id, relationship_type, 1 as depth
  FROM document_relationships
  WHERE child_id = :document_id

  UNION ALL

  -- Recursive case: parents of parents
  SELECT dr.parent_id, dr.child_id, dr.relationship_type, a.depth + 1
  FROM document_relationships dr
  INNER JOIN ancestors a ON dr.child_id = a.parent_id
  WHERE a.depth < 10  -- Prevent infinite loops
)
SELECT d.*, a.relationship_type, a.depth
FROM ancestors a
INNER JOIN documents d ON d.id = a.parent_id
ORDER BY a.depth;
```

### Service Implementation

```python
# src/services/relationship_service.py

from typing import List, Optional
from sqlalchemy.orm import Session
from src.database.models import Document, DocumentRelationship

class RelationshipService:
    def __init__(self, db: Session):
        self.db = db

    def create_relationship(
        self,
        parent_id: str,
        child_id: str,
        relationship_type: str = 'parent_child'
    ) -> DocumentRelationship:
        """Create and validate document relationship"""
        # Validate documents exist
        parent = self.db.query(Document).filter_by(id=parent_id).first()
        child = self.db.query(Document).filter_by(id=child_id).first()

        if not parent or not child:
            raise ValueError("Parent or child document not found")

        # Validate relationship is allowed
        if not self._is_relationship_allowed(parent.document_type, child.document_type):
            raise ValueError(f"{child.document_type} cannot have {parent.document_type} as parent")

        # Check for circular dependency
        if self._creates_circular_dependency(parent_id, child_id):
            raise ValueError("Circular dependency detected")

        # Create relationship
        relationship = DocumentRelationship(
            parent_id=parent_id,
            child_id=child_id,
            relationship_type=relationship_type
        )
        self.db.add(relationship)
        self.db.commit()
        return relationship

    def get_ancestors(self, document_id: str, max_depth: int = 10) -> List[Document]:
        """Get all ancestor documents using recursive CTE"""
        query = text("""
            WITH RECURSIVE ancestors AS (
                SELECT parent_id, child_id, relationship_type, 1 as depth
                FROM document_relationships
                WHERE child_id = :document_id
                UNION ALL
                SELECT dr.parent_id, dr.child_id, dr.relationship_type, a.depth + 1
                FROM document_relationships dr
                INNER JOIN ancestors a ON dr.child_id = a.parent_id
                WHERE a.depth < :max_depth
            )
            SELECT d.* FROM ancestors a
            INNER JOIN documents d ON d.id = a.parent_id
            ORDER BY a.depth
        """)
        result = self.db.execute(query, {'document_id': document_id, 'max_depth': max_depth})
        return [Document(**row) for row in result]

    def get_breadcrumb(self, document_id: str) -> str:
        """Generate navigation breadcrumb"""
        ancestors = self.get_ancestors(document_id)
        ancestors.reverse()  # Root first
        current = self.db.query(Document).filter_by(id=document_id).first()

        breadcrumb_parts = [f"{doc.title}" for doc in ancestors]
        breadcrumb_parts.append(current.title)
        return " > ".join(breadcrumb_parts)

    def detect_ripple_effects(self, document_id: str):
        """Mark descendants when parent changes"""
        descendants = self.get_descendants(document_id)
        for desc in descendants:
            desc.metadata = desc.metadata or {}
            desc.metadata['needs_review'] = True
            desc.metadata['parent_changed'] = {
                'parent_id': document_id,
                'changed_at': datetime.utcnow().isoformat()
            }
        self.db.commit()
```

## Dependencies

**Blockers:**
- F1-E2: Database Schema Design (document_relationships table)
- F1-E4: SQLAlchemy ORM Models (Document, DocumentRelationship models)

**Enables:**
- F3: LangChain Integration (context aggregation)
- F6-F12: All document workflows (relationship creation)
- F18: Ripple Effect Change Propagation

## Testing Strategy

### Unit Tests
- Relationship validation logic
- Circular dependency detection
- Breadcrumb formatting

### Integration Tests
- Full CRUD operations on relationships
- Recursive CTE queries
- Ripple effect propagation
- Parent context aggregation with real data

### Performance Tests
- Ancestor query with 10-level hierarchy (< 100ms)
- Descendant query with 1000 children (< 500ms)
- Bulk relationship creation (100 relationships < 1s)

### Test Coverage Target
- 90% coverage for relationship service

## Definition of Done

- [ ] All relationship CRUD operations working
- [ ] Recursive queries tested with deep hierarchies (10 levels)
- [ ] Validation prevents circular dependencies
- [ ] Breadcrumb generation working
- [ ] Ripple effect detection functional
- [ ] Unit tests passing with 90% coverage
- [ ] Integration tests passing
- [ ] Performance tests meet targets
- [ ] Code reviewed and approved
- [ ] Merged to main branch

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Recursive queries too slow | High | Index on parent_id/child_id, add depth limit |
| Circular dependency detection fails | High | Comprehensive test cases, depth limit in CTE |
| Ripple effects too broad | Medium | Limit propagation depth, batch processing |

---

**Status:** Ready for User Story Breakdown
**Estimated Duration:** 1 sprint (2 weeks)
**Next Action:** Create user stories US-F1-E5-S1 through US-F1-E5-S3
