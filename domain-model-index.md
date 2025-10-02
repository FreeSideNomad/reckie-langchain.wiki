# Domain Model Index

**Purpose**: Catalogue domain concepts found in wiki documentation to inform DDD-based domain model.

**Date**: 2025-10-02
**Status**: Draft

---

## Document Types

### Hierarchy: Vision → Feature → Epic → User Story

**Source**: `wiki/vision.md`, `wiki/meta.md`

| Document Type | Purpose | Parent Types | Children Types | Required Sections |
|---------------|---------|--------------|----------------|-------------------|
| **Research Report** | Foundational research and analysis | None (top-level) | Vision | Subject, Research Methods, Outputs, Research Plan |
| **Business Context** | Business constraints and stakeholder requirements | None (top-level) | Vision | Project Description, Stakeholders, Constraints |
| **Vision** | Strategic goals and high-level capabilities | Research Report, Business Context | Feature | Vision Statement, Objectives, Target Users, Success Metrics, Feature Breakdown |
| **Feature** | Capability bundles grouping related functionality | Vision | Epic | Feature Description, Epics, User Personas, Workflows |
| **Epic** | Implementable chunks of work (1-2 weeks) | Feature | User Story | Epic Overview, Story Breakdown, Technical Design, Acceptance Criteria, DoD |
| **User Story** | Atomic units of work (1-3 days) | Epic | None (leaf) | User Story Format, Acceptance Criteria, Story Points, GitHub Issue |
| **Domain Model** (proposed) | DDD-based domain model for system | None (project singleton) | N/A (references only) | Ubiquitous Language, Bounded Contexts, Strategic Patterns, Tactical Patterns |
| **Information Architecture** (proposed) | User mental model and navigation structure | None (project singleton) | Feature UX | User Mental Model, Navigation, Taxonomies, Metadata Schema |
| **Feature UX Design** (proposed) | Feature-level UX artifacts | Feature, IA | Epic View Model | User Flows, Wireframes, Feature-specific IA |
| **Epic View Model** (proposed) | Screen composition and component breakdown | Epic, Feature UX | N/A (implementation detail) | Screen Composition, View Model Schema, Data Bindings, Interactions |
| **Testing Strategy** (proposed) | Testing approach for features | Feature | Testing Plan | Test Pyramid, Coverage Targets, Tools, Frameworks |
| **Testing Plan** (proposed) | Concrete test cases | Epic | N/A (implementation detail) | Unit Tests, Integration Tests, E2E Tests |

---

## Relationship Types

**Source**: `wiki/epic-f1-e5-document-relationships.md`, `wiki/enhancement-domain-and-ux-model.md`

### 1. Parent-Child (Hierarchical)

**Purpose**: Defines document hierarchy (Vision → Feature → Epic → User Story)

**Attributes**:
- `parent_id` (UUID): Parent document ID
- `child_id` (UUID): Child document ID
- `relationship_type`: "parent_child"
- `created_at`: Timestamp

**Constraints**:
- No circular dependencies (enforced via recursive CTE check)
- Parent must be valid document type for child (e.g., Feature can only be child of Vision)
- Cascading deletes handled carefully (mark as orphaned vs. delete)

**Operations**:
- `get_ancestors(document_id)` → List of parent documents up to root
- `get_descendants(document_id)` → List of child documents (recursive)
- `get_breadcrumb(document_id)` → Formatted breadcrumb path (e.g., "Vision > Feature > Epic")
- `validate_no_cycles(parent_id, child_id)` → Boolean
- `mark_descendants_for_review(parent_id)` → Count of marked documents (ripple effect)

### 2. Context Relationship

**Purpose**: Defines context-provider and context-consumer roles

**Source**: User requirements (Phase 3 prompt)

**Attributes**:
- `provider_id` (UUID): Document providing context
- `consumer_id` (UUID): Document consuming context
- `relationship_type`: "context"
- `role`: "context-provider" or "context-consumer"
- `context_type`: "domain_model" | "ia" | "ux_design" | "custom"

