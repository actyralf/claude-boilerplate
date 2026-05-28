# Feature History

## Team Settings — completed 2026-05-28

### What has been done

First feature on the team Settings tab: admins (owner or admin role)
can now rename their team via an inline edit. The settings screens on
web (`apps/web/src/app/(app)/team/[teamId]/settings/page.tsx`) and
mobile (`apps/mobile/app/team/[teamId]/settings.tsx`) replaced their
placeholder cards with a label-and-Edit affordance that swaps to an
input plus Save/Cancel when the admin taps Edit. Non-admins see the
same screen but without the Edit affordance — the name is read-only.

On the API side a new `PATCH /teams/:id` route ships in the existing
teams feature module. It runs through a new
`UpdateTeamRequestSchema` (just `{ name: TeamNameSchema }`), then a
service-layer `updateTeam(teamId, callerUserId, name)` that loads the
team plus the caller's membership in parallel, returns `null` for
non-admins or non-members (the controller maps that to a 404 — the
same existence-not-leaked pattern as `createEvent` and the other
admin-only team routes), and otherwise writes via Prisma and returns
the `TeamDto` with the caller's role attached. Nine new endpoint
tests cover owner success, admin (non-owner) success, non-admin
member 404, non-member 404, unknown-team 404, empty/whitespace/long
400, trimming, and unauthenticated 401 — the existing teams test
file now sits at the bottom of a 134-test suite, all green.

Shared plumbing: `packages/validation` exposes
`UpdateTeamRequestSchema`/`UpdateTeamRequest` and tightens
`TeamNameSchema.max` from 60 → 30 (applies to both create and update —
one consistent rule for team names everywhere). `packages/api-client`
gains `updateTeam({ accessToken, teamId, name })`. The two web/mobile
`useUpdateTeam` hooks mirror each other: a TanStack Query mutation
with `onMutate` writing the optimistic team-cache update, `onError`
restoring the previous snapshot from the mutation context, and
`onSuccess` setting the canonical response and invalidating the teams
list. Errors surface inline below the input via the existing
`ErrorResponse` reader pattern. Verified end-to-end in the browser:
register → create team → settings → Edit → rename → Save updates the
layout heading and read-only view, reload persists the new name,
empty/short input shows the validation message and Save stays
disabled, Cancel restores cleanly.

### Notable decisions / known gaps

- **TeamNameSchema tightened, not extended.** Lowered the max from 60
  to 30 instead of adding a separate "update" rule. One schema, one
  bound — also applied to create, on the assumption that existing
  teams with longer names are rare and a future backfill (not in
  scope here) can address them if needed.
- **Web uses react-hook-form + zodResolver; mobile uses local state +
  safeParse.** The spec called for RHF on both, but mobile's
  existing `CreateTeamDialog` already does the manual pattern for
  single-field forms and pulling RHF in for one field would have been
  ceremony. Kept consistent with the local convention.
- **Optimistic update writes to `teamKey(teamId)` only.** The layout
  reads from `useTeam(teamId)` (same key) and the teams list is
  invalidated on success — that's enough for the rename to propagate
  to the heading + cards without an extra network round-trip.
- **Mobile Edit affordance is text-only** ("Edit"), not the pencil
  icon used on web. The mobile `Button` wraps children in a `<Text>`
  so a `<View>`/icon inside crashes RN. Text-only matches the
  existing mobile Button usages and keeps the affordance readable.
- **Deferred (mirrors the discuss-step decisions):** sport, location,
  delete team, leave team, admin role management, realtime broadcast
  of name changes to other connected members. The existing "Leave
  team" placeholder button on the settings card is left wired to
  nothing — same shape as before this feature.
- **Orphaned `create-events-mobile.md` left untracked.** That spec
  was loaded into `current-feature.md` once before this feature
  preempted it; the file on disk preserves the spec for a future
  `/feature load create-events-mobile`.

## Create Events (Web) — completed 2026-05-23

### What has been done

Web UI on top of the already-shipped Events API. Admins can now create
events from the team's "Events" tab via a modal — title, datetime-local
date+time (local-TZ → UTC ISO on submit), duration, optional min/max
participants, optional opt-in deadline, and a "Make this a series"
toggle that swaps in `frequency` / `interval` / `count` (cap 52 via the
shared `MAX_SERIES_COUNT`) / `optInLeadHours`. The form is focus-trapped,
escape-closes, and runs the request through `CreateEventRequestSchema`
as a server-shape sanity check before send.

