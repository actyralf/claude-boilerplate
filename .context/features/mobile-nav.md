# Feature: Mobile Navigation

Add a tab navigation to the mobile app.

Main navigation items should be:

## "Play" (Home)

The single screen a user opens 80% of the time.
"Your next game" hero card up top — RSVP, attendees, location, time.
Below: "Open games near you" feed — the discovery surface.
Empty state: "No games yet — find one" / "Create one".

## "Teams"

The recurring-crew surface. List of teams you're in, member rosters, team chat-or-thread, recurring schedule.
Tapping a team drills into its games and members.

## "Schedule"

All your scheduled and past games in chronological order. Filter by team, by sport, by status (going / maybe / declined).
This is the "matchdays" surface, and also where history lives.

Create dummy pages/screens for test.

Keep the current homescreen and the linked design-system screen. Add a small link to it on the new homescreen.

The nav should look similar to this: design/claude-handoff/nav/nav-example.png: Floating and round. Currently I don't see any use for the + button on the screenshot, so nav could cover more space.

## Decisions (settled in `/feature discuss`)

- Routing: root `/` redirects to `/(tabs)/play`. The existing design-system demo moves to `/dev/design-system` and is reached via a small ghost button on the Play screen.
- Tabs implementation: Expo Router `Tabs` with a custom `tabBar` render prop (`FloatingTabBar`). Keeps per-tab stacks, `tabPress`, deep-linking, a11y for free while we own the visual.
- Bar surface: `bg-bg-inverse` (dark pitch pill in light mode, cream in dark). Active slot is a `bg-accent` pill with `text-fg-onaccent`; inactive slots use `text-fg-oninverse`.
- Labels: icon + label both shown. Source strings sentence-case, visual treatment `uppercase tracking-caps font-body-semibold text-2xs`.
- Icons (Lucide via `lucide-react-native`, install at start): Play → `Zap`, Teams → `UsersRound`, Schedule → `CalendarDays`. 24px, `strokeWidth={1.75}`.
- Position: floating ~16px above home-indicator safe-area inset, 20px horizontal margin, `rounded-pill`, `shadow-md`.
