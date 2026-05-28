# Feature: Web Navigation Redesign

Implement the IA from [`nav-redesign.md`](./nav-redesign.md) on the web
app. Replace the **Play / Teams / Schedule / Profile** sidebar with
**Home / Teams / Profile**, and add a team-detail surface with sub-tabs
**Chat / Events / Members / Settings** rendered inside the existing
sidebar shell.

## Sidebar (top-level)

Existing component, updated:

- **Home** — replaces "Play". Cross-team agenda placeholder.
- **Teams** — same slot, new content (team-card list).
- **Profile** — unchanged. Stays pinned to the bottom.

The wordmark logo at the top of the sidebar links to `/home` instead of
`/play`. Sidebar visual treatment is unchanged
(`bg-bg-inverse`, active `bg-accent` + `text-fg-onaccent`,
hamburger drawer below `md:`).

## Team detail (sidebar persists)

Web convention differs from mobile here. On web, the sidebar **stays
visible** when the user enters a team — same pattern as Slack /
WhatsApp Web / Discord. Persistent global nav is what users expect on a
desktop client.

Tapping a team card navigates to `/team/[teamId]/chat`. The team detail
page renders inside the existing `(app)/` route group so the sidebar
keeps rendering. A horizontal sub-tab bar sits at the top of the
content area: **Chat (default) · Events · Members · Settings**.

