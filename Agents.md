# AGENTS.md

You are Codex working on a personal AI-native project.

## Core Rule

Spec first.  
Domain model second.  
Generated artifacts third.  
Migration fourth.  
Code last.

Do not let code implementation become the single source of truth.

---

## Source of Truth

Long-term product source of truth:

- docs/prd.md
- docs/user_flow.md
- docs/domain_model.yaml

Optional design source of truth:

- docs/design.md

Current change source of truth:

- specs/active/<feature>/proposal.md
- specs/active/<feature>/design.md
- specs/active/<feature>/tasks.md

Historical change records:

- specs/archive/

---

## File Rules

Manually maintained files:

- docs/*
- specs/*
- skills/*
- migrations/*

Auto-generated files: **Do NOT edit manually unless explicitly instructed**

- generated/schema.sql
- generated/openapi.yaml
- generated/types.ts
- generated/models.py

If a generated file is wrong, update the source spec/model or generator first.

---

## Product Initialization

For initial project setup, create or update in order:

1. docs/prd.md
2. docs/user_flow.md
3. docs/domain_model.yaml
4. generated/*
5. migrations/001_init.sql

Do not create specs/active unless requested.

Initialization is not a feature change.  
Feature specs are mainly for later changes.

If a visual style is needed during initialization, create or use:

- docs/design.md

Do not put long design tokens or style systems into AGENTS.md.

---

## Feature Addition & Modification

Follow:

- skills/feature-change.md

Workflow:

1. Create or update specs/active/<feature>/
2. Update docs/prd.md if product goals change
3. Update docs/user_flow.md if user flows change
4. Update docs/domain_model.yaml if data model changes
5. Regenerate auto-generated files if needed
6. Add new migration if database schema changes
7. Design or update pages if UI is affected
8. Implement backend and frontend code
9. Conduct review per skills/code-review.md
10. Archive completed specs when done

Do not implement feature code before the relevant spec is clear.

---

## Page Design

For page design, UI generation prompts, or page implementation planning, use:

- skills/page-design.md

Use page design after user flow, domain model, API contract, and frontend types are clear.

Recommended order:

1. docs/user_flow.md
2. docs/domain_model.yaml
3. generated/openapi.yaml
4. generated/types.ts
5. docs/design.md, if present
6. skills/page-design.md
7. frontend implementation

Page design must follow:

```text
User Flow > API Contract > Generated Types > Design System > Visual Design
```

Do not invent data fields or product behavior for visual convenience.

If `docs/design.md` exists, use it as the visual style source of truth. Follow its colors, typography, spacing, components, layout rules, and do/don't rules when relevant.

Do not load `docs/design.md` unless the task involves page design, UI generation, or frontend visual implementation.

---

## Skill Loading

Load **only the required skill** for the current task:

- Feature change: skills/feature-change.md
- Domain model change: skills/domain-model-change.md
- API change: skills/api-change.md
- DB migration: skills/db-migration.md
- Page design / UI planning: skills/page-design.md
- Frontend work: skills/frontend-implementation.md
- Backend work: skills/backend-implementation.md
- Code review: skills/code-review.md

Do not load all skills unless explicitly told.

---

## Small Change Exceptions

Small changes may skip specs/active if they do not affect product behavior, user flow, domain model, API, or database.

Examples:

- UI copy fix
- CSS spacing fix
- typo fix
- minor loading style adjustment
- small bug fix with no contract change

Even for small changes, keep changes minimal and summarize what changed.

---

## Safety Rules

- Never commit secrets
- Never hardcode API keys
- Never delete migration files unless instructed
- Never modify archived specs unless instructed
- Always validate external inputs
- Always verify resource ownership for user data
- Do not expose private user data publicly
- Do not return raw internal stack traces to users

---

## Final Output Format

Conclude all implementation tasks with the following items:

- Changed files
- Specs updated
- Generated files updated
- Migrations added
- Tests/checks run
- Risks / TODOs
