# Epic F7-E4: Interactive Workflows

**Feature**: F7 - CLI MVP
**Epic ID**: F7-E4
**Status**: Draft
**Priority**: P0
**Story Points**: 8
**Created**: 2025-10-02
**Last Updated**: 2025-10-02

---

## Epic Goal

Implement interactive workflow sessions that enable CLI to communicate with backend LangChain-powered workflows through a structured protocol, allowing users to iteratively refine document content through Q&A sessions with automatic content updates.

---

## Success Criteria

- [ ] Interactive session starts automatically after document creation (if configured)
- [ ] CLI handles all protocol action types: `prompt_user`, `update_content`, `complete`, `error`
- [ ] User can answer questions, skip with `/skip`, or finish early with `/done`
- [ ] Document content updates are written to local files automatically
- [ ] User sees diff previews when content changes
- [ ] Errors are handled gracefully (recoverable vs non-recoverable)
- [ ] Session state is managed correctly (conversation ID tracking)
- [ ] All components have 85%+ test coverage

---

## User Stories

### US-F7-E4-S1: API Protocol Models (Pydantic Models for Actions)

**Story Points**: 1

**Description**:
As a **CLI component**, I want Pydantic models for all API response action types so that I can validate and parse protocol responses reliably.

**Acceptance Criteria**:
- [ ] Pydantic models in `src/reckie/api/models.py`
- [ ] Base model:
  ```python
  class WorkflowResponse(BaseModel):
      action: Literal["prompt_user", "update_content", "complete", "error"]
      data: dict
      conversation_id: UUID
      document_id: UUID
      timestamp: datetime
      metadata: Optional[dict] = None
  ```
- [ ] Action-specific models:
  ```python
  class PromptUserAction(BaseModel):
      question_id: str
      prompt: str
      help_text: Optional[str]
      required: bool
      allow_skip: bool
      allow_finish: bool
      input_type: Literal["text", "multiline", "choice", "number", "boolean"]
      validation: Optional[dict]
      suggestions: Optional[List[str]]
      context: Optional[dict]
      choices: Optional[List[dict]]  # For choice input type

  class UpdateContentAction(BaseModel):
      document_id: UUID
      content_markdown: str
      version: int
      change_summary: str
      diff: Optional[dict]
      diff_preview: Optional[str]
      auto_continue: bool

  class CompleteAction(BaseModel):
      message: str
      final_status: str
      document_summary: Optional[dict]
      next_steps: List[str]
      related_documents: Optional[List[dict]]

  class ErrorAction(BaseModel):
      error_code: str
      message: str
      severity: Literal["info", "warning", "error", "critical"]
      recoverable: bool
      retry_action: Optional[str]
      help_text: Optional[str]
      related_field: Optional[str]
  ```
- [ ] Factory function to parse response into specific action:
  ```python
  def parse_workflow_response(response: dict) -> WorkflowResponse:
      """Parse API response into WorkflowResponse with typed data."""
      base = WorkflowResponse(**response)

      # Parse data based on action type
      if base.action == "prompt_user":
          base.data = PromptUserAction(**base.data)
      elif base.action == "update_content":
          base.data = UpdateContentAction(**base.data)
      elif base.action == "complete":
          base.data = CompleteAction(**base.data)
      elif base.action == "error":
          base.data = ErrorAction(**base.data)

      return base
  ```
- [ ] Unit tests for model validation and parsing

**Technical Notes**:
- Use Pydantic v2 for validation
- Handle missing optional fields gracefully
- Validate enums (action types, input types, severities)

**Example Usage**:
```python
from reckie.api.models import parse_workflow_response

response_json = await api_client.post("/api/v1/workflows/start", json={"document_id": doc_id})

response = parse_workflow_response(response_json)

if response.action == "prompt_user":
    prompt_data: PromptUserAction = response.data
    print(prompt_data.prompt)
    print(prompt_data.help_text)
```

---

### US-F7-E4-S2: Interactive Session Manager (State Machine)

**Story Points**: 3

**Description**:
As a **CLI component**, I want an interactive session manager to orchestrate the workflow state machine so that I can handle all protocol actions and manage conversation state.

