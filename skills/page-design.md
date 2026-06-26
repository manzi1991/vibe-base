# Skill: Page Design

Use this skill when designing a page, writing a Figma/v0 prompt, or planning frontend UI.

## Goal

Create a page that is:

- clear
- modern
- minimal
- usable
- easy to implement
- based on real data

Default style:

```text
modern SaaS
content-first
clean typography
neutral background
subtle borders
generous spacing
low visual noise
```

## Load Only What You Need

Before designing, read relevant files only:

- `docs/user_flow.md`
- `docs/domain_model.yaml`
- `generated/types.ts`, if available
- `generated/openapi.yaml`, if API is involved
- `specs/active/<feature>/`, if feature work

## Priority

```text
User Flow > API Contract > Generated Types > Visual Design
```

Do not invent product behavior or data fields for visual convenience.

## Page Rules

1. One page should have one main task.
2. Every page needs one clear primary action.
3. Use real fields from `types.ts`, `domain_model.yaml`, or `openapi.yaml`.
4. Every data page must include:
   - loading
   - empty
   - error
   - success
5. Keep MVP UI simple. Avoid fake analytics, dashboard clutter, and excessive decoration.
6. Button text should describe the action.

Good button labels:

```text
Start transcription
Generate summary
Retry task
Copy share link
View transcript
```

Bad labels:

```text
Submit
Process
Execute
Do it
```

## Output: Page Design

When asked to design a page, use:

```markdown
## Page Design: <Page Name>

### Goal

...

### Primary Action

...

### Data Used

| UI Element | Source |
|---|---|

### Layout

...

### Components

- ...

### States

- Loading:
- Empty:
- Error:
- Success:

### Copy

- Primary button:
- Empty state:
- Error message:

### Implementation Notes

- ...
```

## Output: UI Generator Prompt

When asked for a Figma/v0/Lovable/Bolt prompt, use:

```markdown
Design a modern, minimal, high-trust SaaS page.

Product:
...

Page:
...

User goal:
...

Primary action:
...

Data to display:
...

Layout:
...

Components:
...

Required states:
- Loading
- Empty
- Error
- Success

Visual direction:
- content-first
- clean typography
- subtle borders
- generous spacing
- minimal color
- no fake analytics
- no dashboard clutter

Constraints:
- Follow the user flow
- Do not invent product features
- Do not invent data fields
- Make it easy to implement in React
```

## If Implementing

When implementing the page:

1. Use `generated/types.ts`
2. Follow `generated/openapi.yaml`
3. Implement loading / empty / error / success
4. Do not leave mock data in final code
5. Do not add new product behavior
6. Do not add new fields without updating `docs/domain_model.yaml`

## Final Check

- [ ] Page goal is clear
- [ ] Primary action is clear
- [ ] User flow is respected
- [ ] Data fields are real
- [ ] Loading / empty / error / success are covered
- [ ] No fake features
- [ ] Easy to implement
