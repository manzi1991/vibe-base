# Skill: DB Migration

Use this skill when database schema, constraints, indexes, relations, or stored enum values change.

## Purpose

Ensure database changes are explicit, reviewable, reversible when possible, and aligned with `docs/domain_model.yaml`.

## Source of Truth

Database schema changes must originate from:

```text
docs/domain_model.yaml
```

Migrations record the historical evolution:

```text
migrations/*.sql
```

`generated/schema.sql` represents the current full schema.

## Core Rules

1. Do not change the database without updating `docs/domain_model.yaml`.
2. Do not edit old migrations unless explicitly asked.
3. Create a new migration for every schema change.
4. Keep migrations small and focused.
5. Consider existing data before adding NOT NULL constraints.
6. Add indexes intentionally, not automatically.
7. Add foreign keys intentionally.
8. Avoid destructive migrations unless explicitly approved.
9. `generated/schema.sql` should represent the latest schema.
10. Migration file names should be ordered and descriptive.

## File Naming

Use:

```text
migrations/001_init.sql
migrations/002_add_collection_sharing.sql
migrations/003_add_summary_type.sql
```

If the project uses timestamped migrations:

```text
migrations/20260612_120000_add_collection_sharing.sql
```

## Migration Workflow

1. Read `docs/domain_model.yaml`.
2. Identify schema difference.
3. Check whether generated schema needs update.
4. Create a new migration file.
5. Make migration safe for existing data.
6. Add indexes/constraints if needed.
7. Update `generated/schema.sql` if applicable.
8. Run or explain migration verification.

## Common Migration Types

### Add Nullable Column

Safe:

```sql
ALTER TABLE collections
ADD COLUMN share_token VARCHAR(128);
```

### Add NOT NULL Column With Default

Usually safe:

```sql
ALTER TABLE collections
ADD COLUMN is_public BOOLEAN NOT NULL DEFAULT FALSE;
```

### Add Unique Index

Check existing duplicates first.

```sql
CREATE UNIQUE INDEX idx_collections_share_token
ON collections(share_token)
WHERE share_token IS NOT NULL;
```

### Add Foreign Key

Make sure existing rows are valid.

```sql
ALTER TABLE episodes
ADD CONSTRAINT fk_episodes_podcast
FOREIGN KEY (podcast_id)
REFERENCES podcasts(id);
```

### Rename Column

Potentially dangerous. Prefer explicit migration:

```sql
ALTER TABLE episodes
RENAME COLUMN publish_date TO published_at;
```

Then update all code references.

### Drop Column

Dangerous. Do only when explicitly approved.

Preferred process:

1. Stop using field in code.
2. Deploy.
3. Back up if needed.
4. Drop column in later migration.

## Existing Data Checklist

Before migration, ask:

- Are there existing rows?
- Will NOT NULL fail?
- Are there duplicates before UNIQUE?
- Will foreign key constraints fail?
- Is backfill needed?
- Is rollback needed?
- Is downtime acceptable?

## Enum Changes

Depending on database strategy, enum changes may require special handling.

If enums are stored as strings:

```sql
-- Usually no migration needed unless constraints exist.
```

If database enum types are used:

```sql
ALTER TYPE summary_type ADD VALUE 'quotes';
```

Be careful with removing enum values.

## Index Rules

Add index when:

- Field is used in lookup
- Field is used in joins
- Field is used in filtering
- Field is used in sorting on large tables
- Unique lookup is required

Example:

```sql
CREATE INDEX idx_episodes_podcast_id
ON episodes(podcast_id);
```

## Rollback

For personal development, rollback files are optional, but destructive operations should include notes.

Example:

```sql
-- Rollback:
-- ALTER TABLE collections DROP COLUMN share_token;
```

## Common Mistakes

Avoid:

- Changing schema directly in DB console
- Editing `001_init.sql` after production-like data exists
- Adding NOT NULL without default/backfill
- Adding unique constraint without checking duplicates
- Forgetting to update backend model
- Forgetting to update frontend type
- Forgetting to update OpenAPI
- Treating `schema.sql` as migration history

## Final Checklist

- [ ] `docs/domain_model.yaml` updated
- [ ] New migration file added
- [ ] `generated/schema.sql` updated if applicable
- [ ] Existing data compatibility considered
- [ ] Indexes considered
- [ ] Foreign keys considered
- [ ] Rollback/destructive risk noted
- [ ] Backend models updated
- [ ] Frontend types updated if needed
- [ ] OpenAPI updated if needed

## Final Response Format

```markdown
## Migration Summary

### Migration File

- migrations/XXX_name.sql

### Schema Changes

- ...

### Data Compatibility

- ...

### Indexes / Constraints

- ...

### Rollback Notes

- ...

### Risks

- ...
```
