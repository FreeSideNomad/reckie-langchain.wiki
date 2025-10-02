# Domain Model Catalogue - Existing Implementation

**Purpose**: Catalogue existing entities, services, repositories, and patterns in the codebase.

**Date**: 2025-10-02
**Status**: Draft

---

## Bounded Contexts (Inferred)

### 1. Document Management Context

**Purpose**: Core domain for hierarchical document management and relationships

**Entities**: Document, DocumentRelationship, DocumentVersion, DocumentEmbedding

**Services**: RelationshipService

**Repositories**: Implicit (SQLAlchemy ORM)

### 2. Configuration Context

**Purpose**: System configuration for document types, workflows, and prompts

**Entities**: DocumentType

**Services**: (Not yet implemented)

**Repositories**: Implicit (SQLAlchemy ORM)

### 3. User & Access Context

**Purpose**: User management, authentication, and authorization

**Entities**: User

**Services**: (Not yet implemented - authentication pending)

**Repositories**: Implicit (SQLAlchemy ORM)

### 4. Conversation Context

**Purpose**: AI conversation management and tracking

**Entities**: Conversation, ConversationMetric

**Services**: ConversationChainService, ConversationChainServiceWithTracking, ChatService, EmbeddingService

**Repositories**: Implicit (SQLAlchemy ORM)

---

## Entities (Aggregates & Entities)

### Document (Aggregate Root)

**File**: `src/database/models/document.py`

**Table**: `documents`

**Purpose**: Central entity storing all document types with hierarchical relationships

**Attributes**:
- `id` (UUID, PK): Primary key
- `user_id` (UUID, FK → users): Document owner
- `document_type` (String, FK → document_types): Document type
- `title` (String): User-friendly title
- `content_markdown` (Text, nullable): AI-generated markdown content
- `domain_model` (JSONB): Structured YAML domain model
- `doc_metadata` (JSONB): Tags, priority, story_points, etc.
- `version` (Integer): Version number (incremented on changes)
- `status` (String): Lifecycle status (draft, in_progress, complete, stale)
- `created_at`, `updated_at` (Timestamps): Audit fields
- `created_by`, `updated_by` (UUID, FK → users): Audit users

**Relationships**:
- `user`: Many-to-one with User
- `type`: Many-to-one with DocumentType
- `parent_relationships`: One-to-many with DocumentRelationship (as child)
- `child_relationships`: One-to-many with DocumentRelationship (as parent)
- `conversations`: One-to-many with Conversation
- `versions`: One-to-many with DocumentVersion
- `embeddings`: One-to-many with DocumentEmbedding

**Invariants**:
- `status` must be in: draft, in_progress, complete, stale
- `version` must be >= 1
- Cannot be deleted if has children (enforced by cascade rules)

**Methods**:
- `get_metadata_value(key, default)`: Get metadata from JSONB
- `set_metadata_value(key, value)`: Set metadata in JSONB
- `get_domain_model_value(key, default)`: Get domain model value
- `is_complete()`: Check if status == "complete"
- `is_draft()`: Check if status == "draft"
- `mark_complete()`: Set status to "complete"
- `mark_stale()`: Set status to "stale" (parent changed)
- `increment_version()`: Increment version number

**Aggregate Members**:
- DocumentVersion (Entity within aggregate)
- DocumentEmbedding (Entity within aggregate)
- DocumentRelationship (Entity connecting aggregates)

### DocumentType (Aggregate Root)

**File**: `src/database/models/document_type.py`

**Table**: `document_types`

**Purpose**: Configuration for document types (system prompts, workflows, allowed parents)

**Attributes**:
- `id` (Integer, PK, auto-increment): Primary key
- `type_name` (String, unique): Document type name (e.g., "vision_document")
- `system_prompt` (Text): AI system prompt for conversations
- `workflow_steps` (JSONB): Array of workflow step definitions
- `parent_types` (JSONB): Array of allowed parent document types
- `allowed_personas` (JSONB): Array of personas that can create this type
- `config` (JSONB): Additional type-specific configuration
- `created_at`, `updated_at` (Timestamps)

**Relationships**:
- `documents`: One-to-many with Document

**Invariants**:
- `type_name` must be lowercase with underscores only
- `workflow_steps` must be a list

