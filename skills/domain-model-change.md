# Skill: Domain Model Change

Use this skill when entities, fields, relations, enums, derived fields, or persistence rules change.

## Purpose

Keep `docs/domain_model.yaml` as the technical Single Source of Truth.

Do not let database schema, backend models, frontend types, or API responses drift away from the domain model.

## Source of Truth

```text
docs/domain_model.yaml
```

## Core Rules

1. Every persistent field must be defined in `docs/domain_model.yaml`.
2. Do not add database fields directly in migrations without updating `docs/domain_model.yaml`.
3. Do not add backend model fields directly without updating `docs/domain_model.yaml`.
4. Do not add frontend type fields directly without updating `docs/domain_model.yaml`.
5. Derived fields should be marked as derived and should not be stored unless justified.
6. User-specific state should not be placed on global entities unless justified.
7. Every relation must define target and foreign key.
8. Every enum must list allowed values.
9. Defaults, nullable behavior, uniqueness, and indexes must be explicit when important.
10. Prefer fewer entities at MVP stage.

## Before Adding an Entity

Ask:

- What user flow requires this entity?
- Is it a real domain concept or just a UI grouping?
- Does it need to be stored?
- Who owns it?
- What lifecycle does it have?
- What other objects does it relate to?
- Can it be represented by an existing entity?

## Before Adding a Field

Ask:

- Is this field persistent?
- Is it derived?
- Is it global or user-specific?
- Is it nullable?
- Does it need a default value?
- Does it need uniqueness?
- Does it need an index?
- Does it contain sensitive data?
- Does it affect existing rows?
- Does the frontend need it?
- Does the API expose it?

## Field Categories

### Persistent Field

```yaml
title:
  type: string
  required: true
```

### Nullable Field

```yaml
completedAt:
  type: datetime
  nullable: true
```

### Enum Field

```yaml
status:
  type: enum
  values:
    - pending
    - running
    - completed
    - failed
```

### Derived Field

```yaml
episodeCount:
  type: integer
  derived: true
  source: count(CollectionEpisode)
```

### Relation Field

```yaml
episodeId:
  type: uuid
  references: Episode.id
```

## Relation Rules

Prefer this style:

```yaml
Relations:
  Podcast:
    hasMany:
      episodes:
        target: Episode
        foreignKey: podcastId

  Episode:
    belongsTo:
      podcast:
        target: Podcast
        foreignKey: podcastId
```

Every relation should answer:

- Source object
- Target object
- Cardinality
- Foreign key
- Cascade behavior, if relevant

## Naming Rules

Recommended:

- YAML fields: camelCase
- SQL columns: snake_case
- Python fields: snake_case
- TypeScript fields: camelCase
- API JSON: camelCase

Do not mix naming styles in the same layer.

## Downstream Impact

If `docs/domain_model.yaml` changes, check:

```text
generated/schema.sql
generated/openapi.yaml
generated/types.ts
generated/models.py
migrations/*.sql
backend/*
frontend/*
```

## Migration Requirement

If the change affects stored data, add a migration.

Examples that require migration:

- New table
- New column
- Removed column
- Changed type
- New index
- New unique constraint
- New foreign key
- Changed nullable rule
- New enum value, depending on database strategy

Examples that may not require migration:

- Documentation description change
- Derived field not stored
- API-only response composition
- UI-only label

## Common Mistakes

Avoid:

- Putting `listenProgress` on `Episode` if it is user-specific
- Putting `episodeCount` as stored data if it can be counted
- Putting billing quota directly on `User` if billing will become complex
- Adding `JSON` fields when a real entity is needed
- Adding fields just because the UI currently displays them

## Final Checklist

- [ ] `docs/domain_model.yaml` updated
- [ ] Relations are explicit
- [ ] Enums have values
- [ ] Nullable/default behavior is clear
- [ ] Derived fields are marked
- [ ] User-specific state is not mixed with global state
- [ ] Migration impact checked
- [ ] Generated files impact checked
- [ ] API impact checked
- [ ] Frontend type impact checked

## Final Response Format

```markdown
## Domain Model Change Summary

### Changed Entities

- ...

### Added Fields

- ...

### Changed Relations

- ...

### Derived Fields

- ...

### Migration Needed

Yes / No

### Generated Files To Update

- ...

### Risks

- ...
```
