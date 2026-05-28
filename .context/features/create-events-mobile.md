# Feature: Create Events (Mobile)

## Goals

Port the web Events feature to the Expo app — same product surface, same
API, mobile-native UX.

Admins should be able to create events from the "Events" tab of a team
(API and shared schemas already exist).
On the Events tab, all future events are listed (closest on top).
Each row should show:

- Title
- Date + time
- Duration
- Min/Max players
- Number of players who already opted in (avatar stack + count)
- Number of players on the waitlist

Tapping a row opens an event detail screen with:

- The full participant list, split into Going / Waitlist
- An opt-in (Join) button when the caller hasn't opted in yet
- An indication that the caller is in + a smaller "Withdraw" link
- "You're on the waitlist" + "Leave waitlist" link when waitlisted
- "Rejoin event" when the caller previously cancelled

## Resolved design (from `/feature discuss`)

### Date/time picker — `@expo/ui` drop-in

- Install `@expo/ui` via `pnpm --filter @teamshaker/mobile dlx expo install @expo/ui`.
  The package has an `sdk-55` dist-tag (`55.0.17`) — `expo install` resolves
  to it automatically. Rebuild the dev client once after install since the
  native module needs to link.
- Import: `import DateTimePicker from '@expo/ui/community/datetime-picker'`
- API-compatible with `@react-native-community/datetimepicker`; declarative
  (no `DateTimePickerAndroid.open()`); modern Material 3 / SwiftUI styling.
- Two pickers per datetime field (date + time), composed in a small
  `<DateTimeField>` component that returns an ISO string on change.
  Same component used for `startsAt` and `optInDeadline`.

### Detail screen routing — Stack + (tabs) restructure

- Restructure `apps/mobile/app/team/[teamId]/`:
  - Replace the current `_layout.tsx` (MaterialTopTabs at the team root)
    with a **Stack** layout — owns full-screen navigation for the team.
  - Move the four tabs into a `(tabs)/` group with their own
    `_layout.tsx` (the existing MaterialTopTabs code, lifted unchanged).
  - Move `chat.tsx`, `events.tsx`, `members.tsx`, `settings.tsx` into
    `(tabs)/`. URLs are unchanged because `(tabs)` is a route group.
  - Add `app/team/[teamId]/event/[eventId].tsx` as a stack-pushed
    detail screen. Tabs auto-hide because it's outside `(tabs)/`. Its
    `_layout` inherits the team Stack, so iOS back-swipe and Android
    hardware back work natively.
- Navigation: `router.push(\`/team/${teamId}/event/${eventId}\`)` from
  the list row.
- This is a one-time restructure that also opens room for future
  full-screen modals at the team level (e.g. the create form below).

### Create form — full-screen modal route

- New route `app/team/[teamId]/event/new.tsx` (or `(modals)/new-event.tsx`,
  TBD during impl — practically the same thing). Pushed with
  `presentation: 'modal'` declared in the team Stack `_layout.tsx`.
- Native iOS slide-up sheet, full-vertical scroll, drag-to-dismiss on
  iOS, hardware-back / explicit Cancel on Android.
- Form state via **react-hook-form** + `zodResolver` (matches the web
  `CreateEventDialog`):
  - Client schema mirrors `CreateEventRequestSchema` but holds datetime
    values as ISO strings emitted from `<DateTimeField>`. Numeric
    optional fields stay as strings so empty input doesn't fight Zod.
  - Final pre-submit `CreateEventRequestSchema.safeParse` as the
    server-shape sanity check.
- Fields:
  - `title` (required, 2–120 chars, `autoCapitalize="sentences"`)
  - `startsAt` — `<DateTimeField>` (required)
  - `durationMinutes` — `TextInput` `keyboardType="number-pad"`, default 90
  - `minParticipants` (optional, ≥1)
  - `maxParticipants` (optional, ≥1, must be ≥ min)
  - `optInDeadline` — `<DateTimeField>` (optional; hidden when series toggle is on)
  - Series toggle: native `<Switch>`.
    - When on: `frequency` (segmented control or simple SwitchPicker —
      probably a small horizontal Pressable row), `interval`, `count`
      (1–52 via shared `MAX_SERIES_COUNT`), `optInLeadHours` (optional).
- Submit success: `router.back()` (dismisses the modal) and invalidates
  the events query so the new entries appear at the top of the list.
- Submit error: surface `error.message` from the API (mirrors web).

### Events list screen

- Existing stub at `apps/mobile/app/team/[teamId]/events.tsx` moves to
  `apps/mobile/app/team/[teamId]/(tabs)/events.tsx` and becomes the
  real list.
- `<ScrollView>` with `RefreshControl` (pull-to-refresh →
  `eventsQuery.refetch()`).
- Admin-only "Create event" button at top — derives admin from cached
  `useMembers(teamId)` (same trick the members screen uses). Tap →
  `router.push(\`/team/${teamId}/event/new\`)`.
- Rows rendered as `<EventRow>` cards: title, date+time, duration,
  player range, `<AvatarStack>` of `goingPreview` + going count,
  optional "+N waitlist", "You're in" / "on waitlist" caller hint.
- Empty / loading / error states.

### Event detail screen

- `apps/mobile/app/team/[teamId]/event/[eventId].tsx`.
- `<ScrollView>` + `RefreshControl`.
- Header: title, date+time formatted with `Intl`, duration, min/max,
  opt-in cutoff (if set), "part of series" hint (if `seriesId`).
- `<OptInControl>` reflecting `callerStatus` — primary `<Button>` "Join
  event" / "Rejoin event", or "✓ You're in" + `<LinkButton>` Withdraw,
  or "You're on the waitlist" + Leave waitlist. Closed-cutoff message
  past deadline. Failed mutation surfaces `error.message` inline
  (mirrors web fix).
- Two `<ParticipantsCard>` sections: Going (always rendered, with an
  empty state), Waitlist (only when non-empty). Uses
  `resolveTeamDisplayNames` against cached members for the same name
  disambiguation as the Members screen.

### Query layer

- `apps/mobile/src/lib/events/queries.ts` — straight port of the web
  hooks: `useEvents`, `useEvent`, `useCreateEvent`, `useOptIn`,
  `useWithdraw`. Same keys, same optimistic patching pattern. Reuses
  the same `@teamshaker/api-client` wrappers.

### Components

- `apps/mobile/src/components/events/AvatarStack.tsx` — overlapping
  initials chips with `-space-x-1.5` (NativeWind 4 supports it) and a
  `+N` overflow chip.
- `apps/mobile/src/components/events/EventRow.tsx` — list row /
  pressable card.
- `apps/mobile/src/components/events/DateTimeField.tsx` — RHF-friendly
  wrapper around `@expo/ui` `DateTimePicker` that exposes ISO-string
  value + `onChange(iso)`.
- `apps/mobile/src/components/events/eventDateFormat.ts` — local
  formatters (or re-export from a shared place if a `@teamshaker/utils`
  formatter ends up justified).

## Out of scope (mirrors the web feature)

- Past events listing / archive
- Admin cancel
- Edit single event
- Series edit / delete
- Cancellation flow when `minParticipants` not met at deadline
- Push/email notifications for opt-ins or cancellations

## Notes

- API extensions (`goingPreview`, `participants[]`) already shipped with
  the web feature; no API work in this feature.
- Affected workspaces: `mobile` only.
- Dev-client rebuild required after `expo install @expo/ui` (native
  module).
