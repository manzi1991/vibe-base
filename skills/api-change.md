# Skill: API Change

Use this skill when adding, changing, or removing API endpoints, request bodies, response bodies, status codes, or API error behavior.

## Purpose

Keep the API contract stable, explicit, and aligned with:

```text
docs/user_flow.md
docs/domain_model.yaml
generated/openapi.yaml
generated/types.ts
backend implementation
frontend API client
```

## Source of Truth

API changes should be reflected in:

```text
generated/openapi.yaml
```

If `generated/openapi.yaml` is generated from `docs/domain_model.yaml` and route definitions, update the upstream source first.

## Core Rules

1. Do not implement an API that is not described in the active spec or user flow.
2. Do not return fields that are not defined in the domain model or explicitly composed as view data.
3. Do not break existing API behavior unless the active spec says so.
4. Do not invent request or response shapes in frontend code.
5. Frontend must use `generated/types.ts`.
6. Backend response models must align with `generated/models.py`.
7. Every API should define success and error behavior.
8. Permission behavior must be explicit for private resources.
9. Long-running operations should return task/job status instead of blocking indefinitely.

## Before Adding an Endpoint

Ask:

- Which user flow needs this endpoint?
- What user action triggers it?
- What object does it create, read, update, or delete?
- Does it require authentication?
- Does it require ownership checks?
- Is it synchronous or asynchronous?
- What are success responses?
- What are failure responses?
- Does it need pagination?
- Does it need idempotency?
- Does it affect database schema?

## Endpoint Design Rules

Prefer resource-oriented paths:

```http
GET /episodes/{id}
POST /episodes
GET /episodes/{id}/summary
POST /collections/{id}/share
DELETE /collections/{id}/share
```

Avoid vague action names unless needed:

```http
POST /doSomething
POST /process
```

For long-running jobs, prefer:

```http
POST /episodes
GET /tasks/{id}
```

or:

```http
POST /transcription-tasks
GET /transcription-tasks/{id}
```

## Request Body Template

Define:

- Required fields
- Optional fields
- Types
- Validation constraints

Example:

```yaml
requestBody:
  required: true
  content:
    application/json:
      schema:
        type: object
        required:
          - url
        properties:
          url:
            type: string
            format: uri
```

## Response Body Template

Define response schema explicitly.

Example:

```yaml
responses:
  "201":
    description: Episode created
    content:
      application/json:
        schema:
          $ref: "#/components/schemas/Episode"
```

## Error Rules

Every non-trivial API should consider:

- 400 invalid request
- 401 unauthenticated
- 403 forbidden
- 404 not found
- 409 conflict
- 422 validation error
- 500 internal error

Do not expose raw internal errors.

## Authentication and Authorization

For private resources, define:

- Who can access?
- Who can modify?
- What happens if the user is not owner?
- What happens if unauthenticated?

Example:

```text
User can only update their own Collection.
Public Collection can be read through shareToken without login.
```

## Pagination

For list APIs, consider pagination early.

Recommended response:

```ts
interface Page<T> {
  items: T[];
  nextCursor?: string | null;
}
```

## API Change Workflow

1. Read active spec.
2. Read `docs/user_flow.md`.
3. Check `docs/domain_model.yaml`.
4. Update API design in `specs/active/<feature>/design.md`.
5. Update or regenerate `generated/openapi.yaml`.
6. Update or regenerate `generated/types.ts` if response/request types change.
7. Implement backend route.
8. Update frontend API client.
9. Add tests or manual verification.

## Common Mistakes

Avoid:

- Frontend and backend agreeing only through handwritten assumptions
- Returning database rows directly without response shaping
- Adding fields to API responses that are not in types
- Using one endpoint for unrelated actions
- Hiding permission rules inside implementation only
- Ignoring loading, empty, and error states on frontend

## Final Checklist

- [ ] Endpoint appears in active spec
- [ ] User flow requires the endpoint
- [ ] Request body is defined
- [ ] Response body is defined
- [ ] Error behavior is defined
- [ ] Auth/permission behavior is defined
- [ ] `generated/openapi.yaml` updated
- [ ] `generated/types.ts` updated if needed
- [ ] Backend implementation matches contract
- [ ] Frontend client uses contract
- [ ] Tests or manual verification done

## Final Response Format

```markdown
## API Change Summary

### Added Endpoints

- ...

### Changed Endpoints

- ...

### Removed Endpoints

- ...

### OpenAPI Updated

Yes / No

### Frontend Types Updated

Yes / No

### Backend Routes Updated

- ...

### Risks

- ...
```
