# User Story F1-E2-S1: Users Table Schema Design

## Document Metadata
```yaml
document_type: user_story
story_id: F1-E2-S1
version: 1.0
created_date: 2025-10-01
parent_documents:
  - epic-f1-e2-database-schema-design.md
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
**I want** the users table schema designed and documented
**So that** user authentication and authorization can be implemented in future sprints

## Parent Context

**Epic:** F1-E2 - Database Schema Design
**Feature:** F1 - Database & Vector Store Setup
**Vision:** AI-Powered Hierarchical Document Management System

## Acceptance Criteria

### AC1: Table Schema Defined
- [ ] Table named `users` created
- [ ] Uses UUID as primary key with default generation
- [ ] All columns have appropriate data types
- [ ] NOT NULL constraints where required
- [ ] UNIQUE constraints on username and email
- [ ] DEFAULT values specified

### AC2: Required Columns
- [ ] `id` - UUID PRIMARY KEY DEFAULT uuid_generate_v4()
- [ ] `username` - VARCHAR(50) UNIQUE NOT NULL
- [ ] `email` - VARCHAR(255) UNIQUE NOT NULL
- [ ] `password_hash` - VARCHAR(255) NOT NULL (for future authentication)
- [ ] `role` - VARCHAR(50) NOT NULL DEFAULT 'user'
- [ ] `created_at` - TIMESTAMP WITH TIME ZONE DEFAULT NOW()
- [ ] `updated_at` - TIMESTAMP WITH TIME ZONE DEFAULT NOW()

### AC3: Indexes Created
- [ ] Primary key index on `id` (automatic)
- [ ] Index on `username` for login lookups
- [ ] Index on `email` for email lookups

### AC4: Constraints Validated
- [ ] Primary key constraint prevents NULL ids
- [ ] UNIQUE constraint on username prevents duplicates
- [ ] UNIQUE constraint on email prevents duplicates
- [ ] NOT NULL constraints enforced on required fields
- [ ] DEFAULT values apply on insert

### AC5: Documentation Complete
- [ ] SQL CREATE TABLE statement documented
- [ ] Column descriptions provided
- [ ] Index rationale explained
- [ ] Example queries included

## Implementation Details

### SQL Schema

```sql
-- ==========================================
-- Users Table
-- ==========================================
-- Purpose: Store user accounts for authentication and authorization
-- Used by: All other tables reference this for user tracking
-- ==========================================

CREATE TABLE users (
    -- Primary identifier using UUID v4
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),

    -- Unique username for login (3-50 characters)
    username VARCHAR(50) UNIQUE NOT NULL,

    -- User email address for notifications and password reset
    email VARCHAR(255) UNIQUE NOT NULL,

    -- bcrypt or argon2 hashed password (never store plaintext!)
    -- Will be implemented in authentication feature
    password_hash VARCHAR(255) NOT NULL,

    -- User role for authorization: 'user', 'admin', 'qa_lead', 'ddd_designer'
    role VARCHAR(50) NOT NULL DEFAULT 'user',

    -- Audit timestamps
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- ==========================================
-- Indexes
-- ==========================================

-- Fast username lookup for login
CREATE INDEX idx_users_username ON users(username);

-- Fast email lookup for password reset and notifications
CREATE INDEX idx_users_email ON users(email);

-- ==========================================
-- Comments (PostgreSQL table comments)
-- ==========================================

COMMENT ON TABLE users IS 'User accounts with authentication credentials and roles';
COMMENT ON COLUMN users.id IS 'UUID primary key generated on insert';
COMMENT ON COLUMN users.username IS 'Unique username for login (3-50 chars)';
COMMENT ON COLUMN users.email IS 'User email for notifications and recovery';
COMMENT ON COLUMN users.password_hash IS 'bcrypt/argon2 hashed password (never plaintext)';
COMMENT ON COLUMN users.role IS 'User role: user, admin, qa_lead, ddd_designer';
COMMENT ON COLUMN users.created_at IS 'Account creation timestamp (UTC)';
COMMENT ON COLUMN users.updated_at IS 'Last update timestamp (UTC, auto-updated by trigger)';
```

### Column Details

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PRIMARY KEY, DEFAULT | Unique identifier, auto-generated |
| username | VARCHAR(50) | UNIQUE, NOT NULL | Login username, 3-50 characters |
| email | VARCHAR(255) | UNIQUE, NOT NULL | User email address |
| password_hash | VARCHAR(255) | NOT NULL | Hashed password (bcrypt/argon2) |
| role | VARCHAR(50) | NOT NULL, DEFAULT 'user' | Authorization role |
| created_at | TIMESTAMP WITH TIME ZONE | DEFAULT NOW() | Creation timestamp |
| updated_at | TIMESTAMP WITH TIME ZONE | DEFAULT NOW() | Last update timestamp |

### Supported Roles

- **user** - Standard user (business analyst, product owner)
- **admin** - System administrator
- **qa_lead** - QA lead for testing documents
- **ddd_designer** - Domain-driven design specialist

## Testing Checklist

### Schema Validation
- [ ] Create table without errors
- [ ] Verify all columns exist with correct types
- [ ] Verify indexes created successfully
- [ ] Check constraints are enforced

### Insert Tests
```sql
-- Test 1: Successful insert with all fields
INSERT INTO users (username, email, password_hash, role)
VALUES ('john_doe', 'john@example.com', 'hashed_password_here', 'user')
RETURNING id, username, created_at;
-- Expected: Success with UUID and timestamp

