# Feature: Refactor / polish the Join-a-Team flow

Post-merge refinement of the `feature/join-a-team` work. Mix of real
correctness fixes (one race condition) and UX/code polish. Each item
is independent — pick a subset for v1, defer the rest if needed.

The user will add their own items to this list before `/feature discuss`.

## Issues from the /feature review

### 1. Accept-race in `decideApplication` (correctness)

`apps/api/src/features/teams/service.ts` — the `application.status !==
'pending'` guard in `decideApplication` runs *outside* the transaction:

```ts
// ...read application via findUnique
if (application.status !== 'pending') {
  throw teamErrors.applicationDecided(...);
}
// ...transaction starts here
```

Two admins accepting the same pending application concurrently can both
pass the guard before either commits. Result: two TeamMember rows (the
upsert handles one), but the application gets updated twice and one
`application_accepted` notification fires for a state-change that didn't
happen. Real-world impact is tiny at hobby-sports scale, but the fix is
clean and worth shipping.

**Recommended fix:** atomic conditional update.

```ts
const updated = await tx.teamApplication.updateMany({
  where: { id: applicationId, status: 'pending' },
  data: { status: newStatus, decidedAt: new Date(), decidedById: callerUserId },
});
if (updated.count === 0) {
  throw teamErrors.applicationDecided(...);
}
// then fetch the row for the response + (if accepted) upsert TeamMember
```

Postgres handles the race atomically; the loser of the race gets a 409
instead of silently overwriting.

### 2. Notification dispatch does 3 sequential DB reads per application

`POST /teams/:id/applications` currently:
1. Reads team (for `name` + `createdById`)
2. Reads applicant user (for `email`)
3. Calls `sendNotification(adminId, 'application_received', ...)` which
   reads the admin user (for `email`) inside the dispatcher

That's three round trips for what could be one query (`include`/`select`
on a single `prisma.team.findUnique`). Latency is invisible at v1
traffic but it's wasteful.

**Recommended fix:** denormalize the lookups. The dispatcher already
fetches the recipient user; reduce the controller-side fetches to one
query that pulls team + applicant in a single `findUnique` with `include`.

### 3. Self-demotion UX is jarring

On the Members tab, an admin clicking "Remove admin rights" on
themselves succeeds — but the moment the mutation resolves, the Share
card and Pending Applications card vanish (they're admin-only) while
the user is still mid-interaction. No confirmation, no transition.

**Options:**
- **Confirmation dialog** before self-demote (standard guard).
- **Soft transition** — fade out the admin-only cards over 300ms after
  the role updates so the change is legible.
- **Both.**

### 4. No "your applications" view for applicants

Once a user submits an application, they have no UI to see their
pending applications across multiple teams. They'd have to remember
each team URL and re-visit the join page.

**Suggested surface:** a "Pending applications" card on the existing
`/teams` (list) page (the user's team list), above or below the team
cards. New endpoint: `GET /me/applications?status=pending` (or just
extend the existing list endpoint to allow `userId` filter).

### 5. Mobile auth gate doesn't preserve `next`

`apps/mobile/app/_layout.tsx`'s `RouteGuard` redirects to `/login` when
the user is logged out, without preserving the original destination.
The web `RouteGuard` was fixed in `feature/join-a-team`; mobile got
deferred because v1 didn't ship universal/deep links.

**Recommended fix:** mirror the web pattern using `useSegments` to
build a relative path + push it as a query param when redirecting.
This becomes load-bearing once mobile universal-links land (own
feature).

### 6. Share-card URL display wraps awkwardly on narrow screens

The plaintext URL in the Share card uses `font-mono` + `break-all`,
which works but reads poorly on phone widths. Options:

- **Truncate with ellipsis** (`overflow-hidden text-ellipsis whitespace-nowrap`)
  and keep the full URL only on the Copy button.
- **Two-line display**: domain on line 1, path on line 2.
- **Drop the plaintext URL** — Copy button + QR code is enough.

### 7. Admin sees applicant's raw email in the Pending Applications list

Today the only identifier we have for users is `email`. The Members
tab shows it to admins on every pending application. This is fine
for v1 but warrants a privacy pass once display names / avatars
exist (future feature).

**Out of scope for v1 refactor; flag for the "user profile" feature.**

### 8. Type assertion in members render code

Both web and mobile Members pages narrow `member.role` via:

```ts
<RoleBadge role={member.role as 'owner' | 'admin' | 'member'} />
```

The Zod schema (`TeamRoleSchema`) already validated this at the
api-client boundary, so the cast is safe — but a small helper that
returns a discriminated union (or a `TeamRole`-typed prop on
`RoleBadge`) would remove the cast.

### 9. `getMembers` returns the full email list to every member

`GET /teams/:id/members` returns every member's email to any caller
who is themselves a member. Not a v1 leak (members already share a
team), but worth thinking about once we add display names so we can
return `{ id, name }` to non-admins and `{ id, name, email }` only
to admins.

**Out of scope for v1 refactor; flag for the "user profile" feature.**

## Notes

- Issue 1 is the only correctness fix; everything else is UX or code
  polish.
- Issues 7 and 9 are deferred to a future "user profile" feature (when
  we have display names) — listed here for completeness but not
  intended for this refactor branch.
- The user will add their own items below before `/feature discuss`
  picks the v1 scope.
