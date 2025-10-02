# Feature F7: CLI MVP - Local-First Document Management

**Status**: Draft
**Priority**: P0 (MVP Feature)
**Created**: 2025-10-02
**Last Updated**: 2025-10-02

---

## Overview

A Python CLI tool that provides a local-first development experience for managing hierarchical documents. Users work with markdown files in a local directory structure that mirrors the document hierarchy, with bidirectional sync to the backend API.

**Key Innovation**: Local markdown files + API-driven workflows = Git-like UX for document management

---

## Vision Statement

Enable developers and product managers to manage hierarchical product documentation (Vision → Feature → Epic → User Story) using familiar file-based workflows while leveraging AI-powered document creation through API-driven interactive sessions.

---

## User Personas

1. **Developer** - Creates User Stories, Epics, and Features linked to Vision
2. **Product Manager** - Creates Vision, Features, and manages roadmap
3. **Tech Lead** - Reviews document hierarchy, creates technical specifications

---

## Core Use Cases

### UC1: First-Time Setup
**Actor**: New User
**Precondition**: None
**Flow**:
1. User runs `reckie init`
2. CLI prompts for name and email
3. CLI creates `.reckie` config file with user info and default directory (`./reckie`)
4. CLI creates empty `reckie/` directory structure

**Postcondition**: User configured, ready to sync

### UC2: Sync Documents from API
**Actor**: User
**Precondition**: `.reckie` config exists
**Flow**:
1. User runs `reckie sync`
2. CLI connects to API, fetches all documents for user
3. For each document:
   - Check if local file exists
   - Compare version numbers (document.version vs local .status file)
   - **If local file is newer**: Warn user, create backup `{filename}-backup-{n}.md`, overwrite with API version
   - **If local file doesn't exist or is older**: Create/update local file
   - Create `.status.md` file with document metadata
4. CLI reports sync summary (created, updated, backed up files)

**Postcondition**: Local files match API state, conflicts backed up

### UC3: Create New Document
**Actor**: User
**Precondition**: Documents synced
**Flow**:
1. User runs `reckie create`
2. CLI fetches document types from API, filters out:
   - Single-instance types that already exist (e.g., Vision)
   - Types with unfulfilled dependencies
3. CLI prompts user to select document type
4. **If hierarchical type** (requires parent):
   - CLI lists available parents (filtered by document type configuration)
   - User selects parent
5. CLI prompts for mandatory fields (title, etc.)
6. CLI sends create request to API
7. API creates document in database, returns document ID and initial state
8. CLI creates local file in appropriate directory
9. CLI creates `.status.md` file
10. **If document type has interactive workflow**:
    - CLI enters interactive session (see UC4)

**Postcondition**: Document created in DB and locally, workflow started if applicable

### UC4: Interactive Document Editing Session
**Actor**: User
**Precondition**: Document created, workflow configured
**Flow**:
1. CLI sends "start workflow" request to API with document ID
2. API responds with structured action (question, update, complete)
3. **Action Type: prompt_user**:
   - CLI displays question prompt
   - User provides answer (or skips with `/skip`, or exits with `/done`)
   - CLI sends answer to API, waits for next action
4. **Action Type: update_content**:
   - CLI receives updated markdown content
   - CLI writes to local file
   - CLI displays diff summary
   - CLI waits for next action
5. **Action Type: complete**:
   - CLI displays completion message
   - Workflow ends
6. **User exits early** (`/done`):
   - CLI sends "finish workflow" signal to API
   - API saves current state
   - CLI displays "Workflow paused" message

**Postcondition**: Document content updated based on user inputs

### UC5: View Document Status
**Actor**: User
**Precondition**: Documents synced
**Flow**:
1. User runs `reckie status`
2. CLI scans `reckie/` directory
3. For each document:
   - Read `.status.md` file
   - Display: name, type, status (draft/in_progress/complete/stale), version
4. CLI highlights documents with "stale" status (ripple effect triggered)

**Postcondition**: User sees current state of all documents

---

## File System Structure

### Directory Layout

```
project-root/
├── .reckie                          # CLI config (JSON)
└── reckie/                          # Document workspace
    ├── vision.md                    # Single Vision document
    ├── .vision.status.md            # Vision metadata
    ├── features/
    │   ├── feature-f1-user-auth/
    │   │   ├── feature-f1-user-auth.md
    │   │   ├── .feature-f1-user-auth.status.md
    │   │   └── epics/
    │   │       ├── epic-f1-e1-oauth/
    │   │       │   ├── epic-f1-e1-oauth.md
    │   │       │   ├── .epic-f1-e1-oauth.status.md
    │   │       │   └── user-stories/
    │   │       │       ├── user-story-f1-e1-s1-google-oauth.md
    │   │       │       ├── .user-story-f1-e1-s1-google-oauth.status.md
    │   │       │       ├── user-story-f1-e1-s2-github-oauth.md
    │   │       │       └── .user-story-f1-e1-s2-github-oauth.status.md
    │   │       └── epic-f1-e2-sessions/
    │   │           ├── epic-f1-e2-sessions.md
    │   │           └── .epic-f1-e2-sessions.status.md
    │   └── feature-f2-document-mgmt/
    │       ├── feature-f2-document-mgmt.md
    │       └── .feature-f2-document-mgmt.status.md
    └── research/
        ├── research-langchain-pgvector.md
        └── .research-langchain-pgvector.status.md
```

### File Naming Convention

**Hybrid Pattern**: `{document-type}-{id}-{slug}`

**Examples**:
- `feature-f1-user-authentication.md`
- `epic-f1-e2-session-management.md`
- `user-story-f1-e2-s3-jwt-tokens.md`
- `research-langchain-integration.md`

**Rules**:
- ID component: From document type prefix + sequence (e.g., F1, F1-E2, F1-E2-S3)
- Slug component: Kebab-case derived from title
- Max length: 80 characters
- Special chars: Replace with hyphens