**Methods**:
- `workflow_step_count` (property): Number of steps in workflow
- `parent_type_list` (property): List of allowed parent types
- `allowed_persona_list` (property): List of allowed personas
- `get_workflow_step(step_id)`: Get specific workflow step by ID
- `is_parent_allowed(parent_type_name)`: Check if parent type is allowed
- `is_persona_allowed(persona)`: Check if persona can create this type

**Value Objects** (embedded in JSONB):
- WorkflowStep: `{step_id, description, question_count, context_from, next_step, repeat_until, action, validation}`
- ParentType: String
- Persona: String

### DocumentRelationship (Entity)

**File**: `src/database/models/document_relationship.py`

**Table**: `document_relationships`

**Purpose**: Tracks hierarchical and other relationships between documents

**Attributes**:
- `id` (UUID, PK): Primary key
- `parent_id` (UUID, FK → documents): Parent document
- `child_id` (UUID, FK → documents): Child document
- `relationship_type` (String): Type (parent_child, reference, derived_from)
- `created_at` (Timestamp)

**Relationships**:
- `parent`: Many-to-one with Document
- `child`: Many-to-one with Document

**Constraints**:
- Unique constraint: (parent_id, child_id)
- Check constraint: parent_id != child_id (no self-reference)

**Invariants**:
- `relationship_type` must be in: parent_child, reference, derived_from
- No circular dependencies (enforced by RelationshipService)
- Parent document type must be in child's allowed parent types

### User (Aggregate Root)

**File**: `src/database/models/user.py`

**Table**: `users`

**Purpose**: User authentication and authorization

**Attributes**:
- `id` (UUID, PK): Primary key
- `username` (String, unique): Login username
- `email` (String, unique): Email address (always lowercase)
- `password_hash` (String): Hashed password (bcrypt)
- `role` (String): User role (user, admin, qa_lead, ddd_designer)
- `created_at`, `updated_at` (Timestamps)

**Relationships**:
- `documents`: One-to-many with Document
- `conversations`: One-to-many with Conversation

**Invariants**:
- `email` must contain "@" and valid domain
- `email` always stored in lowercase (event listener enforces)
- `role` must be in: user, admin, qa_lead, ddd_designer

**Methods**:
- `validate_email(email)`: Validate email format
- `validate_role(role)`: Validate role is allowed

### Conversation (Entity)

**File**: `src/database/models/conversation.py`

**Table**: `conversations`

**Purpose**: AI conversation history per document

**Attributes** (inferred from ConversationChainService):
- `id` (UUID, PK)
- `document_id` (UUID, FK → documents)
- `user_id` (UUID, FK → users)
- `messages` (JSONB): Array of message objects `[{role, content}, ...]`
- `state` (JSONB): Workflow state `{current_step, turn_count, started_at, last_activity_at}`
- `created_at`, `updated_at` (Timestamps)

**Relationships**:
- `document`: Many-to-one with Document
- `user`: Many-to-one with User

### ConversationMetric (Entity)

**File**: `src/database/models/conversation_metric.py`

**Table**: `conversation_metrics`

**Purpose**: Token usage and performance tracking per conversation turn

**Attributes**:
- `id` (UUID, PK)
- `conversation_id` (UUID, FK → conversations)
- `prompt_tokens` (Integer): Input tokens
- `completion_tokens` (Integer): Output tokens
- `total_tokens` (Integer): Sum of prompt + completion
- `model` (String): Model used (e.g., "gpt-4-turbo")
- `created_at` (Timestamp)
- `correlation_id` (UUID, nullable): Tracing correlation ID
- `duration_ms` (Integer, nullable): Request duration
- `error_occurred` (Boolean): Whether error happened
- `error_message` (Text, nullable): Error details

**Methods**:
- `has_error` (property): Returns `error_occurred`
- `to_dict()`: Convert to dictionary for serialization

**Invariants**:
- Records facts (model, tokens) NOT costs (calculation in analytics layer)

### DocumentVersion (Entity - Not Yet Implemented)

**File**: `src/database/models/document_version.py`

**Table**: `document_versions` (inferred)

**Purpose**: Version history snapshots for documents

**Attributes** (inferred):
- `id` (UUID, PK)
- `document_id` (UUID, FK → documents)
- `version` (Integer): Version number
- `content_markdown` (Text): Snapshot of markdown content
- `domain_model` (JSONB): Snapshot of domain model
- `created_at` (Timestamp)
- `created_by` (UUID, FK → users)

