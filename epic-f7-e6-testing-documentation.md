# Epic F7-E6: Testing and Documentation

**Feature**: F7 - CLI MVP
**Epic ID**: F7-E6
**Status**: Draft
**Priority**: P0
**Story Points**: 5
**Created**: 2025-10-02
**Last Updated**: 2025-10-02

---

## Epic Goal

Ensure CLI quality and usability through comprehensive testing (unit, integration, E2E) and clear user documentation, achieving 85%+ test coverage and providing complete setup/usage guides.

---

## Success Criteria

- [ ] Unit tests cover all core components (85%+ coverage)
- [ ] Integration tests verify command flows (init, sync, create, status)
- [ ] E2E tests with real API (testcontainers or mocked backend)
- [ ] Test suite runs in CI/CD (GitHub Actions)
- [ ] README provides clear setup instructions
- [ ] User guide documents all commands with examples
- [ ] Contributing guide for CLI development
- [ ] All tests pass consistently

---

## User Stories

### US-F7-E6-S1: Unit Tests (Core Components)

**Story Points**: 2

**Description**:
As a **developer**, I want comprehensive unit tests for all CLI components so that I can confidently refactor and extend functionality without breaking existing features.

**Acceptance Criteria**:
- [ ] Unit tests in `tests/unit/` directory
- [ ] Test coverage for all components:
  - `ConfigManager`: load, save, validation, error handling
  - `APIClient`: GET/POST/PUT/DELETE, retries, error handling
  - `Workspace`: file operations, directory creation, backups
  - `FileNaming`: slug generation, ID extraction, parsing
  - `StatusFile`: read, write, parsing
  - `SyncManager`: version comparison, conflict detection
  - `InteractiveSession`: action handlers, state machine
  - CLI commands: init, sync, create, status
- [ ] Test fixtures for common objects:
  ```python
  @pytest.fixture
  def sample_document():
      return Document(
          id=uuid4(),
          document_type="feature",
          title="Test Feature",
          content_markdown="# Test",
          version=1,
          status="draft"
      )

  @pytest.fixture
  def tmp_workspace(tmp_path):
      return Workspace(tmp_path)

  @pytest.fixture
  def mock_api_client():
      return MagicMock(spec=APIClient)
  ```
- [ ] Mock external dependencies (API calls, file system for some tests)
- [ ] Use pytest markers for test categories:
  ```python
  @pytest.mark.unit
  @pytest.mark.config
  def test_config_manager_load():
      ...
  ```
- [ ] Test coverage report generated:
  ```bash
  pytest tests/unit/ --cov=src/reckie --cov-report=html --cov-report=term
  ```
- [ ] Minimum coverage: 85% line coverage, 80% branch coverage
- [ ] All tests pass with `pytest tests/unit/`

**Technical Notes**:
- Use `pytest` as test framework
- Use `pytest-asyncio` for async tests
- Use `unittest.mock` for mocking
- Use `tmp_path` fixture for temporary file operations
- Use `httpx_mock` for mocking HTTP requests

**Example Tests**:

