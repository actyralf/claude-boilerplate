# Feature: Create Events (Web)

## Goals

Admins should be able to create events in the "Events" tab of a team (API already exists).
On the "Events" tab, all future events are listed (closest on top).
You should see:

- Name of the Event
- Date
- Duration
- Min/Max players
- Number of players who already opted in (tiny avatars + a number, similar to: [Zoom event example](./img/zoom-event-demo.png))
- Number of players on the waitlist
- You should be able to open the event and see the full list of participants
- An opt-in (or join) button if you did not opt-in yet
- An indication that you already opted in and a link to revoke (not as prominent as the button)

## Resolved design (from `/feature discuss`)

### Participant data — API extension

The current `EventDto` only carries counts (`goingCount`, `waitlistCount`, `callerStatus`).
That's enough for the count badges but not for the avatar stack or the detail-page list.

- **Extend `GET /teams/:teamId/events/:eventId`** to return
  `event` plus `participants: ParticipantDto[]` where
  `ParticipantDto = { userId, firstName, lastName, status, optedInAt }`,
  sorted by `optedInAt` asc. `waitlisted` entries follow `going` entries in
  presentation order; sorting by status then `optedInAt` keeps the waitlist
  position stable.
- **Add `goingPreview: ParticipantPreviewDto[]` to `EventDto`** (cap 5 entries)
  where `ParticipantPreviewDto = { userId, firstName, lastName }`. Computed
  alongside the existing `groupBy` in `enrichEvents` with a single batched
  `findMany`. Drives the list-card avatar stack.
- New Zod schemas in `packages/validation/src/events.ts`; new client wrapper
  not needed (the response just grows).
- Tests in `apps/api/src/features/events/__tests__/events.test.ts` extended
  to cover (a) preview cap at 5, (b) preview is `going`-only, (c) detail
  response includes all participants in stable order.

### Past events — deferred

Out of scope for v1. The list shows only **future** events (`startsAt >= now`)
sorted ascending. The API's existing default window includes the last 90 days;
the web filters them out client-side until there's something meaningful to
show on past events (results, attendance, stats).

### Cancel event — deferred to a follow-up

The spec asks for admin cancel, but we're holding it back so we can think
about whether it should be a hard delete or a soft cancel (`cancelledAt` +
notification fan-out). Tracked as a follow-up feature; no cancel affordance
ships in v1.

### Edit, series management — deferred

Single-event edit and whole-series edit/delete are not in v1. The detail
page is read-only beyond the opt-in/withdraw actions.

### Create form

- **Modal dialog** on the Events tab — matches `CreateTeamDialog` shape.
  Admin-only "Create event" button at the top of the list opens it.
- Fields:
  - `title` (required, 2–120 chars)
  - `startsAt` — single native `<input type="datetime-local">`, interpreted
    as local TZ, converted to ISO/UTC before sending.
  - `durationMinutes` — number input, default `90`, 1–1440.
  - `minParticipants` (optional, ≥1)
  - `maxParticipants` (optional, ≥1, must be ≥ min)
  - `optInDeadline` (optional, datetime-local) — only when **not** a series.
  - "Make this a series" toggle:
    - When on: `frequency` (`daily`|`weekly`|`monthly`), `interval` (default 1),
      `count` (1–52), `optInLeadHours` (optional, ≥0).
    - When on: `optInDeadline` field is hidden (the API rejects mixing the two).
- Validates client-side via the existing Zod schemas; surfaces field-level
  errors. On submit failure, maps API error codes (`validation_error`,
  `forbidden`) to inline messages.
- On success: close the dialog, invalidate the events query — the user sees
  the new event(s) at the top of the Upcoming list.

### Detail page

- New route `/team/[teamId]/events/[eventId]` reusing the existing team
  layout.
- Shows: title, date+time formatted in user's locale, duration, min/max,
  opt-in counts, optInDeadline (if present), "part of series" hint if
  `seriesId` is set.
- Participant list split into two sub-lists — **Going** (`going`) and
  **Waitlist** (`waitlisted`) — with avatars + per-team display names
  (using `resolveTeamDisplayNames` against the cached members list so the
  same disambiguation rules apply as elsewhere).
- Opt-in action:
  - `callerStatus === null` → primary "Join event" button (disabled past
    the opt-in deadline / event start, with explanation text).
  - `callerStatus === 'going'` → muted "You're in" indicator + small
    secondary "Withdraw" link.
  - `callerStatus === 'waitlisted'` → "You're on the waitlist" indicator +
    "Leave waitlist" link.
  - `callerStatus === 'cancelled'` → primary "Rejoin" button.
- Optimistic update for opt-in / withdraw: bump count locally, snap back
  on error.

### Query layer

- `apps/web/src/lib/events/queries.ts` (new): `eventsKey(teamId)`,
  `eventKey(teamId, eventId)`, `useEvents(teamId)`, `useEvent(teamId, eventId)`,
  `useCreateEvent(teamId)`, `useOptIn(teamId, eventId)`,
  `useWithdraw(teamId, eventId)`. Mirrors `lib/teams/queries.ts` style.

### Components

- `apps/web/src/components/events/EventCard.tsx` (list-card with avatar stack)
- `apps/web/src/components/events/CreateEventDialog.tsx` (modal form)
- `apps/web/src/components/events/AvatarStack.tsx` (small stack helper —
  overlapping avatars + `+N` chip, reusing existing `Avatar`)
- Detail page lives at `apps/web/src/app/(app)/team/[teamId]/events/[eventId]/page.tsx`.

## Out of scope (explicit)

- Past events listing / archive
- Admin cancel
- Edit single event
- Series edit / delete
- Cancellation flow when `minParticipants` not met at deadline
- Push/email notifications for opt-ins or cancellations
