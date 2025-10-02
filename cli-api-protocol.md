# CLI-API Protocol: Structured Response Format

**Status**: Draft
**Version**: 1.0
**Created**: 2025-10-02
**Last Updated**: 2025-10-02

---

## Overview

This document defines the structured JSON protocol for communication between the Reckie CLI and the backend API. The protocol enables the CLI to provide an interactive document creation experience while the backend (powered by LangChain) orchestrates the conversation flow.

**Design Principle**: API drives behavior, CLI renders and responds.

---

## Architecture Pattern

```
┌─────────────────┐                    ┌─────────────────┐
│   Reckie CLI    │                    │   Backend API   │
│                 │                    │                 │
│  - Renders UI   │                    │  - LangChain    │
│  - Collects     │◄──── JSON ────────►│  - Workflows    │
│    Input        │      Protocol      │  - Document DB  │
│  - Updates      │                    │  - Conversation │
│    Files        │                    │    State        │
└─────────────────┘                    └─────────────────┘
```

**Responsibilities**:

**CLI (View Layer)**:
- Display prompts and messages
- Collect user input
- Write content to local files
- Handle user commands (`/skip`, `/done`, `/help`)
- Display diffs and summaries

**API (Controller + Model)**:
- Manage conversation state (LangChain)
- Determine next question based on previous answers
- Generate document content (AI-powered)
- Validate user input (semantic validation)
- Store documents in database

---

## Base Response Structure

All API responses follow this structure:

```json
{
  "action": "<action_type>",
  "data": { /* action-specific payload */ },
  "conversation_id": "<uuid>",
  "document_id": "<uuid>",
  "timestamp": "2025-10-02T14:45:00Z",
  "metadata": {
    "api_version": "1.0",
    "request_id": "<uuid>"
  }
}
```

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `action` | string | Yes | Action type (see Action Types section) |
| `data` | object | Yes | Action-specific payload |
| `conversation_id` | UUID | Yes | Unique conversation session ID |
| `document_id` | UUID | Yes | Document being edited |
| `timestamp` | ISO 8601 | Yes | Server timestamp |
| `metadata` | object | No | Optional metadata (API version, request ID) |

---

## Action Types

### 1. `prompt_user`

**Purpose**: Request input from user

**When Used**:
- Interactive document creation workflow
- Collecting information about document content
- Asking follow-up questions based on previous answers

**Data Schema**:

```json
{
  "action": "prompt_user",
  "data": {
    "question_id": "q1",
    "prompt": "What is the main goal of this feature?",
    "help_text": "Describe the primary problem this feature solves for users. Be specific about the user pain points and how this feature addresses them.",
    "required": true,
    "allow_skip": true,
    "allow_finish": true,
    "input_type": "text",
    "validation": {
      "min_length": 10,
      "max_length": 500,
      "pattern": null
    },
    "suggestions": [
      "Example: Enable users to authenticate using OAuth providers",
      "Example: Reduce document creation time by 50%"
    ],
    "context": {
      "step": 2,
      "total_steps": 5,
      "previous_answer_summary": "User wants to build authentication feature"
    }
  },
  "conversation_id": "c123...",
  "document_id": "d456..."
}
```

**Field Descriptions**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `question_id` | string | Yes | Unique identifier for this question in workflow |
| `prompt` | string | Yes | Question text to display to user |
| `help_text` | string | No | Additional guidance (displayed on request or after error) |
| `required` | boolean | Yes | Whether user must answer (cannot skip) |
| `allow_skip` | boolean | Yes | Whether `/skip` command is allowed |
| `allow_finish` | boolean | Yes | Whether `/done` command is allowed |
| `input_type` | enum | Yes | Input type: `text`, `multiline`, `choice`, `number` |
| `validation` | object | No | Client-side validation rules |
| `suggestions` | array | No | Example answers to guide user |
| `context` | object | No | Contextual information (step number, summary) |

**Input Types**:

```typescript
type InputType =
  | "text"       // Single-line text (default)
  | "multiline"  // Multi-line text (use editor)
  | "choice"     // Multiple choice (data.choices array)
  | "number"     // Numeric input
  | "boolean"    // Yes/No question
```

**Validation Rules**:

```json
{
  "min_length": 10,           // Minimum characters
  "max_length": 500,          // Maximum characters
  "pattern": "^[A-Z].*",      // Regex pattern
  "min_value": 1,             // For numbers
  "max_value": 100,           // For numbers
  "choices": ["A", "B", "C"]  // For choice input
}
```

**CLI Behavior**:

1. Display prompt (with step context if available)
2. Display help text (if provided)
3. Show suggestions (if provided)
4. Wait for user input
5. Validate input against `validation` rules
6. Show available commands: `/skip`, `/done`, `/help`
7. Send response to API via `POST /api/v1/workflows/{conversation_id}/respond`

**Example CLI Output**:

```
╭───────────────────────────────────────────────────────────╮
│ Step 2 of 5                                               │
│                                                           │
│ What is the main goal of this feature?                   │
│                                                           │
│ 💡 Describe the primary problem this feature solves      │
│    for users. Be specific about user pain points.        │
│                                                           │
│ Examples:                                                 │
│   • Enable users to authenticate using OAuth providers   │
│   • Reduce document creation time by 50%                 │
╰───────────────────────────────────────────────────────────╯

Answer: ▊

Commands: /skip | /done | /help
```

---

### 2. `update_content`

**Purpose**: Update document content in local file

**When Used**:
- After collecting user input, AI generates/updates document content
- Can happen multiple times during workflow (incremental updates)
- Signals that document state has changed

**Data Schema**:

```json
{
  "action": "update_content",
  "data": {
    "document_id": "d456...",
    "content_markdown": "# Feature: User Authentication\n\n## Overview\nThis feature enables users to authenticate using OAuth providers...\n\n## Goals\n- Reduce signup friction\n- Support Google and GitHub OAuth\n- Maintain security best practices\n\n## User Stories\nTBD",
    "version": 2,
    "change_summary": "Added overview and goals sections based on user input",
    "diff": {
      "added_lines": 12,
      "removed_lines": 0,
      "modified_sections": ["Overview", "Goals"]
    },
    "diff_preview": "@@ -1,1 +1,13 @@\n # Feature: User Authentication\n+\n+## Overview\n+This feature enables users to authenticate using OAuth providers...\n+\n+## Goals\n+- Reduce signup friction\n+- Support Google and GitHub OAuth",
    "auto_continue": true
  },
  "conversation_id": "c123...",
  "document_id": "d456..."
}
```

**Field Descriptions**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `document_id` | UUID | Yes | Document being updated |
| `content_markdown` | string | Yes | Full document content (complete replacement) |
| `version` | integer | Yes | New version number (for optimistic locking) |
| `change_summary` | string | Yes | Human-readable summary of changes |
| `diff` | object | No | Diff statistics (lines added/removed/modified) |
| `diff_preview` | string | No | Unified diff format preview |
| `auto_continue` | boolean | Yes | Whether to automatically fetch next action |

**CLI Behavior**:

1. Write `content_markdown` to local file
2. Update version in `.status.md` file
3. Display change summary
4. Display diff preview (if provided)
5. If `auto_continue: true`, automatically call `GET /api/v1/workflows/{conversation_id}/next`
6. If `auto_continue: false`, wait for user to press Enter

**Example CLI Output**:

```
✓ Document updated: feature-f1-user-auth.md

📝 Changes:
   Added overview and goals sections based on user input

📊 Diff:
   +12 lines added
   0 lines removed
   Modified sections: Overview, Goals

─────────────────────────────────────────────────────────────
+## Overview
+This feature enables users to authenticate using OAuth providers...
+
+## Goals
+- Reduce signup friction
+- Support Google and GitHub OAuth
─────────────────────────────────────────────────────────────

Version: 1 → 2

Continuing...
```