**Constraints**:
- Context providers can be top-level documents (no parents)
- Context providers can provide to other top-level documents
- Context providers can provide to any document in hierarchy

**Example**:
- Domain Model (provider) → Feature (consumer)
- Information Architecture (provider) → Epic (consumer)
- Research Report (provider) → Vision (consumer)

**Operations**:
- `get_context_providers(document_id)` → List of documents providing context
- `get_context_consumers(document_id)` → List of documents consuming context
- `aggregate_context(document_id)` → Combined context from all providers

---

## System Prompts

**Source**: `wiki/feature-f2-document-type-configuration.md`, `wiki/epic-f3-e1-openai-conversation-chain.md`, `wiki/meta.md`

### Prompt Template Structure

**Storage**: `document_types.system_prompt` (TEXT column)

**Template Variables**:
| Variable | Purpose | Example Value |
|----------|---------|---------------|
| `{user_name}` | Current user's name | "Alice Johnson" |
| `{document_title}` | Title of document being created | "Payment Processing Platform" |
| `{document_type}` | Type of document | "vision_document" |
| `{parent_context}` | Formatted parent document content | "## Vision: AI-Powered System\n[content...]" |
| `{persona}` | User's current persona | "product_owner" |
| `{conversation_history}` | Recent conversation turns | Last 10 messages |
| `{current_step}` | Current workflow step | "define_vision_statement" |
| `{workflow_state}` | State machine context | `{"subject_defined": true, "methods_defined": false}` |

### Prompt Engineering Principles

**Source**: `wiki/meta.md` (lines 581-656)

1. **Purpose-Driven**: Each prompt defines document type's purpose
2. **Structure-Enforced**: Prompts specify required sections and format
3. **Constraint-Aware**: Prompts define what NOT to include
4. **Context-Injected**: Prompts ALWAYS include `{parent_context}` variable
5. **Few-Shot Examples**: Include 1-3 well-formed example documents
6. **Versioned**: Prompts are versioned (v1, v2...) and A/B tested

### Example System Prompt Pattern

```
You are a {persona} creating a {document_type}.

# Parent Context
{parent_context}

# Your Task
Generate a {document_type} that:
1. Aligns with parent context above
2. Decomposes parent into next level of detail
3. Maintains consistency with ancestor constraints
4. Follows the structure: {required_sections}
5. Asks 3-5 clarifying questions per turn

# Example Document
[few-shot example here]

# Now proceed with user input
```

---

## Workflows

**Source**: User requirements (Phase 3 prompt), `wiki/feature-f6-vision-workflow.md`, `wiki/epic-f3-e1-openai-conversation-chain.md`

### Workflow Types

#### 1. Interactive Workflows

**Trigger**: User-initiated
**Mode**: Synchronous
**Purpose**: Guide user through multi-turn document creation

**Characteristics**:
- 3-5 questions per turn
- Conversation state tracking (`workflow_steps` JSONB)
- Step-by-step progression with user approval
- Live markdown preview updates
- Conditional branching (e.g., "repeat_until: user_approves")

**Examples**:
- Vision Document Workflow: Define Vision Statement → Define Objectives → Identify Users → Define Success Metrics → Derive Features → Iterate Features → Create Feature Documents
- Feature Workflow: Define Feature Scope → Identify Epics → Map User Personas → Derive Epic Breakdown
- Epic Workflow: Define Technical Design → Break into User Stories → Define Testing Strategy

**State Machine**:
```python
class WorkflowState(Enum):
    INIT = "init"
    STEP_1 = "step_1"
    STEP_2 = "step_2"
    ...
    ITERATE = "iterate"
    COMPLETE = "complete"
```

#### 2. Sync Workflows

**Trigger**: Event-driven (document update, relationship change)
**Mode**: Async/Sync (background or immediate)
**Purpose**: Maintain consistency across hierarchy