### Status File Format

**`.{filename}.status.md`** - Human-readable metadata

```markdown
# Document Status

**Document ID**: `550e8400-e29b-41d4-a716-446655440000`
**Document Type**: `feature_document`
**Version**: `3`
**Status**: `in_progress`
**Created**: `2025-10-02T10:30:00Z`
**Updated**: `2025-10-02T14:45:00Z`
**Author**: `john.doe@example.com`

## Parent
- **Vision**: `vision.md` (`a1b2c3d4-...`)

## Children
- **Epic F1-E1**: `epics/epic-f1-e1-oauth/epic-f1-e1-oauth.md`
- **Epic F1-E2**: `epics/epic-f1-e2-sessions/epic-f1-e2-sessions.md`

## Metadata
```json
{
  "priority": "P0",
  "story_points": 13,
  "sprint": "Sprint 5"
}
```

## Notes
This document was last synced on 2025-10-02 at 14:45 UTC.
Version 3 includes updates to authentication flow based on security review.
```

**Key Fields**:
- `Document ID` - UUID from database
- `Version` - Optimistic locking version number
- `Status` - draft | in_progress | complete | stale
- `Parent/Children` - References to related documents (for navigation)
- `Metadata` - Custom JSONB metadata from database

---

## Configuration File

**`.reckie`** - CLI configuration (JSON)

```json
{
  "version": "1.0",
  "user": {
    "name": "John Doe",
    "email": "john.doe@example.com"
  },
  "api": {
    "base_url": "http://localhost:8000",
    "timeout": 30
  },
  "workspace": {
    "directory": "./reckie",
    "backup_directory": "./reckie/.backups"
  },
  "sync": {
    "auto_backup_on_conflict": true,
    "max_backups_per_file": 5
  }
}
```

---

## Sync Conflict Resolution

### Conflict Detection Strategy

**Compare Version Numbers**:
- **Local version** - Stored in `.status.md`
- **Remote version** - From API response

**Conflict Scenarios**:

| Local Version | Remote Version | Action |
|---------------|----------------|--------|
| Does not exist | N | Create local file + status |
| N | N | No action (in sync) |
| N-1 | N | Update local file (normal sync) |
| N | N-1 | **CONFLICT** - Local is newer than remote |
| N+1 | N | **CONFLICT** - Local is ahead of remote |

### Conflict Resolution Flow

**When local file is newer**:

1. **Warn User**:
   ```
   ⚠️  CONFLICT: Local file is newer than remote

   File: feature-f1-user-auth.md
   Local Version: 5
   Remote Version: 4

   Action: Creating backup and overwriting with remote version.
   ```

2. **Create Backup**:
   - Find next available backup number (check existing backups)
   - Copy local file to `.backups/feature-f1-user-auth-backup-1.md`
   - Copy local status to `.backups/.feature-f1-user-auth-backup-1.status.md`

3. **Overwrite with Remote**:
   - Write remote content to local file
   - Update `.status.md` with remote version

4. **Log Conflict**:
   - Append to `.reckie.log`:
     ```
     2025-10-02 14:45:32 [CONFLICT] feature-f1-user-auth.md: local=v5, remote=v4, backup created
     ```

**Manual Intervention**:
User can review backup and decide:
- Accept remote version (do nothing)
- Restore local version (manual copy + `reckie push` in future)
- Merge changes manually (edit file, then `reckie push` in future)

---

## API Response Protocol

### Structured Protocol for CLI Interactions

API endpoints return JSON responses with action directives that drive CLI behavior.

### Response Structure

```json
{
  "action": "prompt_user | update_content | complete | error",
  "data": { /* action-specific payload */ },
  "conversation_id": "uuid",
  "document_id": "uuid",
  "timestamp": "2025-10-02T14:45:00Z"
}
```

### Action Types

#### 1. `prompt_user` - Ask User for Input

**Purpose**: Collect information from user during interactive workflow

**Response Example**:
```json
{
  "action": "prompt_user",
  "data": {
    "question_id": "q1",
    "prompt": "What is the main goal of this feature?",
    "help_text": "Describe the primary problem this feature solves for users.",
    "required": true,
    "allow_skip": true,
    "allow_finish": true,
    "input_type": "text",
    "validation": {
      "min_length": 10,
      "max_length": 500
    }
  },
  "conversation_id": "c123...",
  "document_id": "d456..."
}
```

**CLI Behavior**:
1. Display prompt with help text
2. Wait for user input
3. Show available commands: `/skip`, `/done`, `/help`
4. Validate input (min/max length)
5. Send answer to API via POST `/api/v1/conversations/{id}/respond`

**User Commands**:
- `/skip` - Skip this question (if `allow_skip: true`)
- `/done` - Finish workflow early (if `allow_finish: true`)
- `/help` - Show help text again

#### 2. `update_content` - Update Local File

**Purpose**: Apply AI-generated content changes to local file

**Response Example**:
```json
{
  "action": "update_content",
  "data": {
    "document_id": "d456...",
    "content_markdown": "# Feature: User Authentication\n\n## Overview\n...",
    "version": 2,
    "change_summary": "Added overview section based on user input",
    "diff_preview": "@@ -1,3 +1,8 @@\n # Feature: User Authentication\n+\n+## Overview\n+..."
  },
  "conversation_id": "c123...",
  "document_id": "d456..."
}
```

**CLI Behavior**:
1. Write `content_markdown` to local file
2. Update version in `.status.md`
3. Display change summary and diff preview
4. Automatically continue to next action (send GET `/api/v1/conversations/{id}/next`)

#### 3. `complete` - Workflow Finished

**Purpose**: Signal successful completion of interactive workflow

**Response Example**:
```json
{
  "action": "complete",
  "data": {
    "message": "Feature document created successfully!",
    "final_status": "draft",
    "next_steps": [
      "Review the generated content in feature-f1-user-auth.md",
      "Create child Epic documents using `reckie create`",
      "Run `reckie status` to see document hierarchy"
    ]
  },
  "conversation_id": "c123...",
  "document_id": "d456..."
}
```

