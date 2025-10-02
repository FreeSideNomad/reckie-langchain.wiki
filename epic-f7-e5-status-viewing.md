# Epic F7-E5: Status and Viewing

**Feature**: F7 - CLI MVP
**Epic ID**: F7-E5
**Status**: Draft
**Priority**: P0
**Story Points**: 3
**Created**: 2025-10-02
**Last Updated**: 2025-10-02

---

## Epic Goal

Provide users with clear visibility into document hierarchy and status through formatted CLI output, enabling them to quickly understand the state of their documents and navigate the hierarchy.

---

## Success Criteria

- [ ] User can run `reckie status` to see all documents
- [ ] Documents are displayed in hierarchical tree structure
- [ ] Status indicators show document state (draft, in_progress, complete, stale)
- [ ] Stale documents are highlighted (triggered by ripple effect)
- [ ] User can filter by document type or status
- [ ] Output is formatted with Rich library (colors, icons, tree structure)
- [ ] All components have 85%+ test coverage

---

## User Stories

### US-F7-E5-S1: `reckie status` Command (Hierarchical Display)

**Story Points**: 2

**Description**:
As a **user**, I want to run `reckie status` to see all my documents in a hierarchical tree structure so that I can understand the current state of my document workspace.

**Acceptance Criteria**:
- [ ] `reckie status` command implemented in `src/reckie/cli/status.py`
- [ ] Reads all documents from local workspace (status files)
- [ ] Builds hierarchical tree structure based on parent-child relationships
- [ ] Displays documents as tree with indentation:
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
- [ ] Use Rich Tree for hierarchical display:
  ```python
  from rich.tree import Tree

  tree = Tree("📄 Document Status Overview")
  features_branch = tree.add("Features")
  feature_branch = features_branch.add("⚠️  feature-f1-user-auth.md (v5, stale)")
  ```
- [ ] Support filtering:
  - `--type <document_type>` - Show only specific type
  - `--status <status>` - Show only specific status (draft, in_progress, complete, stale)
- [ ] Sort documents:
  - By hierarchy (Vision → Features → Epics → Stories)
  - Within same level: alphabetically by title
- [ ] Display metadata in tree:
  - Version number
  - Status (draft, in_progress, complete, stale)
  - Last updated timestamp (optional, with `--verbose`)
- [ ] Handle empty workspace:
  ```
  No documents found.

  Run `reckie sync` to download documents from API.
  ```
- [ ] Unit tests for tree building and filtering

**Technical Notes**:
- Build tree from status files:
  ```python
  def build_document_tree(workspace: Workspace) -> dict:
      """Build hierarchical tree from status files."""
      all_statuses = workspace.get_all_statuses()

      # Build parent-child map
      tree = {}
      for status in all_statuses:
          if status.parent_id is None:
              tree[status.document_id] = status
          else:
              # Add to parent's children
              pass

      return tree
  ```
- Use Rich Tree for display:
  ```python
  from rich.tree import Tree
  from rich.console import Console

  console = Console()
  tree = Tree("📄 Document Status Overview")

  # Add nodes recursively
  def add_node(tree_node, document):
      icon = get_status_icon(document.status)
      label = f"{icon} {document.filename} (v{document.version}, {document.status})"
      child_node = tree_node.add(label)

      for child in document.children:
          add_node(child_node, child)

  console.print(tree)
  ```

**Example Output**:
```
╭─────────────────────────────────────────────────────────╮
│ Document Status Overview                                │
╰─────────────────────────────────────────────────────────╯

📄 Vision
  ✓ vision.md (v3, complete)
    Updated: 2025-09-15

🗂️  Features
  ⚠️  feature-f1-user-auth.md (v5, stale)
      Updated: 2025-10-01

      📋 Epics:
        ✓ epic-f1-e1-oauth.md (v3, complete)
            Updated: 2025-09-28

            📝 User Stories:
              ✓ user-story-f1-e1-s1-google-oauth.md (v2, complete)
              ⚠️  user-story-f1-e1-s2-github-oauth.md (v1, stale)

        🔄 epic-f1-e2-sessions.md (v2, in_progress)
            Updated: 2025-10-02

  📝 feature-f2-document-mgmt.md (v1, draft)
      Updated: 2025-10-02

🔬 Research
  ✓ research-langchain-pgvector.md (v4, complete)
    Updated: 2025-09-20

─────────────────────────────────────────────────────────

Legend:
  ✓ complete    🔄 in_progress    📝 draft    ⚠️  stale

Total: 8 documents (3 complete, 2 in_progress, 2 draft, 1 stale)
```

