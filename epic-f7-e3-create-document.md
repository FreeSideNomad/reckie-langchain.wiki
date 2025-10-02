# Epic F7-E3: Create Document

**Feature**: F7 - CLI MVP
**Epic ID**: F7-E3
**Status**: Draft
**Priority**: P0
**Story Points**: 5
**Created**: 2025-10-02
**Last Updated**: 2025-10-02

---

## Epic Goal

Enable users to create new documents through the CLI by selecting document types, choosing parent documents (for hierarchical types), providing mandatory fields, and initiating interactive workflows for document content generation.

---

## Success Criteria

- [ ] User can run `reckie create` to see available document types
- [ ] Document types are filtered based on existence constraints (e.g., only one Vision)
- [ ] User can select parent document for hierarchical types (Feature, Epic, User Story)
- [ ] User provides mandatory fields (title, description, etc.)
- [ ] Document is created in database via API
- [ ] Local file and status file are created immediately
- [ ] Interactive workflow starts automatically if configured for document type
- [ ] All components have 85%+ test coverage

---

## User Stories

### US-F7-E3-S1: `reckie create` Command (Document Type Selection)

**Story Points**: 2

**Description**:
As a **user**, I want to run `reckie create` and see a filtered list of available document types so that I can choose what type of document to create based on what's allowed in the current context.

**Acceptance Criteria**:
- [ ] `reckie create` command implemented in `src/reckie/cli/create.py`
- [ ] Fetches document types from API (`GET /api/v1/document-types`)
- [ ] Filters out document types that:
  - Already exist (if `single_instance: true`, e.g., Vision)
  - Have unfulfilled dependencies (e.g., Epic requires Feature to exist)
- [ ] Displays document types as numbered list with descriptions:
  ```
  Select document type:
    1. Research Document
       Capture research findings and technical investigations

    2. Feature Document
       High-level feature specification

    3. Epic Document
       Collection of related user stories

    4. User Story Document
       Specific user requirement

    5. Testing Strategy
       Test approach and methodology

    6. Testing Plan
       Concrete test cases and scenarios

  Choice (1-6): ▊
  ```
- [ ] User selects by number or type name
- [ ] Invalid selection shows error and re-prompts
- [ ] Proceeds to parent selection (if hierarchical) or field prompts
- [ ] Uses Questionary for interactive selection:
  ```python
  import questionary

  choices = [
      questionary.Choice(f"{dt.display_name} - {dt.description}", value=dt.type_name)
      for dt in document_types
  ]

  selected = questionary.select("Select document type:", choices=choices).ask()
  ```
- [ ] Unit tests for filtering logic

**Technical Notes**:
- Document type filtering logic:
  ```python
  async def get_available_document_types(api_client: APIClient, workspace: Workspace) -> List[DocumentType]:
      """Get document types available for creation."""
      all_types = await api_client.get("/api/v1/document-types")
      available = []

      for doc_type in all_types:
          # Skip if single instance and already exists
          if doc_type["single_instance"]:
              if workspace.document_exists_by_type(doc_type["type_name"]):
                  continue

          # Skip if requires parent but no valid parents exist
          if doc_type["requires_parent"]:
              if not workspace.has_documents_of_types(doc_type["allowed_parent_types"]):
                  continue

          available.append(doc_type)

      return available
  ```

**Example Output**:
```
╭─────────────────────────────────────────────────────────╮
│ Create New Document                                     │
╰─────────────────────────────────────────────────────────╯

Select document type:

  1. Research Document
     Capture research findings and technical investigations

  2. Feature Document
     High-level feature specification (requires Vision parent)

  3. Epic Document
     Collection of related user stories (requires Feature parent)

Choice (1-3): 2

✓ Selected: Feature Document
```

---

### US-F7-E3-S2: Parent Selection (Hierarchical Documents)

**Story Points**: 1

**Description**:
As a **user**, I want to select a parent document when creating hierarchical document types (Feature, Epic, User Story) so that the document is properly linked in the hierarchy.

