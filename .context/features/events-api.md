# Events API

## Goals

Create the API endpoints for managing events:

- Create a new event (single or series)
- Allow opt-in for an event until the optInDeadline (all team members)
- Delete an event (or a series) (admin only)
- Update an event (or a series) (admin only)

## Resolved design (`/feature discuss` — 2026-05-22)

API endpoints over the `Event` / `EventSeries` / `EventParticipation`
schema (Event data structure feature, now merged to `main`).

**In scope:** Express endpoints in a new `apps/api/src/features/events/`
feature folder (router / controller / service / errors, matching `auth/`
and `teams/`), the shared Zod schemas in `@teamshaker/validation`, the
typed `@teamshaker/api-client` wrappers, and API tests under
`apps/api/src/features/events/__tests__/`. **Out of scope:** web and
mobile UI — a later feature.

### Endpoints

All nested under `/teams/:teamId/...`, matching the teams feature. Admin
checks reuse `isAdminRole`; member checks reuse team membership.
Non-members get the existence-not-leaked 404, as elsewhere.

| Method + path | Who | Purpose |
| --- | --- | --- |
| `POST /teams/:teamId/events` | admin | Create a single event or a series |
| `GET /teams/:teamId/events` | member | List events (windowed) |
| `GET /teams/:teamId/events/:eventId` | member | One event |
| `PATCH /teams/:teamId/events/:eventId` | admin | Update one occurrence (decouples from series) |
| `DELETE /teams/:teamId/events/:eventId` | admin | Delete one event |
| `PATCH /teams/:teamId/event-series/:seriesId` | admin | Update a series (content fields) |
| `DELETE /teams/:teamId/event-series/:seriesId` | admin | Delete a whole series |
| `POST /teams/:teamId/events/:eventId/opt-in` | member | Opt in |
| `DELETE /teams/:teamId/events/:eventId/opt-in` | member | Withdraw opt-in |

### Create — single or series

Body discriminates on a `recurrence` field. Absent / null → single event;
present → series.

- **Single:** `{ title, startsAt, durationMinutes, minParticipants?,
  maxParticipants?, optInDeadline? }` — `optInDeadline` an absolute
  timestamp.
- **Series:** adds `recurrence: { frequency, interval, count }` and uses
  `optInLeadHours?` instead of an absolute deadline. Generation creates
  `count` `Event` rows from `startsAt`, each spaced `interval` ×
  `frequency`, all sharing the content fields, all linked to a new
  `EventSeries`. Each occurrence's `optInDeadline` is computed as
  `startsAt − optInLeadHours` (null if `optInLeadHours` omitted).
  `EventSeries.until` is set to the last occurrence's `startsAt`.
- `count` is capped at **52**; a request above that is rejected (400).

### Opt-in

- Caller must be a team member. Allowed while opt-in is open: `now <
  optInDeadline` if set, otherwise `now < startsAt`.
- Status: `maxParticipants` null → `going`. Otherwise `going` if the
  current `going` count is below `maxParticipants`, else `waitlisted`.
- Upsert on the `(eventId, userId)` key: re-opting-in after a previous
  `cancelled` row flips it back and resets `optedInAt` to now (back of the
  waitlist queue). An already-active opt-in returns 409.

### Withdraw

- Caller's participation row → `cancelled` (row kept for history).
- If the caller was `going`, `maxParticipants` is set, and waitlisted
  participants exist, promote the earliest-`optedInAt` waitlisted player
  to `going` — in a transaction. A waitlisted caller withdrawing promotes
  no-one.
- No notification on promotion this feature (deferred).

### List + get

- `GET …/events` default window: `startsAt >= now() − 3 months` (all
  future + last 3 months). `from` / `to` ISO query params override it.
  Ordered by `startsAt` ascending.
- Every event row (list and single) carries `goingCount`,
  `waitlistCount`, and `callerStatus` (the caller's own participation
  status, or `null`).

### Update + delete

- **Single occurrence** (`PATCH …/events/:eventId`): updates content
  fields. If the event has a `seriesId`, the update **decouples** it —
  `seriesId → null`, it becomes a standalone event.
- **Series** (`PATCH …/event-series/:seriesId`): updates content fields
  only — title, `durationMinutes`, min/max participants, opt-in lead —
  propagated to every still-linked occurrence (decoupled occurrences,
  `seriesId = null`, are naturally excluded). The recurrence cadence
  (`frequency` / `interval` / `count`) is immutable; to change it, delete
  and recreate.
- **Delete single** removes one `Event` (participations cascade).
  **Delete series** removes the `EventSeries`; linked occurrences cascade,
  decoupled occurrences survive.

### `minParticipants`

Informational this feature — stored and returned, but nothing enforces
it. A later feature adds the deadline-driven cancellation flow: when the
`optInDeadline` passes and `minParticipants` is unmet, a cancellation flow
starts.

### Decisions recap

- Single-occurrence edit decouples it from its series (`seriesId → null`).
- Series length is a `count` param, capped at 52.
- No waitlist-promotion notification this feature.
- List/get endpoints embed `goingCount` / `waitlistCount` / `callerStatus`.
- Series update changes content fields only; the cadence is immutable.
- Series opt-in deadline is relative (`optInLeadHours`, computed per
  occurrence); single events take an absolute `optInDeadline`.