**Examples**:
- **Ripple Effect**: Parent document updated → mark all descendants as `needs_review`
- **Relationship Validation**: New relationship created → validate no circular dependencies
- **Metadata Update**: Document status changed → update parent metadata (e.g., count of completed children)

**Ripple Effect Detail** (`wiki/epic-f1-e5-document-relationships.md`):
```python
def mark_descendants_for_review(parent_id: UUID) -> int:
    """Mark all descendants when parent changes"""
    descendants = get_descendants(parent_id)
    for descendant in descendants:
        descendant.metadata = {
            "needs_review": True,
            "parent_changed": {
                "parent_id": str(parent_id),
                "changed_at": datetime.utcnow().isoformat(),
                "depth_from_changed": calculate_depth(parent_id, descendant.id)
            }
        }
    return len(descendants)
```

#### 3. Publish Workflows

**Trigger**: Manual (user action) or Scheduled
**Mode**: Async
**Purpose**: Export documents to external systems

**Examples**:
- **Git Wiki Export**: Vision → Feature → Epic documents exported to wiki/ directory as markdown
- **Confluence Export** (future): Documents synced to Confluence spaces
- **Static Site Generation**: Generate documentation website from hierarchy
- **PDF Export**: Render document hierarchy as PDF

**Configuration** (proposed):
```yaml
publish_workflows:
  - name: "Git Wiki Export"
    trigger: "manual"  # or "on_publish", "scheduled"
    target: "git_wiki"
    config:
      repository: "wiki/"
      format: "markdown"
      include_metadata: true
```

#### 4. Issue Sync Workflows

**Trigger**: Manual or Automated (on document status change)
**Mode**: Async
**Purpose**: Synchronize Features, Epics, User Stories with issue tracking systems

**Examples**:
- **GitHub Issues**: Epic → GitHub Issue (with labels, milestones)
- **Jira Sync** (future): User Story → Jira Ticket
- **Bidirectional Sync**: GitHub Issue updated → update User Story document

**Mapping** (current GitHub implementation):
```python
def sync_to_github(user_story: Document) -> int:
    """Create GitHub issue from user story"""
    issue = gh.create_issue(
        title=f"[{user_story.story_id}] {user_story.title}",
        body=render_github_issue_body(user_story),
        labels=["user-story", f"epic-{user_story.parent_epic_id}"],
        assignees=[user_story.assigned_to]
    )
    user_story.metadata["github_issue_number"] = issue.number
    return issue.number
```

#### 5. Validation Workflows

**Trigger**: Event-driven (document save, manual request) or Scheduled
**Mode**: Async
**Purpose**: Validate document quality, completeness, consistency

**Examples**:
- **Schema Validation**: Validate YAML front matter against JSON Schema
- **Completeness Check**: Ensure all required sections present
- **Consistency Check**: Validate references to parent documents still valid
- **Cross-Hierarchy Validation**: Ensure Feature objectives map to Vision objectives

**Validation Rules** (proposed):
```yaml
validation_rules:
  - rule: "required_sections"
    applies_to: ["vision_document", "feature_document"]
    sections: ["## Vision Statement", "## Objectives", "## Success Metrics"]

  - rule: "parent_consistency"
    applies_to: ["feature_document", "epic_document"]
    check: "parent_objectives_referenced"

  - rule: "story_point_range"
    applies_to: ["user_story"]
    min: 1
    max: 8
```

#### 6. Critic Workflows

**Trigger**: On-demand (admin action) or Scheduled
**Mode**: Async
**Purpose**: AI-powered evaluation of document quality for administrators

**Examples**:
- **Quality Evaluation**: AI reviews Epic for completeness, clarity, testability
- **Consistency Report**: AI checks Vision → Feature → Epic consistency
- **Improvement Suggestions**: AI suggests missing acceptance criteria, edge cases
- **Risk Identification**: AI flags missing dependencies, unclear requirements