**Relationships**:
- `document`: Many-to-one with Document

### DocumentEmbedding (Entity)

**File**: `src/database/models/document_embedding.py`

**Table**: `document_embeddings` (inferred)

**Purpose**: Vector embeddings for RAG semantic search

**Attributes** (inferred):
- `id` (UUID, PK)
- `document_id` (UUID, FK → documents)
- `chunk_text` (Text): Text chunk that was embedded
- `chunk_index` (Integer): Position in document
- `embedding` (Vector): pgvector embedding (1536 dimensions for text-embedding-3-small)
- `model` (String): Embedding model used
- `created_at` (Timestamp)

**Relationships**:
- `document`: Many-to-one with Document

---

## Value Objects

### DocumentStatus (Enum-like String)

**Values**: draft, in_progress, complete, stale

**Purpose**: Lifecycle status of documents

**Usage**: Document.status

### RelationshipType (Enum-like String)

**Values**: parent_child, reference, derived_from

**Purpose**: Type of relationship between documents

**Usage**: DocumentRelationship.relationship_type

### UserRole (Enum-like String)

**Values**: user, admin, qa_lead, ddd_designer

**Purpose**: User authorization role

**Usage**: User.role

### WorkflowStep (JSONB Value Object)

**Structure**:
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

**Purpose**: Configuration for a single workflow step

**Usage**: DocumentType.workflow_steps (array of WorkflowStep)

---

## Services (Domain Services)

### RelationshipService

**File**: `src/services/relationship_service.py`

**Purpose**: Manage document relationships with validation and hierarchy traversal

**Constructor**:
- `__init__(db: Session)`: Initialize with database session

**Methods**:

#### Relationship CRUD
- `create_relationship(parent_id, child_id, relationship_type='parent_child')` → DocumentRelationship
  - Validates documents exist, no self-reference, no circular dependency, allowed parent type
  - Creates relationship in database
  - Raises ValueError if validation fails

- `get_relationship(relationship_id)` → Optional[DocumentRelationship]
  - Fetch relationship by ID

- `get_relationships_by_parent(parent_id)` → List[DocumentRelationship]
  - Get all relationships where document is parent

- `get_relationships_by_child(child_id)` → List[DocumentRelationship]
  - Get all relationships where document is child

- `update_relationship_type(relationship_id, new_type)` → DocumentRelationship
  - Update relationship type

- `delete_relationship(relationship_id)` → bool
  - Delete relationship by ID

- `create_bulk_relationships(relationships: List[dict])` → List[DocumentRelationship]
  - Create multiple relationships in transaction
  - All-or-nothing validation

#### Hierarchy Traversal
- `get_ancestors(document_id, max_depth=10)` → List[Tuple[Document, str, int]]
  - Recursive CTE query to get all ancestors
  - Returns list of (Document, relationship_type, depth) tuples
  - Depth=1 is immediate parent, depth=2 is grandparent, etc.
  - Ordered from immediate parent to root

- `get_descendants(document_id, max_depth=None)` → List[Tuple[Document, str, int]]
  - Recursive CTE query to get all descendants
  - Returns list of (Document, relationship_type, depth) tuples
  - Depth=1 is immediate children, depth=2 is grandchildren, etc.
  - Breadth-first order

#### Navigation & Context
- `get_breadcrumb(document_id, separator=' > ', include_ids=False)` → str
  - Generate breadcrumb path from root to document
  - Example: "Vision > Feature F1 > Epic F1-E1 > US-F1-E1-S1"

- `get_breadcrumb_with_details(document_id)` → List[Dict[str, Any]]
  - Breadcrumb with full document details for clickable links
  - Returns list of dicts: `{id, title, document_type, relationship_type}`

- `get_parent_context(document_id, max_chars_per_parent=2000)` → str
  - **RAG Context Aggregation**: Retrieve all ancestor content for LLM prompts
  - Returns formatted markdown with parent context
  - Example output:
    ```markdown
    # Parent Context

    ## vision_document: Product Roadmap 2024
    Our vision is to...

    ## feature_document: User Authentication
    This feature will provide...

    ## epic_document: Social Login
    Users should be able to...
    ```

#### Ripple Effect
- `mark_descendants_for_review(document_id, max_depth=None)` → List[UUID]
  - Mark all descendants when parent changes
  - Sets `doc_metadata.needs_review = true`
  - Sets `doc_metadata.parent_changed = {parent_id, changed_at, depth_from_changed}`
  - Returns list of marked document IDs
  - **IMPORTANT**: Uses `flag_modified(doc, 'doc_metadata')` to ensure SQLAlchemy detects JSONB changes

