# User Story F1-E1-S3: Environment Configuration

## Document Metadata
```yaml
document_type: user_story
story_id: F1-E1-S3
version: 1.0
created_date: 2025-09-30
parent_documents:
  - epic-f1-e1-docker-postgresql-setup.md
  - feature-f1-database-vector-store.md
  - vision.md
references:
  ddd_design: null
status: ready_for_implementation
owner: product_owner
assigned_to: null
sprint: Sprint 1
story_points: 1
```

## User Story

**As a** developer
**I want** environment variable configuration with secure defaults
**So that** database credentials are not hardcoded and can be customized per environment

## Parent Context

**Epic:** F1-E1 - Docker & PostgreSQL Setup
**Feature:** F1 - Database & Vector Store Setup
**Vision:** AI-Powered Hierarchical Document Management System

## Acceptance Criteria

### AC1: .env.example Template Created
- [ ] File `.env.example` exists in project root
- [ ] Contains all required database environment variables
- [ ] Contains placeholder values (not real credentials)
- [ ] Includes comments explaining each variable

### AC2: Required Environment Variables
- [ ] `POSTGRES_USER` - Database username
- [ ] `POSTGRES_PASSWORD` - Database password
- [ ] `POSTGRES_DB` - Database name
- [ ] `POSTGRES_HOST` - Database host (localhost for dev)
- [ ] `POSTGRES_PORT` - Database port (default 5432)
- [ ] `DATABASE_URL` - Full connection string for SQLAlchemy
- [ ] `OPENAI_API_KEY` - OpenAI API key (for future use)

### AC3: Security Best Practices
- [ ] `.env` file added to `.gitignore`
- [ ] `.env.example` committed to git
- [ ] No real credentials in `.env.example`
- [ ] Password placeholder encourages strong passwords

### AC4: Documentation in .env.example
- [ ] Clear comments for each variable
- [ ] Example values provided
- [ ] Format requirements specified (e.g., DATABASE_URL format)
- [ ] Instructions to copy to `.env`

### AC5: .gitignore Configuration
- [ ] `.env` file excluded from git
- [ ] `postgres_data/` directory excluded
- [ ] `__pycache__/` and `*.pyc` excluded
- [ ] `.pytest_cache/` excluded

### AC6: README Instructions
- [ ] Setup section includes: "Copy `.env.example` to `.env`"
- [ ] Specifies which values must be changed
- [ ] Warns about using strong passwords in production
- [ ] Documents how to regenerate DATABASE_URL if credentials change

## Implementation Details

### .env.example File

```bash
# ==========================================
# Database Configuration
# ==========================================
# PostgreSQL connection settings for LangChain Document Management System
#
# SETUP INSTRUCTIONS:
# 1. Copy this file to .env: cp .env.example .env
# 2. Update POSTGRES_PASSWORD to a strong password
# 3. (Optional) Customize other values for your environment
# 4. NEVER commit .env file to git (already in .gitignore)
# ==========================================

# PostgreSQL Database Configuration
# ----------------------------------
# Database user (default: langchain_user)
POSTGRES_USER=langchain_user

# Database password (CHANGE THIS IN PRODUCTION!)
# Use a strong password with: uppercase, lowercase, numbers, special chars
POSTGRES_PASSWORD=change_me_in_production_123!

# Database name
POSTGRES_DB=langchain_docs

# Database host (use 'localhost' for local dev, 'postgres' for Docker network)
POSTGRES_HOST=localhost

# Database port (default PostgreSQL port: 5432)
POSTGRES_PORT=5432

# SQLAlchemy Database URL
# Format: postgresql://{user}:{password}@{host}:{port}/{database}
# This is auto-constructed from the variables above
# Used by: SQLAlchemy, Alembic migrations, FastAPI
DATABASE_URL=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@${POSTGRES_HOST}:${POSTGRES_PORT}/${POSTGRES_DB}

# For Docker internal networking (services communicate via service names)
# Uncomment if running FastAPI in Docker:
# DATABASE_URL=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}

# ==========================================
# OpenAI Configuration
# ==========================================
# OpenAI API key for LLM and embeddings
# Get your key from: https://platform.openai.com/api-keys
# Required for: GPT-4 conversations, text embeddings (RAG)
OPENAI_API_KEY=sk-proj-your-actual-key-here

# OpenAI Model Configuration (optional overrides)
# OPENAI_MODEL=gpt-4  # Default model for conversations
# OPENAI_EMBEDDING_MODEL=text-embedding-3-small  # Default for embeddings
# OPENAI_TEMPERATURE=0.7  # Creativity vs consistency (0.0-1.0)

# ==========================================
# Application Configuration
# ==========================================
# Environment: development, staging, production
ENVIRONMENT=development

# Application host and port (for FastAPI)
APP_HOST=0.0.0.0
APP_PORT=8000

# Enable debug mode (verbose logging)
DEBUG=true

# Secret key for JWT tokens (generate with: openssl rand -hex 32)
SECRET_KEY=your-secret-key-here-change-in-production

# ==========================================
# Optional: Advanced Settings
# ==========================================
# Database connection pool settings
# DB_POOL_SIZE=20
# DB_MAX_OVERFLOW=10

# Logging level: DEBUG, INFO, WARNING, ERROR, CRITICAL
# LOG_LEVEL=INFO

# ==========================================
# Notes
# ==========================================
# - All values with defaults will work out of the box for local development
# - MUST change: POSTGRES_PASSWORD, OPENAI_API_KEY, SECRET_KEY
# - Keep .env file secure and never commit to version control
# - See README.md for detailed setup instructions
```

