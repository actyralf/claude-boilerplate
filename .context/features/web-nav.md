# Feature: Web Navigation

Add a sidebar navigation to the web app.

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

The nav should look similar to this: design/claude-handoff/nav/web-nav-example.png. Currently I don't see any use for the + button on the screenshot. Focus only on the navigation, ignore the rest of the content for now. In the nav, add the profile menu item at the bottom, but don't add the your squads section.

## Decisions (settled in `/feature discuss`)

- Routing: introduce an `app/(app)/_layout.tsx` route group that owns the sidebar. Pages live at `(app)/play|teams|schedule|profile/page.tsx`. Root `/` redirects to `/play`. Existing `HealthScreen` → `/dev/health`. Existing `design-system/` → `/dev/design-system`. Both `/dev/*` routes render outside the group (no sidebar). Play page links to `/dev/design-system`.
- Sidebar surface: `bg-bg-inverse`. Active row: `bg-accent` + `text-fg-onaccent`, `rounded-md`. Inactive row: transparent + `text-fg-oninverse`, `hover:bg-fg-oninverse/5`, `transition-colors duration-120`.
- Wordmark "teamshaker" in `font-display` at the top of the sidebar.
- Profile slot: simple row (icon + "Profile" label) pinned to the bottom, same shape as other nav rows, links to `/profile`. Not an avatar/card block.
- Icons (Lucide via `lucide-react`, already installed): Play → `Zap`, Teams → `UsersRound`, Schedule → `CalendarDays`, Profile → `User`. 18–20px, `strokeWidth={1.75}`.
- Labels: sentence-case. Body type, not the eyebrow uppercase treatment.
- Width ~256px (`w-64`), full viewport height, sticky.
- Responsive: hamburger toggle for narrow viewports. Below `md:` the sidebar collapses behind a hamburger in the top-left; tapping slides it in. Above `md:` always visible.
