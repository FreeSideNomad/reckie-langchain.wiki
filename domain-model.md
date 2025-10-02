# Domain Model - AI-Powered Hierarchical Document Management System

**Version**: 2.0
**Date**: 2025-10-02
**Status**: Draft - Iteration 2 (Based on User Feedback)

---

## Domain Narrative

The **AI-Powered Hierarchical Document Management System** enables teams to decompose strategic vision into executable work through AI-assisted, multi-turn conversations. The system maintains a **strict hierarchy** (Vision → Feature → Epic → User Story) where each level provides **context to its children** through parent content aggregation.

When a **parent document changes**, the system triggers a **ripple effect**, marking all descendants for review to maintain consistency. The system supports multiple **workflow types** (Interactive, Sync, Publish, Issue Sync, Validation, Critic) that operate on documents at different lifecycle stages.

**Key Insight**: The system exhibits **meta-recursive properties** - it manages its own development by storing vision/feature/epic/story documents that describe how the system itself should be built.

---

## Bounded Contexts

### 1. Document Management Context (Core Domain)

**Responsibility**: Manage hierarchical documents and all relationship types (parent-child, context)

**Ubiquitous Language**:
- **Document**: Versioned content artifact with hierarchical relationships
- **Parent-Child Relationship**: Hierarchical relationship (Vision → Feature → Epic → User Story)
- **Context Relationship**: Optional cross-hierarchy relationship for context provision
- **Context Provider**: Document providing context to another document
- **Context Consumer**: Document consuming context from providers
- **Hierarchy**: Tree structure from root documents to leaf documents
- **Breadcrumb**: Navigation path from root to current document
- **Consistency Check**: RAG-powered search identifying documents affected by changes (not just parent-to-child)
- **Ripple Effect**: Legacy term for consistency check (originally parent-to-descendants only)
- **Parent Context**: Aggregated content from all ancestor documents (always included)
- **Optional Context**: Aggregated content from context providers (configurable)

**Aggregates**:
- **Document Aggregate** (Root: Document)
  - Entities: DocumentVersion, DocumentEmbedding, DocumentRelationship
  - Value Objects: DocumentStatus, Metadata, DomainModel

**Domain Services**:
- **DocumentService** (Main External Interface): Manages documents and ALL relationship types
  - Document CRUD operations
  - Relationship management (parent-child, context)
  - Hierarchy traversal (ancestors, descendants)
  - Breadcrumb generation
  - Context aggregation (parent + optional context providers)
  - Consistency check triggering (RAG-based impact analysis)

**Domain Events**:
- DocumentCreated
- DocumentUpdated
- DocumentDeleted
- RelationshipCreated (parent-child or context)
- RelationshipDeleted
- ConsistencyCheckTriggered (replaces RippleEffectTriggered)

**Invariants**:
- Document cannot be its own parent
- No circular dependencies in parent-child hierarchy
- Parent document type must be in child's allowed parent types (defined in DocumentType config)
- Context relationship types and allowed document types defined in DocumentType config (knowledge layer)
- Document status must be: draft, in_progress, complete, stale, needs_review

---

### 2. Configuration Context (Knowledge Layer - CORE DOMAIN - Competitive Advantage)

**Responsibility**: Define document types, workflows, system prompts, and relationship rules - THE SECRET SAUCE

**Strategic Importance**: This is the knowledge layer that enables the system's unique value proposition - dynamically configurable document workflows with AI-powered guidance. This is what competitors cannot easily replicate.

**Ubiquitous Language**:
- **Document Type Configuration**: JSONB-driven template defining structure and behavior
- **System Prompt**: AI instruction template for document creation
- **Workflow Definition**: Multi-step process defined in JSONB
- **Workflow Step**: Single step in a workflow with questions and validation
- **Persona**: User role with specific permissions
- **Parent Type Rule**: Allowed parent document types per child type
- **Context Relationship Rule**: Allowed context provider types per consumer type
- **Configuration Resource**: File-based configuration packaged with deployment

**Aggregates**:
- **DocumentType Aggregate** (Root: DocumentType)
  - Value Objects: WorkflowStep, ParentTypeRule, ContextRelationshipRule, Persona

**Domain Services**:
- **ConfigurationLoaderService**: Load DocumentType configurations from packaged files

**Domain Events**:
- ConfigurationLoaded (from packaged file at startup)

**Invariants**:
- Document type name must be unique
- Workflow steps must form valid state machine (no cycles, all paths lead to terminal state)
- Parent types must reference existing document types
- Context relationship rules must reference existing document types
- System prompt must include `{parent_context}` variable

**Configuration Lifecycle**:
1. **Development**: DocumentType JSONB edited with LLM assistant in database
2. **Package**: Configuration files included in `resources/configuration/` folder
3. **Deployment**: Application loads configurations from packaged files at startup
4. **Immutable**: No runtime updates in production (prevents config drift)

---

### 3. Workflow Orchestration Context (Core Domain)

**Responsibility**: Orchestrate multi-step document creation and maintenance workflows

**Ubiquitous Language**:
- **Interactive Workflow**: User-initiated, synchronous multi-turn conversation
- **Sync Workflow**: Event-driven consistency checks (RAG-powered impact analysis)
- **Publish Workflow**: Manual/scheduled export to external systems
- **Issue Sync Workflow**: Synchronization with issue tracking (GitHub, Jira)
- **Validation Workflow**: Automated quality checks
- **Critic Workflow**: AI-powered document evaluation (writes to document_evaluations table)
- **Workflow State**: Current position in workflow execution
- **Workflow Definition**: JSONB configuration defining steps and transitions

**Aggregates**:
- **Workflow Aggregate** (proposed, Root: Workflow)
  - Entities: WorkflowExecution, WorkflowStepExecution
  - Value Objects: WorkflowState, WorkflowTrigger