**CLI Behavior**:
1. Display completion message
2. Show next steps as numbered list
3. Exit interactive mode
4. Return to main CLI prompt

#### 4. `error` - Handle Errors

**Purpose**: Communicate errors during workflow

**Response Example**:
```json
{
  "action": "error",
  "data": {
    "error_code": "VALIDATION_FAILED",
    "message": "Answer too short (minimum 10 characters)",
    "recoverable": true,
    "retry_action": "Please provide a more detailed answer."
  },
  "conversation_id": "c123...",
  "document_id": "d456..."
}
```

**CLI Behavior**:
1. Display error message in red
2. If `recoverable: true`, allow user to retry
3. If `recoverable: false`, exit workflow with error

---

## CLI Commands

### `reckie init`

**Purpose**: First-time setup

**Interactive Prompts**:
```
Welcome to Reckie CLI!

Let's set up your workspace.

Name: [input]
Email: [input]
API URL (default: http://localhost:8000): [input or Enter]
Workspace directory (default: ./reckie): [input or Enter]

✓ Configuration saved to .reckie
✓ Workspace directory created at ./reckie

Run `reckie sync` to download your documents.
```

**Creates**:
- `.reckie` config file
- `reckie/` directory

### `reckie sync`

**Purpose**: Sync documents from API to local files

**Output**:
```
Syncing documents from API...

✓ Fetched 15 documents from API
✓ Created 3 new files
✓ Updated 2 files
⚠️  1 conflict detected (backup created)

Summary:
  Created:
    - feature-f3-document-mgmt.md
    - epic-f3-e1-create-document.md
    - user-story-f3-e1-s1-api-endpoint.md

  Updated:
    - feature-f1-user-auth.md (v4 → v5)
    - epic-f1-e1-oauth.md (v2 → v3)

  Conflicts:
    - vision.md (local v3, remote v2) → backup created at .backups/vision-backup-1.md

Run `reckie status` to see document statuses.
```

**Flags**:
- `--force` - Overwrite all local files without backup
- `--dry-run` - Preview changes without applying

### `reckie create`

**Purpose**: Create new document

**Flow**:
```
Select document type:
  1. Research Document
  2. Feature Document
  3. Epic Document
  4. User Story Document
  5. Testing Strategy
  6. Testing Plan

Choice: [input]

Select parent Feature:
  1. Feature F1: User Authentication
  2. Feature F2: Document Management
  3. Feature F3: Workflow Engine

Choice: [input]

Title: [input]
Description (optional): [input]

✓ Document created: epic-f1-e3-permissions.md
✓ Status file created: .epic-f1-e3-permissions.status.md

Starting interactive workflow...
[Enters interactive session - see UC4]
```

### `reckie status`

**Purpose**: View all documents and their statuses

**Output**:
```
Document Status Overview:

Vision
  ✓ vision.md (v3, complete)

Features
  ⚠️  feature-f1-user-auth.md (v5, stale)
      Epics:
        ✓ epic-f1-e1-oauth.md (v3, complete)
            User Stories:
              ✓ user-story-f1-e1-s1-google-oauth.md (v2, complete)
              ⚠️  user-story-f1-e1-s2-github-oauth.md (v1, stale)
        🔄 epic-f1-e2-sessions.md (v2, in_progress)

  ✓ feature-f2-document-mgmt.md (v1, draft)

Research
  ✓ research-langchain-pgvector.md (v4, complete)

Legend:
  ✓ = complete
  🔄 = in_progress
  📝 = draft
  ⚠️  = stale (needs review due to parent changes)
```

**Flags**:
- `--type <document_type>` - Filter by document type
- `--status <status>` - Filter by status (draft, in_progress, complete, stale)

### `reckie edit <document_id>`

**Purpose**: Resume interactive workflow for existing document

**Output**:
```
Resuming workflow for: epic-f1-e2-sessions.md

[Enters interactive session - see UC4]
```

### `reckie delete <document_id>` *(Post-MVP)*

**Purpose**: Delete document from database

**Flow**:
```
⚠️  WARNING: This will delete the document from the database.

Document: epic-f1-e2-sessions.md
Children: 3 user stories

Delete children as well? (y/N): [input]

Confirm deletion? (type 'delete' to confirm): [input]

✓ Document deleted from database
ℹ️  Local files will be removed on next sync
```

---

## MVP Scope

### In Scope

✅ **First-Time Setup**:
- `reckie init` command
- User info collection (name, email)
- `.reckie` config file creation

✅ **Document Sync**:
- `reckie sync` command
- Download all documents from API
- Create local file structure (directory hierarchy)
- Conflict detection with backup creation
- Version comparison (optimistic locking)

✅ **Create New Document**:
- `reckie create` command
- Document type selection (filtered list)
- Parent selection (for hierarchical documents)
- Mandatory field prompts
- Local file creation

✅ **Interactive Workflows**:
- API-driven question/answer flow
- Structured protocol (prompt_user, update_content, complete, error)
- User commands: `/skip`, `/done`, `/help`
- Real-time content updates to local files

✅ **Status Viewing**:
- `reckie status` command
- Hierarchical status display
- Status indicators (draft, in_progress, complete, stale)

✅ **File System Structure**:
- Hybrid naming: `{type}-{id}-{slug}.md`
- Directory hierarchy: features/epics/user-stories
- Status files: `.{filename}.status.md` (markdown format)
- Backup directory: `.backups/`

✅ **Unauthenticated API Access** (MVP):
- User info passed in API calls (name, email)
- No authentication required

### Out of Scope (Post-MVP)

❌ **Offline Mode**:
- No queue for changes when API unreachable
- Require API connection for all operations

❌ **Document Deletion**:
- No `reckie delete` command in MVP
- Deleting local files has no effect (repopulated on sync)

