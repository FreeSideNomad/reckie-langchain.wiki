# Feature F3: LangChain Integration & Prompt Management

## Document Metadata
```yaml
document_type: feature
feature_id: F3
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

**Name:** LangChain Integration & Prompt Management
**Priority:** P0 (Blocker)
**Sequence:** 3
**Phase:** Phase 1: Core Infrastructure

## Parent Context

**Vision:** AI-Powered Hierarchical Document Management System
**Vision Reference:** vision.md
**Related Features:** Core orchestration for all document workflows

## Description

Integrate OpenAI GPT-4 via LangChain to power conversational document creation. Implement prompt template system that dynamically loads system prompts from database configuration, injects hierarchical context from parent documents, and manages conversation memory in PostgreSQL. Build context builders that retrieve parent and related documents to provide rich context for AI responses.

## Business Value

- **AI-Powered Guidance:** Enable intelligent, context-aware conversations
- **Context Preservation:** Maintain awareness of parent documents and document hierarchy
- **Memory Management:** Persist conversation history across sessions
- **Flexibility:** Dynamic prompt loading from configuration
- **Scalability:** Efficient context management for deep hierarchies

## Dependencies

**Upstream:**
- F1: Database & Vector Store Setup
- F2: Document Type Configuration System

**Downstream:**
- F4-F12: All document workflows (use LangChain orchestration)
- F14: Document Chat Interface
- F17: RAG-Powered Context Retrieval

## Acceptance Criteria

### AC1: OpenAI Integration
- [ ] OpenAI API key loaded from environment variable (OPENAI_API_KEY)
- [ ] LangChain ChatOpenAI configured with GPT-4
- [ ] Temperature, max_tokens, and other parameters configurable
- [ ] Error handling for API failures (rate limits, timeouts)
- [ ] Token usage tracking and logging

### AC2: Prompt Template System
- [ ] PromptTemplate class wraps system prompts from database
- [ ] Support for template variables:
  - `{user_name}` - Current user's name
  - `{document_title}` - Current document title
  - `{document_type}` - Type of document being created
  - `{parent_context}` - Formatted parent document content
  - `{persona}` - Current user persona
  - `{conversation_history}` - Recent conversation turns
- [ ] Template rendering with Jinja2-style syntax
- [ ] Validation of required variables before rendering

### AC3: Hierarchical Context Builder
- [ ] `ContextBuilder` service retrieves parent documents
- [ ] Parent document content formatted and injected into prompts
- [ ] Support for multiple parents (e.g., Vision refs Research + Business Context)
- [ ] Context formatting strategies:
  - Full markdown content (for small parents)
  - Summary + key points (for large parents)
  - RAG snippets (future optimization)
- [ ] Context size management (truncate if exceeds token limits)
- [ ] Breadcrumb generation (Vision > Feature > Epic > User Story)

### AC4: Conversation Chain Implementation
- [ ] `ConversationChain` per document with memory
- [ ] `PostgresChatMessageHistory` for persistence
- [ ] Support for system message + user message + assistant message format
- [ ] Conversation state tracking (current step in workflow)
- [ ] Ability to resume conversations from database

### AC5: Conversation Memory Management
- [ ] Store conversation history in `conversations` table
- [ ] JSONB format: `[{role: "user", content: "..."}, {role: "assistant", content: "..."}]`
- [ ] Memory window: Keep last 10 messages in context (configurable)
- [ ] Summarization of older messages if conversation > 20 turns
- [ ] Memory scoped per document (separate conversations per document)

### AC6: Document Workflow Orchestrator
- [ ] `DocumentWorkflowOrchestrator` manages workflow steps
- [ ] Loads workflow definition from document_types config
- [ ] Tracks current step in conversation state
- [ ] Advances to next step based on user input or conditions
- [ ] Supports conditional branching (e.g., "if user says 'no more', decompose")
- [ ] Triggers document creation for child documents

### AC7: Response Processing
- [ ] Stream responses from OpenAI (for better UX)
- [ ] Parse structured outputs (e.g., feature lists, YAML models)
- [ ] Extract actionable items (e.g., "create research plan document")
- [ ] Update document markdown incrementally after each turn
- [ ] Validate AI responses (ensure questions are asked, format is correct)

### AC8: Error Handling & Retry Logic
- [ ] Retry on transient OpenAI API errors (3 retries with exponential backoff)
- [ ] Graceful degradation if context too large (truncate intelligently)
- [ ] User-friendly error messages ("AI is temporarily unavailable")
- [ ] Logging of all API calls for debugging
- [ ] Circuit breaker pattern for API failures

## Technical Design

### Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    FastAPI Route Handler                      │
│              POST /api/documents/{id}/chat                    │
└──────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────────┐
│              DocumentWorkflowOrchestrator                     │
│  - Load document type config                                 │
│  - Determine current workflow step                           │
│  - Build context from parents                                │
│  - Construct prompt                                          │
│  - Call ConversationChain                                    │
│  - Process response                                          │
└──────────────────────────────────────────────────────────────┘
           │                  │                   │
           ▼                  ▼                   ▼
┌─────────────────┐  ┌─────────────────┐  ┌────────────────────┐
│ ContextBuilder  │  │ PromptTemplate  │  │ ConversationChain  │
│ - Get parents   │  │ - Load from DB  │  │ - ChatOpenAI       │
│ - Format        │  │ - Render vars   │  │ - Memory (Postgres)│
└─────────────────┘  └─────────────────┘  └────────────────────┘
           │                                       │
           ▼                                       ▼
┌─────────────────────────────────────────────────────────────┐
│                  PostgreSQL Database                         │
│  - documents (parents)                                       │
│  - conversations (history)                                   │
│  - document_types (prompts)                                  │
└─────────────────────────────────────────────────────────────┘
```