**Domain Services**:
- **WorkflowOrchestratorService**: Executes workflow steps based on JSONB configuration
- **ConsistencyCheckService**: RAG-powered search to identify affected documents (replaces RippleEffectService)
- **PublishService**: Implements publish workflow for exports (Git Wiki, Confluence)
- **IssueSyncService**: Synchronizes with GitHub/Jira
- **ValidationService**: Validates document quality and completeness
- **CriticService**: AI-powered evaluation writing to document_evaluations table

**Domain Events**:
- WorkflowStarted
- WorkflowStepCompleted
- WorkflowCompleted
- WorkflowFailed
- DocumentEvaluationCompleted (from Critic workflow)

**Invariants**:
- Workflow must have at least one step
- Workflow steps must form directed acyclic graph (DAG)
- Interactive workflows must define question_count per step
- Sync workflows must define triggering events
- All workflows defined in DocumentType.workflow_steps JSONB (configuration-driven)
- Critic workflow writes to document_evaluations table (not a separate bounded context)

---

### 4. Conversation Context (Supporting Domain)

**Responsibility**: Manage AI conversations, prompt rendering, and token tracking

**Ubiquitous Language**:
- **Conversation**: AI conversation history per document
- **Conversation Turn**: Single user message + AI response
- **Conversation Memory**: Persistent storage of conversation history
- **Prompt Rendering**: Variable substitution in system prompts (parent_context, user_name, etc.)
- **Token**: Unit of LLM input/output (prompt/completion)
- **Correlation ID**: Tracing identifier for distributed requests

**Aggregates**:
- **Conversation Aggregate** (Root: Conversation)
  - Entities: ConversationMetric
  - Value Objects: ConversationState, Message

**Domain Services**:
- **ConversationChainService**: Basic LangChain conversation management
- **ConversationChainServiceWithTracking**: Enhanced with token tracking + resilience
- **PromptRenderingService**: Render system prompts with variable substitution
- **ChatService**: High-level chat interface

**Domain Events**:
- ConversationStarted
- MessageSent
- MessageReceived
- ConversationEnded

**Invariants**:
- Conversation must be associated with a document
- Messages must alternate between user and assistant (enforced by LangChain)
- Token counts must be non-negative
- Conversation metrics record facts (model, tokens) not costs
- System prompts must be rendered before sending to LLM

---

### 5. Embedding & Retrieval Context (Supporting Domain)

**Responsibility**: Generate embeddings and perform semantic search

**Ubiquitous Language**:
- **Embedding**: Vector representation of text for semantic search
- **Chunk**: Text segment for embedding (with overlap)
- **Vector Similarity**: Cosine distance between embeddings
- **RAG Context**: Retrieved context for LLM prompts

**Aggregates**:
- **DocumentEmbedding Entity** (part of Document Aggregate)
  - Value Objects: EmbeddingModel, ChunkMetadata

**Domain Services**:
- **EmbeddingService**: Generate embeddings with internal chunking
- **SemanticSearchService** (proposed): Find similar documents via vector search
- **RAGContextService** (proposed): Unified context retrieval (hierarchical + semantic)

**Domain Events**:
- DocumentEmbedded
- EmbeddingUpdated

**Invariants**:
- Embeddings must be 1536-dimensional (text-embedding-3-small)
- Chunks must not exceed token limit (500 tokens)
- Chunk overlap must be < chunk size

---

### 6. User & Access Context (Generic Subdomain)

**Responsibility**: User authentication and authorization

**Ubiquitous Language**:
- **User**: Authenticated person using the system
- **Role**: Permission level (user, admin, qa_lead, ddd_designer)
- **Persona**: User's current working mode (product_owner, developer, etc.)

**Aggregates**:
- **User Aggregate** (Root: User)
  - Value Objects: Email, PasswordHash, Role

**Domain Services**:
- **AuthenticationService** (proposed): Login, logout, session management
- **AuthorizationService** (proposed): Check permissions

**Domain Events**:
- UserCreated
- UserLoggedIn
- UserLoggedOut

**Invariants**:
- Email must be unique and valid format
- Password must be hashed (never plain text)
- Role must be from allowed set

---

## Context Map

### Customer-Supplier Relationships

**Configuration → All Contexts** (Core Domain - Upstream)
- **Configuration is CORE DOMAIN** (competitive advantage - the secret sauce)
- All other contexts depend on Configuration for document type definitions and workflow rules
- Configuration provides: DocumentType schemas, workflow definitions, relationship rules, system prompts
- Conformist pattern: All contexts conform to Configuration schema
- Immutable in production: Configuration loaded from packaged files at startup

**Workflow Orchestration → Document Management** (Partnership)
- Workflow Orchestration depends on Document Management to create/update documents
- Document Management is upstream, Workflow Orchestration is downstream
- Partnership pattern: Close collaboration for workflow execution
- Consistency Check (RAG-powered) identifies affected documents across entire graph

**Conversation → Document Management** (Customer-Supplier)
- Conversation depends on Document Management for document association
- Document Management is upstream, Conversation is downstream
- Conversation handles prompt rendering before invoking LLM
- Anti-Corruption Layer needed: ConversationAdapter to protect Conversation context

**Embedding & Retrieval → Document Management** (Customer-Supplier)
- Embedding depends on Document Management for content
- Document Management is upstream, Embedding is downstream
- Open Host Service pattern: Document Management provides stable API

### Shared Kernel

**Document Management ↔ User & Access** (Shared Kernel)
- Both contexts share User entity
- Careful coordination needed for User schema changes
- Consider: Split into UserIdentity (User context) and DocumentOwner (DM context)

### Published Language

**All Contexts → Domain Events** (Published Language)
- Domain events serve as integration contract
- Event schema is published language
- Consumers subscribe to events without tight coupling