#### Private Validation Methods
- `_is_relationship_allowed(parent_type, child_type)` → bool
  - Check if parent type is in child's allowed parent types (from DocumentType config)

- `_creates_circular_dependency(parent_id, child_id)` → bool
  - Check if creating relationship would create cycle
  - Uses recursive CTE to find if parent_id is already descendant of child_id

**Design Notes**:
- SQLite compatibility: Converts UUIDs to strings without dashes for queries
- Uses recursive CTEs for efficient hierarchy traversal
- All validation done before database writes (fail fast)
- Bulk operations are transactional (all-or-nothing)

### ConversationChainService

**File**: `src/services/conversation_chain_service.py`

**Purpose**: Basic LangChain conversation management

**Constructor**:
- `__init__(db: Session, model='gpt-4-turbo', temperature=0.7, timeout=30)`

**Methods**:
- `create_chain(conversation_id)` → ConversationChain
  - Creates LangChain ConversationChain with PostgresChatMessageHistory
  - Memory window: last 10 messages

- `stream_response(conversation_id, user_message)` → AsyncIterator[str]
  - Send message and stream response tokens
  - Yields tokens as they arrive from OpenAI

- `invoke_with_tracking(conversation_id, user_message)` → str
  - Non-streaming invocation with full response

- `get_conversation_history(conversation_id)` → List[dict]
  - Retrieve conversation history as list of `{role, content}` dicts

### ConversationChainServiceWithTracking

**File**: `src/services/conversation_chain_service_with_tracking.py`

**Purpose**: Enhanced conversation service with token tracking and resilience

**Constructor**:
- `__init__(db: Session, model='gpt-4-turbo', temperature=0.7, timeout=30)`

**Methods**:
- Inherits all methods from ConversationChainService
- Adds token tracking via `get_openai_callback`
- Adds retry logic with exponential backoff (3 attempts: 4s, 8s, 16s)
- Adds circuit breaker pattern (fail after 5 errors, recover after 60s)
- Adds correlation IDs for tracing

**Retry Configuration**:
- Uses `tenacity` library
- Retry on: RateLimitError, APIError, httpx.TimeoutException
- Stop after 3 attempts
- Wait exponential: 1s multiplier, min 4s, max 10s

**Circuit Breaker Configuration**:
- Uses `pybreaker` library
- Fail threshold: 5 consecutive failures
- Reset timeout: 60 seconds

**Token Tracking**:
- Records `prompt_tokens`, `completion_tokens`, `total_tokens`
- Records `model` name
- Records `duration_ms` (request duration)
- Records `error_occurred`, `error_message` if failed
- Saves to `conversation_metrics` table via `_record_metric()`

### EmbeddingService

**File**: `src/services/embedding_service.py`

**Purpose**: OpenAI embedding generation with internal chunking

**Constructor**:
- `__init__(model='text-embedding-3-small', chunk_size=500, chunk_overlap=50)`

**Methods**:
- `embed_text(text)` → List[float]
  - Generate embedding for single short text (no chunking)
  - Use for: queries, sentences, metadata
  - Returns: 1536-dimensional vector (text-embedding-3-small)

- `embed_document(text)` → List[Tuple[str, List[float]]]
  - Generate embeddings for full document (handles chunking internally)
  - Returns list of (chunk_text, embedding_vector) tuples
  - **Chunking is private implementation detail** - caller doesn't need to know

- `get_chunk_config()` → dict
  - Returns `{chunk_size, chunk_overlap}` for debugging

- `get_model_info()` → dict
  - Returns `{model, dimension}` (text-embedding-3-small = 1536 dim)

**Private Methods**:
- `_chunk_text(text)` → List[str]
  - Internal chunking using RecursiveCharacterTextSplitter
  - Chunk size: 500 characters (default)
  - Chunk overlap: 50 characters (default)
  - Separators: `["\n\n", "\n", ". ", " ", ""]`

**Retry Logic**:
- `embed_document()` decorated with @retry
- Stop after 3 attempts
- Exponential backoff (multiplier=1, min=4s, max=10s)
- Retry on: RateLimitError, APIError