```python
# tests/unit/test_config_manager.py

import pytest
from pathlib import Path
from reckie.config import ConfigManager, Config, UserInfo, APIConfig, WorkspaceConfig

def test_config_manager_save_and_load(tmp_path):
    """Test saving and loading config."""
    config_path = tmp_path / ".reckie"
    config_mgr = ConfigManager(config_path)

    config = Config(
        user=UserInfo(name="Test", email="test@example.com"),
        api=APIConfig(base_url="http://localhost:8000"),
        workspace=WorkspaceConfig(directory=Path("./reckie")),
        sync=SyncConfig()
    )

    config_mgr.save(config)
    loaded = config_mgr.load()

    assert loaded.user.name == "Test"
    assert loaded.user.email == "test@example.com"

def test_config_manager_missing_file():
    """Test error when config missing."""
    config_mgr = ConfigManager(Path("/nonexistent/.reckie"))

    with pytest.raises(ConfigNotFoundError):
        config_mgr.load()

# tests/unit/test_api_client.py

import pytest
import httpx
from reckie.api import APIClient, APIConnectionError

@pytest.mark.asyncio
async def test_api_client_get_success(httpx_mock):
    """Test successful GET request."""
    httpx_mock.add_response(
        method="GET",
        url="http://localhost:8000/api/v1/test",
        json={"status": "ok"}
    )

    client = APIClient("http://localhost:8000")
    response = await client.get("/api/v1/test")

    assert response["status"] == "ok"

@pytest.mark.asyncio
async def test_api_client_retry_on_timeout(httpx_mock):
    """Test retry on timeout."""
    httpx_mock.add_exception(httpx.TimeoutException("Timeout"))
    httpx_mock.add_response(json={"status": "ok"})

    client = APIClient("http://localhost:8000", timeout=5)
    response = await client.get("/api/v1/test")

    assert response["status"] == "ok"
    assert len(httpx_mock.get_requests()) == 2

# tests/unit/test_sync_manager.py

@pytest.mark.asyncio
async def test_sync_creates_new_files(mock_api, tmp_workspace):
    """Test sync creates local files for new documents."""
    mock_api.get.return_value = [
        {
            "id": str(uuid4()),
            "title": "Feature 1",
            "version": 1,
            "content_markdown": "# F1"
        }
    ]

    sync_mgr = SyncManager(tmp_workspace, mock_api)
    result = await sync_mgr.sync("user@example.com")

    assert len(result.created) == 1

@pytest.mark.asyncio
async def test_sync_detects_conflict(mock_api, tmp_workspace):
    """Test conflict detection and backup creation."""
    doc_id = uuid4()

    # Create local file with version 5
    local_status = DocumentStatus(document_id=doc_id, version=5)
    tmp_workspace.write_status(Path("feature.md"), local_status)

    # API returns version 4
    mock_api.get.return_value = [
        {"id": str(doc_id), "version": 4, "content_markdown": "# Updated"}
    ]

    sync_mgr = SyncManager(tmp_workspace, mock_api)
    result = await sync_mgr.sync("user@example.com")

    assert len(result.conflicts) == 1
    assert result.conflicts[0].backup_path.exists()
```

---

### US-F7-E6-S2: Integration Tests (Command Flows)

**Story Points**: 2

**Description**:
As a **developer**, I want integration tests that verify complete command flows so that I can ensure commands work correctly end-to-end with real file system operations.

**Acceptance Criteria**:
- [ ] Integration tests in `tests/integration/` directory
- [ ] Test complete command flows:
  - **Init flow**: `reckie init` → config created → workspace created
  - **Sync flow**: `reckie sync` → files downloaded → status files created → conflicts handled
  - **Create flow**: `reckie create` → document created → local files created
  - **Status flow**: `reckie status` → tree displayed
- [ ] Use real file system (tmp_path fixture)
- [ ] Mock API calls (httpx_mock)
- [ ] Test error scenarios:
  - Missing config
  - API connection failures
  - File permission errors
- [ ] Test data cleanup after each test
- [ ] Integration tests run with `pytest tests/integration/`

**Technical Notes**:
- Use `tmp_path` for temporary workspaces
- Use `httpx_mock` for mocking API
- Use Click's `CliRunner` for command testing:
  ```python
  from click.testing import CliRunner
  from reckie.cli.commands import init

  def test_init_command():
      runner = CliRunner()
      with runner.isolated_filesystem():
          result = runner.invoke(init, input="Test User\ntest@example.com\n\n\n")
          assert result.exit_code == 0
          assert Path(".reckie").exists()
  ```

**Example Tests**:

```python
# tests/integration/test_init_command.py

from click.testing import CliRunner
from pathlib import Path
import json

def test_init_creates_config_and_workspace():
    """Test init command creates config and workspace."""
    runner = CliRunner()

    with runner.isolated_filesystem():
        result = runner.invoke(
            init,
            input="John Doe\njohn@example.com\nhttp://localhost:8000\n./reckie\n"
        )

        assert result.exit_code == 0
        assert Path(".reckie").exists()
        assert Path("reckie").exists()

        # Verify config contents
        with open(".reckie") as f:
            config = json.load(f)

        assert config["user"]["name"] == "John Doe"
        assert config["user"]["email"] == "john@example.com"

def test_init_overwrites_existing_config():
    """Test init prompts for confirmation when config exists."""
    runner = CliRunner()

    with runner.isolated_filesystem():
        # Create initial config
        runner.invoke(init, input="User 1\nuser1@example.com\n\n\n")

        # Try init again
        result = runner.invoke(
            init,
            input="y\nUser 2\nuser2@example.com\n\n\n"
        )

        assert result.exit_code == 0

        with open(".reckie") as f:
            config = json.load(f)

        assert config["user"]["name"] == "User 2"

# tests/integration/test_sync_command.py

import pytest
from click.testing import CliRunner

@pytest.mark.asyncio
async def test_sync_downloads_documents(httpx_mock):
    """Test sync downloads and creates local files."""
    runner = CliRunner()

    with runner.isolated_filesystem():
        # Setup: init workspace
        runner.invoke(init, input="Test\ntest@example.com\n\n\n")

        # Mock API response
        httpx_mock.add_response(
            method="GET",
            url="http://localhost:8000/api/v1/documents",
            json=[
                {
                    "id": str(uuid4()),
                    "document_type": "vision",
                    "title": "Vision",
                    "content_markdown": "# Vision",
                    "version": 1,
                    "status": "draft"
                }
            ]
        )

        # Run sync
        result = runner.invoke(sync)

        assert result.exit_code == 0
        assert "Created 1 new files" in result.output
        assert Path("reckie/vision.md").exists()
```