---

## Ubiquitous Language Glossary

| Term | Definition | Bounded Context | Aliases |
|------|------------|-----------------|---------|
| **Document** | Versioned content artifact with hierarchical relationships | Document Management | Content Item, Artifact |
| **Document Type** | Template defining structure and behavior of documents | Configuration | Template |
| **Relationship** | Connection between documents (parent-child, context) | Document Management | Link, Association |
| **Parent-Child Relationship** | Hierarchical relationship defining document tree | Document Management | Hierarchical Link |
| **Context Relationship** | Cross-hierarchy relationship for context provision | Document Management | Context Link |
| **Consistency Check** | RAG-powered search identifying documents affected by changes | Workflow Orchestration | Impact Analysis, Ripple Effect (legacy) |
| **Parent Context** | Aggregated content from all ancestor documents | Document Management | Hierarchical Context, Ancestor Context |
| **Breadcrumb** | Hierarchical navigation path from root to current document | Document Management | Path, Trail |
| **Workflow** | Multi-step process for creating or updating documents | Workflow Orchestration | Process, Journey |
| **Workflow Step** | Single step in a workflow with questions and validation | Configuration | Stage, Phase |
| **System Prompt** | AI instruction template for document creation | Configuration | Prompt Template, Instruction |
| **Persona** | User role with specific permissions and workflows | User & Access | Role, User Type |
| **Interactive Workflow** | User-initiated, synchronous multi-turn conversation | Workflow Orchestration | Conversational Workflow |
| **Sync Workflow** | Event-driven consistency maintenance | Workflow Orchestration | Background Workflow, Reactive Workflow |
| **Publish Workflow** | Export documents to external systems | Workflow Orchestration | Export Workflow |
| **Issue Sync Workflow** | Synchronization with issue tracking systems | Workflow Orchestration | Ticket Sync |
| **Validation Workflow** | Automated quality and completeness checks | Workflow Orchestration | Quality Check Workflow |
| **Critic Workflow** | AI-powered evaluation for administrators | Workflow Orchestration | Evaluation Workflow |
| **Domain Model** | Project-level DDD model defining entities and patterns | Document Management | Ubiquitous Language, Conceptual Model |
| **Information Architecture** | User mental model and navigation structure | Document Management | IA, Site Structure |
| **View Model** | Screen-level component and data binding specification | Document Management | UI Model, Screen Schema |
| **Bounded Context** | DDD boundary around cohesive domain model | Meta (DDD concept) | Context, Subdomain |
| **Aggregate** | Cluster of entities treated as single unit | Meta (DDD concept) | Aggregate Root |
| **Value Object** | Immutable object defined by attributes | Meta (DDD concept) | VO |
| **Conversation** | AI conversation history per document | Conversation | Chat Session |
| **Conversation Turn** | Single user message + AI response pair | Conversation | Exchange, Round |
| **Token** | Unit of LLM input/output | Conversation | Token Count |
| **Embedding** | Vector representation of text | Embedding & Retrieval | Vector, Semantic Vector |
| **Chunk** | Text segment for embedding | Embedding & Retrieval | Text Segment |
| **RAG Context** | Retrieved Augmented Generation context | Embedding & Retrieval | Retrieved Context |

---

## Strategic Design Decisions

### Decision 1: Hierarchy as Core Invariant + Optional Context Relationships

**Decision**: Document hierarchy (Vision → Feature → Epic → User Story) is a strict invariant enforced by DocumentService. Context relationships are optional cross-hierarchy links.

**Rationale**:
- Business requirement: Traceability from strategy to implementation
- Technical requirement: Parent context aggregation depends on hierarchy
- Flexibility requirement: Documents can consume context from multiple providers (parent hierarchy + optional context links)
- Knowledge layer separation: Context relationship rules defined in DocumentType configuration

**Implications**:
- Parent-child relationships must not form circular dependencies (recursive CTE check)
- Parent types must be validated against DocumentType.parent_types configuration
- Context relationships defined by DocumentType.context_relationship_rules configuration
- Operational relationship management by DocumentService (knowledge rules in Configuration context)
- Ripple effect propagates down parent-child hierarchy only (not context relationships)
- Parent context always included; optional context from context providers

**Trade-offs**:
- ✅ Pro: Clear boundaries, predictable behavior, flexible context aggregation
- ✅ Pro: Configuration-driven (knowledge layer), operational execution (DocumentService)
- ❌ Con: More complex validation (two relationship types)
- 🔧 Mitigation: DocumentService encapsulates all relationship complexity

**Future Enhancement**:
- Context relationship "strength" metadata (0.0-1.0 relevance score) - deferred, not implemented in MVP

### Decision 2: Chunking as Private Implementation Detail

**Decision**: EmbeddingService encapsulates chunking strategy; callers don't manage chunks.

**Rationale**:
- Knowledge vs. Operational Layer separation (Martin Fowler pattern)
- Chunking is infrastructure concern, not domain concern
- Allows changing chunking strategy without breaking callers

**Implications**:
- Public API: `embed_text()` (no chunking) vs `embed_document()` (chunking)
- Chunk size (500 tokens), overlap (50 tokens) are service configuration
- Callers receive list of (chunk, embedding) tuples for documents

**Trade-offs**:
- ✅ Pro: Simplified API, encapsulation, flexibility
- ❌ Con: Less control for callers needing custom chunking
- 🔧 Mitigation: Allow chunk config via constructor params

### Decision 3: Record Facts, Not Costs

**Decision**: ConversationMetric stores model name + token counts, NOT cost calculations.

**Rationale**:
- OpenAI pricing changes frequently (current: $0.01/1K prompt, $0.03/1K completion)
- Hardcoded costs become stale and incorrect
- Cost analytics happen in separate reporting layer with pricing configuration