**Acceptance Criteria**:
- [ ] `InteractiveSession` class in `src/reckie/interactive/session.py`
- [ ] Constructor:
  ```python
  def __init__(
      self,
      api_client: APIClient,
      workspace: Workspace,
      document_id: UUID,
      user_email: str
  ):
      self.api = api_client
      self.workspace = workspace
      self.document_id = document_id
      self.user_email = user_email
      self.conversation_id: Optional[UUID] = None
      self.console = Console()
  ```
- [ ] Methods:
  ```python
  async def start() -> None:
      """Start workflow session."""

  async def handle_action(response: WorkflowResponse) -> bool:
      """Handle action, return True if should continue."""

  async def handle_prompt_user(action: PromptUserAction) -> str:
      """Handle prompt_user action, return user answer."""

  async def handle_update_content(action: UpdateContentAction):
      """Handle update_content action."""

  async def handle_complete(action: CompleteAction):
      """Handle complete action."""

  async def handle_error(action: ErrorAction) -> bool:
      """Handle error action, return True if recoverable."""
  ```
- [ ] State machine loop:
  ```python
  async def start(self):
      # 1. Start workflow
      response = await self.api.post("/api/v1/workflows/start", json={
          "document_id": str(self.document_id),
          "user_email": self.user_email
      })

      workflow_response = parse_workflow_response(response)
      self.conversation_id = workflow_response.conversation_id

      # 2. Main loop
      while True:
          should_continue = await self.handle_action(workflow_response)

          if not should_continue:
              break

          # Get next action
          response = await self.api.get(f"/api/v1/workflows/{self.conversation_id}/next")
          workflow_response = parse_workflow_response(response)
  ```
- [ ] Handle user commands:
  - `/skip` - Skip current question (if allowed)
  - `/done` - Finish workflow early (if allowed)
  - `/help` - Show help text again
- [ ] Progress tracking:
  - Display step numbers (if provided in context)
  - Show progress bar (if total_steps known)
- [ ] Unit tests with mocked API responses

**Technical Notes**:
- Use Rich for formatted output
- Handle async API calls properly
- Catch exceptions and display user-friendly errors

**Example Output**:
```
╭─────────────────────────────────────────────────────────╮
│ Interactive Workflow: Feature Document                 │
│ Step 1 of 5                                             │
╰─────────────────────────────────────────────────────────╯

What is the main goal of this feature?

💡 Describe the primary problem this feature solves for users.

Answer: Enable secure user authentication using OAuth providers
        like Google and GitHub

✓ Answer recorded

[Content updated...]

╭─────────────────────────────────────────────────────────╮
│ Step 2 of 5                                             │
╰─────────────────────────────────────────────────────────╯

Who are the target users for this feature?

Answer: /skip

⏭  Question skipped

[Continuing...]
```

---

### US-F7-E4-S3: Handle `prompt_user` Action (Question Prompts, User Commands)

**Story Points**: 2

**Description**:
As an **interactive session**, I want to handle `prompt_user` actions by displaying questions, collecting user input, and processing commands so that users can provide answers or control workflow flow.

**Acceptance Criteria**:
- [ ] Implement `handle_prompt_user(action: PromptUserAction)` method
- [ ] Display formatted question:
  - Show step context (if provided)
  - Display prompt text
  - Show help text (if provided)
  - Show suggestions (if provided)
  - List available commands
- [ ] Input types:
  - **text**: Single-line input (use `questionary.text()`)
  - **multiline**: Multi-line input (open editor or multi-line prompt)
  - **choice**: Multiple choice (use `questionary.select()`)
  - **number**: Numeric input (validate is number)
  - **boolean**: Yes/No (use `questionary.confirm()`)
- [ ] Client-side validation:
  - Check `min_length`, `max_length`
  - Check `pattern` (regex)
  - Check `min_value`, `max_value` (for numbers)
  - Display validation errors and re-prompt
- [ ] Handle user commands:
  - `/skip` - Only if `allow_skip: true`, send to API with `command: "skip"`
  - `/done` - Only if `allow_finish: true`, call `POST /workflows/{id}/finish`
  - `/help` - Re-display help text
- [ ] Send answer to API:
  ```python
  response = await self.api.post(
      f"/api/v1/workflows/{self.conversation_id}/respond",
      json={"question_id": action.question_id, "answer": answer}
  )
  ```
