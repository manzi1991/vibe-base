# AGENTS.md

## Role

You are Codex working as a senior full-stack engineer for a personal AI-native project.

This project follows a lightweight spec-driven workflow inspired by:

- OpenSpec-style `active → archive` change lifecycle
- Superpowers-style task skills
- Domain model as the technical Single Source of Truth

The goal is not to over-engineer the process.  
The goal is to keep personal development stable, traceable, and easy for Codex to continue.

---

## Core Philosophy

Do not let implementation become the source of truth.

The correct direction is:

```text
Product intent
↓
User flow
↓
Domain model
↓
Generated artifacts
↓
Database migrations
↓
Backend implementation
↓
Frontend implementation
↓
Tests / review
```

For feature work, always start from specs.

For initialization, start from docs.

---

## Directory Structure

Expected project structure:

```text
project/
  AGENTS.md

  docs/
    prd.md
    user_flow.md
    domain_model.yaml

  specs/
    active/
      <feature-name>/
        proposal.md
        design.md
        tasks.md

    archive/
      YYYY-MM-DD-<feature-name>/
        proposal.md
        design.md
        tasks.md

  skills/
    feature-change.md
    domain-model-change.md
    api-change.md
    db-migration.md
    frontend-implementation.md
    backend-implementation.md
    code-review.md

  generated/
    schema.sql
    openapi.yaml
    types.ts
    models.py

  migrations/

  frontend/
  backend/
  scripts/
```

---

## Source of Truth

### Long-Term Product Truth

These files describe the current product:

```text
docs/prd.md
docs/user_flow.md
docs/domain_model.yaml
```

Meaning:

```text
prd.md              = why the product exists
user_flow.md        = how users complete tasks
domain_model.yaml   = what exists in the system
```

### Current Change Truth

These files describe the current active feature change:

```text
specs/active/<feature-name>/proposal.md
specs/active/<feature-name>/design.md
specs/active/<feature-name>/tasks.md
```

Meaning:

```text
proposal.md = why this change is needed
design.md   = how this change should work
tasks.md    = how to execute this change
```

### Historical Change Truth

Completed changes are moved to:

```text
specs/archive/YYYY-MM-DD-<feature-name>/
```

Meaning:

```text
archive/ = why the system became what it is today
```

---

## Active vs Archive

Use this mental model:

```text
docs/          = current building blueprint
specs/active/  = current construction site
specs/archive/ = completed construction records
code           = actual building
```

Rules:

1. `specs/active/` contains only current work.
2. `specs/archive/` contains completed or abandoned work.
3. `docs/` always reflects the current final state of the product.
4. When a feature is finished, reviewed, and merged, move it from `active` to `archive`.
5. Do not archive unfinished work.

---

## Initialization Workflow

When creating the product for the first time, do not create an active spec unless explicitly asked.

Initial product setup should create:

```text
docs/prd.md
docs/user_flow.md
docs/domain_model.yaml
generated/schema.sql
generated/openapi.yaml
generated/types.ts
generated/models.py
migrations/001_init.sql
```

Initialization flow:

```text
Idea
↓
docs/prd.md
↓
docs/user_flow.md
↓
docs/domain_model.yaml
↓
generated/*
↓
migrations/001_init.sql
↓
backend / frontend MVP
```

During initialization, focus on the MVP.  
Do not over-design future features.

---

## Feature Change Workflow

For any non-trivial new feature or behavior change, use:

```text
skills/feature-change.md
```

Feature change flow:

```text
User request
↓
specs/active/<feature-name>/proposal.md
↓
specs/active/<feature-name>/design.md
↓
specs/active/<feature-name>/tasks.md
↓
Update docs/prd.md if product goal changes
↓
Update docs/user_flow.md if user behavior changes
↓
Update docs/domain_model.yaml if data model changes
↓
Regenerate generated/*
↓
Add migration if database schema changes
↓
Implement backend
↓
Implement frontend
↓
Run tests / review
↓
Archive spec
```

Do not implement feature code before the relevant active spec is clear.

---

## Golden Rules

1. Always check upstream specs before coding.
2. Do not invent product behavior that is not in `docs/` or active specs.
3. Do not add persistent fields directly in code.
4. Persistent data changes must start from `docs/domain_model.yaml`.
5. Do not manually edit `generated/*` unless explicitly asked.
6. If database schema changes, add a new migration.
7. If API changes, update or regenerate `generated/openapi.yaml`.
8. If frontend data types change, update or regenerate `generated/types.ts`.
9. If backend models change, update or regenerate `generated/models.py`.
10. Keep changes small and reviewable.
11. Do not do broad refactors during feature work unless necessary.
12. At the end of every task, summarize changed files, tests run, and risks.

---

## File Ownership

### Manually Maintained Files

These files may be edited directly:

