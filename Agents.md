# AGENTS.md

You are Codex working on a personal AI-native project.

## Core Rule
Spec first.
Domain model second.
Generated artifacts third.
Migration fourth.
Code last.

Do not let code implementation become the single source of truth.

## Source of Truth
Long-term product source of truth:
- docs/prd.md
- docs/user_flow.md
- docs/domain_model.yaml

Current change source of truth:
- specs/active/<feature>/proposal.md
- specs/active/<feature>/design.md
- specs/active/<feature>/tasks.md

Historical change records:
- specs/archive/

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

## Product Initialization
For initial project setup, create/update in order:
1. docs/prd.md
2. docs/user_flow.md
3. docs/domain_model.yaml
4. generated/*
5. migrations/001_init.sql

Do not create specs/active unless requested.

## Feature Addition & Modification
Follow: skills/feature-change.md

Workflow:
1. Create or update specs/active/<feature>/
2. Update docs/prd.md if product goals change
3. Update docs/user_flow.md if user flows change
4. Update docs/domain_model.yaml if data model changes
5. Regenerate auto-generated files if needed
6. Add new migration if database schema changes
7. Implement backend and frontend code
8. Conduct review per skills/code-review.md

## Skill Loading
Load **only the required skill** for current task:
- Feature change: skills/feature-change.md
- Domain model change: skills/domain-model-change.md
- API change: skills/api-change.md
- DB migration: skills/db-migration.md
- Frontend work: skills/frontend-implementation.md
- Backend work: skills/backend-implementation.md
- Code review: skills/code-review.md

Do not load all skills unless explicitly told.

## Safety Rules
- Never commit secrets
- Never hardcode API keys
- Never delete migration files unless instructed
- Never modify archived specs unless instructed
- Always validate external inputs
- Always verify resource ownership for user data

## Final Output Format
Conclude all implementation tasks with the following items:
- Changed files
- Specs updated
- Generated files updated
- Migrations added
- Tests/checks run
- Risks / TODOs