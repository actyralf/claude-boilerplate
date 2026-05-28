# Feature: Create Team

## Goals

As a logged in user I want to be able to create a new team and to invite others to join it.

In this feature we focus on creating the team and give it a name. (no invitations yet)

In the API, create a `teams` feature folder to hold routes, controllers etc. for team management.

Add a POST `/teams` route that allows logged in users to create a team. The team has `id`, `name`, and a creation timestamp. The creator is also recorded as the first (and so far only) member.

On the teams page of both clients (mobile and web), create a "New team" button that allows the user to enter a name. Afterwards, the team should appear on the teams list and you should be able to see the details page for the team (with chats etc.), although this is obviously still empty.

Remove the existing dummy teams.

## Decisions (from /feature discuss, 2026-05-06)

- **ID format:** use `cuid()` for `Team.id`, matching every other model in the schema. (Spec said UUID; overridden for consistency.)
- **Ownership / membership:** introduce `Team` *and* `TeamMember` join model now. The creator is auto-inserted as a `TeamMember` with `role = 'owner'`. Lays the groundwork for invitations / multi-user teams without a follow-up migration.
- **API surface:**
  - `POST /teams` — create a team (auth required). Body: `{ name }`.
  - `GET /teams` — list teams the caller is a member of.
  - `GET /teams/:id` — fetch a single team the caller belongs to (404 otherwise).
- **Name validation:** trim, min 2 chars, max 60 chars, duplicates allowed (no DB unique constraint).
- **Client UX:** modal on both web and mobile (not a separate page). After successful create: close modal, refetch list, navigate to the new team's detail page.
- **Out of scope (deferred):** invitations, leaving / removing members, renaming / deleting teams, team avatars, team metadata beyond name + createdAt.
