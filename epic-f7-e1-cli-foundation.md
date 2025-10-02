# Epic F7-E1: CLI Foundation

**Feature**: F7 - CLI MVP
**Epic ID**: F7-E1
**Status**: Draft
**Priority**: P0
**Story Points**: 5
**Created**: 2025-10-02
**Last Updated**: 2025-10-02

---

## Epic Goal

Establish foundational CLI infrastructure including project setup, user configuration management, and API client abstraction to enable all future CLI commands.

---

## Success Criteria

- [ ] Python CLI project with Click framework configured
- [ ] User can run `reckie init` to configure name, email, and workspace
- [ ] `.reckie` config file is created and persisted correctly
- [ ] API client wrapper handles authentication, timeouts, and retries
- [ ] All components have 85%+ test coverage
- [ ] CLI displays formatted output using Rich library

---

## User Stories

### US-F7-E1-S1: Project Setup (Python, Click, httpx, Rich)

**Story Points**: 1

**Description**:
As a **developer**, I want to set up the Python CLI project with all required dependencies so that we have a solid foundation for building CLI commands.

**Acceptance Criteria**:
- [ ] Python 3.11+ project created with `pyproject.toml`
- [ ] Poetry for dependency management
- [ ] Click framework for CLI commands
- [ ] httpx for async HTTP requests
- [ ] Rich for terminal formatting (colors, tables, spinners)
- [ ] Questionary for interactive prompts
- [ ] Pydantic for data validation
- [ ] pytest, pytest-asyncio, pytest-cov for testing
- [ ] Black, isort, mypy for code quality
- [ ] Project structure follows best practices:
  ```
  reckie-cli/
  ├── pyproject.toml
  ├── README.md
  ├── src/
  │   └── reckie/
  │       ├── __init__.py
  │       ├── __main__.py
  │       └── cli/
  └── tests/
  ```
- [ ] Entry point configured: `python -m reckie` or `reckie` (after install)

**Technical Notes**:
- Use Poetry for dependency management (`poetry init`)
- Entry point in `pyproject.toml`:
  ```toml
  [tool.poetry.scripts]
  reckie = "reckie.__main__:main"
  ```

---

### US-F7-E1-S2: `reckie init` Command (User Setup, Config File)

**Story Points**: 2

**Description**:
As a **user**, I want to run `reckie init` to set up my workspace so that the CLI knows my identity and where to store documents.

**Acceptance Criteria**:
- [ ] `reckie init` command is implemented using Click
- [ ] Interactive prompts for:
  - Name (required)
  - Email (required, validated format)
  - API URL (optional, default: `http://localhost:8000`)
  - Workspace directory (optional, default: `./reckie`)
- [ ] `.reckie` config file is created in current directory with JSON format:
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
- [ ] Workspace directory is created if it doesn't exist
- [ ] Welcome message is displayed with next steps
- [ ] If `.reckie` already exists, prompt user to confirm overwrite
- [ ] Email validation: basic regex check (`^[^@]+@[^@]+\.[^@]+$`)

**Example Output**:
```
Welcome to Reckie CLI!

Let's set up your workspace.

Name: John Doe
Email: john@example.com
API URL (default: http://localhost:8000): [Enter]
Workspace directory (default: ./reckie): [Enter]

✓ Configuration saved to .reckie
✓ Workspace directory created at ./reckie

Next steps:
  1. Run `reckie sync` to download your documents
  2. Run `reckie create` to create a new document

Run `reckie --help` for more commands.
```

**Technical Notes**:
- Use `questionary` for prompts:
  ```python
  import questionary
  name = questionary.text("Name:").ask()
  email = questionary.text("Email:").ask()
  ```
- Use `pathlib.Path` for cross-platform paths
- Atomic file write (write to temp file, then rename)

---

### US-F7-E1-S3: Configuration Manager (Read/Write `.reckie`)

**Story Points**: 1

**Description**:
As a **CLI component**, I want a configuration manager to read and write `.reckie` config so that all commands have consistent access to user settings.