**Acceptance Criteria**:
- [ ] Parent selection is triggered when `document_type.requires_parent: true`
- [ ] Fetch eligible parent documents from API based on `allowed_parent_types`
  - Example: Epic requires parent of type `feature_document`
  - Example: User Story requires parent of type `epic_document`
- [ ] Display parents as numbered list with titles:
  ```
  Select parent Feature:
    1. Feature F1: User Authentication
    2. Feature F2: Document Management
    3. Feature F3: Workflow Engine

  Choice (1-3): ▊
  ```
- [ ] If no eligible parents exist:
  ```
  ⚠️  No parent Features found.

  You must create a Feature document first before creating Epics.

  Run: reckie create
       Select "Feature Document"
  ```
  - Exit with error code 1
- [ ] Selected parent ID is passed to API on document creation
- [ ] Parent-child relationship is created automatically by API
- [ ] Unit tests for parent fetching and selection

**Technical Notes**:
- Fetch parents from API:
  ```python
  async def get_eligible_parents(
      api_client: APIClient,
      allowed_parent_types: List[str],
      user_email: str
  ) -> List[Document]:
      """Get documents eligible to be parent."""
      all_docs = await api_client.get(
          "/api/v1/documents",
          params={"user_email": user_email}
      )

      return [
          doc for doc in all_docs
          if doc["document_type"] in allowed_parent_types
      ]
  ```

**Example Output**:
```
╭─────────────────────────────────────────────────────────╮
│ Select Parent Document                                  │
╰─────────────────────────────────────────────────────────╯

Your Epic will be created under a Feature.

Select parent Feature:

  1. Feature F1: User Authentication
     Status: in_progress | Created: 2025-09-15

  2. Feature F2: Document Management
     Status: draft | Created: 2025-09-28

  3. Feature F3: Workflow Engine
     Status: complete | Created: 2025-08-10

Choice (1-3): 1

✓ Selected: Feature F1: User Authentication
```

---

### US-F7-E3-S3: Mandatory Field Prompts

**Story Points**: 1

**Description**:
As a **user**, I want to be prompted for mandatory document fields (title, description, etc.) so that I can provide the minimum required information before document creation.

**Acceptance Criteria**:
- [ ] Prompt for mandatory fields based on document type configuration
- [ ] Required fields for all document types:
  - **Title** (required, 1-200 characters)
  - **Description** (optional, multiline)
- [ ] Additional fields based on document type (from `DocumentType.config`):
  - Feature: **Priority** (choice: P0, P1, P2, P3)
  - Epic: **Story Points** (number: 1-13)
  - User Story: **Acceptance Criteria** (multiline, optional)
- [ ] Field validation:
  - Title: Not empty, max 200 characters
  - Story Points: 1-13 (Fibonacci sequence)
  - Priority: One of P0, P1, P2, P3
- [ ] Display validation errors and re-prompt
- [ ] Use Questionary for prompts:
  ```python
  title = questionary.text(
      "Title:",
      validate=lambda t: len(t) > 0 and len(t) <= 200
  ).ask()

  priority = questionary.select(
      "Priority:",
      choices=["P0 - Critical", "P1 - High", "P2 - Medium", "P3 - Low"]
  ).ask()
  ```
- [ ] Unit tests for field validation

**Technical Notes**:
- Field configuration comes from `DocumentType.config` (JSONB in DB):
  ```json
  {
    "required_fields": [
      {"name": "title", "type": "text", "max_length": 200},
      {"name": "priority", "type": "choice", "choices": ["P0", "P1", "P2", "P3"]}
    ],
    "optional_fields": [
      {"name": "description", "type": "multiline"}
    ]
  }
  ```