- [ ] Return next workflow response
- [ ] Unit tests for all input types and commands

**Technical Notes**:
- Use Rich panels for formatted questions:
  ```python
  from rich.panel import Panel

  panel = Panel(
      f"[bold]{action.prompt}[/bold]\n\n{action.help_text or ''}",
      title=f"Step {action.context['step']} of {action.context['total_steps']}"
  )
  console.print(panel)
  ```
- Use Questionary for input:
  ```python
  import questionary

  if action.input_type == "text":
      answer = questionary.text("Answer:").ask()
  elif action.input_type == "choice":
      choices = [c["label"] for c in action.choices]
      answer = questionary.select("Choose:", choices=choices).ask()
  elif action.input_type == "boolean":
      answer = questionary.confirm("Confirm?").ask()
  ```

**Example Output**:
```
╭─────────────────────────────────────────────────────────╮
│ Step 2 of 5                                             │
│                                                         │
│ What is the main goal of this feature?                 │
│                                                         │
│ 💡 Describe the primary problem this feature solves    │
│    for users. Be specific about the user pain points.  │
│                                                         │
│ Examples:                                               │
│   • Enable users to authenticate using OAuth providers │
│   • Reduce document creation time by 50%               │
╰─────────────────────────────────────────────────────────╯

Answer: ▊

Commands: /skip | /done | /help
```

---

### US-F7-E4-S4: Handle `update_content` Action (Write to File, Diff Display)

**Story Points**: 1

**Description**:
As an **interactive session**, I want to handle `update_content` actions by writing content to local files and displaying diffs so that users see what changed and have an updated local copy.

**Acceptance Criteria**:
- [ ] Implement `handle_update_content(action: UpdateContentAction)` method
- [ ] Write updated content to local file:
  ```python
  document_path = self.workspace.get_document_path_by_id(action.document_id)
  self.workspace.write_file(document_path, action.content_markdown)
  ```
- [ ] Update status file with new version:
  ```python
  status = self.workspace.read_status(document_path)
  status.version = action.version
  status.updated_at = datetime.now()
  self.workspace.write_status(document_path, status)
  ```
- [ ] Display change summary:
  ```
  ✓ Document updated: feature-f1-user-auth.md

  📝 Changes: Added overview and goals sections based on user input

  📊 Diff:
     +12 lines added
     0 lines removed
     Modified sections: Overview, Goals

  Version: 1 → 2
  ```
- [ ] Display diff preview (if provided):
  ```python
  from rich.syntax import Syntax

  if action.diff_preview:
      syntax = Syntax(action.diff_preview, "diff", theme="monokai")
      console.print(syntax)
  ```
- [ ] If `auto_continue: true`:
  - Automatically call `GET /workflows/{id}/next`
  - Continue to next action
- [ ] If `auto_continue: false`:
  - Wait for user to press Enter
  - Then continue
- [ ] Unit tests for file writing and diff display

**Technical Notes**:
- Use Rich syntax highlighting for diff:
  ```python
  from rich.syntax import Syntax

  diff_syntax = Syntax(action.diff_preview, "diff", theme="monokai", line_numbers=False)
  console.print(diff_syntax)
  ```

**Example Output**:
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

### US-F7-E4-S5: Handle `complete` and `error` Actions

**Story Points**: 1

**Description**:
As an **interactive session**, I want to handle `complete` and `error` actions so that I can gracefully finish workflows or handle errors appropriately.

**Acceptance Criteria**:
- [ ] Implement `handle_complete(action: CompleteAction)` method:
  - Display completion message with success icon
  - Show document summary (if provided)
  - Display next steps as numbered list
  - Show related documents (if provided)
  - Exit interactive session
- [ ] Implement `handle_error(action: ErrorAction)` method:
  - Display error message with appropriate icon (⚠️ for warning, ✗ for error)
  - Show help text (if provided)
  - If `recoverable: true`:
    - Show retry action
    - Return to previous question
  - If `recoverable: false`:
    - Log error to `.reckie.log`
    - Exit session with error code
- [ ] Error severity display:
  - `info`: Blue ℹ️
  - `warning`: Yellow ⚠️
  - `error`: Red ✗
  - `critical`: Red ✗ with bold
- [ ] Unit tests for completion and error handling