**Acceptance Criteria**:
- [ ] `ConfigManager` class implemented in `src/reckie/config/manager.py`
- [ ] Methods:
  - `load() -> Config` - Read `.reckie` from current directory
  - `save(config: Config)` - Write config to `.reckie`
  - `exists() -> bool` - Check if `.reckie` exists
  - `get_workspace_dir() -> Path` - Get workspace directory path
  - `get_api_url() -> str` - Get API base URL
  - `get_user_info() -> UserInfo` - Get user name and email
- [ ] `Config` Pydantic model with validation:
  ```python
  class UserInfo(BaseModel):
      name: str
      email: EmailStr

  class APIConfig(BaseModel):
      base_url: HttpUrl
      timeout: int = 30

  class WorkspaceConfig(BaseModel):
      directory: Path
      backup_directory: Path

  class SyncConfig(BaseModel):
      auto_backup_on_conflict: bool = True
      max_backups_per_file: int = 5

  class Config(BaseModel):
      version: str = "1.0"
      user: UserInfo
      api: APIConfig
      workspace: WorkspaceConfig
      sync: SyncConfig
  ```
- [ ] Handle missing `.reckie` gracefully (raise `ConfigNotFoundError`)
- [ ] Handle malformed JSON (raise `ConfigInvalidError`)
- [ ] Unit tests for load, save, validation

**Technical Notes**:
- Use `Pydantic` for validation and serialization
- Use `pathlib.Path` for file operations
- Atomic writes (write to `.reckie.tmp`, then rename)

**Example Usage**:
```python
from reckie.config import ConfigManager

config_mgr = ConfigManager()

# Check if config exists
if not config_mgr.exists():
    print("Run `reckie init` first")
    sys.exit(1)

# Load config
config = config_mgr.load()

# Access settings
api_url = config.api.base_url
user_email = config.user.email
workspace_dir = config.workspace.directory
```

---

### US-F7-E1-S4: API Client Wrapper (httpx Integration)

**Story Points**: 1

**Description**:
As a **CLI component**, I want an API client wrapper to handle HTTP requests with retries, timeouts, and error handling so that all commands can reliably communicate with the backend.

**Acceptance Criteria**:
- [ ] `APIClient` class implemented in `src/reckie/api/client.py`
- [ ] Constructor accepts `base_url` and `timeout`
- [ ] Uses `httpx.AsyncClient` for async HTTP requests
- [ ] Methods:
  - `async def get(url: str, params: dict = None) -> dict`
  - `async def post(url: str, json: dict) -> dict`
  - `async def put(url: str, json: dict) -> dict`
  - `async def delete(url: str) -> dict`
- [ ] Automatic retry with exponential backoff for:
  - Network errors (`httpx.ConnectError`)
  - Timeout errors (`httpx.TimeoutException`)
  - 5xx server errors (max 3 retries)
- [ ] Raise custom exceptions:
  - `APIConnectionError` - Cannot connect to API
  - `APITimeoutError` - Request timeout
  - `APIHTTPError` - HTTP error (4xx, 5xx)
  - `APIResponseError` - Invalid JSON response
- [ ] Include headers:
  - `Content-Type: application/json`
  - `X-API-Version: 1.0`
  - (Post-MVP) `Authorization: Bearer <token>`
- [ ] Log all requests to `.reckie.log` (debug level)
- [ ] Unit tests with mocked httpx responses

**Technical Notes**:
- Use `tenacity` for retry logic:
  ```python
  from tenacity import retry, stop_after_attempt, wait_exponential

  @retry(
      stop=stop_after_attempt(3),
      wait=wait_exponential(multiplier=1, min=2, max=10),
      retry=retry_if_exception_type((httpx.ConnectError, httpx.TimeoutException))
  )
  async def get(self, url: str, params: dict = None) -> dict:
      response = await self.client.get(url, params=params)
      response.raise_for_status()
      return response.json()
  ```