❌ **Cascade Delete**:
- No parent → children deletion
- Implement post-MVP with user confirmation

❌ **JWT Authentication**:
- MVP uses unauthenticated API calls
- JWT authentication added post-MVP

❌ **Push Local Changes to API**:
- MVP is read-only sync (API → local)
- `reckie push` command (local → API) in future

❌ **Real-Time Sync**:
- No file watchers or auto-sync
- Manual sync with `reckie sync` command

❌ **Git Integration**:
- No automatic git commits
- Users manage git separately

❌ **Advanced Filtering**:
- No search commands
- Basic filtering in `reckie status` only

---

## Technical Architecture

### Technology Stack

**CLI Framework**: Python + Click
- Click for command-line interface
- Rich for terminal formatting (colors, tables, spinners)
- Questionary for interactive prompts

**API Client**: Python + httpx
- Async HTTP client for API calls
- Timeout handling
- Retry logic with exponential backoff

**File System**: Python + pathlib
- Cross-platform path handling
- Safe file operations (atomic writes)

**Configuration**: JSON (`.reckie`)
- Simple key-value storage
- Human-readable format

### Project Structure

```
reckie-cli/
├── pyproject.toml              # Python package config
├── README.md
├── src/
│   └── reckie/
│       ├── __init__.py
│       ├── __main__.py         # Entry point
│       ├── cli/
│       │   ├── __init__.py
│       │   ├── commands.py     # Click commands
│       │   ├── init.py         # reckie init
│       │   ├── sync.py         # reckie sync
│       │   ├── create.py       # reckie create
│       │   ├── status.py       # reckie status
│       │   └── edit.py         # reckie edit
│       ├── api/
│       │   ├── __init__.py
│       │   ├── client.py       # HTTP client wrapper
│       │   ├── documents.py    # Document API calls
│       │   ├── workflows.py    # Workflow API calls
│       │   └── models.py       # Pydantic models for API responses
│       ├── fs/
│       │   ├── __init__.py
│       │   ├── workspace.py    # Workspace management
│       │   ├── sync.py         # Sync logic
│       │   ├── naming.py       # File naming conventions
│       │   └── status.py       # Status file read/write
│       ├── config/
│       │   ├── __init__.py
│       │   └── manager.py      # .reckie config management
│       └── interactive/
│           ├── __init__.py
│           ├── session.py      # Interactive workflow session
│           └── protocol.py     # API protocol handling
└── tests/
    ├── unit/
    ├── integration/
    └── fixtures/
```

### Key Classes

#### `APIClient`
```python
class APIClient:
    """HTTP client for API communication."""

    def __init__(self, base_url: str, timeout: int = 30):
        self.base_url = base_url
        self.timeout = timeout
        self.client = httpx.AsyncClient()

    async def get_documents(self, user_email: str) -> List[Document]:
        """Fetch all documents for user."""

    async def create_document(self, data: DocumentCreate) -> Document:
        """Create new document."""

    async def start_workflow(self, document_id: UUID) -> WorkflowResponse:
        """Start interactive workflow."""

    async def respond_to_workflow(
        self, conversation_id: UUID, answer: str
    ) -> WorkflowResponse:
        """Send user answer to workflow."""
```

#### `Workspace`
```python
class Workspace:
    """Manages local file system workspace."""

    def __init__(self, root_dir: Path):
        self.root_dir = root_dir
        self.backups_dir = root_dir / ".backups"

    def get_document_path(self, document: Document) -> Path:
        """Get file path for document based on hierarchy."""

    def read_status(self, document_path: Path) -> DocumentStatus:
        """Read .status.md file."""

    def write_document(self, document: Document, content: str):
        """Write document content to file."""

    def write_status(self, document: Document):
        """Write .status.md file."""

    def create_backup(self, document_path: Path) -> Path:
        """Create backup of local file."""
```

#### `SyncManager`
```python
class SyncManager:
    """Handles sync logic and conflict resolution."""

    def __init__(self, workspace: Workspace, api_client: APIClient):
        self.workspace = workspace
        self.api = api_client

    async def sync(self, user_email: str) -> SyncResult:
        """Sync documents from API to local."""
        # 1. Fetch all documents from API
        # 2. Compare with local files
        # 3. Detect conflicts (version comparison)
        # 4. Create backups for conflicts
        # 5. Write/update local files
        # 6. Return sync summary
```

#### `InteractiveSession`
```python
class InteractiveSession:
    """Manages interactive workflow session."""

    def __init__(
        self,
        api_client: APIClient,
        workspace: Workspace,
        document_id: UUID
    ):
        self.api = api_client
        self.workspace = workspace
        self.document_id = document_id
        self.conversation_id: Optional[UUID] = None

    async def start(self):
        """Start workflow session."""

    async def handle_prompt(self, action: PromptUserAction):
        """Handle prompt_user action."""
        # Display question
        # Wait for user input
        # Handle /skip, /done, /help
        # Send answer to API

    async def handle_update(self, action: UpdateContentAction):
        """Handle update_content action."""
        # Write content to local file
        # Update status file
        # Display diff
        # Continue to next action

    async def handle_complete(self, action: CompleteAction):
        """Handle complete action."""
        # Display completion message
        # Show next steps
        # Exit session
```

---

## API Endpoints

### Required API Endpoints (for MVP)

#### Document Management

**GET `/api/v1/documents`**
- Query param: `user_email` (MVP, no auth)
- Response: List of all documents for user
- Includes: id, type, title, content, version, status, parent_id, children_ids, metadata

**POST `/api/v1/documents`**
- Body: `DocumentCreate` (user_email, document_type, title, parent_id, metadata)
- Response: Created document with id

**GET `/api/v1/documents/{document_id}`**
- Response: Single document with full details

**GET `/api/v1/document-types`**
- Response: List of all document types with configurations
- Used to filter available types in `reckie create`

#### Workflow Management