**Example with Filtering**:
```
$ reckie status --status stale

Stale Documents (Need Review):

  ⚠️  feature-f1-user-auth.md (v5)
      Reason: Parent Vision document was updated

  ⚠️  user-story-f1-e1-s2-github-oauth.md (v1)
      Reason: Parent Epic was updated

Run `reckie sync` to see latest changes.
```

---

### US-F7-E5-S2: Status Indicators (Draft, In Progress, Complete, Stale)

**Story Points**: 1

**Description**:
As a **CLI component**, I want clear visual indicators for document status so that users can quickly identify document state at a glance.

**Acceptance Criteria**:
- [ ] Status icons mapped to status values:
  - `draft` → 📝 (Memo emoji)
  - `in_progress` → 🔄 (Counterclockwise arrows)
  - `complete` → ✓ (Check mark, green)
  - `stale` → ⚠️  (Warning sign, yellow)
- [ ] Colors for status (using Rich):
  - `draft` → Default (white/gray)
  - `in_progress` → Cyan
  - `complete` → Green
  - `stale` → Yellow (bold)
- [ ] Stale status prioritized:
  - If document is `stale`, always show warning icon
  - Even if document is also `complete`, show as `⚠️  (complete, stale)`
- [ ] Helper function:
  ```python
  def format_status(status: str, is_stale: bool = False) -> str:
      """Format status with icon and color."""
      if is_stale:
          return "[yellow]⚠️  stale[/yellow]"

      icons = {
          "draft": "📝",
          "in_progress": "🔄",
          "complete": "✓"
      }

      colors = {
          "draft": "default",
          "in_progress": "cyan",
          "complete": "green"
      }

      icon = icons.get(status, "•")
      color = colors.get(status, "default")

      return f"[{color}]{icon} {status}[/{color}]"
  ```
- [ ] Legend displayed at bottom of output
- [ ] Unit tests for status formatting

**Technical Notes**:
- Use Rich markup for colors:
  ```python
  from rich.console import Console

  console = Console()
  console.print("[green]✓ complete[/green]")
  console.print("[yellow]⚠️  stale[/yellow]")
  console.print("[cyan]🔄 in_progress[/cyan]")
  ```

**Example Output**:
```
Documents by Status:

[green]✓ Complete (3)[/green]
  - vision.md
  - epic-f1-e1-oauth.md
  - user-story-f1-e1-s1-google-oauth.md

[cyan]🔄 In Progress (2)[/cyan]
  - epic-f1-e2-sessions.md
  - epic-f2-e1-create-document.md

[default]📝 Draft (2)[/default]
  - feature-f2-document-mgmt.md
  - testing-plan-e2e.md

[yellow]⚠️  Stale (1)[/yellow]
  - feature-f1-user-auth.md (needs review)
```

---

## Dependencies

**Depends On**:
- Epic F7-E1: CLI Foundation (ConfigManager)
- Epic F7-E2: Document Sync (Workspace, StatusFile)

**Blocks**:
- None (status viewing is read-only)

---

## Technical Design

### Status Command Implementation

