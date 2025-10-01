# User Story F1-E1-S2: pgvector Extension Installation

## Document Metadata
```yaml
document_type: user_story
story_id: F1-E1-S2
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
**I want** pgvector extension installed and verified in PostgreSQL
**So that** vector embeddings can be stored and queried for RAG functionality

## Parent Context

**Epic:** F1-E1 - Docker & PostgreSQL Setup
**Feature:** F1 - Database & Vector Store Setup
**Vision:** AI-Powered Hierarchical Document Management System

## Acceptance Criteria

### AC1: Initialization Script Created
- [ ] File `scripts/init_db.sql` exists
- [ ] SQL script creates pgvector extension
- [ ] SQL script creates uuid-ossp extension
- [ ] Script is idempotent (uses `IF NOT EXISTS`)

### AC2: Extension Installation
- [ ] Script executes: `CREATE EXTENSION IF NOT EXISTS vector;`
- [ ] Script executes: `CREATE EXTENSION IF NOT EXISTS "uuid-ossp";`
- [ ] No errors during extension creation

### AC3: Extension Verification
- [ ] Script verifies pgvector installed with PL/pgSQL check
- [ ] Raises exception if pgvector not found
- [ ] Logs success message if extensions installed

### AC4: Docker Integration
- [ ] `init_db.sql` mounted in docker-compose.yml
- [ ] Mount path: `/docker-entrypoint-initdb.d/init.sql`
- [ ] Script executes automatically on first container start
- [ ] Script runs before any application connections

### AC5: Timezone Configuration
- [ ] Script sets database timezone to UTC
- [ ] Command: `SET timezone = 'UTC';`

## Implementation Details

### File Location
```
langchain-demo/scripts/init_db.sql
```

### Complete Initialization Script

```sql
-- ==========================================
-- PostgreSQL Initialization Script
-- ==========================================
-- Purpose: Install required extensions and configure database
-- Executed: Automatically by Docker on first container start
-- Location: Mounted to /docker-entrypoint-initdb.d/init.sql
-- ==========================================

-- Set timezone to UTC
SET timezone = 'UTC';

-- Create pgvector extension for vector embeddings
-- Required for: Storing OpenAI embeddings (1536 dimensions)
-- Used by: document_embeddings table
CREATE EXTENSION IF NOT EXISTS vector;

-- Create uuid-ossp extension for UUID generation
-- Required for: Primary keys in tables (uuid_generate_v4())
-- Used by: All tables with UUID primary keys
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- ==========================================
-- Verification
-- ==========================================

-- Verify pgvector extension installed successfully
DO $$
DECLARE
    ext_count INTEGER;
BEGIN
    SELECT COUNT(*) INTO ext_count
    FROM pg_extension
    WHERE extname = 'vector';

    IF ext_count = 0 THEN
        RAISE EXCEPTION 'FATAL: pgvector extension failed to install. Check PostgreSQL version and image.';
    ELSE
        RAISE NOTICE 'SUCCESS: pgvector extension installed (version: %)',
            (SELECT extversion FROM pg_extension WHERE extname = 'vector');
    END IF;
END $$;

-- Verify uuid-ossp extension installed
DO $$
DECLARE
    ext_count INTEGER;
BEGIN
    SELECT COUNT(*) INTO ext_count
    FROM pg_extension
    WHERE extname = 'uuid-ossp';

    IF ext_count = 0 THEN
        RAISE EXCEPTION 'FATAL: uuid-ossp extension failed to install.';
    ELSE
        RAISE NOTICE 'SUCCESS: uuid-ossp extension installed';
    END IF;
END $$;

-- Test vector functionality
DO $$
DECLARE
    test_vector vector(3);
BEGIN
    -- Create a test vector to verify pgvector works
    test_vector := '[1,2,3]'::vector;
    RAISE NOTICE 'SUCCESS: Vector operations functional (test vector: %)', test_vector;
EXCEPTION
    WHEN OTHERS THEN
        RAISE EXCEPTION 'FATAL: Vector operations failed: %', SQLERRM;
END $$;

-- ==========================================
-- Database Configuration
-- ==========================================

-- Set statement timeout (optional, for safety)
-- ALTER DATABASE langchain_docs SET statement_timeout = '60s';

-- Log successful initialization
DO $$
BEGIN
    RAISE NOTICE '========================================';
    RAISE NOTICE 'Database initialization complete';
    RAISE NOTICE 'Timezone: UTC';
    RAISE NOTICE 'Extensions: vector, uuid-ossp';
    RAISE NOTICE '========================================';
