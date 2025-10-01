# Epic F1-E1: Docker & PostgreSQL Setup

## Document Metadata
```yaml
document_type: epic
epic_id: F1-E1
version: 1.0
created_date: 2025-09-30
parent_documents:
  - feature-f1-database-vector-store.md
  - vision.md
status: ready_for_decomposition
owner: product_owner
sprint: Sprint 1
story_points: 5
```

## Epic Overview

**Name:** Docker & PostgreSQL Setup
**Feature:** F1 - Database & Vector Store Setup
**Priority:** P0
**Sprint:** Sprint 1
**Estimated Story Points:** 5

## Parent Context

**Feature:** Database & Vector Store Setup
**Feature Reference:** feature-f1-database-vector-store.md
**Vision Reference:** vision.md

## Description

Set up local development environment using Docker Compose with PostgreSQL 15+ and pgvector extension. Create configuration files, environment templates, initialization scripts, and documentation for developers to quickly spin up the database locally. Ensure health checks, data persistence via volumes, and proper networking for FastAPI application to connect.

## Business Value

- **Developer Productivity:** One-command database setup (`docker-compose up`)
- **Consistency:** All developers use identical database configuration
- **Onboarding:** New team members can start in minutes
- **CI/CD Foundation:** Same Docker setup usable in testing/staging

## Acceptance Criteria

### AC1: Docker Compose File
- [ ] `docker-compose.yml` in project root
- [ ] PostgreSQL 15+ service defined
- [ ] Container name: `langchain-demo-postgres`
- [ ] Port mapping: 5432:5432
- [ ] Volume mount for data persistence: `./postgres_data:/var/lib/postgresql/data`
- [ ] Environment variables loaded from `.env` file
- [ ] Network: `langchain-network` (bridge)

### AC2: PostgreSQL Configuration
- [ ] Database name: `langchain_docs` (configurable)
- [ ] User/password from environment variables
- [ ] UTF-8 encoding
- [ ] Timezone: UTC
- [ ] Logging enabled (for debugging)

### AC3: pgvector Extension
- [ ] PostgreSQL image with pgvector support (pgvector/pgvector:pg15)
- [ ] Extension installation script in `scripts/init_db.sql`:
  ```sql
  CREATE EXTENSION IF NOT EXISTS vector;
  CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
  ```
- [ ] Script executed on container initialization

### AC4: Environment Configuration
- [ ] `.env.example` file with template variables:
  ```
  POSTGRES_USER=langchain_user
  POSTGRES_PASSWORD=change_me_in_production
  POSTGRES_DB=langchain_docs
  POSTGRES_HOST=localhost
  POSTGRES_PORT=5432
  DATABASE_URL=postgresql://langchain_user:change_me_in_production@localhost:5432/langchain_docs
  ```
- [ ] `.env` file gitignored
- [ ] README instructions to copy `.env.example` to `.env`

### AC5: Health Checks
- [ ] Healthcheck defined in docker-compose.yml:
  ```yaml
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U langchain_user -d langchain_docs"]
    interval: 10s
    timeout: 5s
    retries: 5
  ```
- [ ] Container reports healthy status within 30 seconds

### AC6: Initialization Script
- [ ] `scripts/init_db.sh` for custom initialization
- [ ] Creates extensions
- [ ] Sets up initial schema (if needed)
- [ ] Idempotent (can run multiple times safely)

### AC7: Documentation
- [ ] README.md section: "Local Development Setup"
- [ ] Prerequisites: Docker, Docker Compose
- [ ] Step-by-step instructions:
  1. Clone repository
  2. Copy `.env.example` to `.env`
  3. Run `docker-compose up -d`
  4. Verify with `docker-compose ps`
  5. Test connection: `psql -h localhost -U langchain_user -d langchain_docs`
- [ ] Troubleshooting section (common issues)

### AC8: Testing
- [ ] `docker-compose up` starts successfully
- [ ] PostgreSQL container healthy within 30s
- [ ] Can connect via psql from host
- [ ] pgvector extension installed (verify with `SELECT * FROM pg_extension WHERE extname='vector';`)
- [ ] Data persists after `docker-compose down` and `docker-compose up`

## User Stories

1. **US-F1-E1-S1:** As a developer, I need a docker-compose.yml file so I can start PostgreSQL with one command
2. **US-F1-E1-S2:** As a developer, I need pgvector extension installed so embeddings can be stored
3. **US-F1-E1-S3:** As a developer, I need environment configuration so database credentials are secure
4. **US-F1-E1-S4:** As a developer, I need health checks so I know when the database is ready
5. **US-F1-E1-S5:** As a developer, I need setup documentation so I can onboard quickly

## Technical Design

### File Structure
```
langchain-demo/
├── docker-compose.yml
├── .env.example
├── .env                    # gitignored
├── .gitignore
├── scripts/
│   └── init_db.sql
├── postgres_data/           # gitignored, volume mount
└── README.md
```

### Docker Compose Configuration

```yaml
version: '3.8'

services:
  postgres:
    image: pgvector/pgvector:pg15
    container_name: langchain-demo-postgres
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
      PGDATA: /var/lib/postgresql/data/pgdata
    ports:
      - "${POSTGRES_PORT:-5432}:5432"
    volumes:
      - ./postgres_data:/var/lib/postgresql/data
      - ./scripts/init_db.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - langchain-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

networks:
  langchain-network:
    driver: bridge
```

### Initialization Script (scripts/init_db.sql)

```sql
-- Enable required extensions
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Set timezone
SET timezone = 'UTC';

-- Create initial schema (if needed for seed data)
-- This will be replaced by Alembic migrations in Epic F1-E3

-- Verify extensions
DO $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_extension WHERE extname = 'vector') THEN
        RAISE EXCEPTION 'pgvector extension not installed';
    END IF;
END $$;
```

## Dependencies

**Upstream:** None (foundational)
**Downstream:**
- Epic F1-E2: Database Schema Design
- Epic F1-E3: Database Migrations with Alembic

## Testing Strategy

### Manual Testing
- [ ] Run `docker-compose up -d`
- [ ] Verify container status: `docker-compose ps`
- [ ] Connect via psql: `psql -h localhost -U langchain_user -d langchain_docs`
- [ ] Check extensions: `\dx`
- [ ] Test data persistence: insert data, restart container, verify data exists

### Automated Testing
- [ ] CI pipeline test: Docker Compose starts successfully
- [ ] Health check passes within 30 seconds
- [ ] Extension verification query succeeds

## Definition of Done

- [ ] All acceptance criteria met
- [ ] All user stories completed
- [ ] Documentation reviewed and clear
- [ ] Manual testing passed
- [ ] Code reviewed (if applicable)
- [ ] No blockers for dependent epics

## Risks & Mitigations

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| pgvector image incompatible with M1 Macs | Medium | Low | Test on ARM architecture, use multi-platform image |
| Port 5432 already in use | Low | Medium | Document how to change port in .env |
| Volume permissions issues | Low | Medium | Document permission fixes for different OSes |

## Notes

- Use official pgvector Docker image to avoid extension compilation
- Keep postgres_data in .gitignore to avoid committing sensitive data
- Future enhancement: Add pgAdmin service for GUI database management

---

**Status:** Ready for User Story Decomposition
**Estimated Stories:** 5
**Estimated Effort:** 4-8 hours