**Example Output**:
```
╭─────────────────────────────────────────────────────────╮
│ Provide Document Details                               │
╰─────────────────────────────────────────────────────────╯

Title: OAuth Integration for Google and GitHub

Description (optional, press Enter to skip):
> This epic covers OAuth 2.0 integration for Google and GitHub
> authentication providers, including redirect flows and token management.
> [Enter] [Enter]

Priority:
  1. P0 - Critical (Must have for MVP)
  2. P1 - High (Should have soon)
  3. P2 - Medium (Nice to have)
  4. P3 - Low (Future consideration)

Choice: 1

Story Points (1-13): 8

✓ All required fields provided
```

---

### US-F7-E3-S4: Local File Creation (Directory Hierarchy)

**Story Points**: 1

**Description**:
As a **CLI component**, I want to create local document file and status file immediately after API confirms document creation so that the user has a local copy to work with during the interactive workflow.

**Acceptance Criteria**:
- [ ] After API returns created document:
  1. Generate filename using `FileNaming.generate_filename()`
  2. Determine file path using `Workspace.get_document_path()`
  3. Create parent directories if needed
  4. Write initial content to markdown file (empty or template)
  5. Write status file with document metadata
- [ ] Initial content options:
  - **Empty**: Just document title as H1 heading
  - **Template**: From `DocumentType.config.template` (if configured)
- [ ] Example initial content:
  ```markdown
  # Epic: OAuth Integration for Google and GitHub

  **Parent**: Feature F1: User Authentication
  **Priority**: P0
  **Story Points**: 8
  **Status**: draft

  ## Overview
  TBD

  ## User Stories
  TBD

  ## Technical Approach
  TBD
  ```
- [ ] Status file created with metadata:
  ```markdown
  # Document Status

  **Document ID**: `<uuid>`
  **Document Type**: `epic_document`
  **Version**: `1`
  **Status**: `draft`
  **Created**: `2025-10-02T15:30:00Z`
  **Updated**: `2025-10-02T15:30:00Z`
  **Author**: `john@example.com`

  ## Parent
  - **Feature F1**: `features/feature-f1-user-auth/feature-f1-user-auth.md`
  ```
- [ ] Display file path to user:
  ```
  ✓ Document created: epic-f1-e3-oauth-integration.md
  ✓ Status file created: .epic-f1-e3-oauth-integration.status.md
  ✓ Location: reckie/features/feature-f1-user-auth/epics/epic-f1-e3-oauth-integration/
  ```
- [ ] Handle file write errors gracefully
- [ ] Unit tests for file creation

**Technical Notes**:
- Reuse `Workspace` methods from Epic F7-E2:
  ```python
  # Create document file
  workspace.create_directory_structure(document)
  workspace.write_document(document, initial_content)
  workspace.write_status(document)
  ```
- Initial content template:
  ```python
  def generate_initial_content(document: Document, parent: Optional[Document] = None) -> str:
      """Generate initial markdown content."""
      content = f"# {document.title}\n\n"

      if parent:
          content += f"**Parent**: {parent.title}\n"

      if "priority" in document.metadata:
          content += f"**Priority**: {document.metadata['priority']}\n"

      if "story_points" in document.metadata:
          content += f"**Story Points**: {document.metadata['story_points']}\n"

      content += f"**Status**: {document.status}\n\n"

      # Add sections from template
      if document_type_config.get("template"):
          content += document_type_config["template"]
      else:
          content += "## Overview\nTBD\n"

      return content
  ```

**Example Output**:
```
Creating document in database...

✓ Document created successfully

Document ID: 550e8400-e29b-41d4-a716-446655440000
Local file: reckie/features/feature-f1-user-auth/epics/epic-f1-e3-oauth-integration/epic-f1-e3-oauth-integration.md

✓ Local files created
✓ Status file created

Starting interactive workflow...
```

---

## Dependencies

**Depends On**:
- Epic F7-E1: CLI Foundation (APIClient, ConfigManager)
- Epic F7-E2: Document Sync (Workspace, FileNaming, StatusFile)

**Blocks**:
- Epic F7-E4: Interactive Workflows (document must be created first)

