# Epic F7-E2: Document Sync

**Feature**: F7 - CLI MVP
**Epic ID**: F7-E2
**Status**: Draft
**Priority**: P0
**Story Points**: 8
**Created**: 2025-10-02
**Last Updated**: 2025-10-02

---

## Epic Goal

Enable bidirectional sync between local markdown files and backend API, including conflict detection, version comparison, and automatic backup creation to ensure users never lose work.

---

## Success Criteria

- [ ] User can run `reckie sync` to download all documents
- [ ] Local files are created with correct directory hierarchy
- [ ] Status files (`.{filename}.status.md`) track metadata
- [ ] Conflict detection compares version numbers (optimistic locking)
- [ ] Conflicting local files are backed up automatically
- [ ] Sync summary displays created, updated, and conflicted files
- [ ] All components have 85%+ test coverage

---

## User Stories

### US-F7-E2-S1: Workspace Manager (File System Operations)

**Story Points**: 2

**Description**:
As a **CLI component**, I want a workspace manager to handle all file system operations (create, read, write directories/files) so that document sync has a reliable abstraction for local storage.

**Acceptance Criteria**:
- [ ] `Workspace` class implemented in `src/reckie/fs/workspace.py`
- [ ] Constructor accepts `root_dir: Path` (workspace directory)
- [ ] Methods:
  - `get_document_path(document: Document) -> Path` - Get file path based on hierarchy
  - `create_directory_structure(document: Document)` - Create parent directories
  - `read_document(document_path: Path) -> str` - Read markdown content
  - `write_document(document: Document, content: str)` - Write markdown file
  - `document_exists(document_id: UUID) -> bool` - Check if local file exists
  - `get_all_document_paths() -> List[Path]` - List all document files
  - `create_backup(document_path: Path) -> Path` - Create backup in `.backups/`
- [ ] Directory structure follows hierarchy:
  ```
  reckie/
  ├── vision.md
  ├── features/
  │   └── feature-f1-user-auth/
  │       ├── feature-f1-user-auth.md
  │       └── epics/
  │           └── epic-f1-e1-oauth/
  │               ├── epic-f1-e1-oauth.md
  │               └── user-stories/
  │                   └── user-story-f1-e1-s1-google.md
  └── research/
      └── research-langchain.md
  ```
- [ ] Atomic file writes (write to temp file, then rename)
- [ ] Handle permissions errors gracefully
- [ ] Unit tests for all methods

**Technical Notes**:
- Use `pathlib.Path` for cross-platform compatibility
- Create parent directories automatically (`mkdir(parents=True, exist_ok=True)`)
- Use atomic writes to prevent corruption:
  ```python
  temp_path = document_path.with_suffix(".tmp")
  temp_path.write_text(content)
  temp_path.replace(document_path)
  ```

**Example Usage**:
```python
workspace = Workspace(Path("./reckie"))

# Create document file
document = Document(
    id=uuid4(),
    document_type="feature",
    title="User Authentication",
    content_markdown="# Feature: User Auth..."
)

path = workspace.get_document_path(document)
# Returns: reckie/features/feature-f1-user-authentication/feature-f1-user-authentication.md

workspace.write_document(document, document.content_markdown)
# Creates directory and writes file atomically
```

---

### US-F7-E2-S2: File Naming Conventions (Hybrid Pattern)

**Story Points**: 1

**Description**:
As a **workspace manager**, I want a file naming module to generate consistent filenames from document data so that all documents follow the hybrid naming pattern (`{type}-{id}-{slug}.md`).

**Acceptance Criteria**:
- [ ] `FileNaming` utility class in `src/reckie/fs/naming.py`
- [ ] Methods:
  - `generate_filename(document: Document) -> str` - Full filename with extension
  - `generate_slug(title: str, max_length: int = 50) -> str` - Kebab-case slug
  - `extract_document_id(filename: str) -> str` - Extract ID from filename
  - `parse_filename(filename: str) -> dict` - Parse type, id, slug
- [ ] Hybrid pattern: `{document_type}-{id}-{slug}.md`
  - Example: `feature-f1-user-authentication.md`
  - Example: `epic-f1-e2-session-management.md`
  - Example: `user-story-f1-e2-s3-jwt-tokens.md`
- [ ] Slug generation rules:
  - Convert to lowercase
  - Replace spaces with hyphens
  - Remove special characters (keep only alphanumeric and hyphens)
  - Max length: 50 characters
  - Truncate on word boundary if too long