---

### US-F7-E6-S3: CLI README and Usage Documentation

**Story Points**: 1

**Description**:
As a **user**, I want clear documentation on how to install, configure, and use the CLI so that I can get started quickly and reference commands as needed.

**Acceptance Criteria**:
- [ ] README.md created in `reckie-cli/` root directory
- [ ] Sections:
  - **Overview**: What is Reckie CLI, key features
  - **Installation**: Poetry install, pip install, requirements
  - **Quick Start**: 5-minute getting started guide
  - **Commands**: All commands with usage examples
  - **Configuration**: .reckie file format, environment variables
  - **Troubleshooting**: Common issues and solutions
  - **Development**: How to contribute, run tests
- [ ] Command examples:
  ```bash
  # Initialize CLI
  reckie init

  # Sync documents from API
  reckie sync

  # Create new document
  reckie create

  # View document status
  reckie status
  reckie status --type epic
  reckie status --status stale
  ```
- [ ] Badges:
  - Build status (GitHub Actions)
  - Test coverage
  - Python version
  - License
- [ ] Screenshots or example output (using asciinema for terminal recordings)
- [ ] Links to API documentation
- [ ] License (MIT)

**Example README Structure**:

```markdown
# Reckie CLI

> Local-first document management CLI powered by AI workflows

[![Build Status](https://github.com/.../workflows/ci/badge.svg)](...)
[![Coverage](https://codecov.io/.../badge.svg)](...)
[![Python Version](https://img.shields.io/badge/python-3.11+-blue.svg)](...)

## Overview

Reckie CLI is a local-first document management tool that syncs hierarchical documents (Vision → Feature → Epic → User Story) with a backend API and provides AI-powered interactive workflows for document creation.

**Key Features**:
- 📁 Local markdown files mirror backend document hierarchy
- 🔄 Bidirectional sync with conflict detection
- 🤖 Interactive AI workflows for document content generation
- 📊 Visual status overview with hierarchical tree display
- ⚡ Fast and reliable (async API calls, atomic file writes)

## Installation

### Requirements
- Python 3.11+
- Backend API running (default: http://localhost:8000)

### Install with pip
```bash
pip install reckie-cli
```

### Install with Poetry
```bash
poetry add reckie-cli
```

### Development Install
```bash
git clone https://github.com/your-org/reckie-cli.git
cd reckie-cli
poetry install
```

## Quick Start

1. **Initialize CLI**:
   ```bash
   reckie init
   # Enter your name, email, and API URL
   ```

2. **Sync documents**:
   ```bash
   reckie sync
   # Downloads all documents from API
   ```

3. **Create a new document**:
   ```bash
   reckie create
   # Select document type, parent, and provide fields
   # Follow interactive workflow to generate content
   ```

4. **View status**:
   ```bash
   reckie status
   # See all documents in hierarchical tree
   ```

## Commands

### `reckie init`
Initialize CLI configuration.

**Usage**:
```bash
reckie init
```

**Prompts**:
- Name (required)
- Email (required)
- API URL (default: http://localhost:8000)
- Workspace directory (default: ./reckie)

**Output**:
- Creates `.reckie` config file
- Creates workspace directory

---

### `reckie sync`
Sync documents from API to local workspace.

**Usage**:
```bash
reckie sync [OPTIONS]
```

**Options**:
- `--force` - Overwrite all local files without backup
- `--dry-run` - Preview changes without applying

**Conflict Resolution**:
- If local file is newer than remote: backup created in `.backups/`
- Backup naming: `{filename}-backup-{n}.md`

---

### `reckie create`
Create a new document.

**Usage**:
```bash
reckie create
```

**Flow**:
1. Select document type (filtered by existence constraints)
2. Select parent document (if hierarchical type)
3. Provide mandatory fields (title, priority, etc.)
4. Document created in database
5. Local files created
6. Interactive workflow starts (if configured)

---

### `reckie status`
View document status and hierarchy.

**Usage**:
```bash
reckie status [OPTIONS]
```

**Options**:
- `--type <type>` - Filter by document type (e.g., `epic`)
- `--status <status>` - Filter by status (`draft`, `in_progress`, `complete`, `stale`)
- `--verbose` / `-v` - Show detailed info (timestamps, metadata)

**Example Output**:
```
📄 Vision
  ✓ vision.md (v3, complete)