---

### 3. `complete`

**Purpose**: Signal successful completion of workflow

**When Used**:
- User completes all questions
- User exits early with `/done` and API considers workflow complete
- Document reaches a stable state

**Data Schema**:

```json
{
  "action": "complete",
  "data": {
    "message": "Feature document created successfully! 🎉",
    "final_status": "draft",
    "document_summary": {
      "title": "Feature: User Authentication",
      "version": 3,
      "sections_created": ["Overview", "Goals", "User Stories", "Technical Approach"],
      "word_count": 450,
      "completeness": 0.7
    },
    "next_steps": [
      "Review the generated content in feature-f1-user-auth.md",
      "Create child Epic documents using `reckie create`",
      "Add technical details to the Technical Approach section",
      "Run `reckie status` to see document hierarchy"
    ],
    "related_documents": [
      {
        "id": "v123...",
        "type": "vision",
        "title": "Product Vision 2024",
        "relationship": "parent"
      }
    ]
  },
  "conversation_id": "c123...",
  "document_id": "d456..."
}
```

**Field Descriptions**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `message` | string | Yes | Completion message to display |
| `final_status` | string | Yes | Document status: `draft`, `in_progress`, `complete` |
| `document_summary` | object | No | Summary of created document |
| `next_steps` | array | Yes | Suggested actions for user |
| `related_documents` | array | No | Parent/child/context documents |

**CLI Behavior**:

1. Display completion message
2. Show document summary (if provided)
3. Display next steps as numbered list
4. Show related documents (if provided)
5. Exit interactive mode
6. Return to main CLI prompt

**Example CLI Output**:

```
╔═══════════════════════════════════════════════════════════╗
║ ✓ Feature document created successfully! 🎉               ║
╚═══════════════════════════════════════════════════════════╝

📄 Document Summary:
   Title: Feature: User Authentication
   Version: 3
   Status: draft
   Sections: Overview, Goals, User Stories, Technical Approach
   Word Count: 450
   Completeness: 70%

🎯 Next Steps:
   1. Review the generated content in feature-f1-user-auth.md
   2. Create child Epic documents using `reckie create`
   3. Add technical details to the Technical Approach section
   4. Run `reckie status` to see document hierarchy

🔗 Related Documents:
   ↑ Parent: Product Vision 2024 (vision)

Press Enter to continue...
```

---

### 4. `error`

**Purpose**: Communicate errors during workflow

**When Used**:
- User input validation fails (semantic validation)
- API encounters an error (e.g., database, LLM failure)
- Workflow enters invalid state

**Data Schema**:

```json
{
  "action": "error",
  "data": {
    "error_code": "VALIDATION_FAILED",
    "message": "Answer too vague. Please provide more specific details about the feature goal.",
    "severity": "warning",
    "recoverable": true,
    "retry_action": "Please describe the specific user problem this feature solves.",
    "help_text": "Good answers include:\n- The current user pain point\n- How this feature addresses it\n- Expected user benefit",
    "related_field": "q1"
  },
  "conversation_id": "c123...",
  "document_id": "d456..."
}
```

**Field Descriptions**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `error_code` | string | Yes | Machine-readable error code |
| `message` | string | Yes | Human-readable error message |
| `severity` | enum | Yes | `info`, `warning`, `error`, `critical` |
| `recoverable` | boolean | Yes | Whether user can retry |
| `retry_action` | string | No | Guidance for retry (if recoverable) |
| `help_text` | string | No | Detailed help for resolving error |
| `related_field` | string | No | Question ID that caused error |

**Error Codes**:

| Code | Severity | Recoverable | Description |
|------|----------|-------------|-------------|
| `VALIDATION_FAILED` | warning | Yes | User input failed semantic validation |
| `INPUT_TOO_SHORT` | warning | Yes | Input below minimum length |
| `INPUT_TOO_LONG` | warning | Yes | Input exceeds maximum length |
| `INVALID_FORMAT` | warning | Yes | Input doesn't match expected format |
| `API_ERROR` | error | No | Backend API error (500) |
| `LLM_ERROR` | error | Yes | LLM failed to generate response (retry) |
| `DATABASE_ERROR` | critical | No | Database connection/query failed |
| `WORKFLOW_INVALID_STATE` | error | No | Workflow in invalid state |

**CLI Behavior**:

**If Recoverable (`recoverable: true`)**:
1. Display error message (yellow warning)
2. Display help text (if provided)
3. Display retry action (if provided)
4. Re-prompt user for input (stay on same question)

**If Not Recoverable (`recoverable: false`)**:
1. Display error message (red error)
2. Display help text (if provided)
3. Log error to `.reckie.log`
4. Exit workflow with error code 1

**Example CLI Output (Recoverable)**:

```
⚠️  Validation Error

Answer too vague. Please provide more specific details about
the feature goal.

💡 Good answers include:
   - The current user pain point
   - How this feature addresses it
   - Expected user benefit

Please describe the specific user problem this feature solves.

Answer: ▊
```

**Example CLI Output (Not Recoverable)**:

```
✗ Critical Error

Backend API encountered a database error.

Error Code: DATABASE_ERROR
Request ID: r789...

Please contact system administrator or try again later.

Press Enter to exit...
```

---

### 5. `choices` *(Extension of prompt_user)*

**Purpose**: Present multiple choice question

**When Used**:
- User needs to select from predefined options
- Reduces ambiguity (e.g., priority levels, document types)

**Data Schema**:

```json
{
  "action": "prompt_user",
  "data": {
    "question_id": "q3",
    "prompt": "What is the priority of this feature?",
    "input_type": "choice",
    "required": true,
    "allow_skip": false,
    "choices": [
      {
        "value": "P0",
        "label": "P0 - Critical (Must have for MVP)",
        "description": "Blocking issue, critical for launch"
      },
      {
        "value": "P1",
        "label": "P1 - High (Should have soon)",
        "description": "Important but not blocking"
      },
      {
        "value": "P2",
        "label": "P2 - Medium (Nice to have)",
        "description": "Valuable but can wait"
      },
      {
        "value": "P3",
        "label": "P3 - Low (Future consideration)",
        "description": "Low priority, long-term"
      }
    ],
    "default": "P1",
    "multiple": false
  },
  "conversation_id": "c123...",
  "document_id": "d456..."
}
```

**CLI Behavior**:

1. Display prompt
2. List choices with numbers
3. Highlight default (if provided)
4. Wait for user to enter number or value
5. Validate selection
6. Send selected value to API

**Example CLI Output**:

```
╭───────────────────────────────────────────────────────────╮
│ What is the priority of this feature?                    │
╰───────────────────────────────────────────────────────────╯

  1. P0 - Critical (Must have for MVP)
     Blocking issue, critical for launch

  2. P1 - High (Should have soon) [default]
     Important but not blocking

  3. P2 - Medium (Nice to have)
     Valuable but can wait

  4. P3 - Low (Future consideration)
     Low priority, long-term

Choice (1-4): ▊
```

---

### 6. `multiline` *(Extension of prompt_user)*

**Purpose**: Collect multi-line text input

**When Used**:
- User needs to provide detailed description
- Markdown content (e.g., user story description)

**Data Schema**:

```json
{
  "action": "prompt_user",
  "data": {
    "question_id": "q4",
    "prompt": "Describe the user story in detail",
    "input_type": "multiline",
    "help_text": "Use markdown format. Include user persona, goal, and benefit.",
    "required": true,
    "allow_skip": false,
    "validation": {
      "min_length": 50,
      "max_length": 2000
    },
    "template": "**As a** [persona]\n**I want to** [goal]\n**So that** [benefit]\n\n## Acceptance Criteria\n- [ ] ...\n\n## Notes\n..."
  },
  "conversation_id": "c123...",
  "document_id": "d456..."
}
```