- [ ] ID format:
  - Feature: `f{n}` (e.g., `f1`, `f2`)
  - Epic: `f{n}-e{m}` (e.g., `f1-e1`, `f1-e2`)
  - User Story: `f{n}-e{m}-s{p}` (e.g., `f1-e1-s1`)
  - Research: `r{n}` (e.g., `r1`)
- [ ] Handle edge cases:
  - Empty title → use document type + ID only
  - Duplicate filenames → append UUID suffix
- [ ] Unit tests for slug generation, ID extraction, parsing

**Technical Notes**:
- Use regex for slug generation:
  ```python
  import re
  def generate_slug(title: str, max_length: int = 50) -> str:
      slug = re.sub(r'[^\w\s-]', '', title.lower())
      slug = re.sub(r'[\s_]+', '-', slug)
      return slug[:max_length].strip('-')
  ```

**Example Usage**:
```python
naming = FileNaming()

document = Document(
    id=uuid4(),
    document_type="feature",
    title="User Authentication System",
    metadata={"feature_id": "f1"}
)

filename = naming.generate_filename(document)
# Returns: "feature-f1-user-authentication-system.md"

slug = naming.generate_slug("User Authentication System")
# Returns: "user-authentication-system"

parsed = naming.parse_filename("feature-f1-user-auth.md")
# Returns: {"type": "feature", "id": "f1", "slug": "user-auth"}
```

---

### US-F7-E2-S3: Status File Read/Write (Markdown Format)

**Story Points**: 2

**Description**:
As a **workspace manager**, I want to read and write `.{filename}.status.md` files so that I can track document metadata (version, status, relationships) locally for sync conflict detection.

**Acceptance Criteria**:
- [ ] `StatusFile` class in `src/reckie/fs/status.py`
- [ ] Methods:
  - `read_status(document_path: Path) -> DocumentStatus` - Read status file
  - `write_status(document_path: Path, status: DocumentStatus)` - Write status file
  - `status_exists(document_path: Path) -> bool` - Check if status file exists
- [ ] Status file format (Markdown):
  ```markdown
  # Document Status

  **Document ID**: `550e8400-e29b-41d4-a716-446655440000`
  **Document Type**: `feature_document`
  **Version**: `3`
  **Status**: `in_progress`
  **Created**: `2025-10-02T10:30:00Z`
  **Updated**: `2025-10-02T14:45:00Z`
  **Author**: `john@example.com`

  ## Parent
  - **Vision**: `vision.md` (`a1b2c3d4-...`)

  ## Children
  - **Epic F1-E1**: `epics/epic-f1-e1-oauth/epic-f1-e1-oauth.md`
  - **Epic F1-E2**: `epics/epic-f1-e2-sessions/epic-f1-e2-sessions.md`

  ## Metadata
  \`\`\`json
  {
    "priority": "P0",
    "story_points": 13
  }
  \`\`\`

  ## Notes
  Last synced on 2025-10-02 at 14:45 UTC.
  ```
- [ ] `DocumentStatus` Pydantic model:
  ```python
  class DocumentStatus(BaseModel):
      document_id: UUID
      document_type: str
      version: int
      status: Literal["draft", "in_progress", "complete", "stale"]
      created_at: datetime
      updated_at: datetime
      author: str
      parent_id: Optional[UUID]
      children_ids: List[UUID]
      metadata: Dict[str, Any]
  ```
- [ ] Parse markdown to extract fields (regex-based)
- [ ] Handle missing status files gracefully (return None)
- [ ] Unit tests for read, write, parsing

**Technical Notes**:
- Status file naming: `.{document_filename}.status.md`
- Example: `.feature-f1-user-auth.status.md`
- Hidden file (starts with `.`) to avoid cluttering directory listings
- Use regex to parse markdown:
  ```python
  version_match = re.search(r'\*\*Version\*\*: `(\d+)`', content)
  version = int(version_match.group(1)) if version_match else 1
  ```

**Example Usage**:
```python
status_mgr = StatusFile()

document_path = Path("reckie/features/feature-f1-user-auth/feature-f1-user-auth.md")

# Read status
status = status_mgr.read_status(document_path)
print(f"Version: {status.version}, Status: {status.status}")

# Write status
new_status = DocumentStatus(
    document_id=uuid4(),
    document_type="feature",
    version=2,
    status="in_progress",
    created_at=datetime.now(),
    updated_at=datetime.now(),
    author="john@example.com",
    parent_id=None,
    children_ids=[],
    metadata={"priority": "P0"}
)

status_mgr.write_status(document_path, new_status)
```