**POST `/api/v1/workflows/start`**
- Body: `{ document_id: UUID }`
- Response: WorkflowResponse with first action (prompt_user)

**POST `/api/v1/workflows/{conversation_id}/respond`**
- Body: `{ answer: str }` or `{ command: "skip" | "done" }`
- Response: WorkflowResponse with next action

**GET `/api/v1/workflows/{conversation_id}/next`**
- Response: WorkflowResponse with next action
- Used after update_content to continue workflow

---

## Data Models

### API Response Models (Pydantic)

```python
from pydantic import BaseModel
from typing import Literal, Optional, List, Dict, Any
from uuid import UUID
from datetime import datetime

class Document(BaseModel):
    id: UUID
    user_email: str  # MVP: no user_id, just email
    document_type: str
    title: str
    content_markdown: Optional[str]
    version: int
    status: Literal["draft", "in_progress", "complete", "stale"]
    parent_id: Optional[UUID]
    children_ids: List[UUID]
    metadata: Dict[str, Any]
    created_at: datetime
    updated_at: datetime

class DocumentType(BaseModel):
    type_name: str
    display_name: str
    description: str
    single_instance: bool  # e.g., Vision can only exist once
    requires_parent: bool
    allowed_parent_types: List[str]
    has_interactive_workflow: bool

class WorkflowResponse(BaseModel):
    action: Literal["prompt_user", "update_content", "complete", "error"]
    data: Dict[str, Any]  # Action-specific payload
    conversation_id: UUID
    document_id: UUID
    timestamp: datetime

class PromptUserAction(BaseModel):
    question_id: str
    prompt: str
    help_text: Optional[str]
    required: bool
    allow_skip: bool
    allow_finish: bool
    input_type: Literal["text", "multiline", "choice"]
    validation: Optional[Dict[str, Any]]

class UpdateContentAction(BaseModel):
    document_id: UUID
    content_markdown: str
    version: int
    change_summary: str
    diff_preview: Optional[str]

class CompleteAction(BaseModel):
    message: str
    final_status: str
    next_steps: List[str]

class ErrorAction(BaseModel):
    error_code: str
    message: str
    recoverable: bool
    retry_action: Optional[str]
```

---

## Sync Algorithm

### Pseudocode

```python
async def sync_documents(user_email: str) -> SyncResult:
    """
    Sync documents from API to local workspace.

    Returns summary of created, updated, and conflicted files.
    """
    result = SyncResult()

    # 1. Fetch all documents from API
    remote_docs = await api.get_documents(user_email)

    # 2. Get local documents
    local_docs = workspace.get_all_documents()

    # 3. Build lookup maps
    remote_map = {doc.id: doc for doc in remote_docs}
    local_map = {doc.id: doc for doc in local_docs}

    # 4. Process each remote document
    for doc_id, remote_doc in remote_map.items():
        local_doc = local_map.get(doc_id)

        if local_doc is None:
            # New document - create locally
            workspace.write_document(remote_doc, remote_doc.content_markdown)
            workspace.write_status(remote_doc)
            result.created.append(remote_doc)

        elif local_doc.version < remote_doc.version:
            # Remote is newer - update locally
            workspace.write_document(remote_doc, remote_doc.content_markdown)
            workspace.write_status(remote_doc)
            result.updated.append(remote_doc)

        elif local_doc.version == remote_doc.version:
            # In sync - no action
            pass

        else:  # local_doc.version > remote_doc.version
            # CONFLICT - local is newer
            backup_path = workspace.create_backup(local_doc.path)
            workspace.write_document(remote_doc, remote_doc.content_markdown)
            workspace.write_status(remote_doc)
            result.conflicts.append({
                "document": remote_doc,
                "local_version": local_doc.version,
                "remote_version": remote_doc.version,
                "backup_path": backup_path
            })
            log_conflict(doc_id, local_doc.version, remote_doc.version)

    # 5. Check for orphaned local files (documents deleted from API)
    # MVP: Do nothing (documents repopulated on next sync)
    # Post-MVP: Could warn user or delete local files

    return result
```

### Conflict Detection Logic

```python
def detect_conflict(local_doc: LocalDocument, remote_doc: Document) -> bool:
    """
    Detect if local and remote versions conflict.

    Conflict occurs when:
    - Local version > remote version (local is ahead)

    No conflict when:
    - Local version < remote version (normal sync)
    - Local version == remote version (in sync)
    """
    return local_doc.version > remote_doc.version
```

### Backup Creation Logic

```python
def create_backup(document_path: Path) -> Path:
    """
    Create backup of local file with incremental numbering.

    Example:
    - First backup: feature-f1-user-auth-backup-1.md
    - Second backup: feature-f1-user-auth-backup-2.md
    """
    backups_dir = workspace.root_dir / ".backups"
    backups_dir.mkdir(exist_ok=True)

    # Find next available backup number
    backup_num = 1
    while True:
        backup_name = f"{document_path.stem}-backup-{backup_num}{document_path.suffix}"
        backup_path = backups_dir / backup_name
        if not backup_path.exists():
            break
        backup_num += 1

    # Copy file and status
    shutil.copy(document_path, backup_path)
    status_path = document_path.parent / f".{document_path.name}.status.md"
    if status_path.exists():
        backup_status_path = backups_dir / f".{backup_name}.status.md"
        shutil.copy(status_path, backup_status_path)

    return backup_path
```

---

## Interactive Workflow State Machine

### State Diagram

