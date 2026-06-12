# Skill: Backend Implementation

Use this skill when implementing backend APIs, services, repositories, jobs, workers, validation, or permissions.

## Purpose

Ensure backend implementation follows domain model, API contract, migrations, and user flow.

## Required Context

Before coding backend, read:

1. `AGENTS.md`
2. `docs/domain_model.yaml`
3. `docs/user_flow.md`
4. `generated/openapi.yaml`
5. `generated/models.py`, if Python backend
6. Relevant migrations
7. Active spec under `specs/active/<feature>/`, if feature work

## Priority Order

When conflicts occur:

```text
Domain Model > Migration > OpenAPI Contract > Backend Implementation Detail
```

Do not create backend behavior that contradicts `docs/domain_model.yaml` or `generated/openapi.yaml`.

## Core Rules

1. Do not add persistent fields directly in backend code.
2. Do not create API responses that are absent from the API contract.
3. Validate all external inputs.
4. Check permissions for user-owned resources.
5. Do not expose internal errors to users.
6. Long-running tasks must have explicit status.
7. Keep business logic in services, not route handlers.
8. Keep database access in repositories or data access layer when possible.
9. Do not hardcode secrets.
10. Do not silently swallow errors.

## Recommended Layering

Use a simple structure:

```text
backend/
  api/
    routes/
  services/
  repositories/
  models/
  jobs/
  schemas/
```

For personal projects, avoid over-engineering, but keep these concerns separate:

```text
route = HTTP handling
service = business logic
repository = database access
job = background processing
schema/model = validation and serialization
```

## API Implementation Rules

For each endpoint:

- Match path and method in `generated/openapi.yaml`
- Match request body
- Match response body
- Match status codes
- Implement error cases
- Implement auth/permission checks

## Validation Rules

Validate:

- Required fields
- URL format
- UUID format
- Enum values
- Length limits
- Ownership
- Resource existence

## Permission Rules

For user-owned resources, check:

```text
current_user.id == resource.userId
```

For public resources, define exactly what is allowed.

Example:

```text
Public Collection can be read by shareToken.
Only owner can enable or disable sharing.
```

## Long-Running Task Rules

For transcription, summarization, imports, downloads, or agent jobs:

Prefer task status:

```text
pending
running
completed
failed
```

Store:

- status
- error message, if safe
- createdAt
- startedAt, if needed
- completedAt
- model/provider, if relevant

Do not make HTTP requests wait for long processing unless explicitly acceptable.

## Error Handling

Map errors clearly:

```text
Validation error  -> 400 or 422
Unauthenticated   -> 401
Forbidden         -> 403
Not found         -> 404
Conflict          -> 409
Unexpected error  -> 500
```

Do not return raw stack traces.

## Database Rules

Before changing DB access:

- Check migration exists
- Check field names
- Check nullable/default behavior
- Check indexes for lookup fields
- Check foreign keys
- Check transaction boundaries

## Common Mistakes

Avoid:

- Route handlers with all business logic
- Adding DB fields without migration
- Returning ORM objects directly
- Skipping permission checks
- Blocking API response on long jobs
- Hardcoding model names or provider configs everywhere
- Creating inconsistent status strings
- Ignoring failed task recovery

## Implementation Workflow

1. Read active spec.
2. Confirm domain model impact.
3. Confirm migration exists if needed.
4. Confirm OpenAPI contract.
5. Implement repository/data access.
6. Implement service logic.
7. Implement route/controller.
8. Add validation.
9. Add permission checks.
10. Add error handling.
11. Add tests or manual checks.

## Final Checklist

- [ ] Domain model respected
- [ ] Migration exists if DB changed
- [ ] OpenAPI contract respected
- [ ] Request validation implemented
- [ ] Response shape correct
- [ ] Permission checks implemented
- [ ] Error handling implemented
- [ ] Long-running tasks use status, if relevant
- [ ] Tests or manual verification done

## Final Response Format

```markdown
## Backend Summary

### Routes Changed

- ...

### Services Changed

- ...

### Database Access Changed

- ...

### Validation / Permission

- ...

### Error Handling

- ...

### Tests / Checks

- ...

### Risks / TODOs

- ...
```