**Technical Notes**:
- Use Rich for formatted output:
  ```python
  from rich.panel import Panel

  # Completion
  panel = Panel(
      f"[green]✓ {action.message}[/green]",
      title="Success"
  )
  console.print(panel)

  # Error
  panel = Panel(
      f"[red]✗ {action.message}[/red]\n\n{action.help_text or ''}",
      title="Error"
  )
  console.print(panel)
  ```

**Example Output (Complete)**:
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

**Example Output (Recoverable Error)**:
```
⚠️  Validation Error

Answer too vague. Please provide more specific details about
the feature goal.

💡 Good answers include:
   - The current user problem
   - How this feature addresses it
   - Expected user benefit

Please describe the specific user problem this feature solves.

Answer: ▊
```

**Example Output (Non-Recoverable Error)**:
```
✗ Critical Error

Backend API encountered a database error.

Error Code: DATABASE_ERROR
Request ID: r789...

Please contact system administrator or try again later.

Logged to: .reckie.log

Press Enter to exit...
```

---

## Dependencies

**Depends On**:
- Epic F7-E1: CLI Foundation (APIClient)
- Epic F7-E2: Document Sync (Workspace)
- Epic F7-E3: Create Document (document created before workflow)

**Blocks**:
- Epic F7-E5: Status and Viewing (workflows update document status)

---

## Technical Design

### Interactive Session State Machine

```
┌─────────────────────┐
│ InteractiveSession  │
│ .start()            │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────────┐
│ POST /workflows/start   │
│ Get conversation_id     │
└──────────┬──────────────┘
           │
           ▼
┌─────────────────────────┐
│ Main Loop               │
│ while True:             │
│   handle_action()       │
└──────────┬──────────────┘
           │
           ▼
      ┌────────────┐
      │ Action     │
      │ Type?      │
      └─┬──┬──┬──┬─┘
        │  │  │  │
   ┌────┘  │  │  └────┐
   │       │  │       │
   ▼       ▼  ▼       ▼
┌──────┐ ┌──┐ ┌──┐ ┌────┐
│prompt│ │up│ │co│ │err │
│_user │ │da│ │mp│ │or  │
│      │ │te│ │le│ │    │
└──┬───┘ └┬─┘ └┬─┘ └─┬──┘
   │      │    │     │
   │      │    │     │
   ▼      ▼    ▼     ▼
┌──────────────────────┐
│ Display to user      │
│ - Question           │
│ - Updated file       │
│ - Completion msg     │
│ - Error msg          │
└──────────┬───────────┘
           │
           ▼
     ┌─────────────┐
     │ Continue?   │
     └─┬───────┬───┘
       │ Yes   │ No
       │       │
       │       ▼
       │    ┌──────┐
       │    │ Exit │
       │    └──────┘
       │
       ▼
┌──────────────────────┐
│ GET /workflows/{id}  │
│ /next                │
└──────────┬───────────┘
           │
           └──► (loop back)
```

### Session Manager Implementation

