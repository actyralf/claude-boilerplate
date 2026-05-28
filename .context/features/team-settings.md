# Team Settings

## Goals

- In the settings section of the team, an admin should be able to change/edit the team name.
- Non-admin members see the team name read-only.

## Scope

- **API + Web + Mobile** (full stack)
- Out of scope: sport, location, admin role management, deleting the team, leaving the team. Settings screen only ships the name field for now — the placeholders for the rest stay as future work.

## API

- New endpoint: `PATCH /teams/:id` — body `{ name: string }`, returns the updated `Team`.
- Authorization: admin/owner only. Non-admin members get a silent 404 (matches the `createEvent` pattern in `apps/api/src/features/events/service.ts:255`).
- Validation: shared `UpdateTeamRequestSchema = { name: TeamNameSchema }` in `packages/validation/src/teams.ts`.
- **Schema change**: tighten `TeamNameSchema` max length from 60 → **30 characters** (applies to both create and update — one consistent rule).
- Tests in `apps/api/src/features/teams/__tests__/`:
  - admin can update name → 200 + updated team
  - non-admin cannot → 404
  - non-member cannot → 404
  - invalid name (empty / >30 chars / whitespace-only) → 400
  - name is trimmed before persisting

## Shared

- `packages/validation/src/teams.ts` — add `UpdateTeamRequestSchema` + `UpdateTeamRequest` type; lower `TeamNameSchema` max to 30.
- `packages/api-client/src/teams.ts` — add `updateTeam(id, body)` method.

## Web

- Path: `apps/web/src/app/(app)/team/[teamId]/settings/page.tsx` (replace placeholder).
- Admin gate uses `useMembers(teamId)` + `self.role` (same pattern as `events/page.tsx:22`).
- UX: **inline edit**
  - Default: team name shown as a label with an "Edit" affordance (pencil icon or "Edit" button).
  - On edit: name becomes an `<input>` with **Save** + **Cancel** buttons.
  - Save is disabled while the field equals the current name or fails Zod validation; shows a loading state during the mutation.
  - Cancel restores the original name and exits edit mode.
- React Hook Form + `zodResolver(UpdateTeamRequestSchema)`.
- **Optimistic update**: `useMutation` updates the team cache immediately; on error revert + surface the message inline below the input (mirrors the opt-in/withdraw error surfacing).
- Non-admin: read-only label, no Edit affordance.

## Mobile

- Path: `apps/mobile/src/app/team/[teamId]/settings.tsx` (replace placeholder).
- Same admin gate and same inline-edit UX as web.
- React Hook Form + `zodResolver(UpdateTeamRequestSchema)`.
- Optimistic update + revert; error surfaces inline.
- Non-admin: read-only label.

## Notes

- No realtime broadcast — other members pick up the new name on next refetch / navigation (TanStack Query invalidation).
- Lowering `TeamNameSchema.max` from 60 → 30 is a deliberate behavior change. Existing teams in the DB with longer names still read fine; only future create/update writes are gated. If any production data violates the new bound, surface it as a follow-up — this feature does not include a backfill.
- Affected workspaces: `api`, `web`, `mobile`, `validation`, `api-client`.
