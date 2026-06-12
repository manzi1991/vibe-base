# Skill: Code Review

Use this skill before finishing any non-trivial feature, domain model change, API change, migration, frontend implementation, or backend implementation.

## Purpose

Catch drift between specs, domain model, generated artifacts, database migrations, frontend code, and backend code.

## Required Context

Read:

1. `AGENTS.md`
2. Active spec under `specs/active/<feature>/`, if present
3. `docs/prd.md`
4. `docs/user_flow.md`
5. `docs/domain_model.yaml`
6. `generated/openapi.yaml`
7. `generated/types.ts`
8. `generated/models.py`
9. Relevant migrations
10. Current git diff

## Review Principle

The code should follow the specs.

Do not let implementation become the source of truth.

## 1. Spec Alignment

Check:

- Does the implementation match `specs/active/<feature>/proposal.md`?
- Does it match `design.md`?
- Are all relevant `tasks.md` items completed or intentionally left?
- Does it match `docs/prd.md`?
- Does it match `docs/user_flow.md`?
- Does it match `docs/domain_model.yaml`?

Questions:

- Did the implementation invent behavior?
- Did the implementation skip behavior?
- Did the user flow change without updating docs?
- Did the data model change without updating domain model?

## 2. Domain Model Review

Check:

- New persistent fields exist in `docs/domain_model.yaml`
- Relations are explicit
- Enums are explicit
- Nullable/default behavior is clear
- Derived fields are not stored accidentally
- User-specific data is not placed on global entities without reason

Common red flags:

- Frontend type has a field missing from domain model
- Backend model has a field missing from domain model
- Migration has a field missing from domain model
- API returns a field missing from domain model or view model

## 3. Generated Files Review

Check:

- Were files under `generated/` manually edited?
- If yes, was this explicitly requested?
- Are generated files consistent with domain model?
- Are types and API contract aligned?

Generated files:

```text
generated/schema.sql
generated/openapi.yaml
generated/types.ts
generated/models.py
```

## 4. Migration Review

Check:

- Is a migration needed?
- Is it present?
- Is it ordered correctly?
- Is it safe for existing data?
- Are NOT NULL constraints safe?
- Are unique constraints safe?
- Are indexes needed?
- Are foreign keys correct?
- Is rollback risk noted?

Red flags:

- Changed schema with no migration
- Edited old migration without reason
- Added NOT NULL column without default/backfill
- Added unique constraint without considering duplicates

## 5. API Review

Check:

- Endpoint matches OpenAPI
- Request body matches OpenAPI
- Response body matches OpenAPI
- Status codes make sense
- Errors are handled
- Auth is handled
- Permission checks exist
- Pagination considered for list endpoints

Red flags:

- Frontend calls endpoint not in OpenAPI
- Backend returns extra or missing fields
- Error handling only logs but does not respond clearly
- Public endpoint exposes private data

## 6. Backend Review

Check:

- Business logic is in service layer where reasonable
- Route handlers are not too large
- Inputs are validated
- Permissions are checked
- Errors are handled
- Long-running tasks have status
- Secrets are not hardcoded
- External calls have failure handling

## 7. Frontend Review

Check:

- Uses `generated/types.ts`
- API calls match `generated/openapi.yaml`
- No final mock data
- Loading state exists
- Empty state exists
- Error state exists
- Success state exists
- User actions match `docs/user_flow.md`
- Figma is followed where applicable

Red flags:

- Hardcoded sample data remains
- Type definitions duplicated manually
- UI assumes success only
- Error silently ignored
- User can trigger forbidden action in UI without handling backend denial

## 8. Security Review

Check:

- No secrets committed
- No API keys hardcoded
- No unsafe eval
- No private data exposed publicly
- Ownership checks for user resources
- Public links use tokens, not predictable IDs if privacy matters
- Input is validated before use

## 9. Test / Verification Review

Check:

- Were tests run?
- If not, why?
- Was happy path verified?
- Was error path verified?
- Was permission behavior verified?
- Was old data compatibility considered?

## 10. Archive Readiness

If feature is complete:

- Are all tasks checked?
- Is active spec ready to archive?
- Should move:

```text
specs/active/<feature>/
```

to:

```text
specs/archive/YYYY-MM-DD-<feature>/
```

Only archive after implementation and verification are complete.

## Final Output Format

```markdown
## Code Review Summary

### Overall Status

Pass / Needs Changes

### Spec Alignment

- ...

### Domain Model

- ...

### Generated Files

- ...

### Migration

- ...

### API

- ...

### Backend

- ...

### Frontend

- ...

### Security

- ...

### Tests / Verification

- ...

### Required Fixes

1. ...

### Optional Improvements

1. ...

### Archive Recommendation

Ready / Not ready
```
