# Epic F1-E3: Database Migrations with Alembic

## Document Metadata
```yaml
document_type: epic
epic_id: F1-E3
version: 1.0
created_date: 2025-09-30
parent_documents:
  - feature-f1-database-vector-store.md
  - vision.md
status: ready_for_decomposition
owner: product_owner
sprint: Sprint 1-2
story_points: 5
```

## Epic Overview

**Name:** Database Migrations with Alembic
**Feature:** F1 - Database & Vector Store Setup
**Priority:** P0
**Sprint:** Sprint 1-2
**Estimated Story Points:** 5

## Parent Context

**Feature:** Database & Vector Store Setup
**Feature Reference:** feature-f1-database-vector-store.md

## Description

Set up Alembic for database migrations to manage schema changes in a version-controlled manner. Create initial migration script that creates all tables from the schema design. Configure Alembic to work with PostgreSQL and pgvector. Implement downgrade migrations for rollback capability. Integrate migrations into Docker entrypoint and CI/CD pipeline.

## Business Value

- **Version Control:** Database schema changes tracked in git
- **Reproducibility:** Same migrations create identical schemas across environments
- **Safety:** Downgrade capability for rollback
- **Team Collaboration:** Multiple developers can manage schema evolution
- **CI/CD Integration:** Automated schema deployment

## Acceptance Criteria

### AC1: Alembic Installation & Configuration
- [ ] Alembic added to requirements.txt
- [ ] Alembic initialized: `alembic init alembic`
- [ ] `alembic.ini` configured with:
  - Script location: `alembic`
  - SQLAlchemy URL from environment variable
  - Logging configuration
- [ ] `alembic/env.py` configured to:
  - Load DATABASE_URL from environment
  - Import SQLAlchemy models (for autogenerate)
  - Support offline and online migrations

### AC2: Initial Migration Script
- [ ] Migration created: `alembic revision -m "initial schema"`
- [ ] File: `alembic/versions/001_initial_schema.py`
- [ ] `upgrade()` function creates:
  - users table
  - document_types table
  - documents table
  - document_relationships table
  - document_embeddings table
  - conversations table
  - document_versions table
  - All indexes
  - All constraints
  - pgvector extension
  - uuid-ossp extension
  - Triggers for updated_at
- [ ] `downgrade()` function drops all tables and extensions

### AC3: Seed Data Migration
- [ ] Migration: `alembic revision -m "seed document types"`
- [ ] File: `alembic/versions/002_seed_document_types.py`
- [ ] `upgrade()` function inserts 9 document types:
  - research_report
  - business_context
  - vision_document
  - feature_document
  - epic_document
  - user_story
  - ddd_design
  - testing_strategy
  - test_plan
- [ ] Each with system prompt, workflow steps, parent types
- [ ] `downgrade()` function deletes seed data

### AC4: Migration Execution Scripts
- [ ] `scripts/run_migrations.sh`:
  ```bash
  #!/bin/bash
  set -e
  echo "Running database migrations..."
  alembic upgrade head
  echo "Migrations complete!"
  ```
- [ ] Make executable: `chmod +x scripts/run_migrations.sh`
- [ ] Script exits with error code if migration fails

### AC5: Docker Integration
- [ ] Update `docker-compose.yml` to run migrations on startup
- [ ] Option 1: Separate migration service (recommended):
  ```yaml
  migrate:
    build: .
    command: alembic upgrade head
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      DATABASE_URL: ${DATABASE_URL}
  ```
- [ ] Option 2: Init container pattern
- [ ] Migrations run automatically when containers start

### AC6: Migration Commands Documentation
- [ ] Document in README.md:
  ```bash
  # Create new migration
  alembic revision -m "description"

  # Auto-generate migration from model changes
  alembic revision --autogenerate -m "description"

  # Upgrade to latest
  alembic upgrade head

  # Downgrade one version
  alembic downgrade -1

  # Show current version
  alembic current

  # Show migration history
  alembic history
  ```

### AC7: Idempotency
- [ ] Migrations can run multiple times without error
- [ ] Use `IF NOT EXISTS` for table creation
- [ ] Use `IF EXISTS` for table drops
- [ ] Check for existing data before inserts (seed data)

### AC8: CI/CD Integration
- [ ] Migration validation in CI pipeline
- [ ] Test migration up and down in isolated database
- [ ] Verify schema matches models after migration
- [ ] No broken migrations merged to main branch

## User Stories

1. **US-F1-E3-S1:** As a developer, I need Alembic configured so migrations can be managed
2. **US-F1-E3-S2:** As a developer, I need initial migration so schema is created
3. **US-F1-E3-S3:** As a developer, I need seed data migration so document types are pre-populated
4. **US-F1-E3-S4:** As a developer, I need migration execution scripts so deployments are automated
5. **US-F1-E3-S5:** As a developer, I need downgrade capability so rollbacks are possible
6. **US-F1-E3-S6:** As a developer, I need migration documentation so team knows how to use Alembic

## Technical Design

### File Structure
```
langchain-demo/
├── alembic/
│   ├── versions/
│   │   ├── 001_initial_schema.py
│   │   └── 002_seed_document_types.py
│   ├── env.py
│   ├── script.py.mako
│   └── README
├── alembic.ini
├── scripts/
│   └── run_migrations.sh
└── requirements.txt
```

### Alembic Configuration (alembic.ini)