### .gitignore File

```gitignore
# ==========================================
# Python
# ==========================================
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg
MANIFEST

# ==========================================
# Virtual Environments
# ==========================================
venv/
env/
ENV/
.venv

# ==========================================
# IDEs
# ==========================================
.vscode/
.idea/
*.swp
*.swo
*~
.DS_Store

# ==========================================
# Environment & Secrets
# ==========================================
.env
.env.local
.env.*.local
*.pem
*.key

# ==========================================
# Database
# ==========================================
postgres_data/
*.db
*.sqlite
*.sqlite3

# ==========================================
# Testing
# ==========================================
.pytest_cache/
.coverage
htmlcov/
.tox/
.hypothesis/

# ==========================================
# Logs
# ==========================================
*.log
logs/

# ==========================================
# Docker
# ==========================================
docker-compose.override.yml

# ==========================================
# Alembic (migrations are tracked, but temp files excluded)
# ==========================================
alembic/versions/__pycache__/

# ==========================================
# Other
# ==========================================
.mypy_cache/
.ruff_cache/
```

### README.md Section (to be added)

```markdown
## Local Development Setup

### Prerequisites

- Docker Desktop (Mac/Windows) or Docker Engine + Docker Compose (Linux)
- Git
- (Optional) PostgreSQL client (psql) for database inspection

### Step-by-Step Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd langchain-demo
   ```

2. **Configure environment variables**
   ```bash
   # Copy the example environment file
   cp .env.example .env

   # Edit .env and update required values:
   # - POSTGRES_PASSWORD: Change to a strong password
   # - OPENAI_API_KEY: Add your OpenAI API key
   # - SECRET_KEY: Generate with: openssl rand -hex 32
   ```

3. **Start the database**
   ```bash
   docker-compose up -d
   ```

4. **Verify database is running**
   ```bash
   # Check container status (should show "healthy")
   docker-compose ps

   # View logs
   docker-compose logs postgres

   # Connect to database (optional)
   psql -h localhost -U langchain_user -d langchain_docs
   # Password: (whatever you set in .env)
   ```

5. **Stop the database**
   ```bash
   docker-compose down

   # To also remove data (fresh start):
   docker-compose down -v
   ```

### Environment Variables

See `.env.example` for all configuration options. Key variables:

| Variable | Required | Description | Default |
|----------|----------|-------------|---------|
| `POSTGRES_PASSWORD` | ✅ Yes | Database password | - |
| `OPENAI_API_KEY` | ✅ Yes | OpenAI API key | - |
| `SECRET_KEY` | ✅ Yes | App secret key | - |
| `POSTGRES_USER` | No | Database user | langchain_user |
| `POSTGRES_DB` | No | Database name | langchain_docs |
| `POSTGRES_PORT` | No | Database port | 5432 |