---

### US-F7-E2-S4: Sync Algorithm (Fetch, Compare, Write)

**Story Points**: 2

**Description**:
As a **user**, I want to run `reckie sync` to download all documents from API and update local files so that my workspace reflects the latest backend state.

**Acceptance Criteria**:
- [ ] `SyncManager` class in `src/reckie/fs/sync.py`
- [ ] Method: `async def sync(user_email: str) -> SyncResult`
- [ ] Sync flow:
  1. Fetch all documents from API (`GET /api/v1/documents?user_email={email}`)
  2. For each remote document:
     - Check if local file exists
     - If exists: Read local status file, compare versions
     - If not exists: Create new file
     - If version conflict: Create backup, overwrite
  3. Write/update local files and status files
  4. Return sync summary
- [ ] `SyncResult` model:
  ```python
  class SyncResult(BaseModel):
      created: List[Document]
      updated: List[Document]
      conflicts: List[ConflictInfo]
      errors: List[str]
  ```
- [ ] `ConflictInfo` model:
  ```python
  class ConflictInfo(BaseModel):
      document: Document
      local_version: int
      remote_version: int
      backup_path: Path
  ```
- [ ] Version comparison logic:
  - `local_version < remote_version` → Update (normal sync)
  - `local_version == remote_version` → Skip (in sync)
  - `local_version > remote_version` → **CONFLICT** (create backup, overwrite)
- [ ] Progress indicator (use Rich spinner)
- [ ] Error handling:
  - API connection errors → Stop sync, display error
  - File write errors → Log, continue with other documents
- [ ] Unit tests with mocked API client

**Technical Notes**:
- Use async for API calls:
  ```python
  documents = await api_client.get("/api/v1/documents", params={"user_email": user_email})
  ```
- Use Rich for progress:
  ```python
  from rich.console import Console
  from rich.progress import track

  console = Console()
  for doc in track(documents, description="Syncing..."):
      workspace.write_document(doc, doc.content_markdown)
  ```

**Example Output**:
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
    - vision.md (local v3, remote v2) → backup at .backups/vision-backup-1.md

Run `reckie status` to see document statuses.
```

---

### US-F7-E2-S5: Conflict Detection and Backup Creation

**Story Points**: 1

**Description**:
As a **sync manager**, I want to detect version conflicts and create automatic backups so that users never lose local changes when remote version is older.

**Acceptance Criteria**:
- [ ] Conflict detection integrated into `SyncManager.sync()`
- [ ] Conflict occurs when: `local_version > remote_version`
- [ ] Backup creation workflow:
  1. Find next available backup number (check existing backups)
  2. Copy local file to `.backups/{filename}-backup-{n}.md`
  3. Copy local status to `.backups/.{filename}-backup-{n}.status.md`
  4. Log conflict to `.reckie.log`
  5. Display warning to user
- [ ] Warning message format:
  ```
  ⚠️  CONFLICT: Local file is newer than remote

  File: feature-f1-user-auth.md
  Local Version: 5
  Remote Version: 4

  Action: Creating backup and overwriting with remote version.
  Backup: .backups/feature-f1-user-auth-backup-1.md
  ```
- [ ] Backup numbering:
  - First backup: `{filename}-backup-1.md`
  - Second backup: `{filename}-backup-2.md`
  - Max backups per file: Configurable (default: 5)
  - If max reached: Delete oldest backup before creating new
- [ ] Log conflict to `.reckie.log`:
  ```
  2025-10-02 14:45:32 [CONFLICT] feature-f1-user-auth.md: local=v5, remote=v4, backup=.backups/feature-f1-user-auth-backup-1.md
  ```
- [ ] Unit tests for conflict detection, backup numbering, cleanup

**Technical Notes**:
- Use `shutil.copy()` for file copy:
  ```python
  import shutil
  shutil.copy(local_path, backup_path)
  ```
- Find next backup number:
  ```python
  backup_num = 1
  while (backups_dir / f"{filename}-backup-{backup_num}.md").exists():
      backup_num += 1
  ```

**Example Usage**:
```python
sync_mgr = SyncManager(workspace, api_client)

# Detect conflict
if local_status.version > remote_doc.version:
    backup_path = workspace.create_backup(local_path)
    console.print(f"[yellow]⚠️  Conflict detected, backup created at {backup_path}[/yellow]")

    # Log conflict
    logger.info(
        f"[CONFLICT] {local_path.name}: local=v{local_status.version}, "
        f"remote=v{remote_doc.version}, backup={backup_path}"
    )

    # Overwrite with remote
    workspace.write_document(remote_doc, remote_doc.content_markdown)