**Critic Prompt Pattern** (proposed):
```
You are a quality assurance expert reviewing a {document_type}.

Document:
{document_content}

Parent Context:
{parent_context}

Evaluate the document against these criteria:
1. Completeness: Are all required sections present and detailed?
2. Consistency: Does it align with parent context?
3. Clarity: Is it understandable to the target persona?
4. Testability: Can acceptance criteria be verified?
5. Risks: What dependencies or edge cases are missing?

Provide:
- Score (1-10) for each criterion
- Specific issues found
- Actionable improvement suggestions
```

**Output** (proposed):
```json
{
  "document_id": "uuid",
  "evaluation_date": "2025-10-02T12:00:00Z",
  "scores": {
    "completeness": 8,
    "consistency": 9,
    "clarity": 7,
    "testability": 6,
    "risks": 5
  },
  "issues": [
    "Missing acceptance criteria for edge case: invalid parent_id",
    "No mention of rollback strategy if migration fails"
  ],
  "suggestions": [
    "Add AC: 'Given invalid parent_id, When creating relationship, Then return 404 error'",
    "Include rollback procedure in migration script"
  ],
  "overall_score": 7.0
}
```

### Workflow Configuration Storage

**Source**: `wiki/feature-f2-document-type-configuration.md`

**Table**: `document_types.workflow_steps` (JSONB)

**Structure**:
```json
[
  {
    "step_id": "define_vision_statement",
    "description": "Create vision statement",
    "question_count": 3-5,
    "context_from": ["research_report", "business_context"],
    "next_step": "define_objectives",
    "validation": {
      "min_words": 50,
      "required_keywords": ["vision", "goal", "impact"]
    }
  },
  {
    "step_id": "derive_features",
    "description": "AI derives feature list from vision",
    "question_count": 3-5,
    "repeat_until": "user_approves",
    "action": "create_feature_documents",
    "next_step": "complete"
  }
]
```

---

## RAG Context Retrieval

**Source**: `wiki/enhancement-domain-and-ux-model.md`, `wiki/epic-f1-e5-document-relationships.md`

### Context Aggregation Patterns

#### 1. Parent Context Aggregation

**Purpose**: Retrieve all ancestor documents for context

**Implementation**:
```python
def get_parent_context(
    document_id: UUID,
    max_chars_per_parent: int = 2000
) -> str:
    """Aggregate parent content for RAG context"""
    ancestors = get_ancestors(document_id)
    formatted = []
    for ancestor in ancestors:
        section = f"## {ancestor.document_type}: {ancestor.title}\n"
        section += ancestor.content_markdown[:max_chars_per_parent]
        formatted.append(section)
    return "\n\n".join(formatted)
```

**Example Output**:
```markdown
## vision_document: AI-Powered Document Management
[vision content truncated to 2000 chars]

## feature_document: Core Document Management
[feature content truncated to 2000 chars]

## epic_document: REST API Layer
[epic content truncated to 2000 chars]
```

#### 2. Domain Model Context Injection

**Source**: `wiki/enhancement-domain-and-ux-model.md` (lines 186-224)

**Purpose**: Include project-level domain model in context

**Implementation**:
```python
def get_parent_context_with_domain_model(
    document_id: UUID,
    include_domain_model: bool = True
) -> dict:
    """Aggregate parent context + domain model"""
    context = {
        "parent_content": get_parent_context(document_id),
        "breadcrumb": get_breadcrumb(document_id)
    }

    if include_domain_model:
        domain_model_doc = get_project_domain_model()
        if domain_model_doc:
            domain_model_data = yaml.safe_load(domain_model_doc.content_markdown)
            context["domain_model"] = domain_model_data
            context["relevant_entities"] = extract_relevant_entities(
                document_id,
                domain_model_data
            )

    return context
```

**Example Output**:
```python
{
    "parent_content": "## Vision: ...\n## Feature: ...",
    "breadcrumb": ["Vision", "Feature", "Epic"],
    "domain_model": {
        "ubiquitous_language": {"terms": [...]},
        "bounded_contexts": [...]
    },
    "relevant_entities": ["Document", "DocumentType", "Relationship"]
}
```