**Design Notes**:
- Chunking encapsulated inside service (callers don't manage chunks)
- Simple public API: `embed_text()` vs `embed_document()`
- Reads OPENAI_API_KEY from environment automatically (via OpenAIEmbeddings)

### ChatService (Inferred - Not Yet Examined)

**File**: `src/services/chat_service.py`

**Purpose**: High-level chat interface (likely wraps ConversationChainServiceWithTracking)

---

## Repositories (Implicit via SQLAlchemy ORM)

**Pattern**: Active Record pattern via SQLAlchemy ORM

**Repositories** (implicit, accessed via `db.query(Model)`):
- DocumentRepository: `db.query(Document)`
- DocumentTypeRepository: `db.query(DocumentType)`
- DocumentRelationshipRepository: `db.query(DocumentRelationship)`
- UserRepository: `db.query(User)`
- ConversationRepository: `db.query(Conversation)`
- ConversationMetricRepository: `db.query(ConversationMetric)`

**Session Management**:
- Dependency injection via `get_db()` in `src/api/dependencies.py`
- Session scope: per-request
- Automatic rollback on exception

**Queries**:
- Simple queries: `db.query(Model).filter(...).first()`
- Recursive CTEs: `db.execute(text("WITH RECURSIVE ..."))` (RelationshipService)

---

## Tactical Patterns (DDD)

### 1. Aggregates

**Document Aggregate**:
- Root: Document
- Members: DocumentVersion, DocumentEmbedding
- Invariants enforced by Document entity
- Cascade rules: delete-orphan on versions and embeddings

**DocumentType Aggregate**:
- Root: DocumentType
- Members: None (references via FK, not owned)
- Invariants: type_name format, workflow_steps structure

**User Aggregate**:
- Root: User
- Members: None (documents and conversations referenced, not owned)
- Invariants: email format, role validation

### 2. Factories

**Not Yet Implemented**:
- DocumentFactory (proposed): Create documents with validation
- RelationshipFactory (proposed): Create relationships with validation

**Current Pattern**: Direct entity construction with service-layer validation

### 3. Domain Services

**RelationshipService** (pure domain service):
- Orchestrates relationship creation with multi-step validation
- Enforces invariants across multiple aggregates
- No business logic in entities - logic lives in service

**ConversationChainServiceWithTracking** (domain service + infrastructure):
- Orchestrates AI conversation with tracking
- Uses external infrastructure (OpenAI, PostgreSQL memory)
- Domain logic: retry, circuit breaker, token tracking

### 4. Repositories

**Current Pattern**: Implicit via SQLAlchemy Session

**Future Pattern**: Explicit Repository classes with methods like:
- `DocumentRepository.find_by_id(id)`
- `DocumentRepository.find_ancestors(id)`
- `DocumentRepository.find_by_status(status)`

### 5. Value Objects

**Implemented as JSONB or Enums**:
- WorkflowStep (JSONB)
- Metadata (JSONB)
- DomainModel (JSONB)
- Status, Role, RelationshipType (string enums)

**Not Yet Value Objects**:
- Breadcrumb (returns string, could be VO)
- Correlation ID (UUID, could be VO)

### 6. Domain Events

**Not Yet Implemented**:
- DocumentCreated event
- DocumentUpdated event
- RelationshipCreated event
- RippleEffectTriggered event

**Current Pattern**: Direct method calls (synchronous)

**Future Pattern**: Event-driven architecture with event bus

---

## Strategic Patterns (DDD)

### 1. Bounded Contexts

**Identified Contexts**:
1. **Document Management**: Documents, relationships, versions
2. **Configuration**: Document types, workflows, prompts
3. **User & Access**: Users, authentication, authorization
4. **Conversation**: AI conversations, metrics, history

**Context Boundaries** (implicit):
- Contexts communicate via shared FKs (documents.user_id, documents.document_type)
- No anti-corruption layers yet
- No context map defined

### 2. Ubiquitous Language

**Terms Used Consistently**:
- Document (not "Content", "Artifact", "Page")
- Relationship (not "Link", "Connection")
- Parent/Child (not "Source/Target", "From/To")
- Breadcrumb (not "Path", "Trail")
- Ripple Effect (not "Cascade", "Propagate")

**Terms Inconsistent**:
- Metadata vs. doc_metadata (model uses doc_metadata, domain uses metadata)
- Type vs. DocumentType (sometimes "type", sometimes "document_type")

### 3. Context Map

**Not Yet Defined**

**Proposed Relationships**:
- Document Management ↔ Configuration: **Customer-Supplier** (DM depends on Config)
- Document Management ↔ User & Access: **Shared Kernel** (both use User entity)
- Document Management ↔ Conversation: **Customer-Supplier** (Conversation depends on DM)

---

## Infrastructure Patterns

### 1. Database

**Technology**: PostgreSQL + pgvector

**Connection**: `src/database/connection.py` (SessionLocal factory)

**Base Model**: `src/database/base.py` (TimestampMixin)

**Migrations**: SQL scripts in `scripts/migrations/`

### 2. ORM

**Technology**: SQLAlchemy 2.0

**Patterns**:
- Mapped classes with type hints (`Mapped[str]`)
- Relationships with back_populates
- Hybrid properties (@hybrid_property)
- Validators (@validates)
- Event listeners (@event.listens_for)
- JSONB support with dialect-specific types

### 3. API Layer

**Technology**: FastAPI

**Entry Point**: `src/api/main.py`

**Routes**:
- `src/api/v1/routes/documents.py`: Document CRUD
- `src/api/v1/routes/relationships.py`: Relationship CRUD
- `src/api/v1/routes/chat.py`: Chat endpoints

**Models** (Pydantic):
- `src/api/v1/models/document.py`: DocumentCreate, DocumentResponse
- `src/api/v1/models/relationship.py`: RelationshipCreate, RelationshipResponse

**Dependencies**: `src/api/dependencies.py` (get_db injection)

### 4. AI Integration

**Technology**: LangChain + OpenAI

**Components**:
- ChatOpenAI (LLM client)
- PostgresChatMessageHistory (conversation memory)
- ConversationChain (orchestration)
- OpenAIEmbeddings (embedding generation)
- RecursiveCharacterTextSplitter (text chunking)

**Patterns**:
- Streaming responses (async generators)
- Callback-based token tracking (get_openai_callback)
- Retry with exponential backoff (tenacity)
- Circuit breaker (pybreaker)

### 5. Testing Infrastructure

**Technology**: pytest, Testcontainers

**Test Types**:
- Unit tests: Pure functions, business logic (67%)
- Integration tests: Service + SQLite (30%)
- E2E tests: Full stack + PostgreSQL + pgvector via Testcontainers (3%)

**Fixtures**:
- `tests/e2e/conftest.py`: PostgreSQL container fixtures
- Session-scoped container for performance
- Transaction rollback for test isolation

**Mock Adapters** (for offline testing):
- `src/testing/mock_adapters/chat.py`: Mock ChatOpenAI
- `src/testing/mock_adapters/embeddings.py`: Mock OpenAIEmbeddings
- `src/testing/mock_adapters/recording_wrapper.py`: Record/replay fixtures

---

## Missing Patterns (Gaps in Implementation)

### 1. Explicit Repositories

**Gap**: No repository abstraction layer

**Current**: Direct SQLAlchemy queries in services

**Proposed**: Repository classes like:
```python
class DocumentRepository:
    def find_by_id(self, id: UUID) -> Optional[Document]
    def find_by_user(self, user_id: UUID) -> List[Document]
    def find_by_type(self, document_type: str) -> List[Document]
    def save(self, document: Document) -> Document
```

### 2. Domain Events

**Gap**: No event-driven architecture

**Current**: Direct method calls (synchronous)

**Proposed**: Event bus with subscribers
```python
class DomainEventBus:
    def publish(self, event: DomainEvent)
    def subscribe(self, event_type: str, handler: Callable)
```

### 3. Specifications Pattern

**Gap**: No reusable query specifications

**Current**: Inline filter conditions

**Proposed**: Specification classes like:
```python
class DocumentsByTypeSpec:
    def __init__(self, document_type: str)
    def to_filter(self) -> ...
```

### 4. CQRS (Command Query Responsibility Segregation)

**Gap**: Same models for reads and writes

**Current**: Document model used for both CRUD and queries

**Proposed**: Separate read models for complex queries

### 5. Anti-Corruption Layers

**Gap**: No context boundaries protection

**Current**: Bounded contexts share entities directly

**Proposed**: ACL between contexts (e.g., ConversationAdapter for Document Management → Conversation communication)

### 6. Saga Pattern (for Multi-Step Workflows)

**Gap**: No workflow orchestration pattern

**Current**: Sequential steps in service methods

**Proposed**: Saga orchestrator for complex workflows (e.g., Vision Workflow with feature derivation)

---

## Naming Conventions

### Database Tables

**Pattern**: Plural, lowercase with underscores

**Examples**: `documents`, `document_types`, `document_relationships`, `users`, `conversations`, `conversation_metrics`

### Entities (ORM Models)

**Pattern**: Singular, PascalCase

**Examples**: `Document`, `DocumentType`, `DocumentRelationship`, `User`, `Conversation`, `ConversationMetric`

### Services

**Pattern**: NounService, PascalCase

**Examples**: `RelationshipService`, `ConversationChainService`, `ConversationChainServiceWithTracking`, `EmbeddingService`, `ChatService`

### API Models (Pydantic)

**Pattern**: NounCreate/NounResponse, PascalCase

**Examples**: `DocumentCreate`, `DocumentResponse`, `RelationshipCreate`, `RelationshipResponse`

### Columns

**Pattern**: Snake_case

**Examples**: `document_type`, `parent_id`, `child_id`, `created_at`, `updated_at`, `doc_metadata`

---

## Design Principles Applied

### 1. SOLID Principles

**Single Responsibility**:
- ✅ RelationshipService: Only manages relationships
- ✅ EmbeddingService: Only generates embeddings
- ✅ ConversationChainService: Only manages conversations

**Open/Closed**:
- ⚠️ Partially: DocumentType workflow steps are configurable (open for extension)
- ❌ Relationship types are hardcoded (should be configurable)

**Liskov Substitution**:
- ✅ ConversationChainServiceWithTracking extends ConversationChainService

**Interface Segregation**:
- ⚠️ Services don't have interfaces yet (Python duck typing used instead)

**Dependency Inversion**:
- ✅ Services depend on abstractions (Session, not concrete database)
- ✅ API layer depends on services, not direct database access

### 2. DRY (Don't Repeat Yourself)

**Applied**:
- ✅ TimestampMixin (created_at, updated_at) reused across entities
- ✅ Recursive CTE queries reused in get_ancestors and get_descendants
- ✅ UUID conversion logic centralized in RelationshipService

**Violations**:
- ❌ JSONB conversion logic duplicated (get_metadata_value, get_domain_model_value)

### 3. Separation of Concerns

**Layers**:
1. **API Layer**: FastAPI routes, Pydantic models
2. **Service Layer**: Business logic, orchestration
3. **Domain Layer**: Entities, value objects, aggregates
4. **Infrastructure Layer**: Database, ORM, external APIs

**Applied**:
- ✅ API routes don't contain business logic (delegate to services)
- ✅ Entities don't contain infrastructure code (no queries in models)
- ✅ Services don't contain presentation logic (return domain objects, not JSON)

---

## Technology Stack Summary

| Layer | Technology | Version |
|-------|-----------|---------|
| **Database** | PostgreSQL | 15+ |
| **Vector Extension** | pgvector | Latest |
| **ORM** | SQLAlchemy | 2.0 |
| **API Framework** | FastAPI | Latest |
| **API Models** | Pydantic | v2 |
| **LLM Framework** | LangChain | Latest |
| **LLM Provider** | OpenAI | GPT-4 Turbo, text-embedding-3-small |
| **Retry Logic** | tenacity | 9.0.0+ |
| **Circuit Breaker** | pybreaker | 1.4.0+ |
| **Testing** | pytest | Latest |
| **E2E Testing** | Testcontainers | Latest |
| **Code Quality** | black, isort, flake8, mypy | Latest |

---

## Next Steps

1. **Complete Domain Model**: Create `domain-model.md` with:
   - Domain Narrative (tell the story)
   - Bounded Context definitions
   - Aggregate definitions with invariants
   - Ubiquitous Language glossary
   - Domain Events catalog

2. **Address Open Questions**: Clarify ambiguities in domain-model-index.md

3. **Refine Architecture**: Identify missing patterns and propose solutions

4. **Iterate**: Refine based on user feedback

---

**Document Metadata**

**Version**: 1.0
**Created**: 2025-10-02
**Author**: Claude Code (LLM Agent)
**Status**: Draft - Pending Review

🤖 **Generated with [Claude Code](https://claude.com/claude-code)**

**Co-Authored-By:** Claude <noreply@anthropic.com>