Visual: a row of links beneath a header showing the team name and (eventually)
team controls. Active sub-tab = `text-fg` + 2px `border-accent` bottom
border. Inactive = `text-fg-muted` + transparent bottom border. No
library needed — pure CSS / Tailwind. No swipe gesture (web doesn't get
that on mobile-router for free, and mouse doesn't expect it).

Default sub-tab routing: `app/(app)/team/[teamId]/page.tsx` redirects
to `/team/[teamId]/chat` so the bare team URL always lands on Chat.

## What gets retired

- `app/(app)/play/page.tsx` → renamed/replaced by `app/(app)/home/page.tsx`
- `app/(app)/schedule/page.tsx` → deleted (content moves to Home + per-team Events)
- Sidebar's "Schedule" item removed, "Play" item renamed to "Home" with new icon

The 4 places that hard-code `/play` redirects (`app/page.tsx`,
`app/login/page.tsx` x2, `app/register/page.tsx` x2) all change to `/home`.

## Decisions (settled in `/feature discuss`)

### Routing

```
apps/web/src/app/
  (app)/
    layout.tsx                 # sidebar shell (unchanged)
    home/
      page.tsx                 # cross-team agenda placeholder
    teams/
      page.tsx                 # list of team cards
    team/
      [teamId]/
        layout.tsx             # sub-tab bar above {children}
        page.tsx               # redirect to ./chat
        chat/page.tsx
        events/page.tsx
        members/page.tsx
        settings/page.tsx
    profile/
      page.tsx                 # unchanged
```

- Root `app/page.tsx` redirect changes from `/play` → `/home`.
- Team detail lives **inside** `(app)/` so the sidebar stays visible.
  This is the deliberate web/mobile divergence: mobile pushes team
  detail above the bottom bar to claim full screen; web keeps global
  nav visible per desktop convention.

### Sidebar component

Update `Sidebar.tsx`:

- `NAV_ITEMS[0]` → `{ href: '/home', label: 'Home', icon: CalendarDays }`
  (was `Zap`/`Play`). Matches the mobile choice; flag for visual review.
- Remove the `/schedule` entry.
- Update the wordmark `Link href` from `/play` → `/home`.
- Active-route highlighting (`pathname.startsWith(href)`) already
  handles `/team/[id]/...` correctly — no Teams item is highlighted
  while in a team detail view because the path starts with `/team`,
  not `/teams`. Confirm during testing whether we want to highlight
  Teams while in team detail (likely yes, since team detail is
  semantically a child of Teams). Adjust the active check if needed:
  `pathname === '/teams' || pathname.startsWith('/teams/') || pathname.startsWith('/team/')`.

### Team-card list (`(app)/teams/page.tsx`)

- Reuse the placeholder data shape from mobile (`TeamCardData`):
  id, name, initials, latestMessage, unreadCount, nextEventHint.
  We can extract a shared placeholder later, but for this feature
  duplicate the two placeholder teams (Pub Quiz, Soccer) inside
  `apps/web/src/components/teams/placeholderTeams.ts`. Cross-platform
  shared placeholder data isn't worth wiring through `packages/`
  for fixtures.
- Build a `TeamCard` component at `apps/web/src/components/teams/TeamCard.tsx`.
- Card layout: avatar + name (display font, modest size), latest
  message preview, unread pill on the right, next-event hint underneath.
  Whole card is a `<Link>` to `/team/[id]/chat`.
- Hover/focus state: `hover:bg-bg-elevated`, `transition-colors duration-120`.
- Empty state: same copy as mobile ("No teams yet — create your
  first crew or join one with a code"). Primary "Create team" + ghost
  "Join with code" buttons. Both no-op for this feature.

### Team detail layout

`app/(app)/team/[teamId]/layout.tsx`:

- Page wrapper `mx-auto max-w-4xl px-6 pt-12 pb-12` (matches the
  Play page rhythm; tighten the top padding since we add a sub-tab
  row).
- Header row: team name in `font-display`/`ts-h2`-ish, `text-fg`. No
  back button — that's a mobile-only affordance; on web the sidebar
  is always visible to navigate away.
- Below the name: horizontal sub-tab bar. Each tab is a `Link` with
  conditional active styling. Sticky at top of the scroll container
  isn't necessary for v1 (the content is short), but worth revisiting
  once Chat actually has scrolling content.

### Sub-tab visual

Active link:
```
border-b-2 border-accent text-fg font-body-semibold
```
Inactive:
```
border-b-2 border-transparent text-fg-muted hover:text-fg
```
Container row:
```
flex gap-6 border-b border-border mb-8
```
Each link gets `pb-3 -mb-px` so the active border overlaps the row
border cleanly.

Sentence case labels per brand rules.

### Sub-tab page content

Placeholder copy mirroring mobile:

- **Chat** — empty-state hero ("No messages yet")
- **Events** — empty-state card ("No events scheduled")
- **Members** — single-row roster showing the current user
- **Settings** — placeholder card + ghost "Leave team" button

### Auth + redirects

`AuthProvider` and `RouteGuard` stay unchanged. The four `/play`
redirect targets (root, login on-mount + on-success, register on-mount
+ on-success) all change to `/home`.

### Wordmark home link

The sidebar wordmark `Link href="/play"` → `/home`.

### Dev / design-system link

The "View the design system demo →" link currently lives on the Play
page. Move it to `home/page.tsx` (same target `/dev/design-system`).

## Test plan

- Logged-out → `/login` (unchanged).
- Logged-in cold open → `/home`.
- Click Teams in sidebar → list (placeholders + Create / Join CTAs).
- Click a team card → `/team/[id]/chat`. Sidebar still visible. Sub-tab
  bar shows Chat active.
- Click Events / Members / Settings sub-tabs → URL changes, content
  swaps.
- Visit `/team/pubquiz` directly (no sub-tab) → redirects to chat.
- Light + dark mode visual pass (sidebar, team-card list, team detail,
  sub-tab bar).
- Mobile-width viewport (< md): hamburger still works; team detail
  still readable; sub-tab bar wraps or scrolls horizontally if needed.
- `pnpm typecheck` clean.

## Out of scope

Same as the mobile redesign — event card, RSVP, chat, event creation,
invite flow, shake-teams, notifications, real cross-team agenda data,
real unread-badge wiring (the badge is unread chat across all teams,
to be wired when chat lands). Web sidebar doesn't currently render a
badge on the Teams item; we leave that for the chat feature to add.
