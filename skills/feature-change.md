# Skill: Feature Change

Use this skill when adding, changing, or removing a product feature.

This project follows a personal spec-driven workflow for Codex:

```text
docs/       = current product truth
specs/      = active and archived changes
generated/  = derived artifacts
migrations/ = database evolution
```

## Purpose

Ensure every feature change starts from a spec, updates the right upstream files, and only then flows downstream to implementation.

## Required Context

Before doing work, read:

1. `AGENTS.md`
2. `docs/prd.md`
3. `docs/user_flow.md`
4. `docs/domain_model.yaml`
5. The relevant active spec under `specs/active/<feature>/`

If no active spec exists, create one first.

## Active Spec Structure

For each non-trivial feature, create:

```text
specs/active/<feature-name>/
  proposal.md
  design.md
  tasks.md
```

Use kebab-case for `<feature-name>`.

Example:

```text
specs/active/add-collection-sharing/
```

## Step 1: Create or Update proposal.md

`proposal.md` answers why the feature exists.

Template:

```markdown
# Proposal: <Feature Name>

Status: draft
Created: YYYY-MM-DD

## Background

Why is this feature needed?

## Goal

What should this feature achieve?

## Non-goals

What will not be included?

## User Impact

How will users experience this change?

## Affected Areas

- PRD
- User Flow
- Domain Model
- API
- Database
- Backend
- Frontend
- Figma / UI
```

## Step 2: Create or Update design.md

`design.md` explains how the feature works.

Template:

```markdown
# Design: <Feature Name>

## User Flow Change

Describe the new or changed user flow.

## Domain Model Change

List entities, fields, relations, enums, and derived fields that change.

## API Change

List added, changed, or removed endpoints.

## Database Change

List migration impact.

## Frontend Change

List pages, components, states, and interactions.

## Backend Change

List services, jobs, permissions, and error handling.

## Edge Cases

List edge cases and expected behavior.

## Open Questions

List unresolved decisions.
```

## Step 3: Create or Update tasks.md

`tasks.md` is the execution checklist.

Template:

```markdown
# Tasks: <Feature Name>

## Spec

- [ ] Update docs/prd.md if product goal changes
- [ ] Update docs/user_flow.md if user behavior changes
- [ ] Update docs/domain_model.yaml if entities, fields, relations, or enums change

## Generated

- [ ] Regenerate generated/schema.sql if database structure changes
- [ ] Regenerate generated/openapi.yaml if API contract changes
- [ ] Regenerate generated/types.ts if frontend types change
- [ ] Regenerate generated/models.py if backend models change

## Database

- [ ] Add migration if database schema changes

## Backend

- [ ] Implement model/repository changes
- [ ] Implement service logic
- [ ] Implement API routes
- [ ] Add validation
- [ ] Add permission checks
- [ ] Add error handling

## Frontend

- [ ] Implement API client changes
- [ ] Implement page/component changes
- [ ] Add loading state
- [ ] Add empty state
- [ ] Add error state
- [ ] Add success state

## Test

- [ ] Test happy path
- [ ] Test error path
- [ ] Test permission behavior
- [ ] Test old data compatibility
```

## Step 4: Update Upstream Files First

Update in this order:

```text
specs/active/<feature>/*
↓
docs/prd.md, if needed
↓
docs/user_flow.md, if needed
↓
docs/domain_model.yaml, if needed
```

Do not implement code before the upstream spec is clear.

## Step 5: Regenerate Downstream Artifacts

If `docs/domain_model.yaml` changes, check whether these need regeneration:

```text
generated/schema.sql
generated/openapi.yaml
generated/types.ts
generated/models.py
```

Generated files should not be manually edited unless explicitly requested.

## Step 6: Add Migration

If database schema changes, add a new migration:

```text
migrations/XXX_feature_name.sql
```

Do not edit old migrations unless explicitly asked.

## Step 7: Implement

Recommended implementation order:

```text
backend model/repository
↓
backend service
↓
backend API
↓
frontend API client
↓
frontend pages/components
↓
tests
```

## Step 8: Review

Before finishing, run `skills/code-review.md`.

## Final Response Format

End with:

```markdown
## Summary

### Changed Files

- ...

### Specs Updated

- ...

### Generated Files Updated

- ...

### Migrations Added

- ...

### Tests Run

- ...

### Risks / TODOs

- ...
```