### Troubleshooting

**Port 5432 already in use:**
```bash
# Change port in .env:
POSTGRES_PORT=5433

# Then restart:
docker-compose down && docker-compose up -d
```

**Permission denied on postgres_data/:**
```bash
# On Linux/Mac:
sudo chown -R $(id -u):$(id -g) postgres_data/

# Or delete and recreate:
rm -rf postgres_data/
docker-compose down -v && docker-compose up -d
```

**Database connection refused:**
```bash
# Wait for health check to pass:
docker-compose ps

# Check logs for errors:
docker-compose logs postgres
```
```

## Testing Checklist

### Manual Testing
- [ ] Create `.env.example` file
- [ ] Create `.gitignore` file
- [ ] Copy `.env.example` to `.env`
- [ ] Modify `POSTGRES_PASSWORD` in `.env`
- [ ] Run `docker-compose up -d`
- [ ] Verify container uses password from `.env`
- [ ] Connect with psql using credentials from `.env`
- [ ] Verify `.env` is not tracked by git: `git status` should not show it

### Security Testing
- [ ] `.env` file not in git tracking
- [ ] `.env.example` does not contain real credentials
- [ ] Strong password template in `.env.example`
- [ ] Comments warn about production security

### Integration Testing
- [ ] Docker Compose reads environment variables correctly
- [ ] DATABASE_URL can be used by SQLAlchemy
- [ ] Environment variables accessible from application code

## Definition of Done

- [ ] `.env.example` created with all variables
- [ ] `.gitignore` created with proper exclusions
- [ ] README updated with setup instructions
- [ ] All acceptance criteria met
- [ ] Manual testing passed
- [ ] Security review completed
- [ ] Documentation reviewed
- [ ] Code committed (`.env.example` and `.gitignore` only)

## Technical Notes

### DATABASE_URL Format
```
postgresql://[user[:password]@][host][:port][/database]
```

Examples:
- Local: `postgresql://user:pass@localhost:5432/dbname`
- Docker: `postgresql://user:pass@postgres:5432/dbname`
- With SSL: `postgresql://user:pass@host:5432/dbname?sslmode=require`

### Environment Variable Substitution
Docker Compose supports variable substitution:
```yaml
${VARIABLE_NAME}  # Required, error if not set
${VARIABLE_NAME:-default}  # Optional with default
```

### Security Considerations
- Never commit `.env` to version control
- Use different credentials per environment (dev, staging, prod)
- Rotate credentials regularly
- Use secrets management in production (AWS Secrets Manager, HashiCorp Vault)

## Dependencies

**Blocked By:**
- US-F1-E1-S1: Docker Compose File Creation

**Blocks:**
- Future application code (needs DATABASE_URL)
- Future LangChain integration (needs OPENAI_API_KEY)

## Estimation

**Story Points:** 1
**Estimated Hours:** 1-2 hours
**Complexity:** Low (configuration files)

## Risks

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| Developers commit .env accidentally | Medium | High | .gitignore configured, pre-commit hooks (future) |
| Weak passwords in production | Medium | Critical | Clear warnings in .env.example, documentation |
| Environment variables not loaded | Low | High | Test immediately after setup, document troubleshooting |

## Sub-Tasks

- [ ] Create `.env.example` with all variables and comments
- [ ] Create/update `.gitignore` with exclusions
- [ ] Add README section for environment setup
- [ ] Test copying `.env.example` to `.env`
- [ ] Test Docker Compose with `.env` variables
- [ ] Verify `.env` is gitignored
- [ ] Verify `.env.example` is tracked
- [ ] Commit changes (`.env.example`, `.gitignore`, README.md)

## Related Documentation

- Twelve-Factor App (Environment Config): https://12factor.net/config
- Docker Compose Environment Variables: https://docs.docker.com/compose/environment-variables/
- PostgreSQL Connection Strings: https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNSTRING

---

**Status:** Ready for Implementation
**Assigned To:** TBD
**Sprint:** Sprint 1
**Estimated Effort:** 1-2 hours