---

## Technical Design

### Create Document Flow Diagram

```
┌─────────────────────┐
│ User: reckie create │
└──────────┬──────────┘
           │
           ▼
┌────────────────────────┐
│ Fetch Document Types   │
│ from API               │
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│ Filter Document Types  │
│ - Single instance      │
│ - Parent requirements  │
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│ Display Type Selection │
│ User selects type      │
└──────────┬─────────────┘
           │
           ▼
    ┌──────────────┐
    │ Requires     │
    │ Parent?      │
    └──┬───────┬───┘
       │ Yes   │ No
       │       │
       ▼       │
┌──────────────┐│
│ Fetch Eligible││
│ Parents       ││
└──────┬────────┘│
       │         │
       ▼         │
┌──────────────┐│
│ Display Parent││
│ Selection     ││
│ User selects  ││
└──────┬────────┘│
       │         │
       └────┬────┘
            │
            ▼
┌────────────────────────┐
│ Prompt for Mandatory   │
│ Fields                 │
│ - Title                │
│ - Priority, etc.       │
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│ Validate Input         │
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│ POST /api/v1/documents │
│ Create document in DB  │
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│ Create Local File      │
│ - Generate filename    │
│ - Write markdown       │
│ - Write status file    │
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│ Start Interactive      │
│ Workflow (if enabled)  │
└────────────────────────┘
```

### Create Document Command Implementation