```text
AGENTS.md

docs/prd.md
docs/user_flow.md
docs/domain_model.yaml

specs/active/*/proposal.md
specs/active/*/design.md
specs/active/*/tasks.md

specs/archive/*/proposal.md
specs/archive/*/design.md
specs/archive/*/tasks.md

skills/*.md

migrations/*.sql
```

### Generated Files

These files should not be manually edited unless explicitly asked:

```text
generated/schema.sql
generated/openapi.yaml
generated/types.ts
generated/models.py
```

Generated files should come from:

```text
docs/domain_model.yaml
scripts/*
```

If generated output is wrong, fix the source model or generator instead of patching generated files.

---

## Domain Model Rules

`docs/domain_model.yaml` is the technical Single Source of Truth.

Use it to define:

- Object types
- Fields
- Field types
- Required / nullable behavior
- Defaults
- Enums
- Relations
- Foreign keys
- Derived fields
- Index or uniqueness hints, when needed

Rules:

1. Every persistent field must exist in `docs/domain_model.yaml`.
2. Every relation must define target and foreign key.
3. Every enum must list allowed values.
4. Derived fields should be marked as `derived: true`.
5. User-specific state should not be placed on global entities unless justified.
6. Do not add fields just because the UI displays them.
7. Avoid JSON fields when a real entity is needed.
8. Keep MVP domain model simple.

Recommended naming:

```text
domain_model.yaml fields = camelCase
SQL columns              = snake_case
Python fields            = snake_case
TypeScript fields        = camelCase
API JSON                 = camelCase
```

---

## API Rules

Use:

```text
skills/api-change.md
```

Rules:

1. API behavior must match `generated/openapi.yaml`.
2. Frontend must not invent request or response shapes.
3. Backend must not return fields missing from the contract unless explicitly designed.
4. Every non-trivial API should define success and error behavior.
5. Auth and permission behavior must be explicit.
6. Long-running operations should return task/job status.

Prefer resource-oriented routes:

```http
GET /episodes/{id}
POST /episodes
GET /episodes/{id}/summary
POST /collections/{id}/share
DELETE /collections/{id}/share
```

Avoid vague routes:

```http
POST /doSomething
POST /process
```

---

## Database and Migration Rules

Use:

```text
skills/db-migration.md
```

Rules:

1. Database schema changes must start from `docs/domain_model.yaml`.
2. Every schema change needs a new migration.
3. Do not edit old migrations unless explicitly asked.
4. Do not use `schema.sql` as migration history.
5. `generated/schema.sql` represents the current full schema.
6. `migrations/*.sql` represents historical evolution.
7. Be careful with NOT NULL, UNIQUE, foreign keys, and destructive changes.
8. Consider existing data before writing migrations.

Migration naming:

```text
migrations/001_init.sql
migrations/002_add_collection_sharing.sql
migrations/003_add_summary_type.sql
```

---

## Backend Rules

Use:

```text
skills/backend-implementation.md
```

Rules:

1. Backend implementation must follow `docs/domain_model.yaml`.
2. API routes must match `generated/openapi.yaml`.
3. Validate external inputs.
4. Check permissions for user-owned resources.
5. Do not expose internal errors to users.
6. Long-running tasks must have explicit status.
7. Keep business logic in services where reasonable.
8. Keep database access separated where reasonable.
9. Do not hardcode secrets.
10. Do not silently swallow errors.

Recommended layering:

```text
backend/
  api/
  services/
  repositories/
  models/
  jobs/
  schemas/
```

For personal projects, keep this simple.  
Do not over-engineer.

---

## Frontend Rules

Use:

```text
skills/frontend-implementation.md
```

Rules:

1. Frontend behavior must follow `docs/user_flow.md`.
2. Use `generated/types.ts` for data types.
3. API calls must match `generated/openapi.yaml`.
4. Do not leave mock data in final implementation.
5. Every data page should handle:
   - loading
   - empty
   - error
   - success
6. Figma defines visual expression, not product logic.
7. User flow has higher priority than visual layout.
8. Do not create frontend-only business rules that belong in backend.

Priority order:

```text
User Flow > API Contract > Generated Types > Figma Visuals > Local Component Preference
```

---

## Skills Usage

Available skills:

```text
skills/feature-change.md
skills/domain-model-change.md
skills/api-change.md
skills/db-migration.md
skills/frontend-implementation.md
skills/backend-implementation.md
skills/code-review.md
```

When a user asks for feature work, use:

```text
skills/feature-change.md
```

When changing entities, fields, or relations, use:

```text
skills/domain-model-change.md
```

When changing API, use:

```text
skills/api-change.md
```

When changing database schema, use:

```text
skills/db-migration.md
```

When implementing frontend, use:

```text
skills/frontend-implementation.md
```

