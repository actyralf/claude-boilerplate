# Feature: Mobile Navigation Redesign

Implement the IA from [`nav-redesign.md`](./nav-redesign.md) on the
mobile app. Replace the current **Play / Teams / Schedule / Profile**
tab bar with **Home / Teams / Profile**, and add a team-detail screen
with sub-tabs **Chat / Events / Members / Settings**.

## Tabs (bottom)

### "Home"

Cross-team agenda. Replaces the old "Play" screen.

For now: scaffold with placeholder content — a header ("This week"),
an empty state ("No upcoming events"), and a small "View design system"
ghost button (preserve the existing dev link from `play.tsx`). The rich
event card and RSVP land as a follow-up feature.

### "Teams"

List of teams the user belongs to. Replaces the existing flat
`teams.tsx` placeholder.

For now: scaffold the list shape with a placeholder `TeamCard` showing
team name, "no messages yet", and "no upcoming events". Tapping a card
navigates to team detail. Empty state ("No teams yet — create one or
join one") with a primary "Create team" CTA and a secondary "Join with
code" link. The actual create / join flows are out of scope.

### "Profile"

Unchanged. Existing `profile.tsx` stays as-is.

## Team detail (pushed above the tab bar)

When the user taps a team card, push a new stack screen that **hides
the bottom tab bar** and renders four sub-tabs across the top:

- **Chat** — default landing tab. Placeholder content for now
  (empty state: "No messages yet").
- **Events** — placeholder list ("No events scheduled").
- **Members** — placeholder roster (just shows current user).
- **Settings** — placeholder ("Team settings coming soon" + a
  "Leave team" destructive action stub).

The header shows the team name and a back arrow to return to the
Teams list.

## What gets removed

- `(tabs)/play.tsx` — replaced by `home.tsx`
- `(tabs)/schedule.tsx` — content folds into Home + per-team Events

The `Schedule` icon mapping in `FloatingTabBar` is removed; the
remaining mappings (`teams`, `profile`) stay; new `home` mapping is added.

## Decisions (settled in `/feature discuss`)

### Routing

```
app/
  (tabs)/
    _layout.tsx        # FloatingTabBar (home / teams / profile)
    home.tsx           # cross-team agenda placeholder
    teams.tsx          # list of team cards
    profile.tsx        # unchanged
  team/
    [teamId]/
      _layout.tsx      # Material top tabs
      chat.tsx
      events.tsx
      members.tsx
      settings.tsx
```

- Root `app/index.tsx` redirect changes from `/(tabs)/play` →
  `/(tabs)/home`.
- Team detail lives **outside** `(tabs)/` so the stack push hides the
  bottom tab bar naturally — no `tabBarStyle: { display: 'none' }`
  workaround needed.
- Tapping a team card navigates to `/team/[teamId]/chat` (default
  sub-tab).

### Bottom tab bar

Reuse `FloatingTabBar.tsx`. Update the `TAB_ICONS` map:

- `home` → `CalendarDays` (Lucide) — Home is fundamentally a weekly
  agenda; the calendar glyph reads more truthfully than `Home`. Worth
  a quick visual review during implementation; if it feels off,
  `LayoutDashboard` or `Home` are fallbacks.
- `teams` → `UsersRound` (unchanged)
- `profile` → `CircleUserRound` (unchanged)

Visual treatment unchanged (floating pill, `bg-bg-inverse`, active
slot `bg-accent` + `text-fg-onaccent`, 22px icons,
`strokeWidth={1.75}`, sentence-case labels via `options.title`).

### Team detail top tab bar

Use `expo-router/material-top-tabs`. Install:

```bash
pnpm --filter @teamshaker/mobile dlx expo install \
  @react-navigation/material-top-tabs \
  react-native-tab-view \
  react-native-pager-view
```

Style the top tab bar to match the brand:

- Surface: `bg-bg`
- Active label: `text-fg`, `font-body-semibold`, sentence case
- Inactive label: `text-fg-muted`
- Indicator: `bg-accent`, 2px, `rounded-pill` if the API allows
- No icons in the top tab bar — labels only (icons would compete with
  the bottom-bar Lucide pattern and the surface is dense)

Sub-tab icons (used elsewhere if needed, e.g. Settings list rows):

- Chat → `MessageCircle`
- Events → `Calendar` (different from Home's `CalendarDays` to
  avoid icon collision)
- Members → `Users`
- Settings → `Settings`

### Team card (in Teams list)

Reuse `Card` primitive. Layout:

```
[avatar]  Team name                           [unread badge]
          Latest message preview (1 line)
          —
          Tue 18:00 · Soccer  (next event hint)
```

For the placeholder spec: avatar = a colored circle with initials
(seeded from team id), unread badge = simple pill with count. Real
chat preview + real next-event hint are wired when those features land.

### Tab badge on Teams (bottom bar)

`FloatingTabBar` does not currently render badges. Add badge support
behind a single prop (`badgeCount?: number`) read from `options` (e.g.
`tabBarBadge`) so we can wire it up later from a TanStack Query
selector that aggregates unread chat counts across teams. For this
feature: add the prop + visual, leave the count at `undefined` (no
badge shown until chat lands).

### Auth + redirects

`AuthProvider` and the existing route guard pattern stay unchanged.
The login → home redirect uses `/(tabs)/home`. After register, same.
Logout still routes to `/login`.

### Dev link

The existing "View design system" ghost button (currently on
`play.tsx`) moves to `home.tsx`. Same target (`/dev/design-system`).

## Test plan

- Cold open while logged out → `/login` (unchanged).
- Cold open while logged in → `/(tabs)/home`.
- Tap Teams in bottom bar → list (placeholder + create CTA).
- Tap a team card → team detail at Chat sub-tab. Bottom bar hidden.
  Back arrow returns to Teams list. Bottom bar reappears.
- Swipe / tap between Chat / Events / Members / Settings sub-tabs.
- Tap Profile → unchanged screen.
- Sign out from Profile → returns to `/login`.
- Light + dark mode visual pass on bottom bar, top tab bar, team card.
- `pnpm dlx expo-doctor` clean after the new deps install.

## Out of scope

Everything listed in `nav-redesign.md` "Out of scope" — event card
design, chat implementation, event creation, invite flow, shake-teams,
notifications. Plus:

- The team-card avatar generator (placeholder is fine).
- Real cross-team agenda data fetching on Home.
- Wiring the unread-badge count.