**Implications**:
- Database stores: `model`, `prompt_tokens`, `completion_tokens`, `total_tokens`
- Cost calculation: `SELECT SUM(total_tokens) * pricing.rate FROM conversation_metrics JOIN pricing`
- Pricing table: `{model, prompt_rate, completion_rate, effective_date}`

**Trade-offs**:
- ✅ Pro: Future-proof, accurate, flexible
- ❌ Con: Requires separate pricing configuration
- 🔧 Mitigation: Include pricing table in Configuration context

### Decision 4: RAG-Powered Consistency Check (Competitive Advantage)

**Decision**: Consistency checks use RAG (semantic search + graph traversal) to identify affected documents across entire graph, not just parent-to-child hierarchy.

**Rationale**:
- **Competitive Advantage**: Traditional systems only propagate changes down hierarchy (parent → child)
- **Innovation**: RAG search finds ALL documents semantically related to change (anywhere in graph)
- **Use Case**: Vision statement change affects not just child Features, but also related Epics/Stories via context relationships
- **Knowledge Layer**: Part of Configuration context's "secret sauce"

**Implications**:
- ConsistencyCheckService uses semantic search (embeddings) + graph traversal (relationships)
- Can mark documents for review regardless of hierarchical position
- Metadata includes `impact_type`: "hierarchical", "contextual", "semantic"
- More comprehensive than simple parent→descendant propagation

**Trade-offs**:
- ✅ Pro: Finds hidden dependencies, comprehensive impact analysis
- ✅ Pro: Competitive differentiator (unique to this system)
- ❌ Con: Slower than simple hierarchy traversal (requires vector search)
- 🔧 Mitigation: Async background job for consistency checks, legacy `mark_descendants_for_review()` for simple cases

### Decision 5: Event-Driven Consistency Check (Future)

**Decision**: Consistency checks will use domain events (not direct method calls).

**Rationale**:
- Current: `trigger_consistency_check()` called synchronously after document update
- Future: Publish `DocumentUpdated` event → ConsistencyCheckHandler subscribes → RAG search → marks affected
- Enables async processing, retry, and extensibility

**Implications**:
- Requires event bus (publish/subscribe)
- Requires event persistence (audit trail)
- Requires idempotent handlers (may replay events)

**Trade-offs**:
- ✅ Pro: Decoupling, scalability, auditability
- ❌ Con: Complexity, eventual consistency
- 🔧 Mitigation: Start with synchronous, migrate to async incrementally

### Decision 6: Configuration-Driven Workflows (Packaged with Deployment)

**Decision**: Workflows defined in JSONB (DocumentType.workflow_steps), edited with LLM assistant, packaged as files with deployment.

**Rationale**:
- Development: DocumentType JSONB edited with LLM assistant in database
- Packaging: Configuration files in `resources/configuration/` folder (part of deployment package)
- Production: Application loads configurations from packaged files at startup (immutable)
- Version control: Configuration files committed to git
- No export step needed: Files always part of deployment package

**Implications**:
- ConfigurationLoaderService: Load from packaged files at startup
- Workflow engine interprets JSONB workflow definitions
- Validation rules defined in JSONB (min_words, required_keywords)
- Workflow steps form state machine (step_id, next_step, repeat_until)
- LLM assistant edits JSONB in development database

**Trade-offs**:
- ✅ Pro: Flexibility (development), stability (production), version control (git)
- ✅ Pro: No code changes for new workflows (JSONB-driven)
- ✅ Pro: LLM assistant helps edit complex JSONB configurations
- ✅ Pro: Simplified deployment (no export step, files always packaged)
- ❌ Con: Configuration changes require redeploy
- 🔧 Mitigation: Fast deployment pipeline

**Configuration File Structure**:
```
resources/configuration/
├── vision_document.json
├── feature_document.json
├── epic_document.json
├── user_story.json
└── ...
```

---

## Aggregate Definitions

### Document Aggregate

**Root Entity**: Document

**Members**:
- DocumentVersion (Entity): Version history snapshots
- DocumentEmbedding (Entity): Vector embeddings for semantic search

**Invariants**:
1. Document must have valid document_type (FK to DocumentType)
2. Document status must be: draft, in_progress, complete, stale
3. Document version must be >= 1
4. Document cannot be deleted if it has children (protect referential integrity)
5. Metadata JSONB changes must use `flag_modified()` (SQLAlchemy quirk)

**Lifecycle**:
1. **Created**: status=draft, version=1
2. **In Progress**: User editing, AI conversations active
3. **Complete**: All workflow steps done, content finalized
4. **Stale**: Parent document changed, needs review (ripple effect)

**Operations**:
- `mark_complete()`: Transition to complete
- `mark_stale()`: Transition to stale (ripple effect)
- `increment_version()`: Create new version snapshot
- `get_metadata_value(key)`: Read from JSONB
- `set_metadata_value(key, value)`: Write to JSONB

**Consistency Boundaries**:
- Changes to Document do NOT automatically update children (eventual consistency via ripple effect)
- Changes to DocumentVersion/DocumentEmbedding CASCADE on Document delete

---

### DocumentType Aggregate

**Root Entity**: DocumentType

**Members**: None (references, not ownership)

**Invariants**:
1. type_name must be unique
2. type_name must be lowercase with underscores only
3. workflow_steps must be valid list of step definitions
4. parent_types must reference existing document types
5. System prompt must include `{parent_context}` variable (proposed validation)

**Lifecycle**:
1. **Created**: Initial workflow definition
2. **Updated**: Workflow steps refined based on feedback
3. **Versioned**: prompt_version incremented on prompt changes (proposed)

**Operations**:
- `get_workflow_step(step_id)`: Retrieve step definition
- `is_parent_allowed(parent_type)`: Validate relationship
- `is_persona_allowed(persona)`: Validate user permission