```

---

## Dependencies

**Depends On**:
- Epic F7-E1: CLI Foundation (ConfigManager, APIClient)

**Blocks**:
- Epic F7-E3: Create Document (uses Workspace)
- Epic F7-E4: Interactive Workflows (writes to workspace)

---

## Technical Design

### Sync Algorithm Pseudocode

```python
async def sync(user_email: str) -> SyncResult:
    """
    Sync documents from API to local workspace.

    Returns summary of created, updated, and conflicted files.
    """
    result = SyncResult()

    # 1. Fetch all documents from API
    console.print("Fetching documents from API...")
    remote_docs = await api.get("/api/v1/documents", params={"user_email": user_email})

    # 2. Build lookup maps
    remote_map = {doc["id"]: doc for doc in remote_docs}
    local_docs = workspace.get_all_documents()  # Returns list of (path, status)
    local_map = {status.document_id: (path, status) for path, status in local_docs}

    # 3. Process each remote document
    for doc_id, remote_doc in track(remote_map.items(), description="Syncing..."):
        local_info = local_map.get(doc_id)

        if local_info is None:
            # New document - create locally
            workspace.write_document(remote_doc, remote_doc["content_markdown"])
            workspace.write_status(remote_doc)
            result.created.append(remote_doc)

        else:
            local_path, local_status = local_info

            if local_status.version < remote_doc["version"]:
                # Remote is newer - update locally
                workspace.write_document(remote_doc, remote_doc["content_markdown"])
                workspace.write_status(remote_doc)
                result.updated.append(remote_doc)

            elif local_status.version == remote_doc["version"]:
                # In sync - no action
                pass

            else:  # local_status.version > remote_doc["version"]
                # CONFLICT - local is newer
                backup_path = workspace.create_backup(local_path)
                workspace.write_document(remote_doc, remote_doc["content_markdown"])
                workspace.write_status(remote_doc)

                result.conflicts.append(ConflictInfo(
                    document=remote_doc,
                    local_version=local_status.version,
                    remote_version=remote_doc["version"],
                    backup_path=backup_path
                ))

                log_conflict(doc_id, local_status.version, remote_doc["version"], backup_path)

    return result
```

### Directory Structure Creation

```python
def get_document_path(document: Document) -> Path:
    """
    Get file path for document based on type and hierarchy.

    Examples:
    - Vision: reckie/vision.md
    - Feature: reckie/features/feature-f1-user-auth/feature-f1-user-auth.md
    - Epic: reckie/features/feature-f1-user-auth/epics/epic-f1-e1-oauth/epic-f1-e1-oauth.md
    - User Story: reckie/features/.../epics/.../user-stories/user-story-f1-e1-s1-google.md
    - Research: reckie/research/research-langchain.md
    """
    filename = FileNaming.generate_filename(document)

    if document.document_type == "vision":
        return self.root_dir / filename

    elif document.document_type == "feature":
        feature_dir = self.root_dir / "features" / filename.replace(".md", "")
        return feature_dir / filename

    elif document.document_type == "epic":
        # Get parent feature directory
        parent_feature = get_parent_document(document)
        feature_dir = get_document_path(parent_feature).parent
        epic_dir = feature_dir / "epics" / filename.replace(".md", "")
        return epic_dir / filename

    elif document.document_type == "user_story":
        # Get parent epic directory
        parent_epic = get_parent_document(document)
        epic_dir = get_document_path(parent_epic).parent
        story_dir = epic_dir / "user-stories"
        return story_dir / filename

    elif document.document_type == "research":
        return self.root_dir / "research" / filename

    else:
        # Default: flat structure
        return self.root_dir / filename
```

---

## Testing Strategy

### Unit Tests

**Coverage**:
- `Workspace`: File operations, directory creation, atomic writes
- `FileNaming`: Slug generation, ID extraction, parsing
- `StatusFile`: Read, write, parsing
- `SyncManager`: Version comparison, conflict detection (mocked API)

**Example Tests**:

```python
# tests/unit/test_workspace.py
def test_workspace_write_document(tmp_path):
    """Test writing document to file."""
    workspace = Workspace(tmp_path)

    document = Document(
        id=uuid4(),
        document_type="feature",
        title="User Auth",
        content_markdown="# Feature"
    )

    workspace.write_document(document, document.content_markdown)

    # Verify file exists
    path = workspace.get_document_path(document)
    assert path.exists()
    assert path.read_text() == "# Feature"