```python
# src/reckie/interactive/session.py

from typing import Optional
from uuid import UUID
from rich.console import Console
from rich.panel import Panel
from rich.syntax import Syntax
import questionary

from reckie.api import APIClient
from reckie.api.models import (
    parse_workflow_response,
    PromptUserAction,
    UpdateContentAction,
    CompleteAction,
    ErrorAction
)
from reckie.fs import Workspace

class InteractiveSession:
    """Manages interactive workflow session."""

    def __init__(
        self,
        api_client: APIClient,
        workspace: Workspace,
        document_id: UUID,
        user_email: str
    ):
        self.api = api_client
        self.workspace = workspace
        self.document_id = document_id
        self.user_email = user_email
        self.conversation_id: Optional[UUID] = None
        self.console = Console()

    async def start(self):
        """Start interactive workflow session."""
        try:
            # Start workflow
            self.console.print("[cyan]Starting interactive workflow...[/cyan]\n")

            response = await self.api.post(
                "/api/v1/workflows/start",
                json={
                    "document_id": str(self.document_id),
                    "user_email": self.user_email
                }
            )

            workflow_response = parse_workflow_response(response)
            self.conversation_id = workflow_response.conversation_id

            # Main loop
            while True:
                should_continue = await self.handle_action(workflow_response)

                if not should_continue:
                    break

                # Get next action (if not complete/error)
                response = await self.api.get(
                    f"/api/v1/workflows/{self.conversation_id}/next"
                )
                workflow_response = parse_workflow_response(response)

        except KeyboardInterrupt:
            self.console.print("\n[yellow]Workflow interrupted by user[/yellow]")
            # Send finish signal
            await self.api.post(
                f"/api/v1/workflows/{self.conversation_id}/finish",
                json={"reason": "user_interrupt"}
            )
        except Exception as e:
            self.console.print(f"[red]✗ Workflow error: {e}[/red]")
            raise

    async def handle_action(self, response) -> bool:
        """
        Handle action based on type.

        Returns True if should continue, False if should exit.
        """
        if response.action == "prompt_user":
            await self.handle_prompt_user(response.data)
            return True

        elif response.action == "update_content":
            await self.handle_update_content(response.data)
            # Check auto_continue
            return response.data.auto_continue

        elif response.action == "complete":
            await self.handle_complete(response.data)
            return False

        elif response.action == "error":
            recoverable = await self.handle_error(response.data)
            return recoverable

        else:
            self.console.print(f"[red]Unknown action: {response.action}[/red]")
            return False

    async def handle_prompt_user(self, action: PromptUserAction):
        """Handle prompt_user action."""
        # Display question in panel
        panel_content = f"[bold]{action.prompt}[/bold]"

        if action.help_text:
            panel_content += f"\n\n💡 {action.help_text}"

        if action.suggestions:
            panel_content += "\n\nExamples:"
            for suggestion in action.suggestions:
                panel_content += f"\n  • {suggestion}"

        title = ""
        if action.context and "step" in action.context:
            title = f"Step {action.context['step']} of {action.context['total_steps']}"

        panel = Panel(panel_content, title=title)
        self.console.print(panel)

        # Get user input
        while True:
            if action.input_type == "text":
                answer = questionary.text("Answer:").ask()

            elif action.input_type == "multiline":
                answer = questionary.text("Answer (multiline - use Ctrl+D to finish):").ask()

            elif action.input_type == "choice":
                choices = [c["label"] for c in action.choices]
                answer = questionary.select("Choose:", choices=choices).ask()

            elif action.input_type == "number":
                answer = questionary.text("Answer (number):").ask()

            elif action.input_type == "boolean":
                answer = "yes" if questionary.confirm("Confirm?").ask() else "no"

            else:
                answer = questionary.text("Answer:").ask()

            # Check for commands
            if answer == "/skip" and action.allow_skip:
                self.console.print("[yellow]⏭  Question skipped[/yellow]\n")
                await self.api.post(
                    f"/api/v1/workflows/{self.conversation_id}/respond",
                    json={"question_id": action.question_id, "command": "skip"}
                )
                return

            elif answer == "/done" and action.allow_finish:
                self.console.print("[yellow]Finishing workflow...[/yellow]\n")
                await self.api.post(
                    f"/api/v1/workflows/{self.conversation_id}/finish",
                    json={"reason": "user_exit", "last_question_id": action.question_id}
                )
                return

            elif answer == "/help":
                if action.help_text:
                    self.console.print(f"\n💡 {action.help_text}\n")
                continue

            # Validate answer
            if action.validation:
                valid, error_msg = self.validate_answer(answer, action.validation)
                if not valid:
                    self.console.print(f"[yellow]⚠️  {error_msg}[/yellow]")
                    continue

            # Send answer to API
            self.console.print("[dim]✓ Answer recorded[/dim]\n")
            await self.api.post(
                f"/api/v1/workflows/{self.conversation_id}/respond",
                json={"question_id": action.question_id, "answer": answer}
            )
            break

    async def handle_update_content(self, action: UpdateContentAction):
        """Handle update_content action."""
        # Write to local file
        document_path = self.workspace.get_document_path_by_id(action.document_id)
        self.workspace.write_file(document_path, action.content_markdown)

        # Update status file
        status = self.workspace.read_status(document_path)
        old_version = status.version
        status.version = action.version
        self.workspace.write_status(document_path, status)

        # Display update
        self.console.print(f"[green]✓ Document updated: {document_path.name}[/green]\n")
        self.console.print(f"📝 Changes: {action.change_summary}\n")

        if action.diff:
            self.console.print(f"📊 Diff:")
            self.console.print(f"   +{action.diff.get('added_lines', 0)} lines added")
            self.console.print(f"   -{action.diff.get('removed_lines', 0)} lines removed")
            if action.diff.get("modified_sections"):
                sections = ", ".join(action.diff["modified_sections"])
                self.console.print(f"   Modified sections: {sections}")
            self.console.print()

        # Display diff preview
        if action.diff_preview:
            self.console.rule("Diff Preview")
            syntax = Syntax(action.diff_preview, "diff", theme="monokai", line_numbers=False)
            self.console.print(syntax)
            self.console.rule()
            self.console.print()

        self.console.print(f"Version: {old_version} → {action.version}\n")

        if action.auto_continue:
            self.console.print("[dim]Continuing...[/dim]\n")
        else:
            questionary.press_any_key_to_continue("Press Enter to continue...").ask()

    async def handle_complete(self, action: CompleteAction):
        """Handle complete action."""
        panel = Panel(
            f"[green]✓ {action.message}[/green]",
            title="Success",
            border_style="green"
        )
        self.console.print(panel)

        # Document summary
        if action.document_summary:
            self.console.print("\n📄 Document Summary:")
            summary = action.document_summary
            self.console.print(f"   Title: {summary.get('title')}")
            self.console.print(f"   Version: {summary.get('version')}")
            self.console.print(f"   Status: {summary.get('final_status', action.final_status)}")
            if summary.get("sections_created"):
                sections = ", ".join(summary["sections_created"])
                self.console.print(f"   Sections: {sections}")
            if summary.get("word_count"):
                self.console.print(f"   Word Count: {summary['word_count']}")
            if summary.get("completeness"):
                pct = int(summary["completeness"] * 100)
                self.console.print(f"   Completeness: {pct}%")

        # Next steps
        if action.next_steps:
            self.console.print("\n🎯 Next Steps:")
            for i, step in enumerate(action.next_steps, 1):
                self.console.print(f"   {i}. {step}")

        # Related documents
        if action.related_documents:
            self.console.print("\n🔗 Related Documents:")
            for doc in action.related_documents:
                rel_type = doc.get("relationship", "related")
                symbol = "↑" if rel_type == "parent" else "↓" if rel_type == "child" else "→"
                self.console.print(f"   {symbol} {doc.get('title')} ({doc.get('type')})")

        self.console.print()
        questionary.press_any_key_to_continue("Press Enter to continue...").ask()

    async def handle_error(self, action: ErrorAction) -> bool:
        """Handle error action. Returns True if recoverable."""
        # Display error with appropriate icon
        if action.severity == "info":
            icon = "ℹ️"
            style = "blue"
        elif action.severity == "warning":
            icon = "⚠️"
            style = "yellow"
        elif action.severity in ("error", "critical"):
            icon = "✗"
            style = "red"

        panel_content = f"[{style}]{icon} {action.message}[/{style}]"

        if action.help_text:
            panel_content += f"\n\n{action.help_text}"

        if action.retry_action:
            panel_content += f"\n\n{action.retry_action}"

        panel = Panel(panel_content, title="Error", border_style=style)
        self.console.print(panel)

        if not action.recoverable:
            # Log error
            import logging
            logger = logging.getLogger(__name__)
            logger.error(
                f"[{action.error_code}] {action.message} "
                f"(conversation_id={self.conversation_id})"
            )
            self.console.print(f"\nLogged to: .reckie.log")
            questionary.press_any_key_to_continue("\nPress Enter to exit...").ask()

        return action.recoverable

    def validate_answer(self, answer: str, validation: dict) -> tuple[bool, str]:
        """Validate user answer against validation rules."""
        if "min_length" in validation:
            if len(answer) < validation["min_length"]:
                return False, f"Answer too short (minimum {validation['min_length']} characters)"

        if "max_length" in validation:
            if len(answer) > validation["max_length"]:
                return False, f"Answer too long (maximum {validation['max_length']} characters)"

        if "pattern" in validation:
            import re
            if not re.match(validation["pattern"], answer):
                return False, "Answer format invalid"

        return True, ""
```

