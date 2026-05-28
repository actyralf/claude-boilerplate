# Refactoring: Join a team

## Goals

- Replace the oversized "Share" Card on the team Members tab with a subtle inline
  "Invite" row containing two text-link triggers (icon + label):
  - "Copy link" — copies the join URL directly (2s "Copied!" feedback)
  - "Show QR" — opens the share dialog
- Build a share dialog (`ShareTeamDialog`) showing only the team name + QR code:
  - Web (≥ md): centered dialog with overlay, `max-w-sm` (~384px)
  - Responsive mobile (< md): full-screen, with Teamshaker mark + "Join us at
    Teamshaker" tagline above the team name
  - Close affordance: X button + Escape key + overlay click (desktop only)
- Only render the "Pending applications" card when there are pending applications,
  and visually highlight it (warm border + count badge) when shown
- Web only — the native Expo app was out of scope for this iteration

## Notes

- Reuse existing join-link generation and the `react-qr-code` library
- Modal lives in `apps/web/src/components/teams/ShareTeamDialog.tsx`, following
  the existing `CreateTeamDialog` overlay pattern
- New primitive `apps/web/src/components/ui/LinkButton.tsx` for the subtle
  text-link triggers (the existing `Button` variants were too prominent)
- No Storybook stories — verified live in-browser at desktop (1280) and phone (390) widths
- No API changes — no new tests
