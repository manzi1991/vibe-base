# Skill: Page Design

Use this skill when designing a page, writing a Figma/v0/Lovable/Bolt prompt, or planning frontend UI.

## Goal

Create a page that is:

- clear
- modern
- minimal
- usable
- easy to implement
- based on real data
- aligned with the project design system, if one exists

Default fallback style, used only when no `docs/design.md` exists:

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
- `docs/design.md`, if a design system exists
- `specs/active/<feature>/`, if feature work

Do not load unrelated skills unless asked.

## Priority

```text
User Flow > API Contract > Generated Types > Design System > Visual Design
```

Do not invent product behavior or data fields for visual convenience.

If `docs/design.md` exists, follow it as the visual style source of truth. Use its colors, typography, spacing, surface rules, component style, responsive behavior, and do/don't rules when relevant.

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
7. If `docs/design.md` exists, apply its visual tokens and component patterns instead of inventing a new style.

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

## Design System Usage

When `docs/design.md` exists, extract only the relevant parts for the current page:

- canvas/background
- primary color
- text colors
- typography
- spacing
- radius
- card/input/button styles
- page rhythm
- do/don't rules

Do not copy the entire design system into the answer. Apply it.

If the design system conflicts with user flow or real data, follow the user flow and real data first.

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

### Design System Applied

- Colors:
- Typography:
- Surfaces:
- Components:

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
Design a modern, high-trust SaaS page.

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
<Use docs/design.md if present. Mention the key visual traits only.>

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
3. Follow `docs/design.md` if present
4. Implement loading / empty / error / success
5. Do not leave mock data in final code
6. Do not add new product behavior
7. Do not add new fields without updating `docs/domain_model.yaml`

## Final Check

- [ ] Page goal is clear
- [ ] Primary action is clear
- [ ] User flow is respected
- [ ] Data fields are real
- [ ] Design system is followed if present
- [ ] Loading / empty / error / success are covered
- [ ] No fake features
- [ ] Easy to implement