**CLI Behavior**:

1. Display prompt and help text
2. If `template` provided, pre-fill editor with template
3. Open editor (use `$EDITOR` env var or fallback to nano/vim)
4. Wait for user to save and close editor
5. Validate input
6. Send content to API

**Example CLI Output**:

```
╭───────────────────────────────────────────────────────────╮
│ Describe the user story in detail                        │
│                                                           │
│ 💡 Use markdown format. Include user persona, goal,      │
│    and benefit.                                           │
╰───────────────────────────────────────────────────────────╯

Opening editor...

[Editor opens with template]

✓ Saved (345 characters)

Sending to API...
```

---

## API Endpoints

### POST `/api/v1/workflows/start`

**Purpose**: Start interactive workflow for document

**Request**:

```json
{
  "document_id": "d456...",
  "user_email": "user@example.com"
}
```

**Response**:

```json
{
  "action": "prompt_user",
  "data": { /* first question */ },
  "conversation_id": "c123...",
  "document_id": "d456...",
  "timestamp": "2025-10-02T14:45:00Z"
}
```

### POST `/api/v1/workflows/{conversation_id}/respond`

**Purpose**: Send user answer to workflow

**Request**:

```json
{
  "question_id": "q1",
  "answer": "Enable users to authenticate using Google and GitHub OAuth",
  "command": null
}
```

**OR (for commands)**:

```json
{
  "question_id": "q1",
  "answer": null,
  "command": "skip"
}
```

**Response**:

```json
{
  "action": "update_content",
  "data": { /* updated content */ },
  "conversation_id": "c123...",
  "document_id": "d456...",
  "timestamp": "2025-10-02T14:45:15Z"
}
```

### GET `/api/v1/workflows/{conversation_id}/next`

**Purpose**: Get next action after auto-continue (e.g., after update_content)

**Response**:

```json
{
  "action": "prompt_user",
  "data": { /* next question */ },
  "conversation_id": "c123...",
  "document_id": "d456...",
  "timestamp": "2025-10-02T14:45:20Z"
}
```

### POST `/api/v1/workflows/{conversation_id}/finish`

**Purpose**: User exits workflow early (`/done` command)

**Request**:

```json
{
  "reason": "user_exit",
  "last_question_id": "q3"
}
```

**Response**:

```json
{
  "action": "complete",
  "data": {
    "message": "Workflow paused. You can resume later with `reckie edit <document_id>`",
    "final_status": "in_progress",
    "next_steps": [
      "Review document content",
      "Resume workflow with `reckie edit d456...`"
    ]
  },
  "conversation_id": "c123...",
  "document_id": "d456...",
  "timestamp": "2025-10-02T14:45:25Z"
}
```

---

## Workflow State Machine

### State Diagram

```
┌─────────┐
│  START  │
└────┬────┘
     │
     │ POST /workflows/start
     │
     ▼
┌──────────────┐
│ PROMPT_USER  │◄────────┐
└────┬─────────┘         │
     │                   │
     │ User Input        │
     │ POST /respond     │
     │                   │
     ▼                   │
┌──────────────┐         │
│   PROCESS    │         │
└────┬─────────┘         │
     │                   │
     │ (LangChain        │
     │  generates        │
     │  response)        │
     │                   │
     ├─► ERROR ──────────┤ (if recoverable)
     │                   │
     ├─► UPDATE_CONTENT  │
     │   │               │
     │   │ auto_continue │
     │   │ GET /next     │
     │   │               │
     │   └───────────────┘
     │
     ├─► COMPLETE
     │
     └─► (repeat)
```

### State Transitions

