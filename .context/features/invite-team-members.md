# Feature: Joining a team

## Goals

A team admin (creator + maybe additional admins later) can create an invite link for a team. The admin can then share that link and users with the link can apply for membership. The admin can then accept the invitation. There should also be an option to present the invite link as QR code (handy e.g. if you are at an event location with your whole team).

## Decisions (from /feature discuss, 2026-05-11)

### Mental model correction

There is no `TeamInvite` entity. The team detail page *is* the invite —
`/teams/:id/join` is a stable, predictable URL anyone can share. Admins
don't "create" invites; they "accept" applications. This collapses a
layer of data model + endpoints from the original spec.

### Scope

- **Ship as one feature**, multiple per-goal commits in a single branch
  (create-team-style sequencing). Pieces are too coupled to deliver
  user value in a phase 1 only.
- **In scope:** `TeamApplication` Prisma model, 4 new application API
  endpoints, dispatcher payload extension, 2 new notification types
  + templates, web + mobile join page, admin applications view + QR
  code on the team detail page's Members tab, **and multi-admin
  support** (any admin can grant admin rights to a member; only the
  creator can revoke admin rights).
- **Out of scope:** leaving teams, removing members, rotating
  ownership, invite-by-email, application messages (free-text note
  from applicant), application expiry, application analytics, bulk
  accept, universal/deep-link routing on mobile (users follow the
  QR URL in browser for v1), notifications on admin grant/revoke
  (silent in v1 — the new admin sees the role badge next time they
  open the team).

### Architectural cost: dispatcher payload extension

The current `sendNotification(userId, type)` signature has no payload.
Application notifications need context the recipient user doesn't
carry (team name, applicant email). So this feature ships a one-time
extension to the notification service:

```ts
interface NotificationPayloads {
  welcome: undefined;
  application_received: { teamName: string; applicantEmail: string };
  application_accepted: { teamName: string };
}

export async function sendNotification<T extends NotificationType>(
  userId: string,
  type: T,
  ...args: NotificationPayloads[T] extends undefined
    ? []
    : [payload: NotificationPayloads[T]]
): Promise<void>
```

After this extension, the welcome caller stays `sendNotification(id,
'welcome')` and new payload-carrying notifications are typed. The
existing welcome notification + template are unchanged.

### Data model

Standalone `TeamApplication` table (membership and application have
different lifecycles). No `@@unique([teamId, userId])` — multiple rows
allowed for history. App-layer guard prevents duplicate pending rows.

```prisma
model TeamApplication {
  id          String   @id @default(cuid())
  teamId      String
  userId      String
  status      String   @default("pending") // 'pending' | 'accepted' | 'rejected'
  createdAt   DateTime @default(now())
  decidedAt   DateTime?
  decidedById String?

  team      Team  @relation(fields: [teamId], references: [id], onDelete: Cascade)
  user      User  @relation(fields: [userId], references: [id], onDelete: Cascade)
  decidedBy User? @relation("ApplicationDecider", fields: [decidedById], references: [id], onDelete: SetNull)

  @@index([teamId, status])
  @@index([userId])
  @@map("team_applications")
}
```

`User` and `Team` get the inverse relations; `User` also gets a
`decidedApplications TeamApplication[] @relation("ApplicationDecider")`.

### Member roles + multi-admin model

`TeamMember.role` is extended to `'owner' | 'admin' | 'member'`. The
underlying column is still a `String`; the existing schema doesn't
need a migration for a new enum value, but `TeamRoleSchema` in
`packages/validation/src/teams.ts` is widened to include `'admin'`.
The existing service-side `parseRole` already uses `TeamRoleSchema.parse`
(thanks tidy-up), so the new value flows through end-to-end.

Authorization rules (symmetric admin model — Slack/Discord-style):

- **`isAdmin(role) → role === 'owner' || role === 'admin'`** — both
  count as admin for permission checks (accept applications, manage
  other admins, list applications, see QR/share card).
- **Owner is unique and never revocable.** `Team.createdById` is the
  owner; their `TeamMember.role` is `'owner'`. No endpoint changes
  this role or transfers ownership in v1.
- **Granting admin** (`member → admin`): any admin can do it.
- **Revoking admin** (`admin → member`): any admin can do it (including
  the admin themselves, i.e. self-demotion works for free).
- Nothing can change the `'owner'` row's role; attempts return 403.
- Rogue-admin coup is structurally mitigated by the immutable owner:
  even if all other admins get demoted by a bad actor, the owner can
  always intervene and restore them.

### API endpoints

#### Join + apply

- `GET /teams/:id/join-info` — auth required. Returns minimal team
  info + caller's relationship to the team:
  ```ts
  {
    team: { id, name, createdAt },
    membership: { role: 'owner' | 'admin' | 'member' } | null,
    latestApplication: { id, status, createdAt } | null,
  }
  ```
  Returns 404 only if the team doesn't exist. Logged-in callers who
  are non-members get a 200 — this is the route's whole point.
- `POST /teams/:id/applications` — auth required. App-layer guards:
  - 409 if caller is already a member
  - 409 if caller has a pending application
  - 201 with the created application otherwise
  - Fires `application_received` notification to the team's owner.
    (Single-owner-as-recipient in v1; multi-admin notification fan-out
    is a follow-up — see "Notable gaps" below.)
- `GET /teams/:id/applications?status=pending` — auth + admin only.
  Returns applications with applicant info `{ id, email }` joined in.
  Non-admins get 404 (existence-not-leaked pattern).