```python
# src/reckie/cli/status.py

import click
from rich.console import Console
from rich.tree import Tree
from rich.table import Table
from rich.panel import Panel
from typing import List, Optional

from reckie.config import ConfigManager, ConfigNotFoundError
from reckie.fs import Workspace
from reckie.fs.status import DocumentStatus

console = Console()

@click.command()
@click.option(
    "--type",
    "doc_type",
    type=str,
    help="Filter by document type (e.g., feature, epic, user_story)"
)
@click.option(
    "--status",
    "status_filter",
    type=click.Choice(["draft", "in_progress", "complete", "stale"]),
    help="Filter by status"
)
@click.option(
    "--verbose",
    "-v",
    is_flag=True,
    help="Show detailed information (timestamps, metadata)"
)
def status(doc_type: Optional[str], status_filter: Optional[str], verbose: bool):
    """View document status and hierarchy."""

    # Load config
    try:
        config_mgr = ConfigManager()
        config = config_mgr.load()
    except ConfigNotFoundError:
        console.print("[red]✗ Configuration not found[/red]")
        console.print("Run `reckie init` first")
        return 1

    # Initialize workspace
    workspace = Workspace(config.workspace.directory)

    # Check if workspace has documents
    all_statuses = workspace.get_all_statuses()

    if not all_statuses:
        console.print("[yellow]No documents found.[/yellow]\n")
        console.print("Run `reckie sync` to download documents from API.")
        return 0

    # Apply filters
    filtered_statuses = all_statuses

    if doc_type:
        filtered_statuses = [
            s for s in filtered_statuses
            if s.document_type == doc_type
        ]

    if status_filter:
        if status_filter == "stale":
            filtered_statuses = [s for s in filtered_statuses if s.status == "stale"]
        else:
            filtered_statuses = [
                s for s in filtered_statuses
                if s.status == status_filter and s.status != "stale"
            ]

    if not filtered_statuses:
        console.print(f"[yellow]No documents matching filters.[/yellow]")
        return 0

    # Build and display tree
    tree = build_document_tree(workspace, filtered_statuses)
    display_tree(tree, verbose)

    # Display legend and summary
    display_legend()
    display_summary(all_statuses)

    return 0


def build_document_tree(
    workspace: Workspace,
    statuses: List[DocumentStatus]
) -> dict:
    """Build hierarchical tree structure."""
    # Create lookup maps
    status_map = {s.document_id: s for s in statuses}

    # Find root documents (no parent)
    roots = [s for s in statuses if s.parent_id is None]

    # Build tree structure
    tree = {}

    for root in roots:
        tree[root.document_type] = tree.get(root.document_type, [])
        tree[root.document_type].append({
            "status": root,
            "children": build_children(root, status_map, workspace)
        })

    return tree


def build_children(
    parent: DocumentStatus,
    status_map: dict,
    workspace: Workspace
) -> List[dict]:
    """Recursively build children."""
    children = []

    for child_id in parent.children_ids:
        if child_id in status_map:
            child_status = status_map[child_id]
            children.append({
                "status": child_status,
                "children": build_children(child_status, status_map, workspace)
            })

    return children


def display_tree(tree: dict, verbose: bool = False):
    """Display document tree using Rich."""
    console.print(
        Panel(
            "Document Status Overview",
            style="bold cyan",
            padding=(0, 2)
        )
    )
    console.print()

    rich_tree = Tree("📄 All Documents")

    # Type order
    type_order = ["vision", "feature", "epic", "user_story", "research", "testing_strategy", "testing_plan"]
    type_labels = {
        "vision": "📄 Vision",
        "feature": "🗂️  Features",
        "epic": "📋 Epics",
        "user_story": "📝 User Stories",
        "research": "🔬 Research",
        "testing_strategy": "🧪 Testing Strategies",
        "testing_plan": "✅ Testing Plans"
    }

    for doc_type in type_order:
        if doc_type not in tree:
            continue

        type_label = type_labels.get(doc_type, doc_type.replace("_", " ").title())
        type_branch = rich_tree.add(f"[bold]{type_label}[/bold]")

        for doc_node in tree[doc_type]:
            add_document_node(type_branch, doc_node, verbose)

    console.print(rich_tree)
    console.print()


def add_document_node(parent_node, doc_node: dict, verbose: bool):
    """Recursively add document nodes to tree."""
    status = doc_node["status"]

    # Format label
    icon = get_status_icon(status.status)
    color = get_status_color(status.status)

    label = f"[{color}]{icon} {status.filename} (v{status.version}, {status.status})[/{color}]"

    if verbose:
        label += f"\n    Updated: {status.updated_at.strftime('%Y-%m-%d %H:%M')}"
        if status.metadata:
            label += f"\n    Metadata: {status.metadata}"

    child_node = parent_node.add(label)

    # Add children
    for child in doc_node["children"]:
        add_document_node(child_node, child, verbose)


def get_status_icon(status: str) -> str:
    """Get icon for status."""
    icons = {
        "draft": "📝",
        "in_progress": "🔄",
        "complete": "✓",
        "stale": "⚠️"
    }
    return icons.get(status, "•")


def get_status_color(status: str) -> str:
    """Get color for status."""
    colors = {
        "draft": "default",
        "in_progress": "cyan",
        "complete": "green",
        "stale": "yellow"
    }
    return colors.get(status, "default")


def display_legend():
    """Display status legend."""
    console.rule("Legend")
    console.print(
        "[green]✓ complete[/green]    "
        "[cyan]🔄 in_progress[/cyan]    "
        "[default]📝 draft[/default]    "
        "[yellow]⚠️  stale[/yellow]"
    )
    console.print()


def display_summary(statuses: List[DocumentStatus]):
    """Display summary statistics."""
    counts = {
        "complete": 0,
        "in_progress": 0,
        "draft": 0,
        "stale": 0
    }

    for status in statuses:
        counts[status.status] = counts.get(status.status, 0) + 1

    total = len(statuses)

    console.print(
        f"Total: {total} documents "
        f"([green]{counts['complete']} complete[/green], "
        f"[cyan]{counts['in_progress']} in_progress[/cyan], "
        f"[default]{counts['draft']} draft[/default], "
        f"[yellow]{counts['stale']} stale[/yellow])"
    )
```

