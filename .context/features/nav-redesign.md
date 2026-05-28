# Feature: Navigation Redesign

Restructure top-level navigation on web and mobile from
**Play / Teams / Schedule** to **Home / Teams / Profile**, with team-scoped
content (chat, events, members, settings) reached by drilling into a team.

## Why

The current Play / Teams / Schedule model has four problems for the actual
product flows (team management, event setup, RSVP, shake-teams, team chat):

1. **"Play"** is semantically fuzzy — neither a clear destination nor an action.
2. **"Schedule"** duplicates what lives inside a team for the typical 1-team
   user. Two paths to the same events.
3. **No home for chat**, which is one of the primary recurring flows.
4. The model assumes events and chat are global, but they're inherently
   scoped to a team — except for one cross-team need: "what do I have this
   week?" A 2-team user (e.g. Mon pubquiz + Tue soccer) shouldn't have to
   switch context just to glance at their week.

The redesign makes events global (cross-team agenda) and chat / management
per-team (where they naturally live).

## Top-level tabs (mobile bottom nav, web sidebar)

### Home

Cross-team agenda. Shows upcoming events from **all** teams the user belongs
to, sorted by date, with inline RSVP. Each event card carries its team's
identity (avatar, color stripe, or short label) so the team is readable at
a glance.

For a 1-team user this degrades cleanly — it just looks like "my events".

Out of scope for this feature: the event card visual design, RSVP
interactions, recurring-event grouping. Home is scaffolded with a placeholder
list; the rich event card lands as a follow-up feature.

### Teams

List of teams the user belongs to, rendered as cards. Each card shows:

- team name + avatar
- latest chat message (preview, truncated)
- unread chat count
- next event hint (e.g. "Tue 18:00 · Soccer")

Tapping a card enters the team. Includes a "create team" / "join team"
affordance (top-right action or dedicated row at the bottom of the list).

**1-team users still see the list** — we do *not* skip it and auto-open the
team. Predictability beats cleverness, and seeing the "create team" /
"join team" affordance encourages users to discover that multi-team is
supported.

### Profile

Account, notification preferences, sign out. Existing profile behavior;
no change in scope.

## Inside a team

Drilling into a team opens a team detail screen with sub-navigation
(top tab bar on mobile, segmented control or sidebar on web):

- **Chat** — team chat. **Default landing tab** when entering a team
  (most common reason to enter is to read/send messages).
- **Events** — this team's full event history + upcoming. "Create event"
  for admins lives here.
- **Members** — roster. Admins can invite / remove from here.
- **Settings** — team settings. Admin-only actions are gated; non-admins
  see read-only info + "leave team".

Out of scope for this feature: chat implementation, event creation flow,
invite flow, shake-teams. This feature scaffolds the routes/screens; rich
content lands as follow-up features.

## Cross-cutting decisions

### Teams tab badge

The badge on the Teams tab represents **total unread chat messages across
all teams**. It does *not* mix in other signals (RSVP needed, team invite
pending, kickoff in 30 min) — those belong on Home or as push
notifications. One badge, one meaning.

### Cross-team Home requires team-readable event cards

Because Home aggregates events from multiple teams, each event card must
make its team identity instantly readable — color stripe, team avatar, or
short label. This is a constraint on the future event-card design, flagged
here so it isn't forgotten.

### "Shake teams" lives on event detail

Not a nav target. It's an action button on the event detail screen, active
near kickoff once registration closes.

### Web vs mobile

Both platforms adopt the same IA. Implementations differ:

- **Mobile**: bottom tab bar (Expo Router `Tabs`), reusing the existing
  floating-pill `FloatingTabBar` component. Team detail uses a top tab
  bar (Material-style) for Chat / Events / Members / Settings.
- **Web**: sidebar (existing pattern from current `(app)/_layout.tsx`).
  Team detail uses a segmented control or secondary sidebar for the
  sub-tabs.

## Migration notes

- Existing `(tabs)/play`, `(tabs)/schedule` routes (mobile) and
  `(app)/play`, `(app)/schedule` (web) get retired or repurposed.
  `play` becomes `home`; `schedule` is dropped (its content moves to
  Home + per-team Events).
- Existing `teams` route stays but its detail screen gains the four
  sub-tabs.
- Root redirects: `/` → `/home` on both platforms.
- Dev/design-system links remain reachable from Home (or Profile, TBD).

## Implementation order

This feature will likely be split into platform-specific implementation
features when scoped (matching the precedent of `mobile-nav.md` /
`web-nav.md`). Suggested order:

1. **Mobile nav restructure** — rewire tabs, scaffold team detail with
   sub-tabs and placeholder content.
2. **Web nav restructure** — same IA, sidebar form.
3. Follow-up features fill in Home (cross-team agenda), team Chat,
   team Events, etc.

## Out of scope

- Event card visual design + RSVP interactions
- Chat implementation
- Event creation / recurring-event setup
- Member invite flow
- Shake-teams UI
- Notification system / push delivery
- Multi-team activity feed beyond upcoming events
