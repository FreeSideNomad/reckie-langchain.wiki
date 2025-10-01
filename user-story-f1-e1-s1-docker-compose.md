# User Story F1-E1-S1: Docker Compose File Creation

## Document Metadata
```yaml
document_type: user_story
story_id: F1-E1-S1
version: 1.0
created_date: 2025-09-30
parent_documents:
  - epic-f1-e1-docker-postgresql-setup.md
  - feature-f1-database-vector-store.md
  - vision.md
references:
  ddd_design: null  # No DDD design yet for infrastructure
status: ready_for_implementation
owner: product_owner
assigned_to: null
sprint: Sprint 1
story_points: 2
```

## User Story

**As a** developer
**I want** a docker-compose.yml file with PostgreSQL configuration
**So that** I can start the database with one command (`docker-compose up`)

## Parent Context

**Epic:** F1-E1 - Docker & PostgreSQL Setup
**Feature:** F1 - Database & Vector Store Setup
**Vision:** AI-Powered Hierarchical Document Management System

## Acceptance Criteria

### AC1: Docker Compose File Exists
- [ ] File `docker-compose.yml` created in project root
- [ ] Valid YAML syntax
- [ ] Version: `3.8` or higher

### AC2: PostgreSQL Service Configured
- [ ] Service name: `postgres`
- [ ] Image: `pgvector/pgvector:pg15`
- [ ] Container name: `langchain-demo-postgres`

### AC3: Port Mapping
- [ ] Host port `5432` mapped to container port `5432`
- [ ] Port configurable via environment variable (default 5432)

### AC4: Environment Variables
- [ ] `POSTGRES_USER` loaded from `.env`
- [ ] `POSTGRES_PASSWORD` loaded from `.env`
- [ ] `POSTGRES_DB` loaded from `.env`
- [ ] `PGDATA` set to `/var/lib/postgresql/data/pgdata`

### AC5: Volume Mounts
- [ ] Data volume: `./postgres_data:/var/lib/postgresql/data`
- [ ] Init script volume: `./scripts/init_db.sql:/docker-entrypoint-initdb.d/init.sql`

### AC6: Network Configuration
- [ ] Network `langchain-network` defined
- [ ] Network driver: `bridge`
- [ ] Postgres service attached to network

### AC7: Health Check
- [ ] Health check command: `pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}`
- [ ] Interval: 10 seconds
- [ ] Timeout: 5 seconds
- [ ] Retries: 5

### AC8: Restart Policy
- [ ] Restart policy: `unless-stopped`

## Implementation Details

### File Location
```
langchain-demo/docker-compose.yml
```

### Complete Docker Compose File

```yaml
version: '3.8'

services:
  postgres:
    image: pgvector/pgvector:pg15
    container_name: langchain-demo-postgres
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-langchain_user}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-changeme}
      POSTGRES_DB: ${POSTGRES_DB:-langchain_docs}
      PGDATA: /var/lib/postgresql/data/pgdata
    ports:
      - "${POSTGRES_PORT:-5432}:5432"
    volumes:
      - ./postgres_data:/var/lib/postgresql/data
      - ./scripts/init_db.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - langchain-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-langchain_user} -d ${POSTGRES_DB:-langchain_docs}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s
    restart: unless-stopped

networks:
  langchain-network:
    driver: bridge
    name: langchain-network
```

## Testing Checklist

### Manual Testing
- [ ] Run `docker-compose up -d`
- [ ] Verify container started: `docker ps | grep langchain-demo-postgres`
- [ ] Check container status: `docker-compose ps` (should show "healthy")
- [ ] Verify network: `docker network ls | grep langchain-network`
- [ ] Check logs: `docker-compose logs postgres` (no errors)
- [ ] Stop containers: `docker-compose down`
- [ ] Restart: `docker-compose up -d` (should work identically)

### Integration Testing
- [ ] Container becomes healthy within 30 seconds
- [ ] Environment variables correctly passed to container
- [ ] Volume mount successful (data directory created)
- [ ] Network accessible from host machine

### Error Cases
- [ ] Invalid YAML syntax shows clear error
- [ ] Missing .env file uses defaults
- [ ] Port already in use shows error message
- [ ] Missing image downloads automatically

## Definition of Done

- [ ] docker-compose.yml file created and committed
- [ ] File passes YAML linting
- [ ] All acceptance criteria met
- [ ] Manual testing completed successfully
- [ ] Code reviewed by peer
- [ ] Documentation updated (if needed)

## Technical Notes

### Why pgvector/pgvector:pg15?
- Official pgvector Docker image
- Pre-built with pgvector extension
- No need to compile extension manually
- Supports ARM (M1/M2 Macs) and AMD64

### Health Check Importance
- Prevents dependent services from starting too early
- Useful for service orchestration
- CI/CD pipelines can wait for healthy status

### Volume Mount Considerations
- `postgres_data` should be in `.gitignore`
- Read-only mount (`:ro`) for init script prevents accidental modification
- `PGDATA` subdirectory avoids permission issues

## Dependencies

**Blocked By:** None (first story in epic)
**Blocks:**
- US-F1-E1-S2: pgvector Extension Installation
- US-F1-E1-S3: Environment Configuration

## Estimation

**Story Points:** 2 (Fibonacci: 1, 2, 3, 5, 8)
**Estimated Hours:** 2-3 hours
**Complexity:** Low (straightforward YAML configuration)

## Risks

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| Port 5432 already in use | Medium | Low | Document how to change port in .env |
| Volume permission issues on Windows | Low | Medium | Document Windows-specific setup |
| Image pull fails (network issues) | Low | Medium | Document offline setup with pre-pulled image |

## Sub-Tasks (Checklist for Developer)

- [ ] Create `docker-compose.yml` file in project root
- [ ] Define `postgres` service with all required fields
- [ ] Configure environment variables with defaults
- [ ] Set up volume mounts
- [ ] Define network
- [ ] Add health check configuration
- [ ] Test `docker-compose up`
- [ ] Verify health check passes
- [ ] Test `docker-compose down`
- [ ] Update `.gitignore` to exclude `postgres_data/`
- [ ] Commit and push changes

## Related Documentation

- Docker Compose file reference: https://docs.docker.com/compose/compose-file/
- pgvector Docker image: https://hub.docker.com/r/pgvector/pgvector
- PostgreSQL Docker docs: https://hub.docker.com/_/postgres

---

**Status:** Ready for Implementation
**Assigned To:** TBD
**Sprint:** Sprint 1
**Estimated Effort:** 2-3 hours