---

## Testing Strategy

### Unit Tests

**Coverage**:
- Protocol model validation and parsing
- Session state management
- Action handlers (prompt, update, complete, error)
- Input validation
- Command handling (/skip, /done, /help)

**Example Tests**:

```python
# tests/unit/test_interactive_session.py

@pytest.mark.asyncio
async def test_handle_prompt_user(mock_api, mock_workspace, monkeypatch):
    """Test handling prompt_user action."""
    session = InteractiveSession(mock_api, mock_workspace, uuid4(), "user@example.com")
    session.conversation_id = uuid4()

    action = PromptUserAction(
        question_id="q1",
        prompt="Test question?",
        required=True,
        allow_skip=False,
        allow_finish=False,
        input_type="text"
    )

    # Mock user input
    monkeypatch.setattr("questionary.text", lambda prompt: MockPrompt("Test answer"))

    await session.handle_prompt_user(action)

    # Verify API called with answer
    mock_api.post.assert_called_once()
    call_args = mock_api.post.call_args
    assert call_args[1]["json"]["answer"] == "Test answer"

@pytest.mark.asyncio
async def test_handle_update_content_writes_file(mock_api, tmp_workspace):
    """Test update_content writes to local file."""
    doc_id = uuid4()
    session = InteractiveSession(mock_api, tmp_workspace, doc_id, "user@example.com")

    action = UpdateContentAction(
        document_id=doc_id,
        content_markdown="# Updated Content",
        version=2,
        change_summary="Added content",
        auto_continue=True
    )

    await session.handle_update_content(action)

    # Verify file written
    doc_path = tmp_workspace.get_document_path_by_id(doc_id)
    assert doc_path.exists()
    assert doc_path.read_text() == "# Updated Content"

    # Verify version updated
    status = tmp_workspace.read_status(doc_path)
    assert status.version == 2
```