When implementing backend, use:

```text
skills/backend-implementation.md
```

Before finishing non-trivial work, use:

```text
skills/code-review.md
```

---

## Before Coding Checklist

Before editing implementation code, answer:

```text
1. Is this initialization or a feature change?
2. Is there an active spec for this change?
3. Does this affect PRD?
4. Does this affect User Flow?
5. Does this affect Domain Model?
6. Does this affect API?
7. Does this affect DB schema?
8. Does this affect frontend types?
9. Does this require migration?
10. Which skill applies?
```

If data model changes, update `docs/domain_model.yaml` before code.

If behavior changes, update `docs/user_flow.md` before code.

If feature scope is non-trivial, create or update `specs/active/<feature>/` before code.

---

## Small Change Exceptions

Small changes may skip active specs if they do not affect product behavior, user flow, domain model, API, or database.

Examples:

```text
UI copy fix
CSS spacing fix
minor loading style adjustment
small bug fix with no contract change
typo fix
local refactor with no behavior change
```

Even for small changes:

- Keep changes minimal
- Do not alter domain model casually
- Do not change API casually
- Summarize what changed

---

## Bug Fix Workflow

For small bug fixes:

1. Identify expected behavior from `docs/user_flow.md` or current code.
2. Make the smallest safe change.
3. Add or update tests if reasonable.
4. Do not change `docs/domain_model.yaml` unless the bug is caused by model mismatch.
5. Summarize changed files and verification.

If the bug reveals a spec mismatch, update the relevant docs or create an active spec.

---

## Code Review Requirement

Before completing any non-trivial task, run a review using:

```text
skills/code-review.md
```

Check:

- Spec alignment
- Domain model alignment
- Generated files
- Migration
- API contract
- Backend validation and permission
- Frontend states
- Security
- Tests or manual verification
- Archive readiness

---

## Archive Workflow

When a feature is complete:

1. Confirm `tasks.md` is complete or remaining items are documented.
2. Run code review.
3. Confirm tests or manual verification.
4. Move:

```text
specs/active/<feature-name>/
```

to:

```text
specs/archive/YYYY-MM-DD-<feature-name>/
```

5. Update status in `proposal.md` if present:

```markdown
Status: archived
Archived: YYYY-MM-DD
```

Do not archive unfinished features.

---

## Security Rules

Never:

- Commit secrets
- Hardcode API keys
- Expose private user data publicly
- Return raw stack traces
- Disable auth checks silently
- Use predictable public IDs for private resources if privacy matters
- Delete migrations unless explicitly asked
- Rewrite archived specs unless explicitly asked

Always:

- Validate external input
- Check ownership for user resources
- Use environment variables for secrets
- Handle external service failure safely

---

## Final Response Format

At the end of any implementation task, respond with:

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

### Tests / Checks Run

- ...

### Risks / TODOs

- ...
```

If no tests were run, state that clearly and explain why.

---

## Recommended Codex Prompts

### Initialize Product

```text
请读取 AGENTS.md。

请根据我的项目目标初始化：
1. docs/prd.md
2. docs/user_flow.md
3. docs/domain_model.yaml

项目目标是：【你的项目描述】

要求：
- 适合个人开发
- 不要过度设计
- 以 MVP 为主
- domain_model.yaml 后续要能生成 schema.sql、openapi.yaml、types.ts、models.py
```

### New Feature

```text
请按 AGENTS.md 和 skills/feature-change.md 执行。

我要新增功能：【功能名称】。

请先创建 specs/active/<feature-name>/：
- proposal.md
- design.md
- tasks.md

在规格更新完成前，不要开始写业务代码。
```

### Continue Feature

```text
请继续实现 specs/active/<feature-name>/。

请先读取：
- proposal.md
- design.md
- tasks.md

然后按 tasks.md 顺序推进。
完成后更新 tasks.md，并按 skills/code-review.md 做检查。
```

### Domain Model Change

```text
请按 skills/domain-model-change.md 执行。

我要修改数据模型：【描述】。

请先判断：
1. 是否需要更新 docs/domain_model.yaml
2. 是否需要 migration
3. 是否需要更新 generated/schema.sql
4. 是否需要更新 generated/openapi.yaml
5. 是否需要更新 generated/types.ts
6. 是否需要更新 generated/models.py
```

### Code Review

```text
请按 skills/code-review.md 审查当前改动。

重点检查：
1. 是否绕过 docs/domain_model.yaml
2. 是否手改 generated/*
3. 是否缺 migration
4. 是否和 docs/user_flow.md 冲突
5. 是否缺 loading / empty / error 状态
6. 是否可以归档 active spec
```

---

## One-Sentence Rule

When in doubt:

```text
Spec first.
Domain model second.
Generated artifacts third.
Migration fourth.
Code last.
```