The Events tab itself lists future-only events soonest first (the API
returns the past-90-days window; the client filters past entries out
until there's something meaningful to show on them). Each `EventCard`
shows date · time + duration · player range · opt-in cutoff · an
`AvatarStack` of up to five going-participants (24px chips, overlapping
with `-space-x-1.5`, `+N` overflow chip) · waitlist count, plus a
muted "You're in" / "on waitlist" hint when the caller has opted in.
The whole card is the link to the detail page.

The detail page at `/team/[teamId]/events/[eventId]` renders the event
header, an `OptInControl` whose surface flips per `callerStatus`
(primary "Join event" / "Rejoin event" button when out, "✓ You're in"
+ Withdraw link, "You're on the waitlist" + Leave waitlist link, plus
a closed-cutoff message past the deadline), and a Going / Waitlist
split list. Participant rows use the same `resolveTeamDisplayNames`
disambiguation the Members tab uses (with a graceful fallback to raw
name fields when the members cache is cold, e.g. deep-link).

A new query layer at `apps/web/src/lib/events/queries.ts` exposes
`useEvents`, `useEvent`, `useCreateEvent`, `useOptIn`, `useWithdraw`.
Opt-in / withdraw optimistically patch both the detail and list caches
(via a small `patchEventInCaches` helper), snapshot the previous detail
for rollback on error, and on success invalidate both caches so the
server's actual `going` vs `waitlisted` decision wins. Failed mutations
surface the API's own `error.message` verbatim under the action button
via a small `ErrorLine` — so e.g. an `opt_in_closed` reads as the
server worded it instead of silently snapping back.

The API gained two additions to support all this in one round-trip per
page: `EventDto.goingPreview` (max 5 `{userId, firstName, lastName}`,
ordered by `optedInAt` asc, computed inside `enrichEvents` via one
batched `findMany` joined to User and sliced per-event in memory) for
the list-card avatar stack, and a `participants[]` array on the
single-event detail response (going-first then waitlisted, each by
`optedInAt` asc) for the Going / Waitlist split. Three new behavioural
tests pin these down — participant ordering on detail, preview cap at
five, preview excludes waitlisted — bringing the API suite to 124/124.

### Notable decisions / known gaps

- `enrichEvents` pulls every going-participation row for the listed
  events, then slices `GOING_PREVIEW_MAX` per event in memory. Prisma
  has no native top-N-per-group; this trades a `LATERAL JOIN` raw query
  for simplicity, bounded by team-size × page-size. Fine at hobby-sports
  scale; revisit if a team ever has hundreds of members on a busy
  schedule.
- Optimistic opt-in / withdraw guesses `going` vs `waitlisted` from
  cached counts so the UI doesn't flicker; the server is the source of
  truth and a subsequent invalidation reconciles. The rollback path
  only snapshots the detail cache — the list cache is invalidated on
  error instead — which is acceptable because the list page is rarely
  mounted while the user is interacting with the detail page.
- Past events: explicitly out of scope for v1. The API still returns
  them (default 90-day window); the client filters by `Date.now()` at
  fetch time. When something meaningful (results, attendance, stats)
  exists to render, a "Past" toggle/section can be added without API
  changes.
- Cancel event: explicitly deferred to a follow-up so we can decide
  hard-delete vs. soft-cancel (with notification fan-out) separately.
  Spec listed cancel as a goal; deferring was decided in `/feature
  discuss`.
- Edit single event and series edit/delete are deferred. The API
  already supports both (`PATCH /events/:id` and the series endpoints),
  so this is purely a web-UI gap.
- Min-not-met cancellation flow is deferred. `minParticipants` is
  collected by the form but no automation acts on it yet.
- Notifications: no push / email side effects on opt-in or create. The
  API's `notifications` module is wired for team-application accept
  only.
- AvatarStack chips have `title=` tooltips but no per-chip `aria-label`,
  so screen readers read only the initials. Acceptable for v1; full
  names are still available on the Going list of the detail page.

## Validation errors module — completed 2026-05-23

### What has been done

Pure refactor: the cross-cutting error schemas — `ErrorCodeSchema`,
`ErrorCode`, `ErrorResponseSchema`, `ErrorResponse` — moved out of
`packages/validation/src/auth.ts`, where they'd been placed during the
original auth feature, into a dedicated
`packages/validation/src/errors.ts`. The enum had been extended by every
feature since (Create Team's `not_found`; Join a Team's
`already_member`, `application_pending`, `application_decided`;
Events API's `opt_in_closed`, `already_opted_in`), so its home alongside
auth-specific request/response shapes was actively misleading.

The package's `index.ts` already wildcard-re-exports each module, so
adding `export * from './errors'` made the move transparent to every
consumer. The only known concrete consumer of `ErrorCode` —
`apps/api/src/errors.ts`, which types `ApiError.code` — imports from the
package root and didn't need to change. One atomic commit; 121/121
tests still pass; lint and build clean across `@teamshaker/validation`,
`@teamshaker/api`, and `@teamshaker/api-client`.

### Notable decisions / known gaps

- **Smallest possible change.** One new file, one removed block in
  `auth.ts`, one extra export in `index.ts`. No call-site touched.
- **The errors module is consumer-agnostic** — it holds the *schema*
  and the *response shape*, not the construction helpers. The
  per-feature factories (`teamErrors`, `eventErrors`, `errors` in
  `auth/errors.ts`) stay where they are — they're feature-local, not
  cross-cutting.
- **No new tests.** Pure refactor over a re-exported public surface;
  existing tests guard against regression and all 121 still pass.

## Events API — completed 2026-05-23

### What has been done

Nine endpoints under `/teams/:teamId/...` over the `Event` /
`EventSeries` / `EventParticipation` schema from the previous feature.
Implementation followed the established `apps/api/src/features/<feature>/`
shape — router / controller / service / errors mirroring `auth/` and
`teams/` — across three ladder-stacked commits (validation schemas →
API feature + tests → api-client wrappers), each one builds on its own.

**Create.** `POST /teams/:teamId/events` accepts a single discriminated
body: omit `recurrence` for a one-shot event with an absolute
`optInDeadline`; include `recurrence: { frequency, interval, count }`
for a series, with the deadline expressed as a relative
`optInLeadHours` (computed per occurrence at generation). The
"generation step" the schema feature deferred lives here — an
`EventSeries` row is created in the same nested-create as the `count`
concrete `Event` rows (capped at 52 per request), each spaced
`interval × frequency`. `EventSeries.until` is set to the last
occurrence's `startsAt` as a cheap "runs until" cache. The response is
one shape for both modes — `{ series: EventSeriesDto | null, events:
EventDto[] }` — so the api-client and clients only handle one case.

**Read.** `GET /teams/:teamId/events` and `GET .../events/:eventId` are
member-readable and **enriched in two batched queries**:
`prisma.eventParticipation.groupBy({ by: ['eventId','status'] })`
resolves `goingCount` and `waitlistCount` for the whole page in one
round-trip, plus a single `findMany` for the caller's own status across
the page. List default window is `startsAt >= now − 90 days`; `from`
and `to` ISO query params override it; results are ordered by
`startsAt` ascending.

**Update + delete.** `PATCH .../events/:eventId` updates content fields
on one occurrence and **unconditionally decouples** it from its series
(`series: { disconnect: true }` — a no-op when `seriesId` is already
null, the same path covers both cases). `PATCH
.../event-series/:seriesId` applies content fields to every still-linked
occurrence via `updateMany` inside a transaction; if `optInLeadHours`
changes, each linked occurrence's absolute `optInDeadline` is
recomputed in the same transaction. The recurrence cadence
(`frequency` / `interval` / `count`) is immutable. Both deletes lean on
the schema's `onDelete: Cascade` — deleting a series cascades to its
linked occurrences and their participations; decoupled occurrences
survive.

**Opt-in + withdraw.** `POST .../events/:eventId/opt-in` gates on `now
< optInDeadline` (or `now < startsAt` when no deadline is set), counts
current `going` rows transactionally, and resolves to `going` or
`waitlisted` against `maxParticipants`. It's an upsert on the
`(eventId, userId)` composite key, so a previously-`cancelled` row is
re-activated and its `optedInAt` resets to now (back of the queue,
fair). Two 409s: `opt_in_closed` and `already_opted_in` (the latter
gates against an existing active row). `DELETE .../events/:eventId/opt-in`
flips the caller's status to `cancelled` and, in the same transaction,
promotes the earliest-`optedInAt` `waitlisted` participant to `going`
when the caller was `going` on a capped event. A waitlisted withdrawal
doesn't promote anyone. No notification on promotion this feature —
deferred at `/feature discuss`.

**Validation + api-client.** `packages/validation/src/events.ts`
carries the DTOs (`EventDto` with `goingCount` / `waitlistCount` /
`callerStatus` baked in, `EventSeriesDto`, `EventParticipationDto`),
the request/response shapes, and the `EventFrequency` /
`ParticipationStatus` enums. The create request uses three refines —
`min ≤ max`, reject `recurrence + optInDeadline`, require `recurrence`
for `optInLeadHours` — so misuses fail before reaching the service.
Update requests reject empty bodies. `ErrorCodeSchema` gained
`opt_in_closed` and `already_opted_in`. `packages/api-client/src/events.ts`
adds nine typed wrappers, each parsing through its response schema for
end-to-end type safety into web and mobile (those clients are deferred
to a separate feature).

**Tests.** 27 new behavioral tests in
`apps/api/src/features/events/__tests__/events.test.ts` covering the
create matrix (single, series, lead-hours computation, count cap,
recurrence + optInDeadline rejection, non-admin 404, 401), list
(ordering, 3-month window, `from` override, non-member 404), get
(single + 404), update single (decouples from series, empty-body
rejection, non-admin 404), update series (propagates to linked,
recomputes deadline, leaves decoupled alone), delete single (cascades
participations), delete series (linked cascade, decoupled survives),
opt-in (going/waitlisted/no-cap, deadline-passed, already-opted-in,
re-opt after cancel), and withdraw (going-promotes-earliest-waitlisted,
waitlisted-no-promotion, no-active-opt-in 404). Full suite: 121
passed (94 prior + 27 new), all three workspaces lint + build clean.

### Notable decisions / known gaps

- **Decouple-on-single-edit is unconditional.** Every `PATCH
  .../events/:eventId` sets `series: { disconnect: true }`. When the
  event is already standalone it's a no-op, so one code path covers
  both cases.
- **Opt-in race at the cap.** Two concurrent opt-ins that both read
  `goingCount < maxParticipants` inside the transaction can both
  resolve to `going`, exceeding the cap by 1. Same class as the
  documented Join-a-Team accept race — acceptable at hobby-sports
  scale; tight fix is an atomic `updateMany`-with-status-filter,
  queued for a follow-up.
- **Withdraw uses a pre-transaction read.** `existing.status` is
  captured before `prisma.$transaction` and re-used inside it; two
  concurrent withdraws could both decide to promote, but the second's
  update just re-confirms the same already-promoted player. Harmless
  in practice.
- **Monthly recurrence overflow.** `setUTCMonth(d.getUTCMonth() + n)`
  follows JS standard behavior — Jan 31 + 1 month lands on Mar 3,
  not Feb 31. Acceptable; future polish if a calendar-aware path is
  ever wanted.
- **No `min ≤ max` cross-validation on update.** The create schema
  enforces it via a refine, but `PATCH /events/:id` and
  `PATCH /event-series/:id` see only the patch — they don't load the
  existing row to validate the resulting min/max. Minor polish.
- **`EventSeries.until` is informational.** Set to the last generated
  occurrence's `startsAt` at create time and not maintained after that
  — every series-wide query goes through the linked `Event` rows
  directly.
- **`enrichEvents` on a freshly-created event/series** does a needless
  groupBy over zero rows. Correct, trivially wasteful — kept for code
  symmetry.
- **Cross-cutting `ErrorCodeSchema` lives in `auth.ts`.** Pre-existing
  organisational quirk (the create-team feature also extended it
  there). A small refactor to its own `errors.ts` file in the
  validation package would be cleaner but is out of scope here.
- **Test coverage is good, not exhaustive.** 401 and non-member-404
  coverage isn't replicated across every endpoint — the shared
  `loadAccess` helper is the actual contract, so confidence is high
  without per-endpoint repetition.
- **Out of scope (deferred):** web and mobile UI for events; the
  deadline-driven cancellation flow that consumes `minParticipants`
  once the opt-in deadline passes; waitlist-promotion notification
  (the dispatcher hook exists — same pattern as
  `application_accepted` — just not wired). All explicitly out of
  scope of this feature.

## Event data structure — completed 2026-05-22

### What has been done

Added the Prisma schema foundation for events and opt-ins — three new
models on `apps/api/prisma/schema.prisma`, the migration
`20260522180433_add_event_models`, and a regenerated client. The feature
is deliberately **schema-only**: no API routes, services, validation
schemas, or UI. It lays the data structure that a later event-creation
feature builds on.

Recurrence is modelled as "series + occurrences". `EventSeries` holds the
recurrence rule — `frequency` (`"daily" | "weekly" | "monthly"`, a
validated string rather than a Prisma enum), `interval` (default 1, so
weekly + interval 2 = fortnightly), and `until` (nullable DateTime, `null`
= open-ended). Every occurrence of a recurring event is its own concrete
`Event` row carrying a `seriesId`; a one-time event is simply an `Event`
with `seriesId = null` and no series row. This was chosen in
`/feature discuss` over a compute-occurrences-on-read rule and over a
parent/child `Event` scheme, so `Event` always means exactly one thing — a
concrete, opt-into-able occurrence. The rule-expansion logic (the
"generation step" that materialises occurrence rows from a series) is left
to a later API feature.

`Event` carries `title`, `startsAt` (a single DateTime instant),
`durationMinutes`, optional `minParticipants` / `maxParticipants`, optional
`optInDeadline`, plus `teamId` and `createdById`. Event content lives on
the `Event` row, not on `EventSeries`, so a single occurrence can later be
edited or cancelled independently. `EventParticipation` is a
composite-keyed join (`@@id([eventId, userId])` — one opt-in per member
per event) with a `status` string (`"going" | "waitlisted" | "cancelled"`,
default `"going"`) so a waitlist works once `maxParticipants` is reached
and cancellations keep history, plus an `optedInAt` timestamp for
first-come ordering.

All three models follow the existing schema's conventions: `cuid()` ids,
snake_case `@@map` (`event_series`, `events`, `event_participations`),
enum-like fields as validated strings (matching `TeamMember.role` /
`TeamApplication.status`). FK delete behaviour is Cascade on the
team / series / participation links and Restrict on `Event.createdBy`
(matching `Team.createdBy`). Back-relations were wired on `User`
(`createdEvents`, `eventParticipations`) and `Team` (`events`,
`eventSeries`). Lint, build, and the full 94-test suite all pass — the
change is additive so existing tests are unaffected.

### Notable decisions / known gaps

- **Recurrence = series + occurrences.** `EventSeries` holds the rule;
  each date is its own `Event`. The compute-on-read alternative was
  rejected because the chosen opt-in row is keyed by a concrete `eventId`,
  which requires occurrences to be real rows.
- **The "generation step" is deferred.** Expanding a series rule into
  `Event` rows — and its horizon (until-date vs. fixed count vs. rolling
  window) — belongs to the events API feature. This schema only holds the
  rule.
- **`updatedAt` on all three models.** In the existing schema only `User`
  has `updatedAt` (`Team`, `TeamMember`, etc. don't). Kept deliberately —
  events and opt-ins are mutable rows. A minor deviation from the
  prevailing pattern, surfaced at `/feature review` and accepted.
- **No `startsAt` index yet.** The events API will likely want
  `@@index([teamId, startsAt])` for "upcoming events" listings — add it
  with that feature, once query patterns are concrete.
- **`EventSeries` has no `createdById`.** The series row is minimal (rule
  + grouping); each generated `Event` carries its own creator.
- **No tests added.** Pure schema with no behavioral code, and the
  codebase has no schema-only test files. Behavioral coverage lands with
  the events API. The migration applying + the build typechecking the
  regenerated client is the verification here.
- **`frequency` / `status` are unconstrained strings** (no DB CHECK).
  Valid values will be enforced by Zod schemas in a later feature, the
  same pattern as `TeamRoleSchema` / `TeamApplicationStatusSchema`.

## Invite team members — mobile — completed 2026-05-14

### What has been done

Ported the web "Invite team members" UX (shipped earlier the same day)
to the native Expo app. The mobile Members tab now matches the web
treatment shape-for-shape, with a couple of mobile-native touches
(haptics, full-screen Modal). Six commits, each independently
bisectable.

**Inline Invite row.** The big always-on Share Card on the Members tab
was replaced with a single line: an `INVITE` eyebrow followed by two
text-link triggers (Copy link / Show QR), built on a new
`apps/mobile/src/components/ui/LinkButton.tsx` primitive (Pressable +
icon + muted label). Copy uses `expo-clipboard`, fires
`Haptics.selectionAsync()` on success (added the `expo-haptics`
dependency via `expo install`), and flips the label to "Copied!" for
2 seconds. Show QR opens the new dialog.

**`ShareTeamDialog` mobile component.** Full-screen RN `Modal`
(`presentationStyle="fullScreen"`, `animationType="slide"`) with the
Teamshaker mark + "Join us at Teamshaker" tagline + team name + a
300px QR code, centered in the remaining space below the header. The
mark is rendered via inline SVG XML + `SvgXml` from `react-native-svg`,
matching the existing `Wordmark.tsx` pattern — no Metro/native build
changes needed. Closes via X button or hardware back. The Modal
contents are wrapped in their own `SafeAreaProvider` because RN Modals
render in a separate native window and don't inherit the root
provider's insets — without that wrapper, the close X overlapped the
dynamic island on notched devices.

**Pending applications, on demand only.** The Pending Applications
card is now rendered only when `applications.length > 0`, with a
warm-toned border, warm-coloured eyebrow, and a count pill — matching
the web treatment.

**Smaller cleanups.** Removed the redundant `Members / Roster` section
header from the mobile Members tab (the tab navigator already says
"Members"). Removed the disabled "Join with code" button from the
mobile `(tabs)/teams.tsx` since the underlying flow doesn't exist
yet. Tightened the default `Card` padding from `p-6` (24px) to `p-4`
(16px) — applies to every mobile screen using `Card` and gives card
content meaningful breathing room on phone widths.

A latent bug surfaced during iteration: the Members tab read `teamId`
via `useLocalSearchParams`, which only returns the current route's
params — but `[teamId]` is on the parent `[teamId]/_layout.tsx`
segment, so the local hook returned `undefined`. Switched to
`useGlobalSearchParams` to resolve params from any ancestor segment.
This convention should apply to any future tab child that needs
`teamId`.

### Notable decisions / known gaps

- **Inline SVG for the logo.** Matches the existing `Wordmark.tsx`
  approach. No SVG-as-asset pipeline (`react-native-svg-transformer`)
  is introduced; the SVG markup lives as a template literal in
  `ShareTeamDialog.tsx`.
- **`SafeAreaProvider` wrapping the Modal.** A specific React Native
  quirk worth remembering: a single `SafeAreaProvider` at the app
  root does not reach into Modals presented as separate native
  windows. Each Modal that needs safe-area awareness must wrap its
  contents in its own provider.
- **Mobile-tab teamId convention.** Use `useGlobalSearchParams`, not
  `useLocalSearchParams`, in tab children of `[teamId]/_layout.tsx`.
  Currently only Members reads `teamId`; chat/events/settings are
  placeholders.
- **No simulator screenshots committed.** Verified live in the iOS
  Simulator during iteration; no design assets versioned.
- **Card padding change is global.** Every screen using `Card`
  inherits `p-4` now. No regressions noticed across the app, but
  worth eyeballing in case a specific screen wanted the older
  spacing.
- **Mobile-native parity is structural, not visual-by-pixel.** Web
  uses `border-2 border-warm/40` on the warm-bordered Pending card;
  mobile applies the same Tailwind classes via NativeWind, which
  resolves the warm token from the same CSS variables.

## Refactor Join a Team — completed 2026-05-14

### What has been done

The team Members tab and the team-share affordance were rebuilt around
a smaller, calmer footprint on web. The original "Share" Card had
become a permanent, attention-grabbing block on a page admins visit
often after the team is set up — six commits replaced it with a much
subtler treatment and added a proper full-screen QR experience for
phone-sized viewports.

**Invite row instead of a card.** The Members tab now opens with a
single inline `INVITE` row containing two text-link buttons (Copy
link / Show QR), built on a new `LinkButton` primitive added
alongside the existing `Button` (the existing `primary`/`ghost`
variants were both too prominent for this use). Copy keeps the 2-second
"Copied!" feedback. Clicking "Show QR" opens a new
`ShareTeamDialog` that mirrors the `CreateTeamDialog` overlay
pattern: centered ~448px (`max-w-md`) dialog at `md+` with a 360px
QR that fills the wrap so the visible padding around the QR matches
the modal's left/right/bottom padding (32px each); below `md` it
goes full-screen with the Teamshaker mark + "Join us at Teamshaker"
tagline above the team name and a 300px QR.

**Pending applications, on demand only.** The Pending Applications
card now renders only when `applications.length > 0`, and when it
does, it uses a warm-toned border (`border-warm/40`), a warm-coloured
eyebrow, and a count pill — making it obvious there's something to
attend to without competing for attention when there isn't.

**Smaller cleanups.** Removed the redundant `Members / Roster`
section header (the tab navigation already says "Members"), and
removed the disabled "Join with code" button on `/teams` since the
underlying flow doesn't exist yet. Also fixed two visual bugs
discovered during iteration: a Chromium quirk where `fixed inset-0`
left a 20px gap at the bottom of the dialog (resolved with an
explicit `min-h-screen` and a comment explaining why), and a
short-viewport overlap where the previously absolute-positioned
mobile header would collide with the centered QR (resolved by
returning the mobile layout to flow with `flex-1` on the QR row).

The native Expo app was scoped out: an initial commit mirroring the
web changes on mobile was reverted after the user clarified that
"mobile" in this feature meant the responsive web view, not the
native client. The mobile Members tab remains untouched.

### Notable decisions / known gaps

- **No shared UI package for the dialog.** Each app keeps its own
  modal primitives; `ShareTeamDialog` lives next to its only caller
  (`apps/web/src/components/teams/`) following the
  `CreateTeamDialog` precedent. No `Sheet`/`Modal` design-system
  primitive yet — that's a separate design-system feature.
- **`LinkButton` is a new primitive.** Lives in
  `apps/web/src/components/ui/LinkButton.tsx`. Reusable across the
  app — anywhere a subtle text-link button is wanted alongside an
  eyebrow label.
- **QR sizes are hardcoded twice (300 mobile, 360 desktop).**
  `react-qr-code` takes a numeric `size` prop, so the responsive
  switch is two `<QRCode>` instances behind `md:hidden` /
  `hidden md:block`. Acceptable trade-off for this single use site.
- **`min-h-screen` workaround on the dialog.** Without it Chromium
  leaves a 20px exposed strip at the bottom of `fixed inset-0` flex
  containers, breaking the overlay coverage. There's an inline
  comment explaining the why so future maintainers don't strip it.
- **Mobile QR is centered in the area below the header, not in the
  full viewport.** Earlier iteration tried absolute positioning to
  achieve true viewport-centering, but that overlaps the header on
  short viewports. Flow layout was the correct trade-off.
- **Screenshots saved at the repo root during Playwright debugging
  were cleaned up before the polish commit.** Going forward, save
  screenshots inside `.playwright-mcp/` (gitignored).

## Join a Team — completed 2026-05-11

### What has been done

End-to-end team-join flow shipped across API, web, and mobile, plus
the one-time architectural extension to the notification service that
made payload-carrying notifications possible. Thirteen commits, each
independently bisectable.

The mental-model correction in `/feature discuss` collapsed a layer
from the original spec: there is no `TeamInvite` entity. The team
detail page *is* the invite — `/teams/:id/join` is a stable,
predictable URL anyone can share. Admins don't create invites; they
accept applications.

**Notification dispatcher payload extension.** `sendNotification` is
now `sendNotification<T>(userId, type, ...payload?)` with typed
payload per notification type via a new `NotificationPayloads`
interface. Types whose payload is `undefined` are callable with two
args (no behavior change for the existing welcome caller); types
with a payload are callable with three. The variadic tuple drops the
payload arg cleanly for undefined-payload types. After this one-time
tax, two new notifications landed: `application_received` (to the
team owner; payload `{ teamName, applicantEmail }`) and
`application_accepted` (to the applicant; payload `{ teamName }`),
each with a React Email template sharing the existing `<EmailLayout>`.

**Multi-admin model.** `TeamRoleSchema` in `@teamshaker/validation`
widened from `'owner' | 'member'` to add `'admin'`. New `isAdminRole`
helper exported alongside, used by every admin-check path on the API.
Symmetric admin rules: both `'owner'` and `'admin'` count as admin
for accept/reject and share visibility; any admin can grant or revoke
admin (including self-demotion); the owner row is immutable as the
structural fallback against rogue-admin coup. No data migration —
the underlying column is a String, `'admin'` is just an additional
allowed value.

**Data model.** New `TeamApplication` table with `(teamId, status)`
and `(userId)` indexes. No `@@unique([teamId, userId])` — multiple
rows allowed so rejection history is preserved and re-applying after
rejection works naturally. App-layer guard prevents duplicate
pending rows. Cascade on team/user deletion; SetNull on the decider
FK so a deleted admin doesn't take historical accept/reject records.

**API endpoints (6 new).** `GET /teams/:id/join-info` returns the
team summary + the caller's `membership` and `latestApplication`
(any logged-in user; non-members get a 200 — the whole point of the
route). `POST /teams/:id/applications` creates a pending row and
fires `application_received` to the owner; 409s on already-member
and already-pending. `GET /teams/:id/applications?status=pending`
and `PATCH /teams/:id/applications/:appId` are admin-only and use
the existence-not-leaked 404 pattern for non-admins; accept inserts
a `TeamMember` row in a transaction and fires `application_accepted`;
reject is silent. `GET /teams/:id/members` returns members with
roles + email (joined from User), sorted by `joinedAt`. `PATCH
/teams/:id/members/:userId` enforces the multi-admin rules above.

**api-client.** Six typed wrappers (`getJoinInfo`, `applyToTeam`,
`listApplications`, `decideApplication`, `listMembers`,
`updateMemberRole`), each parsing through its response schema for
end-to-end type safety into the clients.

**Web.** New `/teams/[teamId]/join` route inside the `(app)` group
shows three terminal states based on `useJoinInfo`: already a
member, application pending, or apply button (with re-apply after
rejection working since the API preserves history). The team
detail's Members tab was rebuilt with three cards: Share (copy
link + QR via `react-qr-code`, admin-only), Pending applications
(accept/skip, admin-only), Current members (with role badges and
admin-only action menus). `NEXT_PUBLIC_WEB_BASE_URL` added to
`.env.example` for the QR target.

**Web auth-redirect plumbing.** Bug surfaced post-spec: the `(app)`
group's `RouteGuard` redirected to `/login` without preserving the
target URL, so logged-out users following a join link lost their
destination. Fixed by capturing `pathname` + `window.location.search`
in the guard and setting `?next=...`. Both `/login` and `/register`
now honor `?next=` and cross-link to each other with the param
preserved, so toggling between sign-in and sign-up doesn't drop the
destination. Shared `nextRedirect.ts` helper holds `safeNextOrHome`
+ `nextQuerySuffix` so the two pages stay in sync.

**Mobile.** Mirror feature surface: new `/teams/[teamId]/join`
route, Members tab rebuilt with the same three cards, QR rendered
via `react-native-qrcode-svg`, copy via `expo-clipboard` (both
installed via `expo install` per project rule).
`EXPO_PUBLIC_WEB_BASE_URL` documented; QR encodes the *web* URL
(universal/deep links to land in the mobile app are deferred).

**Tests.** API suite at completion: 85 tests passing (was 53
pre-branch). New coverage spans every endpoint and every multi-admin
authorization edge: admin promotes/revokes (symmetric), owner-row
immutability (403), self-demotion, same-role no-op, unknown target,
invalid role values, accept inserts TeamMember + fires correct
notification with correct payload, reject is silent, decide-twice
409, re-apply after rejection works.

**Tooling housekeeping.** `db:reset` script lost `--skip-seed` since
the flag was removed in Prisma 7 — fixed in passing. New `lint +
build + test on each affected workspace` step in the `/feature start`
and `/feature complete` skill flow (landed earlier on main, separately
from this branch).

### Notable decisions / known gaps

- **Mental model correction.** The original spec implied admin-created
  invite links with tokens / expiry / single-use semantics. The
  user's clarification mid-discuss collapsed that to a stable URL —
  one fewer entity, one fewer migration, one fewer endpoint surface.
  Cleaner end result.
- **Mobile auth gate doesn't preserve `?next=`.** v1 doesn't ship
  universal/deep links, so a logged-out mobile user opening a join
  URL inside the app isn't a realistic flow. Web's RouteGuard does
  preserve `next`; the QR target is the web URL regardless. Mobile
  guard parity becomes load-bearing the moment universal-links land
  (own feature).
- **`application_received` goes to the owner only, not all admins.**
  Multi-admin fan-out is a follow-up. The accept flow itself works
  for any admin already.
- **Rejection is silent.** No `application_rejected` notification
  type — the applicant sees their rejected status on the join page
  if they re-visit.
- **Self-demotion UX is jarring.** Admin clicking "Remove admin
  rights" on themselves succeeds, but the Share + Pending Applications
  cards disappear mid-interaction. Queued for the polish follow-up.
- **Accept-race condition.** The `application.status !== 'pending'`
  guard in `decideApplication` runs outside the transaction; two
  admins racing to accept the same row can both pass it. Real-world
  impact is tiny at hobby-sports scale; queued for the polish
  follow-up with the recommended `updateMany`-with-status-filter fix.
- **No "your applications" view** for applicants across teams.
  Deferred to the polish follow-up.
- **Share-card URL display wraps awkwardly on narrow screens.**
  Polish follow-up.
- **Admin sees applicant's raw email** in the Pending Applications
  list. Only identifier we have. Deferred to a future "user profile"
  feature once display names exist.
- **`getMembers` returns the full email list to every member.** Not
  a v1 leak (members already share a team context), but warrants a
  privacy pass once display names ship.
- **`react` / `react-dom` ship as production deps on `apps/api`** —
  unavoidable, React Email needs them for SSR rendering. Same
  pattern as the notification-service feature.
- **Polish list captured** in `.context/features/refactor-invitations.md`
  for the next `/feature load` cycle.

## Notification Service — completed 2026-05-10

### What has been done

Pluggable notification infrastructure landed with one concrete trigger
(welcome email on signup) as the smoke test that proves the pipeline
end-to-end. v1 is the *system*, not the messages — every other
notification trigger lands as its own future feature.

Architecture lives at `apps/api/src/features/notifications/`. `channel.ts`
exports a typed `Channel<K>` interface paired with a `ChannelArgs` keyed
map (only `email` for v1). The registry stores channels by key with
their concrete typing — `getChannel('email')` returns a `Channel<'email'>`
whose `send` expects `{ to, subject, react }`. `channels/email.ts` wraps
the Resend SDK; if `RESEND_API_KEY` is unset, `send` short-circuits to
`console.info` so signup completes end-to-end in dev/test envs without
a Resend account. `EMAIL_FROM` defaults to `onboarding@resend.dev`
(Resend's pre-verified shared sender) so dev sends don't need a verified
domain.

`dispatch.ts` owns the per-(type, channel) renderer table and the
single `sendNotification(userId, type)` entry point. The dispatcher
fetches the user from Prisma, then for each channel configured for the
type, asks the preferences hook whether to send and dispatches via the
registry. Per-channel failures are caught and logged; a top-level
`try/catch` wraps the whole function so DB errors and programming bugs
also get swallowed. The function never throws — callers can `await` it
without their own `try/catch`. `preferences.ts` exposes
`userPrefersChannel(userId, type, channel) → true` as the no-op default;
the future preferences feature swaps that implementation without
touching dispatch.

Templates use a shared `<EmailLayout>` (dark pitch-900 hero band with
the Instrument Serif wordmark, paper-200 body, hairline footer) and
per-template body components. `WelcomeEmail` is the v1 template — short
brand-voice copy, no CTA (the user is already logged in after register;
no app URL env var was needed). It's exported both as a named export
(for the dispatcher) and a default export (so the React Email preview
server's discovery scan picks it up), with a `PreviewProps` static for
sensible placeholder data.

Wiring: `POST /auth/register`'s controller awaits
`sendNotification(user.id, 'welcome')` between `registerUser` and
`deliverIssuedTokens`. Registration latency increases by Resend's p50
(~200ms) for the synchronous send, which we accepted for v1 — the
moment a high-volume notification ships (chat, events) is the moment
to introduce a job queue.

Tests: 5 channel-registry unit tests, 3 dispatch tests using a stub
channel (recipient + subject + WelcomeEmail React element + missing-user
path + channel-failure path), 1 new auth integration test asserting
`sendNotification` was called with `(userId, 'welcome')` after a 201
register. The Resend SDK is mocked at the module level via
`vi.mock('resend', ...)` so no path can hit the network during
`pnpm test:api`. Full suite at completion: 53 passed.

Workflow: the React Email preview server is wired as
`pnpm --filter api email:dev` (port 3030). `react-email` and
`@react-email/ui` are dev-only deps so the preview boots without
`pnpm dlx` install prompts. Production deps gain `resend`,
`@react-email/components`, `react`, `react-dom`, and
`@teamshaker/design-system` (for inline brand tokens in templates).
The API tsconfig now declares `jsx: "react-jsx"` and adds `DOM` to
`lib` for React types.

### Notable decisions / known gaps

- **Pluggable from day one.** Channel registry, preferences hook, and
  per-(type, channel) renderer table all built upfront despite v1
  having one channel and one type. Each is in the "expensive to
  retrofit later" category where YAGNI is the wrong default —
  email-only with sync inline rendering would have been roughly half
  the code, but the email-verification, preferences, and SMS features
  all plug in cleanly now without refactoring callers.
- **No CTA primitive.** `EmailLayout` doesn't ship an `EmailButton`
  matching the `<Button variant="primary">` brand. `WelcomeEmail`
  doesn't need one. Extract `EmailButton.tsx` when the second
  template wants a CTA — by then we'll know what variants/sizes the
  real consumers need (YAGNI win).
- **No `notification_log` table.** Resend's dashboard provides
  delivery audit; idempotency isn't needed for a one-shot welcome.
  Add a DB log when a notification type lands that needs retry or
  dedupe (chat, events).
- **No queue / job runner.** Synchronous dispatch in v1 — the
  register handler awaits the email send. The queue arrives with the
  first high-volume notification.
- **Module-load env reads.** `channels/email.ts` reads
  `process.env.RESEND_API_KEY` at top level. Runtime env changes
  don't take effect; matters for tests only if they import
  `email.ts` directly. None currently do — `auth.test.ts` mocks the
  whole notifications module, `dispatch.test.ts` registers its own
  stub channel.
- **The architecture is additive, not literally "no core changes".**
  Adding a type adds one entry to the `definitions` table in
  `dispatch.ts`; adding a channel adds one key to `ChannelArgs` in
  `channel.ts`. One-line touches in core files — small, but not zero.
  The earlier spec wording overstated this; corrected in the spec.
- **Resend prereq is user-owned, non-blocking.** A verified domain and
  a real API key are what move us from `console.info` to actually
  delivered emails. Local dev and CI work without them.
- **`react` / `react-dom` ship as production deps** on a server-only
  API. Unavoidable — React Email needs them for SSR rendering.
  Standard pattern when an API renders templates server-side.
- **Auth-flow shape unchanged.** v1 doesn't introduce email
  verification; `POST /auth/register` still returns tokens
  immediately. Verification lands as its own feature when needed,
  using this service to send the verify email.

## Tidy-up (post-create-team) — completed 2026-05-09

### What has been done

Seven independent code-quality follow-ups from the Create Team
review, plus one bonus fix for a latent test-fixture regression
the previous PR missed. Each landed as its own commit so future
bisects stay clean.

**API (`refactor(api): rename AuthError to ApiError, move to
top-level`).** The class previously lived in
`apps/api/src/features/auth/errors.ts` but was being thrown for
non-auth domains (teams 404s, generic validation), so the name was
already misleading. Moved it to `apps/api/src/errors.ts`
(top-level — no new `lib/` folder for one file) and renamed to
`ApiError`. Auth and teams keep their domain-specific factories;
they now import the shared class instead of defining/aliasing one.
The auth feature index no longer re-exports the class — `app.ts`
imports `ApiError` directly. `instanceof` check in the global
error handler updated accordingly.

**API (`refactor(api): use TeamRoleSchema.parse in teams service`).**
`parseRole` previously coerced any unexpected DB role string to
`'member'`. Replaced the silent fallback with
`TeamRoleSchema.parse(raw)` — unknown values now throw and surface
as a 500 via the global handler instead of being masked.

**API (`test(api): seed joinedAt explicitly in list-ordering
test`).** The teams list-ordering test relied on
`await new Promise(r => setTimeout(r, 5))` between two `POST /teams`
calls to keep `joinedAt` deterministic. Replaced with explicit
`prisma.teamMember.update` calls that set fixed timestamps
(`2026-01-01T10:00:00Z` and `…01Z`), so the test can't flake on
fast or busy CI.

**API (`fix(api): clean teams in auth test beforeEach`).** Bonus
fix: the auth test's `beforeEach` only deleted refresh tokens and
users. After the Create Team feature added a `Restrict` FK from
`Team.createdById → User`, any team residue from concurrent test
files blocked `user.deleteMany()`. Added `teamMember.deleteMany`
+ `team.deleteMany` to the auth test cleanup, matching the teams
test order. Surfaced now because the create-team PR was validated
with `pnpm --filter api build` only, not the full test suite —
the workflow doc requires `pnpm test:api` and going forward we'll
honor that.

**Shared (`refactor: extract teamInitials into @teamshaker/utils
package`).** The 8-line `teamInitials` helper was duplicated
byte-for-byte in `apps/web/src/lib/teams/initials.ts` and the
mobile equivalent. Created a new `packages/utils/` workspace
package as the home for pure cross-platform helpers (validation
stays strictly about schemas, design-system stays about tokens).
Web and mobile both gained `@teamshaker/utils` as a workspace dep
and now import from there; the per-app files are deleted.

**Design system (`feat(design-system): add bg-overlay semantic
token`).** Web's `CreateTeamDialog` used `bg-pitch-900/40` (a
pitch-tinted dim) and mobile's used `rgba(0,0,0,0.40)` (pure
black) — same conceptual element, two visibly different colors.
Added a shared `--color-overlay` / `overlay` token (`pitch-900`
at 40% alpha) to `tokens.css`, `tokens.ts`, the mobile
`global.css`, and the mobile `tailwind.config.js`. Both dialogs
now use `bg-overlay`. Same value in light and dark schemes
because `pitch-900` reads dark in both — splitting it later if
light mode wants a heavier dim is a trivial follow-up.

**Web (`refactor(web): use div for CreateTeamDialog backdrop`).**
The backdrop was a `<button>` with `cursor-default border-0 p-0`
to neutralize button styling — odd shape for a click-anywhere
overlay. Swapped to `<div role="presentation" onClick={onClose}>`;
Esc-to-close was already wired up via the keydown listener.

**Web (`feat(web): add cursor-pointer to Button`).** Tailwind v4
dropped the implicit `cursor: pointer` on `<button>`, so buttons
were rendering with the default arrow cursor on hover. Added
`cursor-pointer` to the cva base classes. The existing
`disabled:pointer-events-none` suppresses the cursor on disabled
buttons for free.

### Notable decisions / known gaps

- **`ApiError` lives at top-level** (`apps/api/src/errors.ts`),
  not in a new `lib/` directory. Single cross-cutting concern; a
  directory for one file would be premature.
- **`@teamshaker/utils` was created over co-locating in
  `packages/validation/src/teams.ts`.** Validation stays strictly
  about Zod schemas; the new package is the right home for any
  future cross-platform pure helper. Cost was a `package.json`,
  `tsconfig.json`, and two workspace deps — small upfront price
  for a clean architectural seam.
- **`bg-overlay` ships the same value in light and dark.**
  Pitch-900 is dark in either scheme, so the dim reads correctly.
  We can branch the value later if light mode wants more
  contrast, but keeping a single value avoids designing in the
  dark for a hypothetical second consumer that doesn't exist yet.
- **Mobile dialog had `KeyboardAvoidingView` + inline backdrop
  styling**; only the backdrop swapped to `bg-overlay` via
  NativeWind. Other inline `style` blocks on the modal are
  positioning concerns and stayed inline.
- **Latent test-fixture bug from create-team** is the lesson
  captured: the `pnpm --filter api build` shortcut doesn't
  exercise FK behavior across test files, only `pnpm test:api`
  does. Going forward, API-touching features run the full test
  suite before we mark them done.

## Create Team — completed 2026-05-08

### What has been done

First end-to-end team primitive: data model, API, and a "New team"
modal on both clients that lands the user on the new team's detail
page.

The Prisma schema gained two models. `Team` (`apps/api/prisma/schema.prisma`)
holds `id` (`cuid()`), `name`, `createdAt`, `createdById`, with a
`Restrict` FK to `User` so a team can't orphan when a creator is
deleted. `TeamMember` is a join model with composite PK
`@@id([teamId, userId])`, `role` (defaulting to `'member'`), and
`joinedAt`. Both team→members and user→memberships have `Cascade`,
so deleting a team or user cleans up their memberships. Indexes on
`teams.createdById` and `team_members.userId` cover the list-by-user
read path. Migration: `20260506155418_add_teams`.

The API has a new feature folder at `apps/api/src/features/teams/`
with the router/controller/service/errors layout matching `auth/`.
`POST /teams` validates the body via `CreateTeamRequestSchema`
(trimmed, 2–60 chars), creates the team and the creator's
owner-role membership in a single Prisma `create` with a nested
`members.create`, returns the team DTO with `role: 'owner'`.
`GET /teams` lists teams for the caller via `prisma.teamMember.findMany`
with `include: { team: true }`, ordered by `joinedAt desc`.
`GET /teams/:id` does a `findUnique` on the composite key — non-members
get a 404, not a 403, so existence isn't leaked. All three routes are
behind `requireAuth`. The supertest suite covers the happy path,
whitespace trimming, duplicate-name allowed, length-bound rejections,
401 without token, member 200, non-member 404, and unknown id 404.

Shared validation (`packages/validation/src/teams.ts`) exports
`TeamNameSchema`, `TeamRoleSchema`, `TeamDtoSchema`,
`CreateTeamRequestSchema`, `TeamListResponseSchema`,
`TeamResponseSchema`. `ErrorCodeSchema` was extended with `not_found`
to cover the new 404. `packages/api-client/src/teams.ts` adds
`listTeams`, `getTeam`, `createTeam`, all parsing through the response
schemas.

Web and mobile each got a `CreateTeamDialog` and a `lib/teams/queries.ts`
with `useTeams` / `useTeam` / `useCreateTeam` (TanStack Query). On
successful create, the mutation invalidates the `['teams']` list key
and primes `['teams', id]` so the detail page renders without a flash.
Web's dialog uses RHF + `zodResolver`, mobile's hand-rolls
`TextInput` styling against the design tokens because there's no
shared mobile `Input` primitive yet. Both teams pages now render the
real team list (loading / error / empty / populated states), and both
team-detail layouts read the name from `useTeam` instead of the
placeholder lookup. The web layout also shows a "Not found" card when
the API returns 404. `placeholderTeams.ts` was deleted from both apps.

### Notable decisions / known gaps

- **`cuid()` over `UUID`** for `Team.id` — overrides the spec to match
  every other model in the schema.
- **`TeamMember` join model from day one** even though we only have
  single-user "teams" right now, so invitations land without a
  follow-up migration.
- **Duplicate team names are allowed** — no DB unique constraint, no
  service-side check.
- **`teamErrors` reuses the `AuthError` class** as a transport for
  any code/status because the global error handler at
  `apps/api/src/app.ts` keys on `instanceof AuthError`. The name is
  misleading now; flagged for rename to a generic `ApiError` in
  `.context/features/tidy-up.md`.
- **`teamInitials` is duplicated byte-for-byte** in
  `apps/web/src/lib/teams/initials.ts` and the mobile equivalent —
  also queued in `tidy-up.md`.
- **Test ordering uses a 5ms `setTimeout`** to keep `joinedAt`
  deterministic; flagged for replacement with explicit fixture
  seeding in `tidy-up.md`.
- **Out of scope / deferred**: invitations, leaving / removing
  members, renaming / deleting teams, team avatars, and any team
  metadata beyond `name + createdAt`. Detail-page tabs (chat /
  events / members / settings) remain placeholders.

## Web Nav Redesign — completed 2026-05-06

### What has been done

Brought the Home / Teams / Profile IA from the mobile redesign over to
the web app. The sidebar (`apps/web/src/components/nav/Sidebar.tsx`)
now shows three top-level items — Home (CalendarDays), Teams
(UsersRound), Profile (User, pinned to the bottom) — with the
wordmark linking to `/home`. Schedule is gone. The Teams nav item
stays highlighted when the user is anywhere under `/team/...`, via a
new `matchPrefixes` field on the nav-item shape so the sidebar's
`pathname.startsWith` check also matches the team-detail subtree.

`/play` was renamed to `/home` and `/schedule` was removed; the five
hard-coded `/play` redirects (root `app/page.tsx`, login + register
both on-mount and on-success) all point at `/home` now. The Home page
(`apps/web/src/app/(app)/home/page.tsx`) is a placeholder for the
future cross-team agenda — eyebrow + display heading + empty-state
card + the existing design-system dev link. The Teams page
(`apps/web/src/app/(app)/teams/page.tsx`) renders a list of team
cards using the same `TeamCardData` shape as mobile (id, name,
initials, latestMessage, unreadCount, nextEventHint), with two
placeholder teams (Pub Quiz, Soccer) and a Create / Join CTA pair at
the bottom.

Team detail lives inside the `(app)/` group so the sidebar persists —
deliberate web/mobile divergence: mobile pushes team detail above the
bottom bar (chat-app convention), web keeps the global nav visible
(Slack / WhatsApp Web convention).
`apps/web/src/app/(app)/team/[teamId]/layout.tsx` renders the team
header (Team eyebrow + display team name from the placeholder lookup,
404 if unknown) and a horizontal sub-tab bar above `{children}`.
Bare `/team/[teamId]` redirects to `chat`. The four sub-tabs (Chat,
Events, Members, Settings) live as separate routes with placeholder
content matching the mobile screens.

The sub-tab indicator
(`apps/web/src/components/teams/TeamSubTabs.tsx`) was iterated twice
during verification. First version used `border-b-2 -mb-px` to overlap
the parent's `border-b border-border`, which (a) triggered an implicit
`overflow-y: auto` because of the spec rule that one axis can't be
`visible` when another is `auto` (gave a phantom 1px vertical
scrollbar) and (b) once `overflow-y-clip` was added to fix the
scrollbar, the active indicator looked thin / cropped because the 1px
overlap was being clipped. Final version separates concerns: a faint
absolute hairline div (`bg-border` at the wrapper bottom) sits behind
the scrollable nav, and each active link renders an absolute
2px-tall accent span at `bottom-0` inset across the link. Hairline
shows through transparent space; accent renders on top under the
active tab. Matches the mobile material-top-tabs visual without the
overflow gymnastics.

### Notable decisions / known gaps

- Home and team-detail content are placeholders; real cross-team
  agenda data, RSVP, chat, event creation, invite flow, shake-teams,
  and notifications all land as separate features.
- Teams nav item stays active under `/team/...` via the new
  `matchPrefixes` mechanism; if we add more sibling routes that should
  share an active highlight (e.g. `/event/[id]`), the same pattern
  scales.
- Sub-tab bar uses `overflow-x-auto overflow-y-clip`; the explicit
  `overflow-y-clip` is the load-bearing piece — without it, the
  CSS-spec's auto-promotion of `overflow-y` to `auto` re-introduces
  the phantom scrollbar.
- Placeholder team data is duplicated in `apps/web/src/components/teams/placeholderTeams.ts`
  and `apps/mobile/src/data/placeholderTeams.ts`. Not worth extracting
  to a shared package for fixtures; it'll be replaced when API
  integration lands.
- The TeamCard's full-card `<Link>` uses `aria-label="Open {name}"`;
  inner content (name, message preview, next event) is plain text. If
  we add inner interactive children later, switch to a wrapper button
  + nested elements pattern.
- Verified manually via Playwright (registered a test user, navigated
  to `/team/soccer/chat`, inspected DOM rects + computed styles to
  confirm the scrollbar fix and indicator alignment).

## Web Login Form — completed 2026-05-06

### What has been done

Implemented web sign-in / sign-up with feature parity to the
just-shipped mobile login. Two top-level routes — `apps/web/src/app/login/page.tsx`
and `register/page.tsx` — sit outside the `(app)` route group so the
sidebar doesn't render. Each page composes a shared
`AuthShell` (`apps/web/src/components/auth/AuthShell.tsx`) that
serves two layouts off the `md` breakpoint: below `md` it mirrors
the mobile photo-hero (full-bleed `soccer-night.jpg`, 0.55 dark
wash, 4-stop bottom gradient, frosted card pinned to the bottom
with real CSS `backdrop-filter: blur(24px) saturate(140%)`); at `md+`
it renders the `LoginDesktop` two-column grid from the handoff
(`gridTemplateColumns: 'minmax(0, 1.05fr) minmax(0, 0.95fr)'`) with
photo + editorial moment left, cream `bg-paper-200` form panel
right, decorative pitch-marking SVG at 0.06 opacity, and a
"© 2026 Teamshaker" footer. The cream wordmark
(`/logo/teamshaker-logo-dark.svg`) sits top-left of the photo on
both layouts.

The form layer uses `react-hook-form` + zod against the existing
`LoginRequestSchema` / `RegisterRequestSchema` from
`@teamshaker/validation` — no new schemas. Errors render inline
after first submit and live-clear on edit
(`mode: 'onSubmit'`, `reValidateMode: 'onChange'`); a top-level
error band surfaces non-field failures (`invalid_credentials`,
`email_taken`, 500s, network errors) in brand voice. The `AuthInput`
primitive (`apps/web/src/components/auth/AuthInput.tsx`) handles the
default / `focus-within` (2px `turf-400`, no layout shift via padding
rebalance) / error (`safety-500`) / disabled states and ships the
eye-toggle on the password row. Submit buttons are accent pills with
`active:scale-[0.97]`, a `hover:-translate-y-px` lift, and the lime
glow shadow (`hover:shadow-[0_8px_24px_rgb(200_224_74/0.4)]`) per
the desktop handoff. "Forgot?" + Apple + Google all trip a
`window.alert(SOON)` (locked decision; OAuth and reset are deferred).

Auth plumbing lives at `apps/web/src/lib/auth/`. `AuthProvider.tsx`
mirrors the mobile shape — `{ user, accessToken, isLoading, login,
register, logout }` — using web semantics (cookie-based refresh,
CSRF double-submit on `/auth/refresh`). `csrf.ts` reads the
non-`HttpOnly` `csrf_token` cookie via `document.cookie` and the
provider echoes it on `/auth/refresh` and `/auth/logout`. Cold-start
hydration: if a CSRF cookie exists, attempt
`refreshWeb` → `getMe`; otherwise resolve unauth without ever hitting
the network. The provider is wired in `app/layout.tsx` next to the
existing `QueryProvider`. `app/page.tsx` was rewritten as a client
component that reads `useAuth` and emits a single
`router.replace('/login' | '/play')` to remove the previous static
`redirect('/play')` bounce. A `RouteGuard` client component wraps
`(app)/layout.tsx`'s contents, showing a centered spinner while
hydrating and redirecting to `/login` if no user. The login + register
pages bounce already-authed users to `/play` from their own
`useEffect`. Profile page (`(app)/profile/page.tsx`) now shows the
signed-in email and a `Sign out` ghost button that calls
`useAuth().logout()` then `router.replace('/login')`.

The auth surfaces opt out of system dark mode for the same reason as
mobile — the photo + cream-frosted-card composition is the brand
moment, and flipping both photo and card to dark collapses the
contrast. All flipping aliases (`text-fg`, `bg-bg-elevated`, etc.)
were swapped for raw stops (`text-pitch-900`, `bg-paper-100`,
`bg-turf-400`, `text-safety-700`, …). A `force-light` utility class
on the `AuthShell` wrappers sets `color-scheme: light` (so
browser-rendered controls — autofill on newer Chrome, scrollbars,
native pickers — render in light mode) and provides a
`:-webkit-autofill` box-shadow fallback that pins autofilled inputs
to `paper-100` / `pitch-900` on older WebKit/Chrome where
`color-scheme` alone isn't enough. The class is named for the
structural fact, not the autofill rule, so future light-locked
overrides accrete naturally under the same selector.

Dependencies added to `apps/web`: `react-hook-form`,
`@hookform/resolvers`, and `zod` (the package isn't a workspace
dep, so it's pulled in directly). No native modules; nothing for
mobile.

### Notable decisions / known gaps

- **Auth surfaces always-light.** Same `tone="photo"` carve-out as
  mobile. Implemented via raw color stops + a `force-light` class
  with `color-scheme: light` + `:-webkit-autofill` fallback. The
  rest of the app still flips with `prefers-color-scheme`.
- **Tab order preserved over visual order.** The desktop label row
  shows "Password" + "Forgot?" inline, but Forgot? sits *after* the
  password input in DOM (with absolute positioning to maintain the
  visual placement). Per WCAG 2.4.3, focus order is email → password
  → eye toggle → Forgot? → Sign in. ARIA can't reorder focus, and
  positive `tabindex` is an anti-pattern; DOM-reorder + CSS-position
  is the standard fix. A comment in `login/page.tsx` calls this out.
- **Browser autofill suppression** added in response to a screenshot
  of the Chrome blue highlight. Two-layer fix: `color-scheme: light`
  for newer browsers, `:-webkit-autofill` box-shadow trick for
  older WebKit/Chrome. The `transition: background-color 5000s`
  is the standard hack — Chrome animates the autofill bg removal,
  so a long transition keeps the override visually stable.
- **Desktop-only third headline line.** The `md+` editorial reads
  "Find a side. \n Shake the lineup. \n Play." per the handoff;
  the third line is hidden below `md` to mirror the mobile copy.
- **Sidebar dead `eslint-disable` comment** removed while in the
  area — pre-existing from the Web Navigation feature, flagged as
  unused after a Next.js ESLint config bump.
- **Out of scope (deferred — same as mobile):** forgot-password
  flow, Apple / Google OAuth (both render "Coming soon" alerts),
  remember-me (the desktop handoff has it; we drop for parity),
  email verification.
- **Skipped from the desktop handoff for mobile parity:** live-ticker
  pill, "EN · GBP" locale toggle, "Start a squad" outline pill in
  the top utility row, "Terms / Privacy / Help" footer link list,
  editorial body paragraph below H1.

## Mobile Login Form — completed 2026-05-06

### What has been done

Implemented the mobile sign-in entry point per the `LoginPhotoHero`
variant in `design/claude-handoff/login-forms/`, plus a sibling
register screen so new users can reach the app without an external
client. Both routes live outside `(tabs)`
(`apps/mobile/app/login.tsx`, `register.tsx`) and share a photo-hero
scaffold: full-bleed `soccer-night.jpg`, uniform 0.55 dark wash, a
4-stop bottom gradient for legibility, the cream wordmark top-left
(rendered inline via `react-native-svg` `SvgXml`), and an editorial
headline above a frosted form card. The card uses `expo-blur`
`BlurView` (RN has no `backdrop-filter`) with paper-100 @ 0.82 over
the blur, 28-radius, drop shadow.

The form layer uses `react-hook-form` + zod against the existing
`LoginRequestSchema` / `RegisterRequestSchema` from
`@teamshaker/validation` — no new schemas needed. Errors render
inline after first submit and live-clear on edit (`mode: 'onSubmit'`,
`reValidateMode: 'onChange'`). A top-level error band surfaces
non-field failures (network, 401, `email_taken`) in brand voice — no
"Oops!". The "Sign in" / "Create account" CTAs are accent pills with
`ArrowRight` and a `scale-[0.97] duration-120` press motion. "Forgot?"
and the Apple/Google social pills render per design and trip a
"Coming soon" alert (locked decision; OAuth and reset are out of
scope).

Auth plumbing lives in `apps/mobile/src/lib/auth/`:
`AuthProvider.tsx` exposes
`{ user, accessToken, isLoading, login, register, logout }`, and
`storage.ts` wraps `expo-secure-store` for the refresh token. On
mount the provider attempts a `/auth/refresh` → `/auth/me`
round-trip with the stored token; the route guard in
`app/_layout.tsx` shows an `ActivityIndicator` splash while that
resolves, then bounces unauthenticated users to `/login` and
authenticated users into `(tabs)`. `app/index.tsx` is auth-aware
— it reads `useAuth` and emits a single declarative `<Redirect>`,
so the boot path is one hop instead of routing through
`(tabs)/play` and bouncing.

Auth surfaces deliberately opt out of system dark mode. The photo +
cream-frosted-card composition is the brand moment, and the design's
intent doesn't carry over when both surfaces flip dark — the card
and the photo collapse to similar greens and lose contrast. Per the
`tone="photo"` carve-out in `CLAUDE.md`, the auth screens lock to
the light palette: flipping aliases (`text-fg`, `bg-bg-elevated`,
`bg-accent`, `text-warm-hover`, `text-fg-ondark`, …) were swapped
for raw stops (`text-pitch-900`, `bg-paper-100`, `bg-turf-400`,
`text-safety-700`, `text-paper-100`, …); the `BlurView` is hardcoded
to `tint="light"`. The rest of the app still flips normally with
the system.

A minimal `Profile` tab was added at
`apps/mobile/app/(tabs)/profile.tsx` so the smoke test could exit
via Sign-out — it shows the signed-in email and a `Sign out` button
that invokes `useAuth().logout()`. Adding the tab forced a
floating-tab-bar fix: with four tabs the inline labels overflowed,
and a `flex-grow` attempt at "label-only-on-active" introduced a
sibling-flex-basis bug that pushed Profile off-screen when Schedule
was selected. The bar is now icon-only across all states, with the
lime accent pill marking the active tab. Screen readers still
announce names via `accessibilityLabel`.

The new dependencies — `expo-blur`, `expo-secure-store`,
`expo-linear-gradient` — were installed via `expo install`;
`react-hook-form` + `@hookform/resolvers` are pure JS and went
through plain `pnpm add`. `expo-secure-store` registered itself as
an Expo config plugin in `app.json`. The
`design/claude-handoff/login-form/` folder was replaced upstream
with a new `login-forms/` folder containing both mobile and desktop
variants; the old folder is removed in this commit and the new one
is checked in.

### Notable decisions / known gaps

- **Auth screens are always-light.** Locked to light palette
  regardless of system scheme; documented inline in
  `PhotoHeroLayout.tsx` as the editorial counterpart to
  `tone="photo"`. The rest of the app still respects system dark
  mode.
- **Wordmark inlined as SVG XML.** Rendered via `react-native-svg`'s
  `SvgXml` rather than shipping a separate SVG asset; the Recoleta
  font stack was downgraded to `Georgia, serif` for the wordmark
  text since RN doesn't have Recoleta loaded. Avoids adding
  `react-native-svg-transformer`.
- **Focus border kept full-strength.** Handoff README specified
  `--turf-400` at 30% alpha, but `accent-ring` in the design system
  is full-strength turf. Went with `accent-ring` for usability and
  alignment with the token. The spec is documented drift — if the
  softer ring is wanted later, add an explicit token (e.g.
  `accent-ring-soft`); don't hardcode `rgba` in components.
- **AuthInput focus tracking bug fixed.** Initially `{...rest}` was
  spread *after* `onFocus`/`onBlur`, so RHF's `field.onBlur`
  overrode the local handler and the focus ring stuck on the
  previously-focused input. Spread now precedes the local handlers.
- **Out of scope (deferred):** forgot-password flow,
  Apple/Google OAuth (both render "Coming soon" alerts), remember-me
  (desktop-only in the handoff), email verification, web login. The
  desktop variant in the same handoff is a future feature.
- **`expo-doctor` reported pre-existing patch-version drift** on
  `expo`, `expo-router`, `expo-font`, `expo-status-bar`,
  `expo-linking`, `expo-constants`, `@expo/metro-runtime`. Not
  introduced by this feature; left untouched.

## Web Navigation — completed 2026-05-06

### What has been done

Added a sidebar navigation to the Next.js web app with three top-level
items — **Play**, **Teams**, **Schedule** — plus a **Profile** row pinned
to the bottom. Routes live under a new `app/(app)/` route group whose
`layout.tsx` owns the sidebar shell and pads the main content area
(`md:pl-64`). URL space is flat: `/play`, `/teams`, `/schedule`,
`/profile`. Root `/` is a server `redirect()` to `/play`, so the app
boots straight into product surface — parity with the mobile feature.
The previously-at-root `HealthScreen` moved to `/dev/health` and the
`design-system/` page moved to `/dev/design-system`; both render
outside the `(app)` group with no sidebar (same "dev scaffolding lives
outside the shell" pattern). The Play page links to
`/dev/design-system` via a small ghost text link.

The sidebar itself lives at
`apps/web/src/components/nav/Sidebar.tsx` — a single client component
using `usePathname()` for active-row detection. Surface is
`bg-bg-inverse` (dark pitch in light mode, cream in dark — flips
cleanly with `prefers-color-scheme`), the active row uses `bg-accent`
with `text-fg-onaccent` and `rounded-md`, and inactive rows use
`text-fg-oninverse` with `hover:bg-fg-oninverse/5
transition-colors duration-120`. Lucide icons map to the same
semantics as mobile: `Zap` (Play), `UsersRound` (Teams),
`CalendarDays` (Schedule), `User` (Profile), all 18px at
`strokeWidth={1.75}`. Labels are sentence-case in source, body
semibold.

The original spec called for a `font-display` "teamshaker" wordmark at
the top of the sidebar; mid-implementation we upgraded this to the
brand-mark SVG already shipped in `design/claude-handoff/login-form/
assets/logo/`. The component renders a `<picture>` element with a
`media="(prefers-color-scheme: dark)"` source, so the logo file swaps
between `teamshaker-logo-dark.svg` (cream wordmark, used on the dark
sidebar in light mode) and `teamshaker-logo.svg` (dark wordmark, used
when the sidebar flips to cream in dark mode). The two `*-logo*.svg`
files were copied into `apps/web/public/logo/` to be served as static
assets.

For narrow viewports (below `md:`) the sidebar collapses behind a
small hamburger button in the top-left of the page — `h-7 w-7`,
`rounded-sm`, no panel/shadow, just a hover surface. Tapping it slides
the sidebar in over a `bg-pitch-900/60` scrim (the one acceptable raw
color stop here — `bg-bg-inverse/60` would flip to a cream scrim
behind a cream sidebar in dark mode, which is wrong). Body scroll is
locked while the drawer is open via a `useEffect` that toggles
`document.body.style.overflow`. Closing happens on link tap, the
in-drawer X button, or scrim click. Both the hamburger and the X
button get `cursor-pointer` so the affordance matches the link
behavior in the rest of the nav.

Each tab gets a placeholder page with a `ts-eyebrow` + `ts-h1` +
`ts-lede` header and a single `Card` block; no real data wiring.

### Notable decisions / known gaps

- Routing pattern mirrors the mobile feature exactly: root redirects
  to Play, dev scaffolding lives at `/dev/*` outside the navigated
  shell. This keeps the two platforms' mental models aligned.
- Sidebar surface is `bg-bg-inverse` (dark pitch pill in light, cream
  in dark) — same call as the mobile floating tab bar, so both
  platforms invert the nav chrome relative to canvas.
- Wordmark replaced with brand SVG via `<picture>` + media-query
  source-swap. No JS needed; stays in step with the design system's
  `prefers-color-scheme` mechanism.
- Backdrop scrim uses a literal `bg-pitch-900/60` — documented in a
  code comment as the one accepted exception to the no-raw-stops rule
  (a semantic alias would invert wrong in dark mode).
- Body-scroll lock: simple `document.body.style.overflow = 'hidden'`
  toggle. Doesn't preserve scrollbar-gutter width; on desktop the
  drawer isn't shown so this isn't a layout-shift concern, but worth
  revisiting if we add a desktop modal pattern.
- The hamburger button uses `text-fg` and `hover:bg-bg-sunken`. Both
  flip with the scheme via the existing CSS-variable system. Position
  is `top-3 left-3` and the page header padding is `pt-16 md:pt-12`,
  giving ~16px clearance on mobile.
- Out of scope and deferred: real data fetching, "+" / create-game
  CTA, "Your squads" section, profile page contents beyond a
  placeholder, auth-gating / redirect rules.

## Mobile Navigation — completed 2026-05-04

### What has been done

Added a tab-based navigation to the Expo app with three top-level tabs —
**Play**, **Teams**, **Schedule** — under a new `(tabs)` route group at
`apps/mobile/app/(tabs)/`. URL space is flat: `/play`, `/teams`,
`/schedule`. Root `/` is a `<Redirect />` to `/(tabs)/play`, so the app
boots straight into product surface. The pre-existing design-system
demo screen was relocated from `app/index.tsx` to
`app/dev/design-system.tsx` (sibling Stack screen, no tab bar) and
remains reachable via a small ghost button at the bottom of the Play
screen.

The visual is a custom `FloatingTabBar` component
(`apps/mobile/src/components/nav/FloatingTabBar.tsx`) plugged into
Expo Router's `Tabs` via the `tabBar` render prop. Surface is
`bg-bg-inverse` (dark pitch pill in light mode, cream in dark — flips
cleanly with `prefers-color-scheme`), the active slot is a `bg-accent`
inner pill with `text-fg-onaccent`, and inactive slots use
`text-fg-oninverse` muted at 80% opacity. Icons are Lucide (`Zap`,
`UsersRound`, `CalendarDays`) at 20px / `strokeWidth={1.75}`. Labels
are sentence-case in source with `uppercase tracking-caps
font-body-semibold text-2xs` as the visual treatment. The bar floats
~16px above the home-indicator safe-area inset with 20px horizontal
margin, `rounded-pill`, `shadow-md`, and the standard
`active:scale-[0.97] duration-120` press motion.

The custom `tabBar` keeps Expo Router / React Navigation's per-tab
stack memory, `tabPress` events, deep-linking, and a11y roles intact —
we only own the rendering. The component's prop type is derived from
`Tabs` itself via
`Parameters<NonNullable<ComponentProps<typeof Tabs>['tabBar']>>[0]`,
so it does not import from `@react-navigation/bottom-tabs` and stays
inside the `expo-router` surface. Each of the three tab screens
renders a `font-display` title, a one-line body description, and a
single placeholder `Card`, with no real data wiring. `lucide-react-native`
+ `react-native-svg` were added via `expo install` to keep the
SDK 55 compatibility matrix.

### Notable decisions / known gaps

- Root `/` redirects to `/(tabs)/play` (rather than keeping the demo as
  the default route) — the spec named Play as home, and the demo is
  dev scaffolding, not product.
- Bar surface is `bg-bg-inverse`, not `bg-bg-elevated` — the reference
  mockup showed a high-contrast dark pill on a light canvas, and
  `bg-bg-inverse` is the only semantic that gives that shape and still
  inverts cleanly in dark mode.
- Tab bar component derives its props type from `expo-router`'s `Tabs`
  rather than importing `BottomTabBarProps` from
  `@react-navigation/bottom-tabs`. This avoids adding a direct
  dependency that's already a transitive of `expo-router`.
- Tab screens currently use `flex-1` layouts with a hard-coded `pb-32`
  on Play to clear the floating bar. Once tabs gain scrollable content
  we'll want a shared `tabBarOffset` constant (bar height + safe-area
  inset) wired into screen padding.
- `pointerEvents="box-none"` is set as a prop on the bar wrapper — it
  works on RN 0.83 but is the legacy API; modern RN prefers it on
  `style`. Cheap to update later.
- No active-pill slide animation; the active slot snaps. Matches the
  reference's static look and avoids a Reanimated dependency for what
  is otherwise a static visual.
- Out of scope and deferred: real data fetching for any tab, a "+" /
  create-game FAB, deep linking + push-notification routing, secondary
  Stack navigators within tabs, web sidebar nav.

## Auth API — completed 2026-05-04

### What has been done

Built the email/password authentication endpoints — `POST /auth/register`,
`POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`, and
`GET /auth/me` — under `apps/api/src/features/auth/`. Short-lived JWT
access tokens (15 min) for `Authorization: Bearer` use, paired with
opaque DB-backed refresh tokens (30 day, 32 random bytes, sha256-hashed
at rest) carried via `RefreshToken` Prisma model. Rotation on every
`/refresh` with reuse-detection: presenting a revoked token revokes the
entire family for that user (suspected token theft). Centralized error
envelope `{ error: { code, message } }` via a typed `AuthError` class
and an express error handler.

**Channel split.** The web vs mobile distinction is split across the
two pairs of endpoints by where the channel is *known*. On `/refresh`
and `/logout`, the server detects channel by presence: `refresh_token`
cookie → web, `refreshToken` body field → mobile, cookie wins if both
arrive (with one test pinning that rule). On `/register` and `/login`
there's no incoming refresh token to read, so the client declares
intent via `X-Client-Type: web|mobile`; web responses set the cookies,
mobile responses include `refreshToken` in the JSON body. CORS
`allowedHeaders` extended to permit `X-CSRF-Token` and `X-Client-Type`
for the future web preflight.

**Cookies.** Refresh cookie ships `HttpOnly; Secure; SameSite=Strict;
Path=/auth; Max-Age=30d`. The CSRF cookie is non-HttpOnly (JS reads it),
`SameSite=Strict; Path=/`. `Secure` is auto-disabled when
`NODE_ENV !== 'production'` so localhost works.

**CSRF.** Double-submit cookie pattern on `/auth/refresh` and
`/auth/logout` whenever the web flow is detected. Server compares the
`csrf_token` cookie against the `X-CSRF-Token` header with
`crypto.timingSafeEqual`. Mobile flow skips CSRF entirely (no cookie to
forge). New tokens are minted on every `login` and `refresh` so the
pair stays in lockstep with the rotated refresh token.

**Shared layer.** `packages/validation` gained `RegisterRequest`,
`LoginRequest`, `RefreshRequestBody`, `LogoutRequestBody`, `UserDto`,
`AuthResponse`, `MeResponse`, `ErrorCode`, `ErrorResponse` Zod schemas
(emails normalized to lowercase, password min 8 chars, no symbol-soup).
`packages/api-client` gained typed `register`, `login`, `refreshWeb`/
`refreshMobile`, `logoutWeb`/`logoutMobile`, `getMe` — split per channel
where the request shape diverges, unified where it doesn't. Web variants
default to `credentials: 'include'`.

**Feature-folder shape.** `apps/api/src/features/auth/` is split into
`config` (TTLs, secret resolution, cookie names), `tokens`
(JWT sign/verify, opaque-token gen + sha256, CSRF token gen + constant-
time compare), `cookies` (set/clear pair), `errors` (the `AuthError`
class plus a small factory map), `service` (registration, login,
refresh-with-rotation, logout, family-revocation), `middleware`
(`requireAuth` for bearer-authed routes, plus `readClientType`,
`readPresentedRefresh`, `verifyCsrfForWeb` helpers), `controller` (thin
HTTP handlers), `router` (route table). `index.ts` re-exports
`authRouter`, `requireAuth`, and `AuthError` so callers don't reach
into individual files. The `Express.Request` type is augmented with
`userId?: string` via the global `Express` namespace (the standard
`@types/express` augmentation slot — `express-serve-static-core` is
only a transitive dep here).

**Race-condition fix on registration.** The first cut did a
`findUnique` then `create`, which leaks a window where two concurrent
identical-email signups can both pass the find check. Tightened to a
`try/create` that catches Prisma's `P2002` unique-violation and
re-throws `errors.emailTaken()` — surfaced via a small structural
guard rather than `instanceof Prisma.PrismaClientKnownRequestError`,
since the class lives in `@prisma/client-runtime-utils` which isn't a
direct dep and TS doesn't narrow the `export import` re-export.

**Tests.** 29 supertest cases under `apps/api/src/__tests__/auth.test.ts`
covering all five endpoints and both channels: register success per
channel; duplicate email → 409; weak password / invalid email / missing
`X-Client-Type` → 400; login per channel + email casing normalization;
refresh rotation (mobile body + web cookie), missing/unknown token,
family-revocation on revoked-token reuse, CSRF missing/mismatch on web
→ 403, mobile-skips-CSRF, cookie-wins-when-both-present; logout cookie-
clearing + revocation + idempotent no-token case + CSRF on web; `/me`
with valid/missing/malformed/expired bearer.

**Tooling.** Added a sibling `apps/api/tsconfig.test.json` that extends
the build tsconfig and includes test files — fixed an IDE-only `Cannot
find name 'process'` issue without polluting the build output (the
build tsconfig still excludes `__tests__/`).

**Verified.** `pnpm test:api` 30/30 ✓ · `pnpm --filter api build` ✓ ·
`pnpm --filter api lint` ✓ · `pnpm -r typecheck` ✓.

**New deps.** `jsonwebtoken` + `@types/jsonwebtoken`, `cookie-parser`
+ `@types/cookie-parser`. `bcrypt` was already present.

**Schema.** New `RefreshToken` model with rotation-chain self-relation
(`replacedById`/`replaces`), unique index on `tokenHash`, regular index
on `userId`, and cascade-on-User-delete. Migration
`20260504124956_add_refresh_token`.

### Notable decisions / known gaps

- `requireAuth` lives in the auth feature (`features/auth/middleware.ts`)
  rather than a top-level `middleware/` folder. Reasoning: the auth
  feature owns the token format, secret config, and the
  `req.userId` augmentation; one-way imports from other features into
  auth are the right shape. A top-level `middleware/` tends to drift
  into a junk drawer.
- `JWT_ACCESS_SECRET` is required at runtime (no fallback). Dev `.env`
  carries `dev-secret-change-me`; production must inject a real secret
  via the deployment env. The test setup falls back to `test-secret`
  when not otherwise set.
- `apps/api/.env` is gitignored — the dev secret is not committed.
- Email-already-registered returns `409 email_taken` directly. We will
  revisit user-enumeration concerns when email verification lands.
- Out of scope (deferred to future features): email verification,
  password reset, "logout everywhere", login rate-limiting, account
  lockout, OAuth providers.
- The `X-Client-Type` header is client-asserted, not a security
  boundary — a malicious client can claim either value. That's fine
  here because the channel split only governs *response shape* (cookie
  vs body); both shapes contain the same tokens, and CSRF + cookie
  flags do the actual security work.

## Dark Theme — completed 2026-05-04

### What has been done

Added a system-preference-driven dark theme to the Teamshaker design
system. No manual toggle, no theme provider — the user's OS setting
wins on both platforms.

**Token strategy.** Extended `packages/design-system/src/tokens.css`
with a `@media (prefers-color-scheme: dark) { :root { ... } }` block
that overrides every flippable semantic alias. Tailwind v4 utilities
already resolve as `var(--color-bg)` etc., so flipping the variables
at runtime cascades through every utility — no `dark:` variants in
components. Same pattern in `apps/mobile/global.css`; NativeWind 4 +
react-native-css-interop pick up the indirection.

**Surface stack.** Light keeps the cream paper canvas; dark uses
pitch-900 canvas, lifted pitch-700 cards (third palette, not a pure
mirror), pitch-950 sunken sections, and paper-200 cream blocks for
`bg-inverse`. Borders flip from pitch-alpha (light) to cream-alpha
(dark). Drop shadows can't fall on dark, so dark mode swaps in
`inset 0 1px 0 rgb(255 255 255 / 0.04)` + outer drop. Status colors
unchanged in both schemes.

**Accents.** Introduced semantic aliases — `accent` /
`accent-hover` / `accent-press` / `accent-ring` and `warm` /
`warm-hover` — so components stop hardcoding `turf-400` /
`safety-500`. Light keeps the brand signatures; dark steps to dimmer
siblings (`turf-300` / `safety-300`) so accents glow rather than
burn against pitch. Migration touched Button, Badge, Input, Card,
Avatar, the focus-ring tokens on every focusable, and the demo
callsites — no raw turf/safety remains in component code.

**`fg-oninverse`** — added as a sibling of `fg-onaccent`/`fg-ondark`
because `bg-bg-inverse` flips with the canvas, so its text color
must too. Light: paper-100 (cream on pitch). Dark: pitch-900 (ink on
cream).

**Card rename.** `tone="dark"` was misleading once the variant
flipped — a "dark"-toned Card is a cream block in dark mode.
Renamed to `tone="inverse"`. `tone="photo"` stayed (genuinely always
dark, for full-bleed image backdrops).

**Demo additions.** Web `/design-system` gets a pure-CSS
`<SchemeIndicator />` (two spans, `dark:hidden` / `hidden dark:inline`
— no JS, no hydration cost). Mobile home screen shows current scheme
as a small caption via `useColorScheme()`.

**Avatar size bug fixed.** `size-10` was rendering 80px (not 40px)
because brand spacing tokens `--spacing-7..10` override Tailwind v4's
default 4×N scale. Realigned avatars to size-6/7/8/9 (24/32/40/56
per BRAND.md) and left a comment so the next person doesn't repeat
the trap. Same fix on mobile via `w-N h-N`.

**Coding standards updated** with the full surface-stack table, the
`tone="inverse"` semantic, the "use semantic alias / don't reach for
`dark:` for color" rule, and a note clarifying iOS simulator's color
scheme is independent of host macOS.

**Verified:** typecheck/lint/test (7/7) clean, web build clean
(compiled CSS confirmed to include the dark `@media` override block
flipping every alias plus shadow tokens), mobile expo-export clean,
expo-doctor 18/18, web spot-check via dev server, mobile visually
verified by the user via Cmd+Shift+A.

### Notable decisions / known gaps

- iOS Simulator uses its own color scheme setting (Cmd+Shift+A or
  Settings → Developer → Dark Appearance) — it does not follow host
  macOS automatically. That's iOS Simulator behavior, not our code.
- No `useColorScheme()` on web; Tailwind v4 utilities flip via the
  CSS variable indirection alone.
- `tone="photo"` Card is intentionally always dark — kept as the
  literal-dark escape hatch for image backdrops.

## Implement Design System — completed 2026-05-04

### What has been done

Built out the full Teamshaker brand layer from the
`design/claude-handoff/design-system/` spec. `packages/design-system`
now holds the canonical token set as both a Tailwind v4 `@theme`
stylesheet (web) and a parallel TS tree (mobile): pitch / paper / turf
/ safety / sky / status scales, semantic aliases (`bg-bg`, `text-fg`,
`text-fg-ondark`, etc.), type / space / radius / shadow tokens, and a
shared `cn` helper.

Web (`apps/web`) loads Instrument Serif / Inter / JetBrains Mono via
`next/font/google` using a `--font-X-loaded` indirection so the
package's `@theme` stays font-loader-agnostic. Brand body defaults and
the `.ts-display` … `.ts-caption` editorial helpers live in
`globals.css`. Component primitives (`Button`, `Card`, `Badge`,
`Input`, `Avatar`) ship under `src/components/ui/` using
`class-variance-authority` for variant API. The `/design-system` route
demos every color scale, semantic surface, the type ladder, and each
component variant. Logos copied to `public/logo/`.

Mobile (`apps/mobile`) consumes the same TS tokens through NativeWind
v4 on a Tailwind v3 `theme.extend` config (the deliberate exception to
the v3-config ban). Fonts load via `expo-font` +
`@expo-google-fonts/{instrument-serif,inter,jetbrains-mono}` with
explicit per-weight font keys (`font-body-semibold`, `font-mono-bold`,
…) since RN treats each weight as a separate family. The home screen
demos the system mirroring the web `/design-system` route.

Coding standards rewritten to match the implementation: documented the
brand-spec/implementation source-of-truth split, the semantic alias
table, light-only-with-inverse-blocks reality (no `.dark` toggle yet),
the web/mobile font-loading patterns, the `duration-120` press motion,
and the brand voice rules engineers should enforce in code (sentence
case, one primary action per screen, emoji policy).

**Verified:** typecheck/lint/test (7/7) clean across all packages,
`pnpm build` for web and `expo export` for mobile, expo-doctor 18/18,
and a live web spot-check on `/design-system` confirming brand classes
and `next/font` variables resolve through to the served CSS. Mobile
visually verified by the user.

**New deps:** `class-variance-authority` + `lucide-react` (web),
`class-variance-authority` + `expo-font` + 3× `@expo-google-fonts/*`
(mobile, all via `expo install`).

### Notable decisions / known gaps

- No full dark theme — brand spec is light-only with `bg-bg-inverse`
  for inverse blocks. Old `.dark { ... }` placeholder removed.
- Mobile skipped logo SVG rendering (would need `react-native-svg`);
  the wordmark renders as styled text in the demo. Add the SVG path
  when a screen actually needs the mark.
- Component coverage covers spec priorities 1–5 (Button, Card,
  Input/Field, Badge, Avatar). Segmented control, stat block, bottom
  sheet, and top nav deferred — they're closer to product features
  than brand layer.

## Restore pnpm Strictness — completed 2026-05-04

### What has been done

Migrated off the workspace-wide `shamefully-hoist=true` workaround onto
Expo SDK 55's native pnpm-isolated resolver. `.npmrc` now has only
`auto-install-peers` + `strict-peer-dependencies`. Mobile metro config
shrunk to default `getDefaultConfig` + `withNativeWind`. Verified clean
across typecheck, lint, 7 tests, full builds, expo-doctor 18/18, and a
live mobile boot in the simulator (NativeWind classes render correctly).

`eslint-plugin-import` wired per-package (api/web/packages/\* enforced,
mobile excluded) as a belt-and-suspenders strictness layer.

Cleaned up `@prisma/client-runtime-utils` direct dep — was a workaround
from setup-monorepo that's no longer needed under Prisma v7's bundled
runtime.

Coding standards updated with a "use `expo install`" rule: future mobile
dep additions should go through `expo install` to stay aligned with the
SDK compatibility matrix (the four version mismatches caught by
expo-doctor in this feature traced back to me using `pnpm add` during
setup-monorepo).

## Set up Monorepo — completed 2026-05-04

### What has been done

Bootstrapped the pnpm monorepo with three apps (Express + Prisma v7 API,
Next.js v16 web, Expo v55 mobile) and three shared packages (`api-client`,
`validation`, `design-system`). API exposes `/health` querying a real Postgres
instance with a seeded `User`/`AuthAccount` schema. Web and mobile both
consume the typed client through TanStack Query providers; CORS configured.
ESLint flat config wired across the workspace. Postgres DB
`teamshaker_dev` created on local Postgres (owner `ralfsiewert`).

### Notable decisions / known gaps

- `shamefully-hoist=true` set in `.npmrc` to make Metro work — loses pnpm
  strictness workspace-wide. Tracked as separate feature
  `restore-pnpm-strictness` to migrate to Expo SDK 55's native isolated
  support.
- Workspace package source uses extension-less imports (TS-only); API runs
  via `tsx` rather than compiled `node dist/index.js`. Will revisit when
  shipping a real deployment.
- `AuthAccount` model added preemptively for the future OAuth feature
  (intentional scope decision, kept after review).
