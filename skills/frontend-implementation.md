# Skill: Frontend Implementation

Use this skill when implementing frontend pages, components, client-side state, API clients, or UI behavior.

## Purpose

Ensure frontend work follows user flows, uses generated types, matches API contracts, and handles real application states.

## Required Context

Before coding frontend, read:

1. `AGENTS.md`
2. `docs/user_flow.md`
3. `docs/domain_model.yaml`
4. `generated/openapi.yaml`
5. `generated/types.ts`
6. Active spec under `specs/active/<feature>/`, if feature work
7. Figma design, screenshot, or UI instructions, if available

## Priority Order

When conflicts occur:

```text
User Flow > API Contract > Generated Types > Figma Visuals > Local Component Preference
```

Figma defines how it looks.  
`user_flow.md` defines how it behaves.  
`openapi.yaml` and `types.ts` define what data exists.

## Core Rules

1. Do not invent API response shapes.
2. Use `generated/types.ts` for data types.
3. Do not hardcode mock data in final implementation.
4. Do not put backend business rules in UI components.
5. Every page must handle loading, empty, error, and success states.
6. Every user action should map to `docs/user_flow.md` or active spec.
7. Do not create UI flows that conflict with specs.
8. Keep components small and readable.
9. Prefer explicit state names.
10. Do not hide API errors silently.

## Page State Requirements

Every data-driven page should handle:

```text
loading
empty
error
success
unauthorized / forbidden, if relevant
```

Example:

```tsx
if (isLoading) return <LoadingState />;
if (error) return <ErrorState error={error} />;
if (!data || data.items.length === 0) return <EmptyState />;
return <SuccessView data={data} />;
```

## API Client Rules

API clients must match `generated/openapi.yaml`.

Recommended structure:

```text
frontend/
  lib/
    api/
      episodes.ts
      collections.ts
  features/
    episodes/
    collections/
  components/
  pages/ or app/
```

Do not spread raw `fetch` calls everywhere. Prefer a small API layer.

## Type Rules

Use generated types:

```ts
import type { Episode, Transcript, Summary } from "@/generated/types";
```

Avoid duplicate handwritten versions:

```ts
// Bad
interface MyEpisode {
  id: string;
  title: string;
}
```

unless it is a UI-specific view model.

If creating a view model, name it clearly:

```ts
type EpisodeCardViewModel = {
  id: string;
  title: string;
  subtitle: string;
};
```

## UI Component Rules

Components should be:

- Small
- Named clearly
- Mostly presentational when possible
- Separated from API fetching when reasonable

Prefer:

```text
EpisodeDetailPage
EpisodeSummaryPanel
TranscriptViewer
TaskStatusBadge
```

Avoid:

```text
BigComponent
DataStuff
MainThing
```

## Form Rules

Forms should include:

- Validation
- Disabled state during submission
- Error display
- Success behavior
- Clear submit action

## Figma Implementation Rules

When using Figma:

1. Match layout and visual hierarchy.
2. Preserve user flow from `user_flow.md`.
3. Do not create fake data structures just to match the design.
4. If Figma lacks error/empty/loading states, add reasonable ones.
5. Reuse components where appropriate.

## Common Mistakes

Avoid:

- Building static pages that do not call real APIs
- Hardcoding fake IDs
- Creating frontend-only fields not in types
- Ignoring API errors
- Treating Figma as product logic
- Putting permission assumptions only in UI
- Adding new user flows without updating `docs/user_flow.md`

## Implementation Workflow

1. Read active spec.
2. Read user flow.
3. Read OpenAPI and generated types.
4. Identify required pages/components.
5. Implement API client if needed.
6. Implement page states.
7. Implement components.
8. Wire interactions.
9. Remove mock data.
10. Run frontend checks if available.

## Final Checklist

- [ ] Matches `docs/user_flow.md`
- [ ] Uses `generated/types.ts`
- [ ] API calls match `generated/openapi.yaml`
- [ ] No final mock data
- [ ] Loading state exists
- [ ] Empty state exists
- [ ] Error state exists
- [ ] Success state exists
- [ ] Permission/unauthorized state considered
- [ ] Figma matched where applicable
- [ ] Tests or manual verification done

## Final Response Format

```markdown
## Frontend Summary

### Pages / Components Changed

- ...

### API Client Changes

- ...

### States Implemented

- Loading:
- Empty:
- Error:
- Success:

### Types Used

- ...

### Tests / Checks

- ...

### Risks / TODOs

- ...
```