-- Test 2: Insert with defaults (role defaults to 'user')
INSERT INTO users (username, email, password_hash)
VALUES ('jane_doe', 'jane@example.com', 'hashed_password_here')
RETURNING id, role, created_at, updated_at;
-- Expected: Success, role='user', timestamps populated

-- Test 3: Duplicate username (should fail)
INSERT INTO users (username, email, password_hash)
VALUES ('john_doe', 'different@example.com', 'hashed_password_here');
-- Expected: ERROR - duplicate key value violates unique constraint "users_username_key"

-- Test 4: Duplicate email (should fail)
INSERT INTO users (username, email, password_hash)
VALUES ('different_user', 'john@example.com', 'hashed_password_here');
-- Expected: ERROR - duplicate key value violates unique constraint "users_email_key"

-- Test 5: Missing required field (should fail)
INSERT INTO users (username, email)
VALUES ('test_user', 'test@example.com');
-- Expected: ERROR - null value in column "password_hash" violates not-null constraint
```

### Query Tests
```sql
-- Test 1: Lookup by username
SELECT id, username, email, role FROM users WHERE username = 'john_doe';
-- Expected: Should use idx_users_username (verify with EXPLAIN)

-- Test 2: Lookup by email
SELECT id, username, email, role FROM users WHERE email = 'john@example.com';
-- Expected: Should use idx_users_email (verify with EXPLAIN)

-- Test 3: List all users
SELECT id, username, email, role, created_at FROM users ORDER BY created_at DESC;
-- Expected: All users returned, newest first
```

## Definition of Done

- [ ] SQL CREATE TABLE statement written
- [ ] All columns defined with correct types
- [ ] All constraints added (PK, UNIQUE, NOT NULL)
- [ ] All indexes created
- [ ] Table comments added
- [ ] Test data inserted successfully
- [ ] UNIQUE constraints validated (duplicate tests fail)
- [ ] NOT NULL constraints validated (missing field tests fail)
- [ ] Indexes verified with EXPLAIN
- [ ] Documentation complete in schema.md
- [ ] Code committed to migration file

## Technical Notes

### Why UUID for Primary Key?
- **Distributed systems**: UUIDs work across multiple databases
- **Security**: Non-sequential IDs prevent enumeration attacks
- **Merge safety**: No ID collisions when merging databases
- **Generated client-side**: IDs can be created before insert

### Why VARCHAR(255) for Email?
- RFC 5321 allows email addresses up to 320 characters
- VARCHAR(255) covers 99.9% of real-world emails
- Indexed efficiently in PostgreSQL

### Why Separate username and email?
- Username for display (can be changed)
- Email for authentication/recovery (unique identifier)
- Users may want different public usernames vs private emails

### Password Hashing
- **Never store plaintext passwords**
- Use bcrypt (recommended) or argon2
- Password_hash column sized for bcrypt output (60 chars + room for algorithm upgrades)

### Updated_at Trigger
The `updated_at` timestamp will be automatically updated by a trigger (created in AC8 of parent epic):

```sql
CREATE TRIGGER update_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

## Dependencies

**Blocked By:**
- Epic F1-E1: Docker & PostgreSQL Setup (completed)
- US-F1-E1-S2: pgvector Extension Installation (uuid-ossp needed)

**Blocks:**
- US-F1-E2-S2: Document Types Table (no direct dependency)
- US-F1-E2-S3: Documents Table (references users.id)

## Estimation

**Story Points:** 1
**Estimated Hours:** 1-2 hours
**Complexity:** Low (straightforward table definition)

## Sub-Tasks

- [ ] Write CREATE TABLE SQL statement
- [ ] Add all column definitions
- [ ] Add constraints (PK, UNIQUE, NOT NULL, DEFAULT)
- [ ] Create indexes on username and email
- [ ] Add table and column comments
- [ ] Write test INSERT statements
- [ ] Test UNIQUE constraints (duplicate tests)
- [ ] Test NOT NULL constraints (missing field tests)
- [ ] Verify indexes with EXPLAIN ANALYZE
- [ ] Document schema in docs/schema/schema.md
- [ ] Add to Alembic migration (US-F1-E3-S1)
- [ ] Commit and push changes

## Related Documentation

- PostgreSQL UUID type: https://www.postgresql.org/docs/current/datatype-uuid.html
- PostgreSQL indexes: https://www.postgresql.org/docs/current/indexes.html
- Email validation: RFC 5321

---

**Status:** Ready for Implementation
**Assigned To:** TBD
**Sprint:** Sprint 1
**Estimated Effort:** 1-2 hours
