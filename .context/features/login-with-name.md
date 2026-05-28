# Feature: Login with name & avatar

## Goals

For web and mobile, add this:

- All members should be required to provide first name and last name at login.
- Avatars should use initials from first name / last name.
- In the players list, show first name.
- If there is more than one player with the same first name in a team, display first name and first letter of last name for these players.
- If there is more than one player with the same first name AND first letter of the last name, display first name and last name.
- If there is more than one player with the exact same first AND last name, show first name, last name and a number that gets assigned to the player when he joins the team.
- In any case - if the display name is too long, abbreviate it and show the real display name on hover.
- Allow changing first name / last name on the personal profile page.

## Decisions

- **Existing users:** not in production yet — delete all test users and update the seed to include `firstName` / `lastName`. No backfill / migration prompt needed.
- **Truncation reveal:** on click (web) or tap (mobile), open a small user-card popup showing the full display name. Future iteration: link from the card to the user profile.
- **Numeric suffix on exact duplicates:** do **not** persist a number. Compute on the fly from the order players joined the team (team-join timestamp → rank). When a collision exists, show the number on **all** colliding players (e.g. `Max Müller 1`, `Max Müller 2`), not just the newcomer.
- **Disambiguation scope:** per team only. Cross-team event rosters don't exist yet, so we don't need a cross-team display-name resolver.

## Implementation plan

- **Schema:** add `firstName` and `lastName` to `users`, drop the legacy `name` column. Wipe test data and update seed accordingly.
- **Display-name resolver:** lives in `@teamshaker/utils` (client-side). Signature `resolveTeamDisplayNames(players)` returns `{ userId, displayName, fullName }` for each player, where:
  - `displayName` = disambiguated string per the rules above (`First`, `First L.`, `First Last`, or `First Last N` with `N` derived from team-join order).
  - `fullName` = always `${firstName} ${lastName}`, used for the on-click/tap popup.
- **Truncation:** no length math in shared code. Web uses Tailwind `truncate` (`text-overflow: ellipsis`); mobile uses `<Text numberOfLines={1}>`. Both rely on native layout, which is more accurate than character counts.
- **Popup:** click (web) / tap (mobile) opens a small user card showing `fullName`. Stub for "visit profile" link added but not wired up (future iteration).
- **Avatars:** initials = first letter of `firstName` + first letter of `lastName` (both uppercased). Replaces existing avatar fallback wherever it appears.