### Core Classes

```python
# src/services/langchain_service.py

from langchain.chat_models import ChatOpenAI
from langchain.chains import ConversationChain
from langchain.memory import PostgresChatMessageHistory, ConversationBufferWindowMemory
from langchain.prompts import ChatPromptTemplate, SystemMessagePromptTemplate, HumanMessagePromptTemplate

class LangChainService:
    def __init__(self):
        self.llm = ChatOpenAI(
            model="gpt-4",
            temperature=0.7,
            streaming=True
        )

    def create_conversation_chain(self, document_id: int) -> ConversationChain:
        """Create conversation chain with PostgreSQL memory"""
        message_history = PostgresChatMessageHistory(
            connection_string=os.getenv("DATABASE_URL"),
            session_id=f"doc_{document_id}"
        )
        memory = ConversationBufferWindowMemory(
            chat_memory=message_history,
            k=10,  # Keep last 10 messages
            return_messages=True
        )
        return ConversationChain(llm=self.llm, memory=memory)

    def build_prompt(self, document_type: str, context: dict) -> ChatPromptTemplate:
        """Build prompt from database config with context injection"""
        # Load system prompt from document_types table
        # Inject context variables
        # Return formatted ChatPromptTemplate


class ContextBuilder:
    def build_context(self, document_id: int) -> dict:
        """Build hierarchical context for document"""
        document = self.get_document(document_id)
        context = {
            'document_title': document.title,
            'document_type': document.document_type,
            'parent_context': self.get_parent_context(document),
            'breadcrumb': self.build_breadcrumb(document),
            'related_docs': self.get_related_docs(document)
        }
        return context

    def get_parent_context(self, document: Document) -> str:
        """Retrieve and format parent document content"""
        parents = self.get_parent_documents(document)
        formatted = []
        for parent in parents:
            formatted.append(f"## {parent.title} ({parent.document_type})\n{parent.content_markdown[:2000]}")
        return "\n\n".join(formatted)


class DocumentWorkflowOrchestrator:
    def __init__(self, langchain_service: LangChainService, context_builder: ContextBuilder):
        self.langchain = langchain_service
        self.context_builder = context_builder

    async def process_user_message(self, document_id: int, user_message: str) -> str:
        """Process user message and return AI response"""
        # 1. Load document and workflow config
        # 2. Build context
        # 3. Determine current step
        # 4. Build prompt
        # 5. Get AI response
        # 6. Update document markdown
        # 7. Check if step complete, advance workflow
        # 8. Return response
```

### Prompt Template Example

```python
# System prompt loaded from database for "research_report" type

system_prompt_template = """
You are a business analyst helping the user build a research report.

Current document: {document_title}
User persona: {persona}

Parent context:
{parent_context}

Workflow step: {current_step}

Instructions:
- Ask 3-5 clarifying questions per turn
- If user provides < 5 sentences for subject, prompt for more
- Update the research report markdown after each turn
- When subject, methods, and output are defined, create {subject}-research-plan.md

Current conversation state: {workflow_state}
"""

# Rendered with variables:
# - document_title: "Canadian Banking Payment Processing Study"
# - persona: "business_analyst"
# - parent_context: "" (no parents for research report)
# - current_step: "define_subject"
# - workflow_state: {"subject_defined": false, "methods_defined": false}
```

## User Stories (To Be Decomposed into Epics)

1. As a developer, I need OpenAI integrated so AI can power conversations
2. As a system, I need dynamic prompt loading so prompts come from configuration
3. As a user, I need context from parent docs so AI understands the full picture
4. As a system, I need conversation memory so context persists across sessions
5. As a developer, I need workflow orchestration so multi-step processes execute
6. As a user, I need error handling so API failures don't break the experience

## Non-Functional Requirements

### Performance
- AI response time < 5 seconds (streaming)
- Context building < 500ms
- Conversation history load < 200ms

### Reliability
- 99.5% uptime for LangChain service
- Automatic retry on transient failures
- Graceful degradation if OpenAI unavailable

### Cost Management
- Token usage logging
- Cost alerts if > $X per day
- Caching of repeated queries (future)

### Observability
- Log all prompts and responses (sanitized)
- Track token usage per document type
- Monitor API latency and errors

## Testing Strategy

### Unit Tests
- Prompt template rendering
- Context building logic
- Workflow step transitions
- Error handling and retries

### Integration Tests
- Full conversation flow with mock OpenAI
- Database memory persistence
- Parent context retrieval

### E2E Tests
- Real conversation with OpenAI (use test API key)
- Multi-turn conversation persistence
- Document update after AI response

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| OpenAI API costs too high | High | Token limits, caching, usage monitoring |
| Context too large (token limit) | Medium | Intelligent truncation, summarization |
| API rate limiting | Medium | Exponential backoff, queue management |
| Prompt injection attacks | Low | Input sanitization, prompt engineering |

## Open Questions

1. Should we support multiple LLM providers (Anthropic, local models)?
2. What is the token budget per conversation turn?
3. Should we implement response caching for identical questions?
4. Do we need human-in-the-loop approval before document updates?

## Success Metrics

- [ ] 95% of AI responses include 3-5 questions
- [ ] < 5 second response time for 90% of requests
- [ ] < $0.50 average cost per document creation
- [ ] Zero prompt injection incidents

## Next Steps

1. Decompose into epics
2. Set up OpenAI API key and test connection
3. Implement basic conversation chain
4. Add context building

---

**Status:** Ready for Epic Decomposition
**Pending Epics:** ~6-8 epics estimated