🗂️  Features
  ⚠️  feature-f1-user-auth.md (v5, stale)
      📋 Epics:
        ✓ epic-f1-e1-oauth.md (v3, complete)
        🔄 epic-f1-e2-sessions.md (v2, in_progress)

Legend:
  ✓ complete    🔄 in_progress    📝 draft    ⚠️  stale
```

---

## Configuration

### `.reckie` File

```json
{
  "version": "1.0",
  "user": {
    "name": "John Doe",
    "email": "john@example.com"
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

### Environment Variables

- `RECKIE_API_URL` - Override API URL (takes precedence over config)
- `RECKIE_WORKSPACE` - Override workspace directory

## File Structure

```
project-root/
├── .reckie                     # CLI config
└── reckie/                     # Document workspace
    ├── vision.md
    ├── .vision.status.md       # Status metadata
    ├── features/
    │   └── feature-f1-user-auth/
    │       ├── feature-f1-user-auth.md
    │       ├── .feature-f1-user-auth.status.md
    │       └── epics/
    │           └── epic-f1-e1-oauth/
    │               ├── epic-f1-e1-oauth.md
    │               └── user-stories/
    │                   └── user-story-f1-e1-s1-google.md
    └── .backups/               # Conflict backups
```

## Troubleshooting

### "Cannot connect to API"
**Cause**: API server not running or wrong URL

**Solution**:
1. Check API server is running: `curl http://localhost:8000/health`
2. Verify API URL in `.reckie` config
3. Test connection: `reckie sync`

### "Configuration not found"
**Cause**: `.reckie` file missing

**Solution**: Run `reckie init` to create configuration

### "Permission denied" errors
**Cause**: No write permissions for workspace directory

**Solution**: Check directory permissions: `ls -la reckie/`

### Sync conflicts
**Cause**: Local file newer than remote

**Solution**:
- Review backup in `.backups/` directory
- Manually merge changes if needed
- Push local changes (post-MVP feature)

## Development

### Run Tests
```bash
# All tests
pytest

# Unit tests only
pytest tests/unit/

# Integration tests
pytest tests/integration/

# With coverage
pytest --cov=src/reckie --cov-report=html
```

### Code Quality
```bash
# Format code
black src/ tests/
isort src/ tests/

# Type checking
mypy src/

# Linting
flake8 src/ tests/
```

### Build and Install Locally
```bash
poetry build
pip install dist/reckie_cli-*.whl
```

## Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Add tests for new features
4. Ensure all tests pass
5. Submit a pull request

## License

MIT License - see [LICENSE](LICENSE) file

## Links

- [API Documentation](https://api-docs.example.com)
- [User Guide](https://docs.example.com/cli)
- [GitHub Issues](https://github.com/.../issues)
```

---

## Dependencies

**Depends On**:
- All epics (testing requires all features implemented)

**Blocks**:
- None (testing is final step before release)

---

## Technical Design

### Test Configuration

**pytest.ini**:

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*

# Coverage
addopts =
    --cov=src/reckie
    --cov-report=html
    --cov-report=term-missing
    --cov-fail-under=85

# Markers
markers =
    unit: Unit tests (fast, no external dependencies)
    integration: Integration tests (file system, mocked API)
    e2e: End-to-end tests (real API, slow)
    slow: Slow tests (long-running)

# Async
asyncio_mode = auto
```

**pyproject.toml** (testing dependencies):

```toml
[tool.poetry.group.dev.dependencies]
pytest = "^8.0.0"
pytest-asyncio = "^0.23.0"
pytest-cov = "^4.1.0"
pytest-httpx = "^0.30.0"
pytest-mock = "^3.12.0"
black = "^24.1.0"
isort = "^5.13.0"
mypy = "^1.8.0"
flake8 = "^7.0.0"
```

### CI/CD Pipeline

**GitHub Actions** (`.github/workflows/cli-ci.yml`):

```yaml
name: CLI Tests

on:
  push:
    branches: [main, 'feature/**']
    paths:
      - 'reckie-cli/**'
  pull_request:
    branches: [main]

jobs:
  test:
    name: Test CLI
    runs-on: ubuntu-latest

    strategy:
      matrix:
        python-version: ['3.11', '3.12']

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}

      - name: Install Poetry
        run: |
          curl -sSL https://install.python-poetry.org | python3 -
          echo "$HOME/.local/bin" >> $GITHUB_PATH

      - name: Install dependencies
        working-directory: reckie-cli
        run: |
          poetry install

      - name: Run linting
        working-directory: reckie-cli
        run: |
          poetry run black --check src/ tests/
          poetry run isort --check src/ tests/
          poetry run flake8 src/ tests/

      - name: Run type checking
        working-directory: reckie-cli
        run: |
          poetry run mypy src/

      - name: Run unit tests
        working-directory: reckie-cli
        run: |
          poetry run pytest tests/unit/ -v --cov=src/reckie --cov-report=xml

      - name: Run integration tests
        working-directory: reckie-cli
        run: |
          poetry run pytest tests/integration/ -v

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          file: ./reckie-cli/coverage.xml
          flags: cli
          name: cli-coverage
```

---

## Testing Strategy

### Test Pyramid

```
      /\
     /E2E\      ~5 tests   - Full CLI flows (5%)
    /------\
   /Integr-\   ~30 tests  - Command flows (30%)
  /----------\
 / Unit      \ ~65 tests  - Component logic (65%)
/-------------\

Total: ~100 tests
```

### Coverage Goals

- **Line Coverage**: ≥85%
- **Branch Coverage**: ≥80%
- **Critical Paths**: 100% (sync, create, interactive workflow)

### Test Execution

```bash
# Fast tests only (unit)
pytest tests/unit/ -m "unit"

# All tests except E2E
pytest tests/ -m "not e2e"

# All tests
pytest tests/

# With coverage
pytest tests/ --cov=src/reckie --cov-report=html

# Parallel execution
pytest tests/ -n auto
```

---

## Open Questions

1. **E2E Tests**: Should we use testcontainers for real API or mock backend?
   - **Decision**: Mock backend for MVP, testcontainers post-MVP
   - **Rationale**: Faster tests, less infrastructure

2. **Test Data**: Where to store fixtures (JSON files, Python code)?
   - **Decision**: Python fixtures in conftest.py
   - **Rationale**: Easier to maintain, type-checked

3. **Performance Tests**: Should we add performance benchmarks?
   - **Decision**: Post-MVP
   - **Rationale**: Focus on correctness first

---

## Risks and Mitigations

### Risk 1: Flaky Integration Tests
**Likelihood**: Medium
**Impact**: Medium
**Mitigation**: Use deterministic mocks, avoid time-based assertions

### Risk 2: Low Test Coverage
**Likelihood**: Low
**Impact**: High
**Mitigation**: Fail CI/CD if coverage below 85%, review PRs for tests

### Risk 3: Slow Test Suite
**Likelihood**: Low
**Impact**: Medium
**Mitigation**: Parallel execution (pytest-xdist), cache dependencies

---

## Acceptance Criteria (Epic Level)

Epic F7-E6 is complete when:

- [ ] Unit tests cover all components (85%+ coverage)
- [ ] Integration tests verify command flows
- [ ] Test suite runs in CI/CD
- [ ] README provides complete setup guide
- [ ] All commands documented with examples
- [ ] Troubleshooting section helps users resolve common issues
- [ ] All tests pass consistently

---

## Timeline

**Estimated Duration**: 4-5 days

**Breakdown**:
- Day 1: US-F7-E6-S1 (Unit tests - part 1)
- Day 2: US-F7-E6-S1 (Unit tests - part 2)
- Day 3: US-F7-E6-S2 (Integration tests)
- Day 4: US-F7-E6-S3 (Documentation)
- Day 5: CI/CD setup, final testing

---

**Epic Version**: 1.0
**Last Reviewed**: 2025-10-02
**Next Review**: After all user stories completed