### Alternative: Table View

```python
def display_table(statuses: List[DocumentStatus], verbose: bool = False):
    """Display documents as table (alternative to tree)."""
    table = Table(title="Document Status")

    table.add_column("Status", style="bold")
    table.add_column("Type")
    table.add_column("Title")
    table.add_column("Version", justify="center")
    table.add_column("Updated", justify="right")

    for status in sorted(statuses, key=lambda s: (s.document_type, s.filename)):
        icon = get_status_icon(status.status)
        color = get_status_color(status.status)

        table.add_row(
            f"[{color}]{icon} {status.status}[/{color}]",
            status.document_type,
            status.title,
            str(status.version),
            status.updated_at.strftime("%Y-%m-%d")
        )

    console.print(table)
```

---

## Testing Strategy

### Unit Tests

**Coverage**:
- Tree building from status files
- Filtering by type and status
- Status icon and color mapping
- Legend and summary display

**Example Tests**:

```python
# tests/unit/test_status_command.py

def test_build_document_tree():
    """Test building hierarchical tree."""
    statuses = [
        DocumentStatus(
            document_id=uuid4(),
            document_type="vision",
            filename="vision.md",
            version=1,
            status="complete",
            parent_id=None,
            children_ids=[]
        ),
        DocumentStatus(
            document_id=uuid4(),
            document_type="feature",
            filename="feature-f1.md",
            version=2,
            status="in_progress",
            parent_id=statuses[0].document_id,
            children_ids=[]
        )
    ]

    tree = build_document_tree_sync(statuses)

    assert "vision" in tree
    assert len(tree["vision"]) == 1
    assert tree["vision"][0]["status"].filename == "vision.md"

def test_filter_by_status():
    """Test filtering documents by status."""
    statuses = [
        DocumentStatus(document_id=uuid4(), status="draft"),
        DocumentStatus(document_id=uuid4(), status="complete"),
        DocumentStatus(document_id=uuid4(), status="stale")
    ]

    stale = [s for s in statuses if s.status == "stale"]

    assert len(stale) == 1
    assert stale[0].status == "stale"

def test_get_status_icon():
    """Test status icon mapping."""
    assert get_status_icon("complete") == "✓"
    assert get_status_icon("stale") == "⚠️"
    assert get_status_icon("draft") == "📝"
```

### Integration Tests

**Scenarios**:
- Full status command with real workspace
- Filtering by type and status
- Empty workspace handling

---

## Open Questions

1. **Tree vs Table**: Should we offer both views (`--format tree|table`)?
   - **Decision**: Tree view default, add table view post-MVP
   - **Rationale**: Tree better represents hierarchy, table for flat view later

2. **Verbose Mode**: What additional info to show in verbose mode?
   - **Decision**: Timestamps, metadata, author
   - **Rationale**: Useful for debugging, not cluttering default view

3. **Refresh Interval**: Should status auto-refresh (watch mode)?
   - **Decision**: No auto-refresh in MVP
   - **Rationale**: Adds complexity, user can run command again

---

## Risks and Mitigations

### Risk 1: Large Workspaces (100+ Documents)
**Likelihood**: Low
**Impact**: Medium
**Mitigation**: Pagination or filtering required, add limits

### Risk 2: Deep Hierarchies (5+ Levels)
**Likelihood**: Low
**Impact**: Low
**Mitigation**: Rich Tree handles deep nesting well

### Risk 3: Terminal Width Limits
**Likelihood**: Medium
**Impact**: Low
**Mitigation**: Rich automatically wraps text, use `console.width` for limits

---

## Acceptance Criteria (Epic Level)

Epic F7-E5 is complete when:

- [ ] User can run `reckie status` to see all documents
- [ ] Documents displayed in hierarchical tree structure
- [ ] Status indicators are clear (icons, colors)
- [ ] Stale documents are highlighted
- [ ] Filtering works (by type and status)
- [ ] Legend and summary displayed
- [ ] Unit tests achieve 85%+ coverage
- [ ] Integration tests verify status display

---

## Timeline

**Estimated Duration**: 2-3 days

**Breakdown**:
- Day 1: US-F7-E5-S1 (Status command, tree building)
- Day 2: US-F7-E5-S2 (Status indicators, formatting)
- Day 3: Testing, documentation

---

**Epic Version**: 1.0
**Last Reviewed**: 2025-10-02
**Next Review**: After US-F7-E5-S1 completion