**Example Usage**:
```python
from reckie.api import APIClient

api = APIClient(base_url="http://localhost:8000", timeout=30)

try:
    documents = await api.get("/api/v1/documents", params={"user_email": "user@example.com"})
except APIConnectionError:
    print("Cannot connect to API. Is the server running?")
except APITimeoutError:
    print("Request timeout. Please try again.")
except APIHTTPError as e:
    print(f"API error: {e.status_code} - {e.message}")
```

---

## Dependencies

**Depends On**:
- None (foundational epic)

**Blocks**:
- Epic F7-E2: Document Sync
- Epic F7-E3: Create Document
- Epic F7-E4: Interactive Workflows
- Epic F7-E5: Status and Viewing

---

## Technical Design

### CLI Entry Point (`src/reckie/__main__.py`)

```python
import click
from reckie.cli import init, sync, create, status, edit

@click.group()
@click.version_option(version="1.0.0")
def cli():
    """Reckie CLI - Local-first document management."""
    pass

cli.add_command(init.init)
cli.add_command(sync.sync)
cli.add_command(create.create)
cli.add_command(status.status)
cli.add_command(edit.edit)

def main():
    cli()

if __name__ == "__main__":
    main()
```

### Configuration Manager (`src/reckie/config/manager.py`)

```python
from pathlib import Path
from typing import Optional
from pydantic import BaseModel, EmailStr, HttpUrl, validator
import json

class ConfigNotFoundError(Exception):
    """Raised when .reckie config file is not found."""
    pass

class ConfigInvalidError(Exception):
    """Raised when .reckie config file is malformed."""
    pass

class UserInfo(BaseModel):
    name: str
    email: EmailStr

class APIConfig(BaseModel):
    base_url: str  # Use str instead of HttpUrl for flexibility
    timeout: int = 30

    @validator("base_url")
    def validate_url(cls, v):
        if not v.startswith(("http://", "https://")):
            raise ValueError("base_url must start with http:// or https://")
        return v

class WorkspaceConfig(BaseModel):
    directory: Path
    backup_directory: Path

class SyncConfig(BaseModel):
    auto_backup_on_conflict: bool = True
    max_backups_per_file: int = 5

class Config(BaseModel):
    version: str = "1.0"
    user: UserInfo
    api: APIConfig
    workspace: WorkspaceConfig
    sync: SyncConfig

class ConfigManager:
    """Manages .reckie configuration file."""

    def __init__(self, config_path: Optional[Path] = None):
        self.config_path = config_path or Path(".reckie")

    def exists(self) -> bool:
        """Check if .reckie config exists."""
        return self.config_path.exists()

    def load(self) -> Config:
        """Load config from .reckie file."""
        if not self.exists():
            raise ConfigNotFoundError(
                f"Config file not found: {self.config_path}\n"
                "Run `reckie init` to create configuration."
            )

        try:
            with open(self.config_path, "r") as f:
                data = json.load(f)
            return Config(**data)
        except json.JSONDecodeError as e:
            raise ConfigInvalidError(f"Invalid JSON in config file: {e}")
        except Exception as e:
            raise ConfigInvalidError(f"Failed to load config: {e}")

    def save(self, config: Config):
        """Save config to .reckie file."""
        # Atomic write: write to temp file, then rename
        temp_path = self.config_path.with_suffix(".tmp")

        try:
            with open(temp_path, "w") as f:
                json.dump(config.dict(), f, indent=2, default=str)
            temp_path.replace(self.config_path)
        except Exception as e:
            if temp_path.exists():
                temp_path.unlink()
            raise RuntimeError(f"Failed to save config: {e}")

    def get_workspace_dir(self) -> Path:
        """Get workspace directory path."""
        return self.load().workspace.directory

    def get_api_url(self) -> str:
        """Get API base URL."""
        return self.load().api.base_url

    def get_user_info(self) -> UserInfo:
        """Get user info."""
        return self.load().user
```

### API Client (`src/reckie/api/client.py`)