```
┌──────────────┐
│   START      │
└──────┬───────┘
       │
       ▼
┌──────────────────────┐
│ API: Start Workflow  │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Action: prompt_user  │ ◄──────┐
└──────┬───────────────┘        │
       │                        │
       ▼                        │
┌──────────────────────┐        │
│ User Input           │        │
├──────────────────────┤        │
│ - Answer             │        │
│ - /skip              │        │
│ - /done              │        │
└──────┬───────────────┘        │
       │                        │
       ├─ Answer ───────────────┘
       │
       ├─ /done ──────────────┐
       │                      │
       ▼                      ▼
┌──────────────────────┐  ┌─────────────┐
│ Action: update_content│  │ Action:     │
└──────┬───────────────┘  │ complete    │
       │                  └─────────────┘
       ▼
┌──────────────────────┐
│ Write to Local File  │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Continue (next action)│
└──────┬───────────────┘
       │
       │ ┌─ prompt_user ─────┐
       │ │                   │
       │ └───────────────────┘
       │
       ├─ complete ──────────┐
       │                     │
       ▼                     ▼
   ┌─────────┐          ┌──────┐
   │  ERROR  │          │ DONE │
   └─────────┘          └──────┘
```

### State Transitions

| Current State | User Input | Next Action | Side Effect |
|---------------|------------|-------------|-------------|
| prompt_user | Answer | API call → next action | Send answer to API |
| prompt_user | /skip | API call → next action | Send skip signal |
| prompt_user | /done | complete | Send finish signal |
| update_content | (auto) | API call → next action | Write file, update status |
| complete | (auto) | DONE | Display message, exit |
| error (recoverable) | Retry | prompt_user | Retry same question |
| error (non-recoverable) | (auto) | EXIT | Display error, exit |

---

## Error Handling

### Network Errors

**Scenario**: API unreachable

**Handling**:
```python
try:
    response = await api_client.get_documents(user_email)
except httpx.ConnectError:
    console.print("[red]✗ Cannot connect to API[/red]")
    console.print(f"API URL: {api_client.base_url}")
    console.print("\nPlease check:")
    console.print("  1. API server is running")
    console.print("  2. Network connection is available")
    console.print("  3. API URL in .reckie is correct")
    sys.exit(1)
```

### API Errors

**Scenario**: API returns 4xx or 5xx error

**Handling**:
```python
try:
    response = await api_client.create_document(data)
    response.raise_for_status()
except httpx.HTTPStatusError as e:
    if e.response.status_code == 400:
        console.print("[red]✗ Invalid document data[/red]")
        console.print(e.response.json().get("detail", "Unknown error"))
    elif e.response.status_code == 500:
        console.print("[red]✗ API server error[/red]")
        console.print("Please contact system administrator")
    else:
        console.print(f"[red]✗ API error: {e.response.status_code}[/red]")
    sys.exit(1)
```

### File System Errors

**Scenario**: Cannot write to local file

**Handling**:
```python
try:
    workspace.write_document(document, content)
except PermissionError:
    console.print(f"[red]✗ Permission denied writing to {document_path}[/red]")
    console.print("Please check file permissions")
    sys.exit(1)
except OSError as e:
    console.print(f"[red]✗ File system error: {e}[/red]")
    sys.exit(1)
```

### User Input Errors

**Scenario**: Invalid user input during workflow

**Handling**:
```python
answer = prompt("Answer: ")

# Validate locally first (before API call)
if action.validation:
    if len(answer) < action.validation.get("min_length", 0):
        console.print("[yellow]⚠  Answer too short, please provide more detail[/yellow]")
        continue  # Re-prompt
    if len(answer) > action.validation.get("max_length", 10000):
        console.print("[yellow]⚠  Answer too long, please be more concise[/yellow]")
        continue  # Re-prompt

# Send to API for semantic validation
response = await api_client.respond_to_workflow(conversation_id, answer)

if response.action == "error":
    if response.data["recoverable"]:
        console.print(f"[yellow]⚠  {response.data['message']}[/yellow]")
        console.print(response.data.get("retry_action", "Please try again."))
        continue  # Re-prompt
    else:
        console.print(f"[red]✗ {response.data['message']}[/red]")
        sys.exit(1)
```

---

## Testing Strategy

### Unit Tests

**Components to Test**:
- `FileNaming` - Slug generation, path construction
- `WorkspaceManager` - Status file read/write, backup creation
- `APIClient` - Request/response handling (mocked)
- `SyncManager` - Conflict detection logic
- `InteractiveSession` - Protocol handling

**Example Test**:
```python
def test_conflict_detection():
    """Test that local version > remote version triggers conflict."""
    local_doc = LocalDocument(version=5)
    remote_doc = Document(version=4)

    assert detect_conflict(local_doc, remote_doc) is True

def test_backup_numbering():
    """Test that backups are numbered incrementally."""
    workspace = Workspace(Path("/tmp/test"))

    # Create first backup
    backup1 = workspace.create_backup(Path("feature.md"))
    assert backup1.name == "feature-backup-1.md"

    # Create second backup
    backup2 = workspace.create_backup(Path("feature.md"))
    assert backup2.name == "feature-backup-2.md"
```

### Integration Tests

**Scenarios to Test**:
- Full sync flow (API → local files)
- Create document with interactive workflow
- Conflict resolution with backup creation
- Error handling (network failures, API errors)

**Example Test**:
```python
@pytest.mark.asyncio
async def test_sync_creates_local_files(mock_api, tmp_workspace):
    """Test that sync creates local files from API documents."""
    # Mock API returns 3 documents
    mock_api.get_documents.return_value = [
        Document(id=uuid4(), type="vision", title="Vision", version=1),
        Document(id=uuid4(), type="feature", title="Feature 1", version=1),
        Document(id=uuid4(), type="epic", title="Epic 1", version=1),
    ]

    sync_manager = SyncManager(tmp_workspace, mock_api)
    result = await sync_manager.sync("user@example.com")

    assert len(result.created) == 3
    assert (tmp_workspace.root_dir / "vision.md").exists()
    assert (tmp_workspace.root_dir / "features" / "feature-f1-feature-1" / "feature-f1-feature-1.md").exists()
```

### E2E Tests

**Scenarios to Test**:
- Full CLI flow: init → sync → create → status
- Interactive workflow with real API (testcontainers)
- Conflict resolution end-to-end

