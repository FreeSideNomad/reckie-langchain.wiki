# Epic F3-E1: OpenAI Integration & Basic Conversation Chain

## Document Metadata
```yaml
document_type: epic
epic_id: F3-E1
parent_feature: F3
version: 1.0
created_date: 2025-10-01
status: ready_for_user_stories
owner: product_owner
story_points: 5
priority: P0
sprint: Sprint 3
```

## Epic Overview

**Name:** OpenAI Integration & Basic Conversation Chain
**Feature:** F3 - LangChain Integration & Prompt Management
**Story Points:** 5
**Priority:** P0 (Blocker)
**Dependencies:** F1-E2 (Database Schema - conversations table), F2-E1 (Configuration Service)

## Parent Context

**Feature:** LangChain Integration & Prompt Management
**Vision:** AI-Powered Hierarchical Document Management System

This epic implements the core LangChain integration with OpenAI GPT-4, including conversation chain setup, memory management in PostgreSQL, streaming responses, and basic error handling. This provides the foundation for all AI-powered document workflows.

## Business Value

- **AI Conversations:** Enable intelligent, context-aware document creation
- **Memory:** Preserve conversation history across sessions
- **Streaming:** Real-time response streaming for better UX
- **Reliability:** Error handling and retry logic for API failures
- **Cost Control:** Token usage tracking and limits

## Detailed Acceptance Criteria

### AC1: OpenAI Client Configuration
- [ ] Environment variable: `OPENAI_API_KEY` (required)
- [ ] Environment variable: `OPENAI_MODEL` (default: gpt-4-turbo-preview)
- [ ] LangChain `ChatOpenAI` configured with:
  - model: from env var
  - temperature: 0.7 (configurable)
  - streaming: true
  - max_tokens: 2000 (configurable)
- [ ] Validate API key on startup
- [ ] Log successful connection

### AC2: Conversation Memory with PostgreSQL
- [ ] Use LangChain's `PostgresChatMessageHistory`
- [ ] Session ID format: `doc_{document_id}`
- [ ] Connection string from `DATABASE_URL` env var
- [ ] Store messages in `conversations` table as JSONB
- [ ] Memory window: last 10 messages (configurable)
- [ ] `ConversationBufferWindowMemory` wrapper
- [ ] Persist immediately after each message

### AC3: Basic Conversation Chain
- [ ] `ConversationChain` with ChatOpenAI + PostgresChatMessageHistory
- [ ] System message + user message format
- [ ] Support for conversation context injection
- [ ] Stateless chain creation (new chain per request)
- [ ] Return full conversation history with response

### AC4: Streaming Response Support
- [ ] Enable streaming in ChatOpenAI (streaming=True)
- [ ] Yield tokens as they arrive from OpenAI
- [ ] Buffer and return complete response
- [ ] Handle stream interruptions gracefully
- [ ] Log full response after streaming complete

### AC5: Token Usage Tracking
- [ ] Track tokens per request:
  - prompt_tokens
  - completion_tokens
  - total_tokens
- [ ] Store in conversation metadata
- [ ] Aggregate by document, user, document_type
- [ ] Log to database for cost analysis
- [ ] Alert if single request > 3000 tokens

### AC6: Error Handling & Retry Logic
- [ ] Catch OpenAI API errors:
  - Rate limit (429)
  - Timeout
  - Invalid API key (401)
  - Server error (500)
- [ ] Retry transient errors (3 attempts with exponential backoff)
- [ ] User-friendly error messages
- [ ] Log all errors with request context
- [ ] Circuit breaker pattern (pause after 5 consecutive failures)

### AC7: Basic Prompt Construction
- [ ] Load system prompt from document type configuration
- [ ] Inject into system message
- [ ] Simple variable substitution:
  - {document_title}
  - {document_type}
  - {user_name}
- [ ] No complex context yet (handled in E2)

### AC8: Conversation State Management
- [ ] Store conversation state in JSONB `state` column
- [ ] State fields:
  - current_step: workflow step ID
  - turn_count: number of exchanges
  - started_at: timestamp
  - last_activity_at: timestamp
- [ ] Update state after each turn
- [ ] Load state when resuming conversation

## User Stories