```python
import httpx
import logging
from typing import Optional, Dict, Any
from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type

logger = logging.getLogger(__name__)

class APIConnectionError(Exception):
    """Cannot connect to API."""
    pass

class APITimeoutError(Exception):
    """API request timeout."""
    pass

class APIHTTPError(Exception):
    """API returned HTTP error."""
    def __init__(self, status_code: int, message: str):
        self.status_code = status_code
        self.message = message
        super().__init__(f"HTTP {status_code}: {message}")

class APIResponseError(Exception):
    """Invalid API response (not JSON)."""
    pass

class APIClient:
    """HTTP client for backend API."""

    def __init__(self, base_url: str, timeout: int = 30):
        self.base_url = base_url.rstrip("/")
        self.timeout = timeout
        self.client = httpx.AsyncClient(
            timeout=timeout,
            headers={
                "Content-Type": "application/json",
                "X-API-Version": "1.0"
            }
        )

    async def close(self):
        """Close HTTP client."""
        await self.client.aclose()

    @retry(
        stop=stop_after_attempt(3),
        wait=wait_exponential(multiplier=1, min=2, max=10),
        retry=retry_if_exception_type((httpx.ConnectError, httpx.TimeoutException))
    )
    async def get(self, endpoint: str, params: Optional[Dict[str, Any]] = None) -> dict:
        """GET request with retries."""
        url = f"{self.base_url}{endpoint}"
        logger.debug(f"GET {url} params={params}")

        try:
            response = await self.client.get(url, params=params)
            response.raise_for_status()
            return response.json()
        except httpx.ConnectError as e:
            logger.error(f"Connection error: {e}")
            raise APIConnectionError(f"Cannot connect to {self.base_url}")
        except httpx.TimeoutException as e:
            logger.error(f"Timeout error: {e}")
            raise APITimeoutError(f"Request timeout after {self.timeout}s")
        except httpx.HTTPStatusError as e:
            logger.error(f"HTTP error: {e.response.status_code}")
            raise APIHTTPError(e.response.status_code, e.response.text)
        except Exception as e:
            logger.error(f"Response error: {e}")
            raise APIResponseError(f"Invalid response: {e}")

    @retry(
        stop=stop_after_attempt(3),
        wait=wait_exponential(multiplier=1, min=2, max=10),
        retry=retry_if_exception_type((httpx.ConnectError, httpx.TimeoutException))
    )
    async def post(self, endpoint: str, json: Dict[str, Any]) -> dict:
        """POST request with retries."""
        url = f"{self.base_url}{endpoint}"
        logger.debug(f"POST {url} json={json}")

        try:
            response = await self.client.post(url, json=json)
            response.raise_for_status()
            return response.json()
        except httpx.ConnectError as e:
            logger.error(f"Connection error: {e}")
            raise APIConnectionError(f"Cannot connect to {self.base_url}")
        except httpx.TimeoutException as e:
            logger.error(f"Timeout error: {e}")
            raise APITimeoutError(f"Request timeout after {self.timeout}s")
        except httpx.HTTPStatusError as e:
            logger.error(f"HTTP error: {e.response.status_code}")
            raise APIHTTPError(e.response.status_code, e.response.text)
        except Exception as e:
            logger.error(f"Response error: {e}")
            raise APIResponseError(f"Invalid response: {e}")

    async def put(self, endpoint: str, json: Dict[str, Any]) -> dict:
        """PUT request (no retry for updates)."""
        url = f"{self.base_url}{endpoint}"
        logger.debug(f"PUT {url} json={json}")

        try:
            response = await self.client.put(url, json=json)
            response.raise_for_status()
            return response.json()
        except httpx.HTTPStatusError as e:
            raise APIHTTPError(e.response.status_code, e.response.text)

    async def delete(self, endpoint: str) -> dict:
        """DELETE request (no retry for deletes)."""
        url = f"{self.base_url}{endpoint}"
        logger.debug(f"DELETE {url}")

        try:
            response = await self.client.delete(url)
            response.raise_for_status()
            return response.json()
        except httpx.HTTPStatusError as e:
            raise APIHTTPError(e.response.status_code, e.response.text)
```

---

## Testing Strategy

### Unit Tests