**Consistency Boundaries**:
- Changes to DocumentType do NOT automatically update existing documents
- Migration required to apply new workflows to existing documents

---

### Workflow Aggregate (Proposed)

**Root Entity**: Workflow

**Members**:
- WorkflowExecution (Entity): Execution instance per document
- WorkflowStepExecution (Entity): Execution instance per step

**Invariants**:
1. Workflow must have at least one step
2. Workflow steps must form DAG (no cycles)
3. Workflow must define trigger (manual, event, scheduled)
4. Interactive workflows must define question_count per step

**Lifecycle**:
1. **Pending**: Workflow ready to execute
2. **Running**: Workflow execution in progress
3. **Completed**: All steps completed successfully
4. **Failed**: Workflow failed, retry/rollback needed

**Operations** (proposed):
- `start_workflow(document_id)`: Initialize execution
- `execute_step(step_id, input)`: Execute single step
- `advance_to_next_step()`: State transition
- `rollback()`: Undo workflow (if supported)

**Consistency Boundaries**:
- Workflow execution is scoped to single document
- Workflow state persisted in Conversation.state JSONB (current implementation)
- Future: Separate WorkflowExecution table for complex workflows

---

### Conversation Aggregate

**Root Entity**: Conversation

**Members**:
- ConversationMetric (Entity): Token usage per turn

**Invariants**:
1. Conversation must be associated with a document
2. Conversation must be associated with a user
3. Messages must be valid JSONB array of `{role, content}`
4. State must be valid JSONB workflow state

**Lifecycle**:
1. **Started**: First user message
2. **Active**: Conversation ongoing
3. **Paused**: No activity for > 1 hour
4. **Completed**: Workflow finished, document marked complete

**Operations**:
- `add_message(role, content)`: Append to message history
- `update_state(key, value)`: Update workflow state
- `get_recent_messages(count=10)`: Retrieve last N messages for context

**Consistency Boundaries**:
- ConversationMetric records are append-only (no updates)
- Conversation state is eventually consistent with Document status

---

### User Aggregate

**Root Entity**: User

**Members**: None

**Invariants**:
1. Email must be unique and valid format
2. Email always stored lowercase
3. Password must be hashed (never plain text)
4. Role must be in allowed set: user, admin, qa_lead, ddd_designer

**Lifecycle**:
1. **Created**: Initial registration
2. **Active**: Can log in and create documents
3. **Suspended**: Cannot log in (proposed)
4. **Deleted**: Soft delete (proposed)

**Operations**:
- `validate_email(email)`: Check format
- `validate_role(role)`: Check allowed values
- `has_permission(permission)`: Authorization check (proposed)

**Consistency Boundaries**:
- User deletion does NOT cascade to documents (reassign to admin or system user)

---

## Domain Events Catalogue

### Document Management Events

| Event | Trigger | Payload | Subscribers |
|-------|---------|---------|-------------|
| **DocumentCreated** | Document.save() | `{document_id, user_id, document_type, parent_id}` | RippleEffectHandler, IssueSyncHandler, EmbeddingHandler |
| **DocumentUpdated** | Document.update() | `{document_id, old_version, new_version, changed_sections}` | RippleEffectHandler, ValidationHandler |
| **DocumentDeleted** | Document.delete() | `{document_id, document_type, cascade_children}` | CleanupHandler, IssueSyncHandler |
| **DocumentMarkedComplete** | Document.mark_complete() | `{document_id, completed_at}` | NotificationHandler, MetricsHandler |
| **DocumentMarkedStale** | Document.mark_stale() | `{document_id, parent_id, stale_at}` | NotificationHandler, ReviewHandler |

### Relationship Events

| Event | Trigger | Payload | Subscribers |
|-------|---------|---------|-------------|
| **RelationshipCreated** | DocumentService.create_relationship() | `{parent_id, child_id, relationship_type}` | BreadcrumbCacheInvalidator, ContextCacheInvalidator |
| **RelationshipDeleted** | DocumentService.delete_relationship() | `{parent_id, child_id, orphaned_children}` | CleanupHandler, ValidationHandler |

### Workflow Events

| Event | Trigger | Payload | Subscribers |
|-------|---------|---------|-------------|
| **WorkflowStarted** | WorkflowOrchestrator.start() | `{document_id, workflow_type, started_by}` | MetricsHandler, NotificationHandler |
| **WorkflowStepCompleted** | WorkflowOrchestrator.complete_step() | `{document_id, step_id, next_step}` | ProgressTracker, MetricsHandler |
| **WorkflowCompleted** | WorkflowOrchestrator.complete() | `{document_id, workflow_type, created_children}` | DocumentMarkedComplete, NotificationHandler |
| **WorkflowFailed** | WorkflowOrchestrator.fail() | `{document_id, step_id, error}` | ErrorHandler, NotificationHandler |

### Consistency Check Events

| Event | Trigger | Payload | Subscribers |
|-------|---------|---------|-------------|
| **ConsistencyCheckTriggered** | DocumentService.trigger_consistency_check() | `{changed_document_id, affected_document_ids[], check_type}` | NotificationHandler, MetricsHandler |
| **DocumentReviewed** | User marks document as reviewed | `{document_id, reviewed_by, review_notes}` | ConsistencyCheckClearer |

### Conversation Events

| Event | Trigger | Payload | Subscribers |
|-------|---------|---------|-------------|
| **ConversationStarted** | ConversationChainService.create_chain() | `{document_id, user_id, started_at}` | MetricsHandler |
| **MessageSent** | ConversationChainService.send() | `{conversation_id, role='user', content}` | ConversationLogger |
| **MessageReceived** | ConversationChainService.receive() | `{conversation_id, role='assistant', content, tokens}` | ConversationMetricRecorder |
| **ConversationEnded** | ConversationChainService.end() | `{conversation_id, ended_at, total_turns}` | MetricsHandler |