**Example Test**:
```python
def test_cli_full_workflow(testcontainers_api):
    """Test full CLI workflow from init to document creation."""
    # Run reckie init
    result = subprocess.run(
        ["reckie", "init"],
        input="John Doe\njohn@example.com\n\n\n",
        capture_output=True,
        text=True
    )
    assert result.returncode == 0
    assert Path(".reckie").exists()

    # Run reckie sync
    result = subprocess.run(["reckie", "sync"], capture_output=True)
    assert result.returncode == 0

    # Run reckie create (with mock interactive input)
    # ...
```

---

## Future Enhancements (Post-MVP)

### 1. Push Local Changes to API
**Description**: Allow users to edit local files and push changes back to API

**Commands**:
- `reckie push` - Push all local changes
- `reckie push <file>` - Push specific file

**Optimistic Locking**:
- Send version number with update request
- API rejects if version mismatch (concurrent edit)
- CLI prompts user to resolve conflict

### 2. JWT Authentication
**Description**: Replace user email with JWT token

**Changes**:
- `reckie login` - Authenticate with credentials, store JWT in `.reckie`
- Include `Authorization: Bearer <token>` in API requests
- Token refresh logic

### 3. Document Deletion
**Description**: Delete documents from database

**Commands**:
- `reckie delete <document_id>` - Delete single document
- `reckie delete <document_id> --cascade` - Delete with children

**Confirmation**:
- Prompt for confirmation
- Show list of affected documents (children)
- Type 'delete' to confirm

### 4. Real-Time Sync
**Description**: Watch local files for changes, auto-sync

**Implementation**:
- Use `watchdog` library to monitor file changes
- Debounce events (avoid rapid API calls)
- Background sync process

### 5. Git Integration
**Description**: Automatically commit changes to git

**Commands**:
- `reckie git enable` - Enable git integration
- Auto-commit after sync/create/edit
- Commit message includes document title and action

### 6. Search and Filtering
**Description**: Advanced search and filtering

**Commands**:
- `reckie search <query>` - Full-text search across documents
- `reckie list --type epic --status draft` - Filtered list

### 7. Diff Viewer
**Description**: Show detailed diffs before applying updates

**Implementation**:
- Use `difflib` or `diff-match-patch`
- Colorized diff output (red = removed, green = added)
- Interactive approval (y/n)

### 8. Configuration Profiles
**Description**: Support multiple API environments

**Commands**:
- `reckie profile add prod http://api.prod.com`
- `reckie profile use prod`

**Config**:
```json
{
  "profiles": {
    "local": {"api_url": "http://localhost:8000"},
    "staging": {"api_url": "https://staging-api.example.com"},
    "prod": {"api_url": "https://api.example.com"}
  },
  "active_profile": "local"
}
```

### 9. Document Templates
**Description**: Create custom templates for document types

**Implementation**:
- Store templates in `reckie/.templates/`
- Use Jinja2 for variable substitution
- `reckie create --template <name>`

### 10. Export to External Systems
**Description**: Export documents to Confluence, Notion, GitHub Wiki

**Commands**:
- `reckie export --format confluence --destination <url>`
- `reckie export --format github-wiki --repo <owner/repo>`

---

## Epics Breakdown

### Epic F7-E1: CLI Foundation (5 SP)
**User Stories**:
- US-F7-E1-S1: Project setup (Python, Click, httpx, Rich) (1 SP)
- US-F7-E1-S2: `reckie init` command (user setup, config file) (2 SP)
- US-F7-E1-S3: Configuration manager (read/write `.reckie`) (1 SP)
- US-F7-E1-S4: API client wrapper (httpx integration) (1 SP)

### Epic F7-E2: Document Sync (8 SP)
**User Stories**:
- US-F7-E2-S1: Workspace manager (file system operations) (2 SP)
- US-F7-E2-S2: File naming conventions (hybrid pattern) (1 SP)
- US-F7-E2-S3: Status file read/write (markdown format) (2 SP)
- US-F7-E2-S4: Sync algorithm (fetch, compare, write) (2 SP)
- US-F7-E2-S5: Conflict detection and backup creation (1 SP)

### Epic F7-E3: Create Document (5 SP)
**User Stories**:
- US-F7-E3-S1: `reckie create` command (document type selection) (2 SP)
- US-F7-E3-S2: Parent selection (hierarchical documents) (1 SP)
- US-F7-E3-S3: Mandatory field prompts (1 SP)
- US-F7-E3-S4: Local file creation (directory hierarchy) (1 SP)

### Epic F7-E4: Interactive Workflows (8 SP)
**User Stories**:
- US-F7-E4-S1: API protocol models (Pydantic models for actions) (1 SP)
- US-F7-E4-S2: Interactive session manager (state machine) (3 SP)
- US-F7-E4-S3: Handle `prompt_user` action (question prompts, user commands) (2 SP)
- US-F7-E4-S4: Handle `update_content` action (write to file, diff display) (1 SP)
- US-F7-E4-S5: Handle `complete` and `error` actions (1 SP)

### Epic F7-E5: Status and Viewing (3 SP)
**User Stories**:
- US-F7-E5-S1: `reckie status` command (hierarchical display) (2 SP)
- US-F7-E5-S2: Status indicators (draft, in_progress, complete, stale) (1 SP)

### Epic F7-E6: Testing and Documentation (5 SP)
**User Stories**:
- US-F7-E6-S1: Unit tests (FileNaming, SyncManager, etc.) (2 SP)
- US-F7-E6-S2: Integration tests (sync flow, create flow) (2 SP)
- US-F7-E6-S3: CLI README and usage documentation (1 SP)

**Total Story Points**: 34 SP

---

## Acceptance Criteria (Feature Level)

### CLI MVP is complete when:

✅ **Setup and Configuration**:
- [ ] User can run `reckie init` and provide name/email
- [ ] `.reckie` config file is created with correct structure
- [ ] `reckie/` workspace directory is created