```python
# src/reckie/cli/create.py

import click
import questionary
from rich.console import Console
from reckie.config import ConfigManager
from reckie.api import APIClient
from reckie.fs import Workspace, FileNaming
from reckie.interactive import InteractiveSession

console = Console()

@click.command()
async def create():
    """Create a new document."""

    # 1. Load config
    try:
        config_mgr = ConfigManager()
        config = config_mgr.load()
    except ConfigNotFoundError:
        console.print("[red]✗ Configuration not found[/red]")
        console.print("Run `reckie init` first")
        return 1

    # 2. Initialize workspace and API client
    workspace = Workspace(config.workspace.directory)
    api_client = APIClient(config.api.base_url, config.api.timeout)

    try:
        # 3. Fetch and filter document types
        console.print("Fetching available document types...")
        document_types = await get_available_document_types(api_client, workspace)

        if not document_types:
            console.print("[yellow]⚠️  No document types available[/yellow]")
            console.print("All document types either already exist or have unfulfilled dependencies.")
            return 0

        # 4. Display type selection
        choices = [
            questionary.Choice(
                f"{dt['display_name']} - {dt['description']}",
                value=dt
            )
            for dt in document_types
        ]

        selected_type = questionary.select(
            "Select document type:",
            choices=choices
        ).ask()

        if not selected_type:
            console.print("[yellow]Cancelled[/yellow]")
            return 0

        console.print(f"✓ Selected: {selected_type['display_name']}")

        # 5. Parent selection (if hierarchical)
        parent_id = None
        if selected_type["requires_parent"]:
            parents = await get_eligible_parents(
                api_client,
                selected_type["allowed_parent_types"],
                config.user.email
            )

            if not parents:
                console.print(f"[red]✗ No parent documents found[/red]")
                console.print(f"You must create a {selected_type['allowed_parent_types'][0]} first.")
                return 1

            parent_choices = [
                questionary.Choice(
                    f"{p['title']} (Status: {p['status']})",
                    value=p
                )
                for p in parents
            ]

            selected_parent = questionary.select(
                f"Select parent {selected_type['allowed_parent_types'][0]}:",
                choices=parent_choices
            ).ask()

            if not selected_parent:
                console.print("[yellow]Cancelled[/yellow]")
                return 0

            parent_id = selected_parent["id"]
            console.print(f"✓ Selected: {selected_parent['title']}")

        # 6. Prompt for mandatory fields
        fields = await prompt_for_fields(selected_type)

        if not fields:
            console.print("[yellow]Cancelled[/yellow]")
            return 0

        console.print("✓ All required fields provided")

        # 7. Create document via API
        console.print("\nCreating document in database...")

        document_data = {
            "user_email": config.user.email,
            "document_type": selected_type["type_name"],
            "title": fields["title"],
            "parent_id": parent_id,
            "metadata": {k: v for k, v in fields.items() if k != "title"}
        }

        created_doc = await api_client.post("/api/v1/documents", json=document_data)

        console.print("[green]✓ Document created successfully[/green]")
        console.print(f"Document ID: {created_doc['id']}")

        # 8. Create local files
        workspace.write_document(created_doc, generate_initial_content(created_doc))
        workspace.write_status(created_doc)

        doc_path = workspace.get_document_path(created_doc)
        console.print(f"[green]✓ Local file created: {doc_path}[/green]")

        # 9. Start interactive workflow (if enabled)
        if selected_type.get("has_interactive_workflow", False):
            console.print("\n[cyan]Starting interactive workflow...[/cyan]")
            session = InteractiveSession(api_client, workspace, created_doc["id"])
            await session.start()

        return 0

    except APIConnectionError as e:
        console.print(f"[red]✗ Cannot connect to API: {e}[/red]")
        return 1
    except Exception as e:
        console.print(f"[red]✗ Error: {e}[/red]")
        return 1
    finally:
        await api_client.close()


async def get_available_document_types(api_client: APIClient, workspace: Workspace) -> List[dict]:
    """Get document types available for creation."""
    all_types = await api_client.get("/api/v1/document-types")
    available = []

    for doc_type in all_types:
        # Skip if single instance and already exists
        if doc_type.get("single_instance", False):
            if workspace.document_exists_by_type(doc_type["type_name"]):
                continue

        # Skip if requires parent but no valid parents exist
        if doc_type.get("requires_parent", False):
            # We'll check this more thoroughly in parent selection
            pass

        available.append(doc_type)

    return available


async def get_eligible_parents(
    api_client: APIClient,
    allowed_parent_types: List[str],
    user_email: str
) -> List[dict]:
    """Get documents eligible to be parent."""
    all_docs = await api_client.get(
        "/api/v1/documents",
        params={"user_email": user_email}
    )

    return [
        doc for doc in all_docs
        if doc["document_type"] in allowed_parent_types
    ]


async def prompt_for_fields(document_type: dict) -> dict:
    """Prompt user for mandatory fields."""
    fields = {}

    # Title (always required)
    title = questionary.text(
        "Title:",
        validate=lambda t: 0 < len(t) <= 200 or "Title must be 1-200 characters"
    ).ask()

    if not title:
        return None

    fields["title"] = title

    # Additional fields from document type config
    config = document_type.get("config", {})

    for field_config in config.get("required_fields", []):
        field_name = field_config["name"]
        field_type = field_config["type"]

        if field_name == "title":
            continue  # Already prompted

        if field_type == "choice":
            value = questionary.select(
                f"{field_name.replace('_', ' ').title()}:",
                choices=field_config["choices"]
            ).ask()
        elif field_type == "number":
            value = questionary.text(
                f"{field_name.replace('_', ' ').title()}:",
                validate=lambda v: v.isdigit() or "Must be a number"
            ).ask()
            value = int(value) if value else None
        else:
            value = questionary.text(f"{field_name.replace('_', ' ').title()}:").ask()

        if value is None:
            return None

        fields[field_name] = value

    return fields


def generate_initial_content(document: dict) -> str:
    """Generate initial markdown content."""
    content = f"# {document['title']}\n\n"

    # Add metadata
    if "priority" in document.get("metadata", {}):
        content += f"**Priority**: {document['metadata']['priority']}\n"

    if "story_points" in document.get("metadata", {}):
        content += f"**Story Points**: {document['metadata']['story_points']}\n"

    content += f"**Status**: {document.get('status', 'draft')}\n\n"

    # Add placeholder sections
    content += "## Overview\nTBD\n\n"

    return content
```