| Current State | Event | Next State | API Call |
|---------------|-------|------------|----------|
| START | Workflow started | PROMPT_USER | POST /workflows/start |
| PROMPT_USER | User answer | PROCESS | POST /workflows/{id}/respond |
| PROMPT_USER | User `/skip` | PROCESS | POST /workflows/{id}/respond (command: skip) |
| PROMPT_USER | User `/done` | COMPLETE | POST /workflows/{id}/finish |
| PROCESS | LLM generates question | PROMPT_USER | (response to /respond) |
| PROCESS | LLM generates content | UPDATE_CONTENT | (response to /respond) |
| PROCESS | Validation error | ERROR (recoverable) | (response to /respond) |
| PROCESS | API error | ERROR (not recoverable) | (response to /respond) |
| PROCESS | Workflow complete | COMPLETE | (response to /respond) |
| UPDATE_CONTENT | auto_continue = true | (next action) | GET /workflows/{id}/next |
| UPDATE_CONTENT | auto_continue = false | WAIT_USER | (wait for Enter) |
| ERROR (recoverable) | User retry | PROMPT_USER | (re-display question) |
| ERROR (not recoverable) | - | EXIT | (exit CLI) |
| COMPLETE | - | EXIT | (exit workflow) |

---

## Conversation State Management

### LangChain Integration

Backend uses LangChain's `ConversationChain` with `PostgresChatMessageHistory` to manage state.

**Conversation Memory**:

```python
from langchain.chains import ConversationChain
from langchain.memory import ConversationBufferMemory
from langchain_community.chat_message_histories import PostgresChatMessageHistory

# Initialize conversation
history = PostgresChatMessageHistory(
    connection_string=db_url,
    session_id=str(conversation_id)
)

memory = ConversationBufferMemory(
    chat_memory=history,
    return_messages=True
)

chain = ConversationChain(
    llm=ChatOpenAI(model="gpt-4"),
    memory=memory,
    prompt=system_prompt_template
)

# Generate next question based on previous answers
response = chain.predict(input=user_answer)
```

**State Persistence**:

- Conversation messages stored in `conversation_messages` table
- Each turn: user message + AI response
- CLI can resume interrupted workflows (future enhancement)

### Context Passed to LLM

**System Prompt Variables**:

```python
system_prompt = """
You are helping create a {document_type} document.

Document Context:
- Parent Document: {parent_title} ({parent_type})
- Document Type Config: {document_type_config}

Previous Answers:
{conversation_history}

Current Question: {current_question}

Generate a response that:
1. Validates the user's answer
2. If valid: Generate next question OR update document content
3. If invalid: Request clarification with specific guidance
"""
```

**Variables Injected**:
- `document_type` - Type of document being created
- `parent_title` - Parent document title (for context)
- `document_type_config` - Workflow steps from `DocumentType.workflow_steps` (JSONB)
- `conversation_history` - Previous Q&A pairs
- `current_question` - Current question ID and prompt

---

## Protocol Versioning

### Version Header

All API requests/responses include version:

```http
X-API-Version: 1.0
```

### CLI Version Check

CLI checks API version on startup:

```python
async def check_api_version(api_client: APIClient):
    """Check if API version is compatible with CLI."""
    api_version = await api_client.get_version()

    if api_version.major != CLI_VERSION_MAJOR:
        console.print(
            f"[red]✗ API version mismatch[/red]\n"
            f"CLI expects v{CLI_VERSION_MAJOR}.x but API is v{api_version.major}.{api_version.minor}\n"
            f"Please upgrade CLI or contact administrator."
        )
        sys.exit(1)

    if api_version.minor < CLI_VERSION_MINOR:
        console.print(
            f"[yellow]⚠  API version is older than CLI[/yellow]\n"
            f"Some features may not work. Consider upgrading API.\n"
        )
```

### Deprecation Strategy

When adding breaking changes:

1. Bump major version (e.g., 1.0 → 2.0)
2. Support both versions for 2 releases
3. Return `X-Deprecation-Warning` header:
   ```http
   X-Deprecation-Warning: API v1 will be deprecated in v3.0. Migrate to v2.
   ```