#### 3. Unified Context Service

**Source**: `wiki/enhancement-domain-and-ux-model.md` (lines 669-735)

**Purpose**: Single API for all context types

**Implementation**:
```python
class UnifiedContextService:
    def get_unified_context(
        document_id: UUID,
        include_domain_model: bool = True,
        include_ux_designs: bool = True
    ) -> dict:
        """Get complete context for RAG"""
        return {
            "document": get_document(document_id),
            "parent_content": get_parent_context(document_id),
            "domain_model": get_domain_model() if include_domain_model else None,
            "information_architecture": get_ia() if include_ux_designs else None,
            "ux_designs": get_ux_designs(document_id) if include_ux_designs else None,
            "view_models": get_view_models(document_id) if include_ux_designs else None,
            "breadcrumb": get_breadcrumb(document_id),
            "relevant_entities": extract_relevant_entities(document_id),
            "relevant_patterns": extract_relevant_patterns(document_id)
        }
```

#### 4. Vector Similarity Search (Future)

**Source**: Inferred from F1-E6 (Vector Embeddings)

**Purpose**: Semantic search for related documents

**Proposed Implementation**:
```python
def get_similar_documents(
    document_id: UUID,
    similarity_threshold: float = 0.8,
    limit: int = 5
) -> List[Document]:
    """Find semantically similar documents using pgvector"""
    current_doc = get_document(document_id)
    query_embedding = embedding_service.embed_text(current_doc.content_markdown[:500])

    # Vector similarity search
    similar = db.query(Document).filter(
        Document.embedding.cosine_distance(query_embedding) < 1 - similarity_threshold
    ).limit(limit).all()

    return similar
```

---

## Domain Events

**Source**: Inferred from workflows and relationship management

### Event Types

| Event | Trigger | Payload | Consumers |
|-------|---------|---------|-----------|
| `DocumentCreated` | Document inserted | `{document_id, document_type, user_id, parent_id}` | Ripple Effect, Issue Sync |
| `DocumentUpdated` | Document updated | `{document_id, old_version, new_version, changed_sections}` | Ripple Effect, Validation |
| `DocumentDeleted` | Document deleted | `{document_id, document_type, cascade_children}` | Cleanup, Issue Sync |
| `RelationshipCreated` | Relationship inserted | `{parent_id, child_id, relationship_type}` | Circular Dependency Check, Breadcrumb Update |
| `RelationshipDeleted` | Relationship deleted | `{parent_id, child_id, orphaned_children}` | Cleanup, Validation |
| `WorkflowStepCompleted` | Workflow step advanced | `{document_id, workflow_step, next_step}` | Document Generation, Notification |
| `WorkflowCompleted` | All workflow steps done | `{document_id, document_type, created_children}` | Status Update, Notification |
| `RippleEffectTriggered` | Parent document changed | `{parent_id, affected_descendants_count}` | AI Review, Notification |
| `ValidationFailed` | Document validation error | `{document_id, validation_errors}` | Notification, Logging |
| `IssueSync RequestedSent` | User requested GitHub sync | `{document_id, issue_number, platform}` | GitHub API, Status Update |

### Event-Driven Architecture (Proposed)

**Pattern**: Event Sourcing + CQRS (future enhancement)

```python
class DomainEventBus:
    def publish(self, event: DomainEvent) -> None:
        """Publish domain event to subscribers"""
        for subscriber in self.subscribers[event.event_type]:
            subscriber.handle(event)

# Example: Ripple Effect Subscriber
class RippleEffectHandler:
    def handle(self, event: DocumentUpdated) -> None:
        """Handle document update by triggering ripple effect"""
        if event.changed_sections_include_critical():
            affected_count = mark_descendants_for_review(event.document_id)
            publish(RippleEffectTriggered(
                parent_id=event.document_id,
                affected_descendants_count=affected_count
            ))
```

---

## Personas