---

## Testing Strategy

### Unit Tests

**Coverage**:
- Document type filtering logic
- Parent eligibility checking
- Field validation
- Initial content generation

**Example Tests**:

```python
# tests/unit/test_create_command.py

def test_filter_single_instance_documents(mock_workspace):
    """Test that single-instance types are filtered if they exist."""
    all_types = [
        {"type_name": "vision", "single_instance": True},
        {"type_name": "feature", "single_instance": False}
    ]

    mock_workspace.document_exists_by_type.return_value = True

    available = filter_document_types(all_types, mock_workspace)

    assert len(available) == 1
    assert available[0]["type_name"] == "feature"

def test_get_eligible_parents():
    """Test filtering parents by type."""
    all_docs = [
        {"id": "1", "document_type": "feature", "title": "Feature 1"},
        {"id": "2", "document_type": "epic", "title": "Epic 1"},
        {"id": "3", "document_type": "feature", "title": "Feature 2"}
    ]

    parents = get_eligible_parents_sync(all_docs, ["feature"])

    assert len(parents) == 2
    assert all(p["document_type"] == "feature" for p in parents)

def test_generate_initial_content():
    """Test initial content generation."""
    document = {
        "title": "User Authentication",
        "status": "draft",
        "metadata": {"priority": "P0", "story_points": 8}
    }

    content = generate_initial_content(document)

    assert "# User Authentication" in content
    assert "**Priority**: P0" in content
    assert "**Story Points**: 8" in content
    assert "## Overview" in content
```

### Integration Tests

**Scenarios**:
- Full create flow: type selection → parent selection → fields → API call → file creation
- Create document without parent (e.g., Research)
- Create document with parent (e.g., Epic)
- Handle API errors gracefully

---

## Open Questions

1. **Default Priority**: Should we pre-select a default priority (e.g., P1)?
   - **Decision**: Yes, default to P1 (High priority)
   - **Rationale**: Most documents are high priority, reduces user friction

2. **Story Points**: Should we enforce Fibonacci sequence (1, 2, 3, 5, 8, 13)?
   - **Decision**: Yes, use dropdown with Fibonacci values
   - **Rationale**: Standard agile practice

3. **Template System**: Should templates support variables (e.g., `{{parent_title}}`)?
   - **Decision**: Post-MVP enhancement
   - **Rationale**: Keep initial implementation simple

---

## Risks and Mitigations

### Risk 1: No Eligible Parents
**Likelihood**: Medium
**Impact**: Medium
**Mitigation**: Clear error message, guide user to create parent first

### Risk 2: API Document Creation Fails
**Likelihood**: Low
**Impact**: High
**Mitigation**: Don't create local files until API confirms success, rollback on error

### Risk 3: File Creation Fails After API Success
**Likelihood**: Low
**Impact**: Medium
**Mitigation**: Document ID returned, user can sync later to recover

---

## Acceptance Criteria (Epic Level)

Epic F7-E3 is complete when:

- [ ] All 4 user stories are implemented and tested
- [ ] User can run `reckie create` and see filtered document types
- [ ] User can select parent for hierarchical documents
- [ ] User provides mandatory fields with validation
- [ ] Document is created in database via API
- [ ] Local file and status file are created
- [ ] Interactive workflow starts if configured
- [ ] Unit tests achieve 85%+ coverage
- [ ] Integration tests verify full create flow

---

## Timeline

**Estimated Duration**: 3-4 days

**Breakdown**:
- Day 1: US-F7-E3-S1 (Type selection)
- Day 2: US-F7-E3-S2 (Parent selection) + US-F7-E3-S3 (Field prompts)
- Day 3: US-F7-E3-S4 (File creation)
- Day 4: Testing, integration, documentation

---

**Epic Version**: 1.0
**Last Reviewed**: 2025-10-02
**Next Review**: After US-F7-E3-S1 completion