1. **US-F3-E1-S1: OpenAI Client & Memory Setup** (2 points)
   - Configure ChatOpenAI and PostgresChatMessageHistory

2. **US-F3-E1-S2: Conversation Chain with Streaming** (2 points)
   - Implement ConversationChain with streaming support

3. **US-F3-E1-S3: Token Tracking & Error Handling** (1 point)
   - Add token usage logging and retry logic

## Technical Design

### Service Architecture

```python
# src/services/langchain_service.py

import os
from typing import AsyncIterator
from langchain.chat_models import ChatOpenAI
from langchain.chains import ConversationChain
from langchain.memory import ConversationBufferWindowMemory
from langchain.memory.chat_message_histories import PostgresChatMessageHistory
from langchain.prompts import ChatPromptTemplate, SystemMessagePromptTemplate, HumanMessagePromptTemplate
from langchain.callbacks.streaming_stdout import StreamingStdOutCallbackHandler
from sqlalchemy.orm import Session
from src.database.models import Conversation
import logging

logger = logging.getLogger(__name__)

class LangChainService:
    def __init__(self, db: Session):
        self.db = db
        self.llm = ChatOpenAI(
            model=os.getenv("OPENAI_MODEL", "gpt-4-turbo-preview"),
            temperature=float(os.getenv("OPENAI_TEMPERATURE", "0.7")),
            streaming=True,
            max_tokens=int(os.getenv("OPENAI_MAX_TOKENS", "2000")),
            api_key=os.getenv("OPENAI_API_KEY")
        )
        self.max_retries = 3
        self.failure_count = 0
        self.circuit_open = False

    def create_conversation_chain(self, document_id: str, system_prompt: str) -> ConversationChain:
        """Create conversation chain with PostgreSQL memory"""
        # Create message history
        message_history = PostgresChatMessageHistory(
            connection_string=os.getenv("DATABASE_URL"),
            session_id=f"doc_{document_id}"
        )

        # Create memory with window
        memory = ConversationBufferWindowMemory(
            chat_memory=message_history,
            k=10,  # Keep last 10 messages
            return_messages=True
        )

        # Create prompt template
        prompt = ChatPromptTemplate.from_messages([
            SystemMessagePromptTemplate.from_template(system_prompt),
            HumanMessagePromptTemplate.from_template("{input}")
        ])

        # Create conversation chain
        chain = ConversationChain(
            llm=self.llm,
            memory=memory,
            prompt=prompt,
            verbose=True
        )

        return chain

    async def send_message(
        self,
        document_id: str,
        user_message: str,
        system_prompt: str
    ) -> AsyncIterator[str]:
        """Send message and stream response"""
        # Check circuit breaker
        if self.circuit_open:
            raise Exception("Circuit breaker open - too many failures")

        # Create chain
        chain = self.create_conversation_chain(document_id, system_prompt)

        # Send message with retry
        retry_count = 0
        while retry_count < self.max_retries:
            try:
                # Stream response
                full_response = ""
                async for token in chain.astream({"input": user_message}):
                    full_response += token
                    yield token

                # Track token usage
                self._track_token_usage(document_id, user_message, full_response)

                # Update conversation state
                self._update_conversation_state(document_id)

                # Reset failure count on success
                self.failure_count = 0
                return

            except Exception as e:
                retry_count += 1
                logger.error(f"Error in conversation: {e}, retry {retry_count}/{self.max_retries}")

                if retry_count >= self.max_retries:
                    self.failure_count += 1
                    if self.failure_count >= 5:
                        self.circuit_open = True
                        logger.error("Circuit breaker opened")
                    raise

                # Exponential backoff
                import time
                time.sleep(2 ** retry_count)

    def _track_token_usage(self, document_id: str, prompt: str, completion: str):
        """Estimate and log token usage"""
        # Rough estimate: 1 token ~= 4 characters
        prompt_tokens = len(prompt) // 4
        completion_tokens = len(completion) // 4
        total_tokens = prompt_tokens + completion_tokens

        # Log to database
        conversation = self.db.query(Conversation).filter_by(document_id=document_id).first()
        if conversation:
            state = conversation.state or {}
            state['token_usage'] = state.get('token_usage', [])
            state['token_usage'].append({
                'prompt_tokens': prompt_tokens,
                'completion_tokens': completion_tokens,
                'total_tokens': total_tokens,
                'timestamp': datetime.utcnow().isoformat()
            })
            conversation.state = state
            self.db.commit()

        logger.info(f"Token usage for doc {document_id}: {total_tokens} tokens")

    def _update_conversation_state(self, document_id: str):
        """Update conversation state metadata"""
        conversation = self.db.query(Conversation).filter_by(document_id=document_id).first()
        if conversation:
            state = conversation.state or {}
            state['turn_count'] = state.get('turn_count', 0) + 1
            state['last_activity_at'] = datetime.utcnow().isoformat()
            conversation.state = state
            conversation.updated_at = datetime.utcnow()
            self.db.commit()
```