**Source**: `wiki/vision.md` (lines 88-145)

| Persona | Role | Primary Document Types | Responsibilities |
|---------|------|------------------------|------------------|
| **Business Analyst** | Research and requirements gathering | Research Report, Business Context | Conduct research, define business requirements, identify stakeholders |
| **Product Owner** | Strategic planning and feature prioritization | Vision, Feature | Define product vision, prioritize features, approve epics |
| **QA Lead** | Testing strategy and quality assurance | Testing Strategy, Testing Plan | Define testing approach, create test plans, ensure quality |
| **DDD Designer** | Domain modeling and architecture | Domain Model, Information Architecture | Model domain, define ubiquitous language, design bounded contexts |
| **Developer** | Implementation | User Story, Code | Implement user stories, write tests, integrate systems |
| **UX Designer** (proposed) | User experience design | Feature UX Design, Epic View Model | Design user flows, create wireframes, define view models |

---

## Ubiquitous Language (Emerging)

**Source**: Extracted from wiki documents

| Term | Definition | Bounded Context | Aliases |
|------|------------|-----------------|---------|
| **Document** | A versioned content artifact with hierarchical relationships | Document Management | Content Item, Artifact |
| **Document Type** | A template defining structure and behavior of documents | Configuration | Template |
| **Relationship** | Connection between two documents (parent-child, context) | Document Management | Link, Association |
| **Ripple Effect** | Propagation of change notifications from parent to descendants | Change Management | Cascade, Impact Analysis |
| **Parent Context** | Aggregated content from all ancestor documents | RAG Context | Hierarchical Context |
| **Workflow** | Multi-step process for creating or updating documents | Workflow Orchestration | Process, Journey |
| **System Prompt** | AI prompt template for a specific document type | Prompt Management | Template, Instruction |
| **Persona** | User role with specific permissions and document access | Access Control | Role, User Type |
| **Breadcrumb** | Hierarchical path from root to current document | Navigation | Path, Trail |
| **Domain Model** | Project-level DDD model defining entities and patterns | Domain Modeling | Ubiquitous Language, Conceptual Model |
| **Information Architecture** | User mental model and navigation structure | UX Design | IA, Site Structure |
| **View Model** | Screen-level component and data binding specification | UX Design | UI Model, Screen Schema |
| **Bounded Context** | DDD boundary around a cohesive domain model | Domain Modeling | Context, Subdomain |
| **Aggregate** | DDD cluster of entities treated as a single unit | Domain Modeling | Aggregate Root |
| **Value Object** | DDD immutable object defined by its attributes | Domain Modeling | VO |

---

## Configuration Patterns

**Source**: `wiki/feature-f2-document-type-configuration.md`

### Document Type Configuration

**Table**: `document_types`

**Columns**:
- `type_name` (PK): Unique identifier (e.g., "vision_document")
- `system_prompt`: AI prompt template
- `workflow_steps`: JSONB array of workflow step definitions
- `parent_types`: Array of allowed parent document types
- `allowed_personas`: Array of personas that can create this type
- `config`: JSONB for custom configuration (e.g., `is_project_singleton`, `schema_validation`)

**Example**:
```sql
INSERT INTO document_types (type_name, system_prompt, workflow_steps, parent_types, allowed_personas, config)
VALUES (
    'vision_document',
    'You are a product strategist creating a vision document...',
    '[{"step_id": "define_vision_statement", "question_count": 3-5}, ...]',
    ARRAY['research_report', 'business_context'],
    ARRAY['product_owner', 'business_analyst'],
    '{"is_project_singleton": false, "requires_parent": true}'
);
```

### Workflow Step Configuration

**JSONB Structure**:
```json
{
  "step_id": "define_vision_statement",
  "description": "Create vision statement",
  "question_count": 5,
  "context_from": ["research_report", "business_context"],
  "validation": {
    "min_words": 50,
    "required_keywords": ["vision", "goal"]
  },
  "next_step": "define_objectives",
  "repeat_until": null,
  "action": null
}
```