### Embedding Events

| Event | Trigger | Payload | Subscribers |
|-------|---------|---------|-------------|
| **DocumentEmbedded** | EmbeddingService.embed_document() | `{document_id, chunk_count, model}` | MetricsHandler |
| **EmbeddingUpdated** | Document content changed | `{document_id, old_embedding_ids, new_embedding_ids}` | SemanticSearchIndexer |

---

## Service Definitions

### DocumentService (Domain Service - Main External Interface)

**Purpose**: Unified API for ALL document and relationship operations

**Responsibilities**:
- **Document CRUD**: Create, read, update, delete documents
- **Relationship Management**: Create/delete parent-child and context relationships
- **Hierarchy Traversal**: Navigate ancestors and descendants
- **Breadcrumb Generation**: Build navigation paths
- **Context Aggregation**: Retrieve parent context + optional context providers
- **Ripple Effect**: Mark descendants for review when parent changes
- **Validation**: Enforce all business rules (circular dependencies, allowed types)

**Document CRUD Methods**:
- `create_document(user_id, document_type, title, content, parent_id=None)` → Document
- `get_document(document_id)` → Optional[Document]
- `update_document(document_id, title=None, content=None, metadata=None)` → Document
- `delete_document(document_id, cascade=False)` → bool
- `list_documents(user_id=None, document_type=None, status=None)` → List[Document]

**Relationship Management Methods**:
- `create_parent_child_relationship(parent_id, child_id)` → DocumentRelationship
  - Validates: parent type in child's allowed_parent_types (from DocumentType config)
  - Validates: no circular dependencies (recursive CTE check)
  - Validates: no self-reference

- `create_context_relationship(provider_id, consumer_id)` → DocumentRelationship
  - Validates: provider type in consumer's allowed_context_providers (from DocumentType config)
  - Note: Context relationships do NOT check for circular dependencies (optional cross-hierarchy links)

- `delete_relationship(relationship_id)` → bool

- `get_relationships_by_parent(parent_id)` → List[DocumentRelationship]

- `get_relationships_by_child(child_id)` → List[DocumentRelationship]

**Hierarchy Traversal Methods**:
- `get_ancestors(document_id, max_depth=10)` → List[Tuple[Document, str, int]]
  - Returns: List of (document, relationship_type, depth) tuples
  - Depth=1 is immediate parent, depth=2 is grandparent, etc.
  - Ordered from immediate parent to root

- `get_descendants(document_id, max_depth=None)` → List[Tuple[Document, str, int]]
  - Returns: List of (document, relationship_type, depth) tuples
  - Depth=1 is immediate children, depth=2 is grandchildren, etc.
  - Breadth-first order

**Navigation Methods**:
- `get_breadcrumb(document_id, separator=' > ', include_ids=False)` → str
  - Example: "Vision > Feature F1 > Epic F1-E1 > US-F1-E1-S1"

- `get_breadcrumb_with_details(document_id)` → List[Dict[str, Any]]
  - Returns: `[{id, title, document_type, relationship_type}, ...]`
  - Useful for rendering clickable breadcrumb links

**Context Aggregation Methods**:
- `get_parent_context(document_id, max_chars_per_parent=2000)` → str
  - Retrieves ALL ancestor documents
  - Returns formatted markdown with parent context
  - Always included in LLM prompts

- `get_context_providers(document_id)` → List[Document]
  - Retrieves all context provider documents
  - Based on context relationships (not parent-child)
  - Optional context (configured per document type)

- `get_unified_context(document_id, include_providers=True)` → dict
  - Returns: `{parent_context, context_providers, breadcrumb, document}`
  - Complete context for RAG prompts

**Consistency Check Methods** (RAG-Powered Impact Analysis):
- `trigger_consistency_check(document_id)` → List[UUID]
  - **RAG-powered search** to identify ALL documents affected by change (not just descendants!)
  - Uses semantic search + graph traversal to find impacted documents
  - Sets `metadata.needs_review = true` on affected documents
  - Sets `metadata.changed_reference = {source_document_id, changed_at, impact_type}`
  - Returns list of affected document IDs
  - **Key Innovation**: Can mark documents anywhere in graph (cross-hierarchy), not just parent→child

- `mark_descendants_for_review(document_id, max_depth=None)` → List[UUID]
  - **Legacy method**: Simple hierarchy-based marking (parent → descendants)
  - Used for workflows that only need hierarchical propagation
  - Faster than full RAG consistency check

- `clear_review_flag(document_id)` → bool
  - Clears `needs_review` flag after user review

**Private Validation Methods**:
- `_is_parent_child_allowed(parent_type, child_type)` → bool
  - Checks DocumentType.parent_types configuration

- `_is_context_relationship_allowed(provider_type, consumer_type)` → bool
  - Checks DocumentType.context_relationship_rules configuration

- `_creates_circular_dependency(parent_id, child_id)` → bool
  - Recursive CTE check for parent-child relationships only
  - NOT checked for context relationships

**Design Patterns**:
- **Facade Pattern**: Unified interface hiding complexity of relationships
- **Domain Service**: Orchestrates Document and DocumentRelationship aggregates
- **Knowledge/Operational Separation**: Validation rules from DocumentType (knowledge), execution in DocumentService (operational)

**Note**: RelationshipService responsibilities moved to DocumentService for unified external interface

---

### ConversationChainServiceWithTracking (Domain Service + Infrastructure)

**Purpose**: Manage AI conversations with token tracking and resilience

**Responsibilities**:
- Create LangChain conversation chains with PostgreSQL memory
- Stream AI responses to client
- Track token usage per turn
- Retry on transient failures (rate limits, timeouts)
- Circuit breaker on persistent failures
- Record conversation metrics