4. CLI displays warning but continues to work

---

## Error Handling Examples

### Example 1: Validation Error (Recoverable)

**User Input**: "make auth"

**API Response**:

```json
{
  "action": "error",
  "data": {
    "error_code": "VALIDATION_FAILED",
    "message": "Answer too vague. Please provide more specific details about the feature goal.",
    "severity": "warning",
    "recoverable": true,
    "retry_action": "Please describe:\n- What user problem does this solve?\n- What is the expected benefit?",
    "related_field": "q1"
  },
  "conversation_id": "c123...",
  "document_id": "d456..."
}
```

**CLI Behavior**:

```
⚠️  Answer too vague. Please provide more specific details about the feature goal.

Please describe:
- What user problem does this solve?
- What is the expected benefit?

Answer: ▊
```

### Example 2: LLM Error (Recoverable)

**API Response**:

```json
{
  "action": "error",
  "data": {
    "error_code": "LLM_ERROR",
    "message": "AI service temporarily unavailable. Retrying...",
    "severity": "error",
    "recoverable": true,
    "retry_action": "Automatically retrying in 3 seconds...",
    "related_field": null
  },
  "conversation_id": "c123...",
  "document_id": "d456..."
}
```

**CLI Behavior**:

```
⚠️  AI service temporarily unavailable. Retrying...

Automatically retrying in 3 seconds... 2... 1...

[CLI automatically resends last request]
```

### Example 3: Database Error (Not Recoverable)

**API Response**:

```json
{
  "action": "error",
  "data": {
    "error_code": "DATABASE_ERROR",
    "message": "Failed to save document. Please try again later.",
    "severity": "critical",
    "recoverable": false,
    "help_text": "If this error persists, contact system administrator.",
    "related_field": null
  },
  "conversation_id": "c123...",
  "document_id": "d456..."
}
```

**CLI Behavior**:

```
✗ Critical Error

Failed to save document. Please try again later.

Error Code: DATABASE_ERROR
Conversation ID: c123...

If this error persists, contact system administrator.

Press Enter to exit...
```

---

## Testing Strategy

### Unit Tests (API Response Parsing)

```python
def test_parse_prompt_user_action():
    """Test parsing of prompt_user action."""
    response = {
        "action": "prompt_user",
        "data": {
            "question_id": "q1",
            "prompt": "Test question?",
            "required": True,
            "allow_skip": False
        },
        "conversation_id": "c123",
        "document_id": "d456"
    }

    action = WorkflowResponse.parse_obj(response)
    assert action.action == "prompt_user"
    assert action.data["question_id"] == "q1"

def test_parse_update_content_action():
    """Test parsing of update_content action."""
    response = {
        "action": "update_content",
        "data": {
            "document_id": "d456",
            "content_markdown": "# Test",
            "version": 2,
            "change_summary": "Updated",
            "auto_continue": True
        },
        "conversation_id": "c123",
        "document_id": "d456"
    }

    action = WorkflowResponse.parse_obj(response)
    assert action.action == "update_content"
    assert action.data["version"] == 2
```

### Integration Tests (Full Workflow)

```python
@pytest.mark.asyncio
async def test_workflow_full_flow(mock_api):
    """Test complete workflow from start to finish."""
    # Mock API responses
    mock_api.start_workflow.return_value = WorkflowResponse(
        action="prompt_user",
        data={"question_id": "q1", "prompt": "Test?", "required": True}
    )

    mock_api.respond.return_value = WorkflowResponse(
        action="update_content",
        data={"content_markdown": "# Test", "version": 2, "auto_continue": True}
    )

    mock_api.next.return_value = WorkflowResponse(
        action="complete",
        data={"message": "Done!", "final_status": "draft"}
    )

    # Run workflow
    session = InteractiveSession(mock_api, workspace, document_id)
    await session.start()

    # Verify API calls
    assert mock_api.start_workflow.called
    assert mock_api.respond.called
    assert mock_api.next.called
```