- `PATCH /teams/:id/applications/:appId` — body `{ status: 'accepted'
  | 'rejected' }`. Auth + admin only. On `accepted`: creates a
  `TeamMember` row (role `'member'`) in a transaction, sets
  `decidedAt` + `decidedById`, fires `application_accepted`
  notification to the applicant. On `rejected`: just updates status
  + decided fields, no notification (silent rejection).

#### Membership role changes (new)

- `PATCH /teams/:id/members/:userId` — body `{ role: 'admin' | 'member' }`.
  Auth required. Authorization:
  - **Caller must be admin** (`role === 'owner' || role === 'admin'`).
    Both grant (`member → admin`) and revoke (`admin → member`) use
    the same permission check.
  - Target user's current role must not be `'owner'` (403 otherwise).
  - Target user must already be a member of the team (404 otherwise).
  - Self-demotion is permitted (caller `userId` == target `userId`
    going `admin → member`).
  - No-op if the role doesn't actually change (return 200 with the
    current row).
  - No notification in v1 (silent; the new admin sees their badge
    next time they open the team).

### Privacy / auth

- Join page (`/teams/:id/join`) requires login. Logged-out visitors
  redirect to `/login?next=/teams/:id/join`.
- Logged-in non-members see the team name + apply button. URL holder
  already knows the team exists; another hop isn't real privacy.
- The QR encodes `${WEB_BASE_URL}/teams/:id/join` — new env var,
  documented in `.env.example`. Mobile users follow the URL in a
  browser for v1.

### Re-apply after rejection

Multiple rows per `(teamId, userId)` allowed. Re-apply creates a new
`TeamApplication` row with `status: 'pending'`. App-layer check
rejects with 409 if there's already a pending row. Rejected rows stay
visible in admin history (informally — no admin-history UI in v1).
Admin's pending list filters `status = 'pending'`.

### Notifications

- **`application_received`** — to the team's owner (currently
  `team.createdById`; multi-admin fan-out is a follow-up). Payload
  `{ teamName, applicantEmail }`. Sent from `POST /teams/:id/applications`.
- **`application_accepted`** — to the applicant. Payload `{ teamName }`.
  Sent from `PATCH /teams/:id/applications/:appId` when the new
  status is `'accepted'`.
- **Rejection is silent.** No `application_rejected` type. Applicants
  see their rejected status if they re-visit the join page.
- **Admin grant/revoke is silent.** No notifications in v1.
- Both notifications get a new React Email template sharing the
  existing `<EmailLayout>`.

### UI placement (both clients)

Everything admin-facing for applications + role changes goes on the
team detail page's **Members** tab, in this order:

1. **Share** card at the top — copy-link button + QR code (admin only).
2. **Pending applications** card — list with accept/reject buttons
   (admin only).
3. **Current members** card — the existing list, now with role badges
   (`Owner`, `Admin`, `Member`) and an action menu per member (admin
   callers only):
   - For members: "Make admin"
   - For admins (including self): "Remove admin rights"
   - The owner row has no action menu (role is fixed).
   - Non-admins see badges only, no action menu.

Settings tab stays clean for future delete-team / rename-team / leave
controls.

### Join page UI

A new route `/teams/:id/join` (web) and `/team/[teamId]/join` (mobile,
outside the team-detail tabs since those require membership). Shows:

- Team name (display heading)
- One of three states based on `latestApplication.status`:
  - `null` or `'rejected'` — "Apply to join" button
  - `'pending'` — disabled state with "Application pending" message
  - `'accepted'` — "You're already in — go to team" (link to
    `/team/:id/chat`)

### QR libraries

- Web: `react-qr-code` (~5kb, SVG, MIT). Rendered inline on the
  Members tab share card.
- Mobile: `react-native-qrcode-svg` (SDK-friendly, MIT). Same surface.
- Install with `expo install react-native-qrcode-svg` on mobile
  (per project rule). Plain `pnpm add` on web.

### Suggested commit sequence

1. Notification service: extend `sendNotification` to accept typed
   payload; add `application_received` + `application_accepted`
   types + email templates. (Standalone, exists before any
   join-flow code.)
2. Validation: widen `TeamRoleSchema` to include `'admin'`.
3. Prisma: add `TeamApplication` model + migration + inverse
   relations on `Team` and `User`.
4. API: `GET /teams/:id/join-info` + tests.
5. API: `POST /teams/:id/applications` + tests +
   `application_received` notification trigger.
6. API: `GET /teams/:id/applications` and
   `PATCH /teams/:id/applications/:appId` + tests +
   `application_accepted` notification trigger.
7. API: `PATCH /teams/:id/members/:userId` (grant/revoke admin) +
   tests covering admin-only-caller, can't-touch-owner, self-demotion,
   no-op when role unchanged.
8. `@teamshaker/api-client`: typed wrappers for all new endpoints.
9. Web: join page + Members tab additions (Share card with copy
   link, Pending applications card, role badges, admin actions
   menu) + `WEB_BASE_URL` env var. QR rendering on the Share card.
10. Mobile: join page + Members tab additions + QR rendering.

### Notable gaps to revisit later

- **Multi-admin notification fan-out.** `application_received` goes
  only to the owner in v1, even when other admins exist. A future
  small change loops admins instead of just the owner.
- **Owner transfer / step-down.** No way to change the owner in v1.
- **Notifications on admin grant/revoke.** Silent in v1; revisit if
  admins are missing role changes too often.