**Test Coverage**:
- `ConfigManager`: load, save, validation, error handling
- `APIClient`: GET/POST/PUT/DELETE, retries, error handling
- Config models: Pydantic validation

**Example Tests**:

```python
# tests/unit/test_config_manager.py
def test_config_manager_save_and_load(tmp_path):
    """Test saving and loading config."""
    config_path = tmp_path / ".reckie"
    config_mgr = ConfigManager(config_path)

    config = Config(
        user=UserInfo(name="Test User", email="test@example.com"),
        api=APIConfig(base_url="http://localhost:8000"),
        workspace=WorkspaceConfig(directory=Path("./reckie"), backup_directory=Path("./reckie/.backups")),
        sync=SyncConfig()
    )

    config_mgr.save(config)
    assert config_path.exists()

    loaded_config = config_mgr.load()
    assert loaded_config.user.name == "Test User"
    assert loaded_config.user.email == "test@example.com"

def test_config_manager_missing_file():
    """Test error when config file missing."""
    config_mgr = ConfigManager(Path("/nonexistent/.reckie"))

    with pytest.raises(ConfigNotFoundError):
        config_mgr.load()

# tests/unit/test_api_client.py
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
    # First request: timeout
    httpx_mock.add_exception(httpx.TimeoutException("Timeout"))
    # Second request: success
    httpx_mock.add_response(json={"status": "ok"})

    client = APIClient("http://localhost:8000", timeout=5)
    response = await client.get("/api/v1/test")

    assert response["status"] == "ok"
    assert len(httpx_mock.get_requests()) == 2  # Retried once
```

### Integration Tests

**Test Scenarios**:
- `reckie init` creates config and workspace
- Config manager integrates with API client
- End-to-end: init → load config → create API client

---

## Open Questions

1. **Config File Location**: Should `.reckie` be in current directory or home directory (`~/.reckie`)?
   - **Decision**: Current directory (project-specific config)
   - **Rationale**: Allows multiple projects with different API endpoints

2. **API Timeout Default**: 30 seconds reasonable for LLM-powered responses?
   - **Decision**: 30 seconds (can be increased via config)
   - **Rationale**: LLM responses can take 5-10 seconds, plus network latency

3. **Retry Logic**: Should PUT/DELETE requests also retry?
   - **Decision**: No retries for PUT/DELETE (idempotency concerns)
   - **Rationale**: GET/POST are safe to retry, PUT/DELETE can have side effects

---

## Risks and Mitigations

### Risk 1: httpx Compatibility Issues
**Likelihood**: Low
**Impact**: Medium
**Mitigation**: Pin httpx version, test with multiple Python versions (3.11, 3.12)

### Risk 2: Config File Corruption
**Likelihood**: Low
**Impact**: High
**Mitigation**: Atomic writes (write to temp file, then rename), backup before overwrite

### Risk 3: API Connection Failures
**Likelihood**: Medium
**Impact**: Medium
**Mitigation**: Clear error messages, retry with exponential backoff, log to `.reckie.log`

---

## Acceptance Criteria (Epic Level)

Epic F7-E1 is complete when:

- [ ] All 4 user stories are implemented and tested
- [ ] User can run `reckie init` successfully
- [ ] `.reckie` config file is created with correct structure
- [ ] `ConfigManager` loads and saves config reliably
- [ ] `APIClient` makes HTTP requests with retries and error handling
- [ ] Unit tests achieve 85%+ coverage
- [ ] Integration tests verify init flow end-to-end
- [ ] Documentation updated (README with setup instructions)

---

## Timeline

**Estimated Duration**: 3-4 days

**Breakdown**:
- Day 1: US-F7-E1-S1 (Project Setup)
- Day 2: US-F7-E1-S2 (`reckie init`) + US-F7-E1-S3 (ConfigManager)
- Day 3: US-F7-E1-S4 (APIClient)
- Day 4: Testing, integration, documentation

---

**Epic Version**: 1.0
**Last Reviewed**: 2025-10-02
**Next Review**: After US-F7-E1-S1 completion
