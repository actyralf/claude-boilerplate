# Feature: Tidy-up (post-create-team)

## Goals

Address code-quality nits surfaced during the `/feature review` of the
Create Team feature. None are blockers, but they accumulate quickly if
left in place.

### 1. Generalize `AuthError` → shared `ApiError`

`apps/api/src/features/teams/errors.ts` reuses the `AuthError` class for
non-auth errors (`validation_error`, `not_found`). It works because the
global error handler at `apps/api/src/app.ts` catches any `AuthError`
and the `ErrorCodeSchema` was extended with `not_found`, but the name
is misleading now that it's thrown across domains.

**Decision (2026-05-08 discuss):** rename to `ApiError`, place at
`apps/api/src/errors.ts` (top-level — no new `lib/` directory for a
single file).

- Move + rename: `apps/api/src/features/auth/errors.ts` AuthError →
  `apps/api/src/errors.ts` ApiError.
- Update the import in `apps/api/src/app.ts` and the `instanceof`
  check in the global error handler.
- Update `apps/api/src/features/auth/errors.ts` (auth-domain factory
  stays where it is, just imports `ApiError`) and
  `apps/api/src/features/teams/errors.ts` (teams factory stays, just
  imports `ApiError`).
- Verify no other files import `AuthError` by name.

### 2. De-duplicate `teamInitials`

`apps/web/src/lib/teams/initials.ts` and
`apps/mobile/src/lib/teams/initials.ts` are byte-for-byte identical
pure utility code.

**Decision (2026-05-08 discuss):** create a new
`@teamshaker/utils` workspace package as the home for cross-platform
pure helpers. Architecturally cleanest; keeps `validation` strictly
about schemas.

- Add `packages/utils/` with `package.json` (name `@teamshaker/utils`,
  `private: true`, workspace-style `main`/`types` exports — match
  the existing `packages/validation` setup), `tsconfig.json`,
  `src/index.ts`.
- Move `teamInitials` into `packages/utils/src/teams.ts` (or directly
  `src/initials.ts` — pick the simpler one if there's only one
  helper); re-export from `src/index.ts`.
- Add `@teamshaker/utils` to the workspace dependency lists for
  `apps/web` and `apps/mobile`.
- Replace both `lib/teams/initials.ts` files with imports from the
  new package, then delete the now-empty files.

### 3. Tighten `parseRole`

`apps/api/src/features/teams/service.ts:parseRole` silently coerces any
unexpected DB role string to `'member'`. Replace with `TeamRoleSchema`
parse so unknown values throw loudly — the schema is already imported
from `@teamshaker/validation`.

### 4. Replace 5ms `setTimeout` in teams test

`apps/api/src/features/teams/__tests__/teams.test.ts` uses
`await new Promise((r) => setTimeout(r, 5))` to keep `joinedAt`
deterministic for the list-ordering test. Replace with explicit
`joinedAt` seeding via `prisma.teamMember.update` (or a direct SQL
fixture) so the test can't flake on slow CI.

### 5. Web modal backdrop element

`apps/web/src/components/teams/CreateTeamDialog.tsx` uses a `<button>`
with `cursor-default border-0 p-0` as the backdrop. Functional but
unusual — replace with `<div role="presentation" onClick={onClose} />`
(or move the click handler onto the outer dialog wrapper). The Esc
handler already exists, so we don't lose keyboard close.

### 6. Backdrop color token

The two `CreateTeamDialog` backdrops have already drifted:
- web `bg-pitch-900/40` → `#1c2517` (brand olive-green) at 40% alpha
- mobile `rgba(0,0,0,0.4)` → pure black at 40% alpha

Same conceptual element, two different colors across platforms.
Add a `bg-overlay` semantic token to
`packages/design-system/src/tokens.css` (Tailwind v4 `@theme` block)
and `packages/design-system/src/tokens.ts` (TS tree for mobile),
then switch both dialogs to it.

- Pick one source of truth for the value. `pitch-900` (the web side)
  is the brand-aligned choice; mobile's pure-black is incidental.
- Light + dark mode: both can use the same alpha-on-pitch since
  pitch-900 is dark in both schemes. If we want the dim to be
  heavier in light mode, we can encode that in the dark override
  later — out of scope here.

### 7. Button pointer cursor (web)

`apps/web/src/components/ui/Button.tsx` doesn't set a cursor.
Tailwind v4 no longer applies `cursor: pointer` to `<button>` by
default, so buttons currently show the arrow cursor on hover.

- Add `cursor-pointer` to the `button` cva base classes.
- Disabled state already has `disabled:pointer-events-none`, so the
  cursor will be suppressed there for free — no extra rule needed.
- Mobile is unaffected (no cursors on RN).

## Notes

- Source: `/feature review` on `feature/create-team` (2026-05-08).
- Each goal is independent — separate commits per goal per the
  ai-interaction workflow.
- Out of scope: any new functionality, refactors of files not listed
  above.