```ini
[alembic]
script_location = alembic
file_template = %%(year)d%%(month).2d%%(day).2d_%%(hour).2d%%(minute).2d_%%(slug)s
prepend_sys_path = .
version_path_separator = os

sqlalchemy.url = driver://user:pass@localhost/dbname  # Overridden by env.py

[loggers]
keys = root,sqlalchemy,alembic

[handlers]
keys = console

[formatters]
keys = generic

[logger_root]
level = WARN
handlers = console
qualname =

[logger_sqlalchemy]
level = WARN
handlers =
qualname = sqlalchemy.engine

[logger_alembic]
level = INFO
handlers =
qualname = alembic

[handler_console]
class = StreamHandler
args = (sys.stderr,)
level = NOTSET
formatter = generic

[formatter_generic]
format = %(levelname)-5.5s [%(name)s] %(message)s
datefmt = %H:%M:%S
```

### Alembic Environment (alembic/env.py)

```python
import os
from logging.config import fileConfig
from sqlalchemy import engine_from_config, pool
from alembic import context

# Import your models for autogenerate support
from src.database.models import Base

config = context.config

# Override sqlalchemy.url with environment variable
config.set_main_option(
    "sqlalchemy.url",
    os.getenv("DATABASE_URL", "postgresql://langchain_user:password@localhost:5432/langchain_docs")
)

if config.config_file_name is not None:
    fileConfig(config.config_file_name)

target_metadata = Base.metadata

def run_migrations_offline() -> None:
    """Run migrations in 'offline' mode."""
    url = config.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )

    with context.begin_transaction():
        context.run_migrations()

def run_migrations_online() -> None:
    """Run migrations in 'online' mode."""
    connectable = engine_from_config(
        config.get_section(config.config_ini_section),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    with connectable.connect() as connection:
        context.configure(
            connection=connection,
            target_metadata=target_metadata
        )

        with context.begin_transaction():
            context.run_migrations()

if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

### Initial Migration (001_initial_schema.py - excerpt)

```python
"""initial schema

Revision ID: 001
Revises:
Create Date: 2025-09-30
"""
from alembic import op
import sqlalchemy as sa
from sqlalchemy.dialects import postgresql
from pgvector.sqlalchemy import Vector

revision = '001'
down_revision = None
branch_labels = None
depends_on = None

def upgrade() -> None:
    # Enable extensions
    op.execute('CREATE EXTENSION IF NOT EXISTS vector')
    op.execute('CREATE EXTENSION IF NOT EXISTS "uuid-ossp"')

    # Create users table
    op.create_table(
        'users',
        sa.Column('id', postgresql.UUID(as_uuid=True), server_default=sa.text('uuid_generate_v4()'), primary_key=True),
        sa.Column('username', sa.String(50), nullable=False, unique=True),
        sa.Column('email', sa.String(255), nullable=False, unique=True),
        sa.Column('password_hash', sa.String(255), nullable=False),
        sa.Column('role', sa.String(50), server_default='user', nullable=False),
        sa.Column('created_at', sa.TIMESTAMP(timezone=True), server_default=sa.func.now()),
        sa.Column('updated_at', sa.TIMESTAMP(timezone=True), server_default=sa.func.now())
    )
    op.create_index('idx_users_username', 'users', ['username'])
    op.create_index('idx_users_email', 'users', ['email'])

    # Create document_types table
    # ... (similar pattern for all tables)

    # Create updated_at trigger
    op.execute("""
        CREATE OR REPLACE FUNCTION update_updated_at_column()
        RETURNS TRIGGER AS $$
        BEGIN
            NEW.updated_at = NOW();
            RETURN NEW;
        END;
        $$ LANGUAGE plpgsql;
    """)

    op.execute("""
        CREATE TRIGGER update_documents_updated_at
        BEFORE UPDATE ON documents
        FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
    """)

def downgrade() -> None:
    # Drop tables in reverse order
    op.drop_table('document_versions')
    op.drop_table('conversations')
    op.drop_table('document_embeddings')
    op.drop_table('document_relationships')
    op.drop_table('documents')
    op.drop_table('document_types')
    op.drop_table('users')

    # Drop extensions
    op.execute('DROP EXTENSION IF EXISTS vector')
    op.execute('DROP EXTENSION IF EXISTS "uuid-ossp"')
```

## Dependencies

**Upstream:**
- Epic F1-E1: Docker & PostgreSQL Setup
- Epic F1-E2: Database Schema Design

**Downstream:**
- Epic F1-E4: SQLAlchemy ORM Models
- All feature implementations (depend on schema)

## Testing Strategy

### Migration Testing
- [ ] Run `alembic upgrade head` on fresh database
- [ ] Verify all tables created
- [ ] Run `alembic downgrade base`
- [ ] Verify all tables dropped
- [ ] Run upgrade again, verify idempotency
- [ ] Test autogenerate: change model, generate migration, verify diff

### CI Pipeline Tests
- [ ] Spin up test database
- [ ] Run migrations
- [ ] Verify schema with SQLAlchemy inspector
- [ ] Run downgrade
- [ ] Verify clean state

## Definition of Done

- [ ] Alembic configured and working
- [ ] Initial migration creates full schema
- [ ] Seed data migration populates document types
- [ ] Downgrade migrations tested
- [ ] Docker integration complete
- [ ] Documentation complete
- [ ] All tests passing

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Migration fails in production | Critical | Test in staging, backup before migration, rollback plan |
| Autogenerate creates incorrect migrations | High | Always review autogenerated migrations before applying |
| Schema drift between environments | Medium | Enforce migrations in all environments, no manual schema changes |
| Downgrade migration loses data | High | Test downgrades in dev, warn users, backup data |

## Notes

- Never edit applied migrations (create new one instead)
- Always test both upgrade and downgrade
- Use autogenerate as starting point, but review carefully
- Consider squashing migrations periodically to reduce count

---

**Status:** Ready for User Story Decomposition
**Estimated Stories:** 6
**Estimated Effort:** 8-12 hours