---

## Performance Considerations

### Response Time Targets

| Action Type | Target Response Time | Notes |
|-------------|---------------------|-------|
| `prompt_user` | < 1 second | Fast (no LLM call) |
| `update_content` | < 5 seconds | LLM generates content |
| `complete` | < 1 second | Fast (finalize state) |
| `error` | < 500ms | Immediate (no processing) |

### Optimization Strategies

**1. Stream LLM Responses** (Post-MVP):
```json
{
  "action": "update_content",
  "data": {
    "streaming": true,
    "stream_url": "ws://api.example.com/stream/{conversation_id}"
  }
}
```

CLI connects to WebSocket and displays incremental updates.

**2. Cache Workflow Steps**:

Cache `DocumentType.workflow_steps` in memory to avoid DB lookups.

**3. Parallel Validation**:

Run client-side and server-side validation in parallel:
- CLI validates syntax (length, format)
- API validates semantics (quality, relevance)

**4. Request Batching** (Future):

Allow CLI to send multiple answers in one request:
```json
{
  "answers": [
    {"question_id": "q1", "answer": "..."},
    {"question_id": "q2", "answer": "..."}
  ]
}
```

---

## Security Considerations

### Input Validation

**Client-Side (CLI)**:
- Validate length (min/max)
- Validate format (regex)
- Sanitize special characters

**Server-Side (API)**:
- Validate semantic meaning (LLM-based)
- Check for injection attempts (SQL, XSS)
- Rate limiting per conversation

### Authentication (Post-MVP)

**JWT Token Flow**:

```
1. User: reckie login (enter credentials)
2. API: Return JWT token
3. CLI: Store token in .reckie (encrypted)
4. CLI: Include token in all requests:
   Authorization: Bearer <token>
5. API: Validate token, extract user_id
```

### Rate Limiting

**Per User**:
- Max 60 requests/minute per conversation
- Max 10 concurrent conversations per user

**Response Header**:
```http
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1696278000
```

**CLI Behavior**:

If rate limited (HTTP 429):
```
⚠️  Rate limit exceeded

You have made too many requests. Please wait 30 seconds.

Retrying in: 30s... 29s... 28s...
```

---

## Future Enhancements

### 1. Streaming Responses

**Use Case**: Show LLM-generated content in real-time

**Protocol**:
- WebSocket connection for streaming
- Server sends incremental updates
- CLI renders progressively

### 2. Rich Media Attachments

**Use Case**: Upload images, diagrams as part of document

**Protocol**:
```json
{
  "action": "prompt_user",
  "data": {
    "question_id": "q5",
    "prompt": "Upload system architecture diagram",
    "input_type": "file",
    "allowed_types": ["image/png", "image/jpeg"],
    "max_size": 5242880
  }
}
```

### 3. Real-Time Collaboration

**Use Case**: Multiple users editing same document

**Protocol**:
- WebSocket connection for real-time updates
- Broadcast changes to all connected clients
- Operational Transform for conflict resolution

### 4. Undo/Redo

**Use Case**: Revert to previous workflow step

**Protocol**:
```json
{
  "action": "undo",
  "data": {
    "steps": 1
  }
}
```

CLI sends undo request, API reverts conversation state.

---

## Glossary

- **Action**: Type of response (prompt_user, update_content, complete, error)
- **Conversation ID**: Unique identifier for workflow session
- **Question ID**: Unique identifier for question within workflow
- **Recoverable Error**: Error that allows user to retry
- **Auto-Continue**: Flag to automatically fetch next action
- **Semantic Validation**: LLM-based validation of answer quality

---

## References

- **Feature F7**: CLI MVP
- **Epic F3-E1**: OpenAI Conversation Chain
- **LangChain Documentation**: https://python.langchain.com/docs/modules/memory/

---

**Document Version**: 1.0
**Last Reviewed**: 2025-10-02
**Next Review**: After Epic F7-E4 completion