**Key Methods**:
- `create_chain(conversation_id)` → ConversationChain
- `stream_response(conversation_id, user_message)` → AsyncIterator[str]
- `invoke_with_tracking(conversation_id, user_message)` → str
- `get_conversation_history(conversation_id)` → List[dict]

**Private Methods**:
- `_record_metric(conversation_id, prompt_tokens, completion_tokens, ...)` → None
- `_invoke_with_retry(chain, message, correlation_id)` → dict

**Retry Configuration**:
- Retry on: RateLimitError, APIError, httpx.TimeoutException
- Stop after: 3 attempts
- Backoff: Exponential (1s multiplier, min 4s, max 10s)

**Circuit Breaker Configuration**:
- Fail threshold: 5 consecutive failures
- Reset timeout: 60 seconds

**Design Pattern**: Domain Service + Adapter (wraps LangChain infrastructure)

---

### EmbeddingService (Domain Service)

**Purpose**: Generate OpenAI embeddings with internal chunking

**Responsibilities**:
- Chunk large documents (500 tokens, 50 overlap)
- Generate embeddings via OpenAI API
- Retry on rate limits
- Return chunk-embedding pairs

**Key Methods**:
- `embed_text(text)` → List[float] (single embedding, no chunking)
- `embed_document(text)` → List[Tuple[str, List[float]]] (chunks + embeddings)
- `get_chunk_config()` → dict
- `get_model_info()` → dict

**Private Methods**:
- `_chunk_text(text)` → List[str]

**Retry Configuration**:
- Retry on: RateLimitError, APIError
- Stop after: 3 attempts
- Backoff: Exponential (1s multiplier, min 4s, max 10s)

**Design Pattern**: Domain Service (encapsulates chunking strategy)

---

### WorkflowOrchestratorService (Proposed Domain Service)

**Purpose**: Execute multi-step workflows with state management

**Responsibilities**:
- Load workflow definition from DocumentType
- Track current workflow step
- Execute step logic (ask questions, validate input, update document)
- Advance to next step or repeat current step
- Trigger actions (create child documents, publish, sync to issues)
- Handle errors and retries

**Proposed Methods**:
- `start_workflow(document_id, workflow_type)` → WorkflowExecution
- `process_user_input(execution_id, user_message)` → WorkflowStepResult
- `advance_step(execution_id)` → WorkflowStepResult
- `complete_workflow(execution_id)` → Document
- `rollback_workflow(execution_id)` → None

**State Machine** (example for Vision Workflow):
```
INIT → DEFINE_VISION_STATEMENT → DEFINE_OBJECTIVES → IDENTIFY_USERS
     → DEFINE_SUCCESS_METRICS → DERIVE_FEATURES → ITERATE_FEATURES
     → CREATE_FEATURE_DOCS → COMPLETE
```

**Design Pattern**: State Machine + Command Pattern

---

## Proposed Repository Interfaces

### DocumentRepository

```python
class DocumentRepository:
    def find_by_id(self, id: UUID) -> Optional[Document]
    def find_by_user(self, user_id: UUID) -> List[Document]
    def find_by_type(self, document_type: str) -> List[Document]
    def find_by_status(self, status: str) -> List[Document]
    def find_stale_documents(self) -> List[Document]
    def save(self, document: Document) -> Document
    def delete(self, document: Document) -> None
    def exists(self, id: UUID) -> bool
```

### RelationshipRepository

```python
class RelationshipRepository:
    def find_by_id(self, id: UUID) -> Optional[DocumentRelationship]
    def find_by_parent(self, parent_id: UUID) -> List[DocumentRelationship]
    def find_by_child(self, child_id: UUID) -> List[DocumentRelationship]
    def save(self, relationship: DocumentRelationship) -> DocumentRelationship
    def delete(self, relationship: DocumentRelationship) -> None
    def find_ancestors(self, document_id: UUID, max_depth: int) -> List[Tuple[Document, str, int]]
    def find_descendants(self, document_id: UUID, max_depth: int) -> List[Tuple[Document, str, int]]
```

### ConversationRepository

```python
class ConversationRepository:
    def find_by_id(self, id: UUID) -> Optional[Conversation]
    def find_by_document(self, document_id: UUID) -> Optional[Conversation]
    def find_by_user(self, user_id: UUID) -> List[Conversation]
    def save(self, conversation: Conversation) -> Conversation
    def delete(self, conversation: Conversation) -> None
```

---

## Resolved Questions (Iteration 2)

### Confirmed Decisions

1. **Workflows are JSONB-Driven** ✅
   - Decision: All workflows configured in DocumentType.workflow_steps JSONB
   - Export: Configurations exported to `resources/configuration/{type_name}-v{version}.json`
   - Development: LLM assistant edits JSONB in database
   - Production: Application loads from file (immutable, no runtime updates)
   - No code changes needed for new workflows

2. **Context Relationships - Many-to-Many** ✅
   - Decision: Documents can consume context from multiple providers
   - Parent hierarchy context: Always included
   - Optional context: From context relationships (cross-hierarchy)
   - Configuration: DocumentType.context_relationship_rules defines allowed provider types
   - Operational: DocumentService manages concrete relationships
   - Strength metadata: Future enhancement, NOT implemented in MVP

3. **Relationship Management Consolidated in DocumentService** ✅
   - Decision: RelationshipService responsibilities moved to DocumentService
   - Rationale: DocumentService is main external interface for all document operations
   - DocumentService now handles: CRUD, relationships, hierarchy, context, consistency checks