def test_workspace_create_backup(tmp_path):
    """Test backup creation with numbering."""
    workspace = Workspace(tmp_path)
    document_path = tmp_path / "feature.md"
    document_path.write_text("content")

    # Create first backup
    backup1 = workspace.create_backup(document_path)
    assert backup1.name == "feature-backup-1.md"
    assert backup1.exists()

    # Create second backup
    backup2 = workspace.create_backup(document_path)
    assert backup2.name == "feature-backup-2.md"

# tests/unit/test_sync_manager.py
@pytest.mark.asyncio
async def test_sync_manager_creates_new_files(mock_api, tmp_workspace):
    """Test sync creates local files for new documents."""
    mock_api.get.return_value = [
        {"id": str(uuid4()), "title": "Feature 1", "version": 1, "content_markdown": "# F1"}
    ]

    sync_mgr = SyncManager(tmp_workspace, mock_api)
    result = await sync_mgr.sync("user@example.com")

    assert len(result.created) == 1
    assert result.created[0]["title"] == "Feature 1"

@pytest.mark.asyncio
async def test_sync_manager_detects_conflict(mock_api, tmp_workspace):
    """Test sync detects version conflict and creates backup."""
    doc_id = uuid4()

    # Create local file with version 5
    local_status = DocumentStatus(document_id=doc_id, version=5)
    tmp_workspace.write_status(Path("feature.md"), local_status)

    # Mock API returns version 4
    mock_api.get.return_value = [
        {"id": str(doc_id), "version": 4, "content_markdown": "# Updated"}
    ]

    sync_mgr = SyncManager(tmp_workspace, mock_api)
    result = await sync_mgr.sync("user@example.com")

    assert len(result.conflicts) == 1
    assert result.conflicts[0].local_version == 5
    assert result.conflicts[0].remote_version == 4
    assert result.conflicts[0].backup_path.exists()
```

### Integration Tests

**Scenarios**:
- Full sync flow with real file system (tmp_path)
- Sync with conflicts creates backups
- Multiple sync runs don't duplicate files

---

## Open Questions

1. **Max Backups**: Should we enforce max backups per file? What happens when limit reached?
   - **Decision**: Max 5 backups (configurable), delete oldest when limit reached
   - **Rationale**: Prevent `.backups/` from growing unbounded

2. **Orphaned Local Files**: What if local file exists but document deleted from API?
   - **MVP Decision**: Do nothing (files repopulated on next sync)
   - **Post-MVP**: Warn user, optionally delete orphaned files

3. **Large Documents**: Should we display progress for large syncs (100+ documents)?
   - **Decision**: Yes, use Rich progress bar with count
   - **Example**: `Syncing... ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 85/100 85%`

---

## Risks and Mitigations

### Risk 1: File System Permissions
**Likelihood**: Medium
**Impact**: High
**Mitigation**: Check write permissions before sync, clear error messages

### Risk 2: Backup Directory Grows Large
**Likelihood**: Medium
**Impact**: Low
**Mitigation**: Enforce max backups per file, provide `reckie clean-backups` command

### Risk 3: Network Failures During Sync
**Likelihood**: Medium
**Impact**: Medium
**Mitigation**: API client retries, resume sync on next run (idempotent)

---

## Acceptance Criteria (Epic Level)

Epic F7-E2 is complete when:

- [ ] All 5 user stories are implemented and tested
- [ ] User can run `reckie sync` successfully
- [ ] Local files are created with correct directory structure
- [ ] Status files track version and metadata
- [ ] Conflicts are detected and backups created automatically
- [ ] Sync summary displays all changes
- [ ] Unit tests achieve 85%+ coverage
- [ ] Integration tests verify full sync flow

---

## Timeline

**Estimated Duration**: 5-6 days

**Breakdown**:
- Day 1: US-F7-E2-S1 (Workspace Manager)
- Day 2: US-F7-E2-S2 (File Naming) + US-F7-E2-S3 (Status Files)
- Day 3-4: US-F7-E2-S4 (Sync Algorithm)
- Day 5: US-F7-E2-S5 (Conflict Detection)
- Day 6: Testing, integration, documentation

---

**Epic Version**: 1.0
**Last Reviewed**: 2025-10-02
**Next Review**: After US-F7-E2-S1 completion