---

## Testing Strategy

**Source**: `wiki/epic-f1-e7-rest-api-layer.md`, CLAUDE.md

### Testing Pyramid

**Distribution**: 67% Unit, 30% Integration, 3% E2E

| Test Type | Purpose | Tools | Speed | Count (est.) |
|-----------|---------|-------|-------|--------------|
| **Unit** | Pure functions, business logic | pytest, pytest-mock | Fast (ms) | ~200 tests |
| **Integration** | Service layer + SQLite | pytest, SQLAlchemy | Medium (2-3s) | ~90 tests |
| **E2E** | Full stack + PostgreSQL + pgvector | pytest, Testcontainers | Slow (30-60s) | ~10 tests |

### E2E Test Scenarios (Critical Paths Only)

**Source**: CLAUDE.md (lines 596-610)

1. Create document hierarchy (Vision → Feature → Epic → Story)
2. Ripple effect propagation (update parent, verify descendants marked)
3. Breadcrumb navigation (verify hierarchical path)
4. Relationship validation (circular dependency prevention)
5. Parent context aggregation (RAG context retrieval)
6. Concurrent updates (race condition handling)
7. Large document performance (baseline)
8. Cascade delete (relationship deletion behavior)
9. Search filters (document search with filters)
10. Full workflow (Vision → Feature → Epic → Story)

---

## Open Questions & Clarifications Needed

### Document Types

1. **Research Report & Business Context**: Should these have workflow steps, or are they manually authored?
2. **Testing Strategy vs. Testing Plan**: What's the boundary? Is Testing Strategy feature-level and Testing Plan epic-level?
3. **Domain Model Versioning**: Should domain model be versioned separately from documents, or is it a document itself?

### Relationships

4. **Context Relationship Cardinality**: Can a document have multiple context providers? Multiple consumers?
5. **Relationship Metadata**: Should relationships store additional metadata (e.g., "strength" of context relevance)?
6. **Bidirectional vs. Unidirectional**: Are relationships always bidirectional, or can they be one-way?

### Workflows

7. **Workflow Extensibility**: How are new workflow types added? Database configuration or code-based?
8. **Workflow Triggers**: Are all workflows configurable (manual, scheduled, event-driven), or are some hardcoded?
9. **Critic Workflow Output**: Where are critic evaluation results stored? New table? Document metadata?

### System Prompts

10. **Prompt A/B Testing**: How is prompt versioning and A/B testing implemented? Separate prompts table?
11. **Prompt Composition**: Can prompts be composed from reusable fragments (e.g., "context injection" + "question asking" patterns)?
12. **Prompt Validation**: How are prompts validated before deployment? Test conversations?

### RAG Context

13. **Context Size Limits**: What's the maximum context size before truncation? How is truncation intelligent (preserve key sections)?
14. **Context Caching**: Should aggregated context be cached? For how long? Cache invalidation strategy?
15. **Vector Search Integration**: When does semantic search replace/augment hierarchical context retrieval?

### Domain Events

16. **Event Persistence**: Should domain events be persisted for audit trail? Separate events table?
17. **Event Ordering**: Do events need guaranteed ordering (FIFO queue)?
18. **Event Replay**: Should the system support event replay for rebuilding state?

---

## Next Steps

1. **Clarify Open Questions**: Present clarifying questions to user for refinement
2. **Catalogue Existing Implementation**: Create `domain-model-catalogue.md` by examining source code in `src/`
3. **Draft Domain Model**: Create `domain-model.md` with DDD structure (Bounded Contexts, Aggregates, Entities, Services)
4. **Iterate**: Refine domain model based on user feedback

---

**Document Metadata**

**Version**: 1.0
**Created**: 2025-10-02
**Author**: Claude Code (LLM Agent)
**Status**: Draft - Pending Review

🤖 **Generated with [Claude Code](https://claude.com/claude-code)**

**Co-Authored-By:** Claude <noreply@anthropic.com>