4. **Configuration is CORE DOMAIN** ✅
   - Decision: Configuration Context is CORE DOMAIN (competitive advantage)
   - Rationale: JSONB-driven workflows + LLM assistant editing = secret sauce
   - Strategic importance: What competitors cannot easily replicate
   - Packaged with deployment (no export step needed)

5. **Critic Workflow is NOT Separate Context** ✅
   - Decision: Critic is a workflow in Workflow Orchestration context
   - Writes to document_evaluations table (part of operational data)
   - Not a separate bounded context (same as Publish, Issue Sync workflows)

6. **RAG-Powered Consistency Check** ✅
   - Decision: Consistency checks use RAG (semantic search + graph traversal)
   - Competitive advantage: Finds affected documents anywhere in graph (not just parent→child)
   - Impact types: hierarchical, contextual, semantic
   - Legacy method available for simple hierarchy-only cases

7. **Prompt Rendering in Conversation Context** ✅
   - Decision: PromptRenderingService moved to Conversation context
   - Rationale: Prompt rendering is part of conversation flow, not configuration

8. **Testing Strategy vs. Testing Plan** ✅
   - Testing Strategy (feature-level): Meta document defining approach (pyramid, tools, coverage targets)
   - Testing Plan (epic-level): Concrete test cases (unit tests, integration tests, E2E scenarios)
   - Strategy is parent of Plan (hierarchical relationship)

## Remaining Open Questions

### Document Types

1. **Research Report & Business Context Workflows**: Should these have multi-turn workflows, or are they manually authored?
   - **Hypothesis**: Manually authored (no workflow steps)
   - **Next Step**: Confirm with user

2. **Domain Model Versioning**: Should domain model be versioned separately from documents, or is it a document itself?
   - **Hypothesis**: Domain model is a document (document_type="domain_model")
   - **Next Step**: Confirm with user

### Workflows

3. **Workflow Trigger Configuration**: How are sync/publish/issue-sync workflow triggers defined?
   - **Hypothesis**: JSONB config: `{trigger_type: "event", event: "DocumentUpdated", conditions: {...}}`
   - **Next Step**: Design trigger configuration schema

4. **Critic Workflow Scheduling**: On-demand only, or also scheduled (daily, weekly)?
   - **Hypothesis**: Both on-demand (admin action) and scheduled (cron-based)
   - **Next Step**: Confirm requirements

### System Prompts

5. **Prompt A/B Testing**: How is prompt versioning and A/B testing implemented? Separate prompts table?
    - **Status**: Future enhancement (not MVP)
    - **Next Step**: Document in future enhancements section

6. **Prompt Composition**: Can prompts be composed from reusable fragments?
    - **Status**: Future enhancement (not MVP)
    - **Next Step**: Document in future enhancements section

### RAG Context

7. **Context Size Limits**: What's the maximum context size before truncation?
    - **Hypothesis**: 8K tokens max, preserve headers + first/last paragraphs per parent
    - **Next Step**: Confirm token budget with user

8. **Context Caching**: Should aggregated context be cached?
    - **Hypothesis**: Redis cache with TTL=5min, invalidate on DocumentUpdated event
    - **Next Step**: Discuss caching strategy with user

9. **Vector Search Integration**: When does semantic search replace/augment hierarchical context retrieval?
    - **Hypothesis**: Hybrid approach - hierarchical context (mandatory) + semantic search (optional related docs)
    - **Next Step**: Confirm RAG strategy with user

### Domain Events

10. **Event Persistence**: Should domain events be persisted for audit trail?
    - **Hypothesis**: Yes, domain_events table {event_type, payload, timestamp, aggregate_id}
    - **Next Step**: Confirm audit requirements with user

11. **Event Ordering**: Do events need guaranteed ordering (FIFO queue)?
    - **Hypothesis**: Yes for same document (document_id → partition key)
    - **Next Step**: Confirm with user

12. **Event Replay**: Should the system support event replay for rebuilding state?
    - **Status**: Future enhancement (not MVP)
    - **Next Step**: Document in future enhancements section

---

## Next Steps for Iteration

1. **User Review**: Present domain model to user for feedback
2. **Clarify Open Questions**: Ask 3-5 clarifying questions (next iteration)
3. **Refine Model**: Update based on user answers
4. **Implementation Plan**: Prioritize missing patterns (repositories, domain events, workflows)
5. **Iterate**: Repeat refinement process

---

**Document Metadata**

**Version**: 3.0 (Draft - Iteration 3)
**Created**: 2025-10-02
**Updated**: 2025-10-02 (Iteration 3)
**Author**: Claude Code (LLM Agent)
**Status**: Ready for User Review

**Changelog - Version 3.0** (Critical Corrections):
- **Configuration is CORE DOMAIN** (competitive advantage, secret sauce)
- **RAG-Powered Consistency Check**: Finds affected documents anywhere in graph (not just parent→child)
- **Removed Critic as Separate Context**: Critic is a workflow, writes to document_evaluations table
- **PromptRenderingService moved to Conversation Context** (not Configuration)
- **Removed Configuration Export**: Files packaged with deployment (no export step)
- **Updated 6 Bounded Contexts** (was 7): Document Management, Configuration (CORE), Workflow Orchestration, Conversation, Embedding, User & Access
- **Consistency Check replaces Ripple Effect**: RAG-powered impact analysis across entire graph
- Updated all domain events: ConsistencyCheckTriggered, DocumentEvaluationCompleted
- Updated DocumentService with RAG-powered consistency check methods
- Resolved 8 major architectural decisions

**Related Documents**:
- `domain-model-index.md` - Domain concepts from wiki
- `domain-model-catalogue.md` - Existing implementation catalogue
- `wiki/vision.md` - System vision
- `wiki/meta.md` - Meta-analysis of development methodology

🤖 **Generated with [Claude Code](https://claude.com/claude-code)**

**Co-Authored-By:** Claude <noreply@anthropic.com>