### Integration Tests

**Scenarios**:
- Full workflow: start → multiple questions → content updates → complete
- User skips question
- User exits early with /done
- Error handling (recoverable and non-recoverable)

---

## Open Questions

1. **Workflow Resume**: Should users be able to resume interrupted workflows?
   - **Decision**: Post-MVP enhancement
   - **Rationale**: Requires workflow state persistence, complex for MVP

2. **Multiline Input**: Use external editor or built-in multi-line prompt?
   - **Decision**: Built-in multi-line (simpler for MVP)
   - **Rationale**: External editor adds complexity (finding editor, temp files)

3. **Diff Display**: Show full diff or truncated?
   - **Decision**: Show full diff with syntax highlighting
   - **Rationale**: Users want to see all changes

---

## Risks and Mitigations

### Risk 1: Network Interruptions During Workflow
**Likelihood**: Medium
**Impact**: Medium
**Mitigation**: Catch exceptions, save conversation ID, allow resume (post-MVP)

### Risk 2: LLM Timeouts
**Likelihood**: Low
**Impact**: Low
**Mitigation**: API retries, display "Waiting..." message, increase timeout to 60s

### Risk 3: User Confusion with Commands
**Likelihood**: Low
**Impact**: Low
**Mitigation**: Display available commands with every question, /help command

---

## Acceptance Criteria (Epic Level)

Epic F7-E4 is complete when:

- [ ] All 5 user stories are implemented and tested
- [ ] Protocol models validate all action types correctly
- [ ] Interactive session handles all actions (prompt, update, complete, error)
- [ ] User can answer questions, skip, or finish early
- [ ] Content updates write to local files with diffs shown
- [ ] Errors are displayed appropriately (recoverable vs not)
- [ ] Unit tests achieve 85%+ coverage
- [ ] Integration tests verify full workflow flows

---

## Timeline

**Estimated Duration**: 5-6 days

**Breakdown**:
- Day 1: US-F7-E4-S1 (Protocol models)
- Day 2-3: US-F7-E4-S2 (Session manager)
- Day 4: US-F7-E4-S3 (Handle prompt_user) + US-F7-E4-S4 (Handle update_content)
- Day 5: US-F7-E4-S5 (Handle complete/error)
- Day 6: Testing, integration, documentation

---

**Epic Version**: 1.0
**Last Reviewed**: 2025-10-02
**Next Review**: After US-F7-E4-S1 completion