END $$;
```

### Directory Structure Creation

```bash
# Ensure scripts directory exists
mkdir -p scripts
```

## Testing Checklist

### Manual Testing
- [ ] Create `scripts/init_db.sql` with above content
- [ ] Run `docker-compose down -v` (remove volumes)
- [ ] Run `docker-compose up -d`
- [ ] Check logs: `docker-compose logs postgres | grep SUCCESS`
- [ ] Should see: "SUCCESS: pgvector extension installed"
- [ ] Should see: "SUCCESS: uuid-ossp extension installed"
- [ ] Should see: "SUCCESS: Vector operations functional"

### Database Verification
```bash
# Connect to database
docker-compose exec postgres psql -U langchain_user -d langchain_docs

# Inside psql:
# 1. List extensions
\dx

# Should show:
# Name       | Version | Schema | Description
# -----------+---------+--------+---------------------------
# vector     | 0.5.0   | public | vector data type and ivfflat access method
# uuid-ossp  | 1.1     | public | generate universally unique identifiers

# 2. Test vector creation
SELECT '[1,2,3]'::vector;

# Should return: [1,2,3]

# 3. Test UUID generation
SELECT uuid_generate_v4();

# Should return: a UUID like '550e8400-e29b-41d4-a716-446655440000'

# 4. Check timezone
SHOW timezone;

# Should return: UTC
```

### Error Cases
- [ ] Script fails gracefully if extensions can't be installed
- [ ] Error messages are clear and actionable
- [ ] Script is idempotent (running twice doesn't error)

## Definition of Done

- [ ] `scripts/init_db.sql` created
- [ ] Script executes successfully on container start
- [ ] pgvector extension verified in database
- [ ] uuid-ossp extension verified in database
- [ ] Vector operations tested and working
- [ ] All acceptance criteria met
- [ ] Manual testing completed
- [ ] Code committed to repository

## Technical Notes

### Why pgvector?
- Enables storing vector embeddings directly in PostgreSQL
- Supports similarity search (cosine, L2, inner product)
- No need for separate vector database (Pinecone, Weaviate)
- Simpler architecture, lower costs

### Vector Dimensions
- OpenAI `text-embedding-3-small`: 1536 dimensions
- OpenAI `text-embedding-3-large`: 3072 dimensions
- Our schema uses 1536 (standard for most RAG use cases)

### Extension Order Matters
- pgvector must be installed before creating tables with vector columns
- uuid-ossp must be installed before using uuid_generate_v4()
- init_db.sql runs before Alembic migrations (safe)

### Docker Entrypoint Behavior
- Scripts in `/docker-entrypoint-initdb.d/` run on first start only
- Scripts run in alphabetical order (we only have one)
- Scripts don't run if data directory already exists
- To re-run: `docker-compose down -v` (deletes volumes)

## Dependencies

**Blocked By:**
- US-F1-E1-S1: Docker Compose File Creation

**Blocks:**
- Epic F1-E2: Database Schema Design (needs extensions)
- Epic F1-E3: Database Migrations (migrations will use vector type)

## Estimation

**Story Points:** 1
**Estimated Hours:** 1-2 hours
**Complexity:** Low (straightforward SQL script)

## Risks

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| pgvector not available in image | Very Low | High | Using official pgvector/pgvector image |
| Extension version incompatible | Low | Medium | Pin to specific pgvector version if needed |
| Script fails silently | Low | High | Added explicit verification with error raising |

## Sub-Tasks

- [ ] Create `scripts/` directory if it doesn't exist
- [ ] Create `scripts/init_db.sql` file
- [ ] Add extension creation commands
- [ ] Add timezone configuration
- [ ] Add verification checks
- [ ] Add logging statements
- [ ] Test with fresh database (docker-compose down -v && up)
- [ ] Verify extensions in psql
- [ ] Test vector operations
- [ ] Test UUID generation
- [ ] Commit changes

## Related Documentation

- pgvector GitHub: https://github.com/pgvector/pgvector
- pgvector installation: https://github.com/pgvector/pgvector#installation
- PostgreSQL extensions: https://www.postgresql.org/docs/current/sql-createextension.html
- Docker init scripts: https://hub.docker.com/_/postgres (see "Initialization scripts")

---

**Status:** Ready for Implementation
**Assigned To:** TBD
**Sprint:** Sprint 1
**Estimated Effort:** 1-2 hours