### FastAPI Route for Chat

```python
# src/routes/chat.py

from fastapi import APIRouter, Depends, WebSocket, WebSocketDisconnect
from sqlalchemy.orm import Session
from src.database.connection import get_db
from src.services.langchain_service import LangChainService
from src.services.document_type_service import DocumentTypeService

router = APIRouter(prefix="/api/documents", tags=["Chat"])

@router.websocket("/{document_id}/chat")
async def chat_websocket(
    websocket: WebSocket,
    document_id: str,
    db: Session = Depends(get_db)
):
    """WebSocket endpoint for real-time chat"""
    await websocket.accept()

    langchain_service = LangChainService(db)
    doc_type_service = DocumentTypeService(db)

    try:
        while True:
            # Receive user message
            user_message = await websocket.receive_text()

            # Get system prompt
            document = db.query(Document).filter_by(id=document_id).first()
            system_prompt = doc_type_service.get_system_prompt(
                document.document_type,
                {"document_title": document.title, "document_type": document.document_type}
            )

            # Stream response back to client
            async for token in langchain_service.send_message(document_id, user_message, system_prompt):
                await websocket.send_text(token)

            # Send end-of-message marker
            await websocket.send_text("[DONE]")

    except WebSocketDisconnect:
        logger.info(f"WebSocket disconnected for document {document_id}")
    except Exception as e:
        logger.error(f"Error in WebSocket: {e}")
        await websocket.send_text(f"[ERROR] {str(e)}")
```

## Dependencies

**Blockers:**
- F1-E2: Database Schema Design (conversations table)
- F2-E1: Configuration Service (system prompt loading)

**Enables:**
- F3-E2: Hierarchical Context Builder
- F3-E3: Document Workflow Orchestrator
- All document workflows

## Testing Strategy

### Unit Tests
- LangChain service initialization
- Conversation chain creation
- Token usage calculation
- Error handling and retry logic

### Integration Tests
- Full conversation with mock OpenAI responses
- Memory persistence in PostgreSQL
- Circuit breaker behavior

### E2E Tests
- Real conversation with OpenAI (test API key)
- WebSocket streaming
- Multi-turn conversation

### Test Coverage Target
- 85% coverage for LangChain service

## Definition of Done

- [ ] OpenAI client configured and tested
- [ ] Conversation chain working with PostgreSQL memory
- [ ] Streaming responses functional
- [ ] Token usage tracked and logged
- [ ] Error handling with retry logic
- [ ] Circuit breaker implemented
- [ ] WebSocket endpoint functional
- [ ] Unit tests passing with 85% coverage
- [ ] Integration tests passing
- [ ] E2E tests passing
- [ ] Code reviewed and approved
- [ ] Merged to main branch

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| OpenAI API costs too high | High | Token limits, usage monitoring, alerts |
| API rate limiting | High | Retry logic, exponential backoff, circuit breaker |
| Streaming connection drops | Medium | Graceful error handling, resume capability |
| Memory storage grows large | Medium | Memory window (10 messages), archiving old conversations |

## Cost Estimation

**OpenAI API Costs:**
- gpt-4-turbo-preview: $0.01 per 1K prompt tokens, $0.03 per 1K completion tokens
- Average conversation turn: 500 prompt + 300 completion tokens = $0.014
- 100 conversations × 10 turns = $14
- Affordable for development and MVP

---

**Status:** Ready for User Story Breakdown
**Estimated Duration:** 1 sprint (2 weeks)
**Next Action:** Create user stories US-F3-E1-S1 through US-F3-E1-S3
