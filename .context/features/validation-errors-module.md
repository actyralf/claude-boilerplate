# Validation errors module

## Goals

Move the cross-cutting error schemas out of
`packages/validation/src/auth.ts` (where they were originally placed for
the auth feature) into a dedicated
`packages/validation/src/errors.ts` module.

Affected definitions:

- `ErrorCodeSchema` — the `z.enum([...])` of every valid error code
- `ErrorCode` — the inferred type
- `ErrorResponseSchema` — the `{ error: { code, message } }` response shape

The package's `index.ts` already re-exports everything via wildcard
`export * from`, so consumers who import from the package root
(`@teamshaker/validation`) shouldn't need to change anything. The one
known consumer of `ErrorCode` is `apps/api/src/errors.ts` — verify its
import still resolves.

## Notes

- Pure refactor — no behavioural change. Existing tests cover behaviour
  and should still pass; no new tests.
- Originally flagged in the Events API feature review and recorded in
  feature history as "small refactor for a different day."
- The schema has been extended by multiple features
  (`not_found`, `already_member`, `application_pending`,
  `application_decided`, `opt_in_closed`, `already_opted_in`) — its
  home alongside the auth-specific schemas is misleading.
- Out of scope: changing any error code value, the error response
  shape, or how `ApiError` is constructed inside feature folders.
