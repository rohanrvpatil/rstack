# Database Tables

> Living reference for tables used across the project. Update when a feature adds, modifies, or depends on tables.

**Last updated:** [YYYY-MM-DD] — [Feature name or change summary]

---

## How to use this file

- **New feature:** Add a section under [Feature tables](#feature-tables) or extend an existing feature section.
- **Schema change:** Update the affected table entry and note the migration path.
- **Removed table:** Move the entry to [Deprecated tables](#deprecated-tables) with removal date.

---

## Feature tables

### [Feature Name] — [YYYY-MM-DD]

Brief description of what this feature stores and why.

#### `table_name`

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| `id` | UUID / BIGINT | NO | — | Primary key |
| `created_at` | TIMESTAMP | NO | `now()` | — |
| `...` | ... | ... | ... | ... |

**Primary key:** `id`  
**Foreign keys:**

| Column | References | On delete |
|--------|------------|-----------|
| `user_id` | `users(id)` | CASCADE / SET NULL |

**Indexes:**

| Name | Columns | Purpose |
|------|---------|---------|
| `idx_table_name_user_id` | `user_id` | Lookup by owner |

**Relationships (read path):**

```
users ──< table_name >── related_table
```

**Migration files:** `[path/to/migration]`  
**ORM / model files:** `[path/to/model.py]`, `[path/to/schema.ts]`  
**Queries / services:** `[path/to/service.py]`

**Notes:**

- [Business rules, soft-delete behavior, partitioning, etc.]

---

## Shared / existing tables touched

Tables not owned by this feature but read or updated by it.

| Table | Operation | Feature usage |
|-------|-----------|---------------|
| `users` | READ | Resolve actor for authorization |
| `jobs` | UPDATE | Set status after sync |

---

## Deprecated tables

| Table | Deprecated | Removed | Replacement |
|-------|------------|---------|-------------|
| — | — | — | — |