✅ **Document Sync**:
- [ ] User can run `reckie sync` to download all documents
- [ ] Local files are created with correct directory hierarchy
- [ ] Status files (`.status.md`) are created for each document
- [ ] Conflict detection works (version comparison)
- [ ] Backups are created for conflicting files (`.backups/` directory)
- [ ] Sync summary is displayed (created, updated, conflicts)

✅ **Create Document**:
- [ ] User can run `reckie create` and see filtered document types
- [ ] User can select parent for hierarchical documents
- [ ] User can provide mandatory fields (title, etc.)
- [ ] Document is created in database via API
- [ ] Local file and status file are created

✅ **Interactive Workflows**:
- [ ] Interactive session starts after document creation
- [ ] User sees questions one at a time
- [ ] User can answer, skip (`/skip`), or finish (`/done`)
- [ ] Document content updates are written to local file
- [ ] Completion message is displayed with next steps

✅ **Status Viewing**:
- [ ] User can run `reckie status` to see all documents
- [ ] Documents are displayed in hierarchical structure
- [ ] Status indicators are shown (✓, 🔄, 📝, ⚠️)
- [ ] Stale documents are highlighted

✅ **Error Handling**:
- [ ] Network errors are caught and user-friendly messages shown
- [ ] API errors (4xx, 5xx) are handled gracefully
- [ ] File system errors (permissions) are caught
- [ ] Invalid user input is validated before API call

✅ **Testing**:
- [ ] Unit tests cover core logic (≥85% coverage)
- [ ] Integration tests verify sync and create flows
- [ ] E2E tests validate full CLI workflow

---

## Open Questions

1. **Document ID Format**: Should IDs in filenames be numeric (F1, F1-E2) or UUIDs?
   - **Current**: Hybrid with numeric IDs (F1, F1-E2-S3)
   - **Alternative**: Use UUIDs for uniqueness (longer filenames)

2. **Status File Location**: Should status files be in same directory or separate `.status/` folder?
   - **Current**: Same directory as document (`.{filename}.status.md`)
   - **Alternative**: Separate `.status/` subdirectory

3. **Backup Retention**: How many backups should be kept per file?
   - **Current**: Unlimited (all backups kept)
   - **Alternative**: Keep last N backups (configurable in `.reckie`)

4. **Concurrent Edits**: How should CLI handle case where two users edit same document?
   - **Current**: Optimistic locking (version check on sync)
   - **Future**: Real-time collaboration with WebSockets

5. **Large Documents**: Should CLI paginate or truncate very large documents?
   - **Current**: No pagination (display full content)
   - **Future**: Paginate status output, truncate diffs

---

## Success Metrics

### MVP Success Criteria

1. **User Adoption**: 10+ users actively using CLI for document management
2. **Sync Reliability**: <1% sync failures due to CLI bugs
3. **Workflow Completion**: 80% of interactive workflows completed successfully
4. **Conflict Rate**: <5% of syncs result in conflicts
5. **User Satisfaction**: Average rating ≥4/5 in feedback survey

### Performance Targets

- **Sync Speed**: Sync 100 documents in <5 seconds
- **Startup Time**: CLI startup <500ms
- **Interactive Latency**: <2 seconds per workflow turn
- **File Write Speed**: <100ms per document

---

## Dependencies

### External Dependencies

1. **Backend API**: Document and workflow endpoints must be implemented
2. **Database**: PostgreSQL with document data
3. **LangChain**: Conversation workflows behind API

### Python Libraries

```toml
[tool.poetry.dependencies]
python = "^3.11"
click = "^8.1.0"              # CLI framework
httpx = "^0.27.0"             # Async HTTP client
rich = "^13.7.0"              # Terminal formatting
questionary = "^2.0.1"        # Interactive prompts
pydantic = "^2.6.0"           # Data validation
pathlib = "^1.0.1"            # Cross-platform paths

[tool.poetry.group.dev.dependencies]
pytest = "^8.0.0"
pytest-asyncio = "^0.23.0"
pytest-cov = "^4.1.0"
mypy = "^1.8.0"
black = "^24.1.0"
isort = "^5.13.0"
```

---

## Risks and Mitigations

### Risk 1: API Changes Break CLI
**Likelihood**: Medium
**Impact**: High
**Mitigation**:
- Version API endpoints (`/api/v1/`)
- CLI checks API version on startup
- Display warning if version mismatch

### Risk 2: Sync Conflicts Are Confusing
**Likelihood**: Medium
**Impact**: Medium
**Mitigation**:
- Clear conflict messages with examples
- Automatic backup creation
- Documentation on conflict resolution

### Risk 3: Large Document Sets Slow Down Sync
**Likelihood**: Low
**Impact**: Medium
**Mitigation**:
- Incremental sync (only changed documents)
- Pagination for API requests
- Local caching of document metadata

### Risk 4: Users Lose Work Due to Overwrite
**Likelihood**: Low
**Impact**: High
**Mitigation**:
- Always create backups before overwriting
- Log all overwrites to `.reckie.log`
- Post-MVP: Add `reckie restore` command

---

## Glossary

- **CLI**: Command-Line Interface
- **MVP**: Minimum Viable Product
- **API**: Application Programming Interface (backend REST API)
- **Sync**: Synchronize documents from API to local files
- **Conflict**: Local file is newer than remote (version mismatch)
- **Backup**: Copy of local file before overwriting
- **Status File**: Metadata file (`.status.md`) for each document
- **Workspace**: Local `reckie/` directory containing documents
- **Interactive Workflow**: API-driven question/answer session
- **Optimistic Locking**: Version-based concurrency control

---

## References

- **Domain Model**: `wiki/domain-model.md`
- **Feature F2**: Document Type Configuration
- **Feature F3**: LangChain Integration
- **Epic F1-E5**: Document Relationships and Hierarchy

---

**Document Version**: 1.0
**Last Reviewed**: 2025-10-02
**Next Review**: After Epic F7-E1 completion
