# Invite team members — mobile

Port the recently-shipped web "Invite team members" UX to the native
Expo app. Bring the mobile Members tab in line with what the web tab
became, using mobile-native primitives.

## Goals

- **Inline Invite row** on the mobile Members tab (replaces the previous
  big Share Card):
  - `INVITE` eyebrow + two text-link triggers (Copy link / Show QR), each
    with a Lucide icon
  - Copy link copies the join URL via `expo-clipboard` with a 2-second
    "Copied!" feedback and a light haptic on success
  - Show QR opens the share dialog
- **`ShareTeamDialog` mobile component** — full-screen RN `Modal`:
  - Teamshaker mark + "Join us at Teamshaker" tagline + team name +
    centered QR (300px)
  - Close affordance (X button + RN `onRequestClose` for hardware back)
  - QR sits in flow below the header (avoids overlap on short devices)
  - Wrapped in its own `SafeAreaProvider` so top insets work — the root
    `SafeAreaProvider` doesn't reach into native Modal windows, so
    without this the close X collides with the dynamic island
- **Pending applications, on demand only** — render only when
  `applications.length > 0`, with a warm border + count pill (parity
  with web)
- **Remove the redundant `Members / Roster` section header** from the
  mobile Members tab (the tab navigator already says "Members")
- **Remove the disabled "Join with code" button** from the mobile
  `(tabs)/teams.tsx` — the underlying flow doesn't exist yet
- **Add a `LinkButton` mobile primitive** mirroring the web one
- **Tighten the default `Card` padding** from `p-6` to `p-4` (16px) —
  applies to every mobile screen using `Card`

## Notes

- Web reference shipped 2026-05-14 — see
  `.context/feature-history.md` ("Refactor Join a Team") for the
  shipped web behaviour
- Mobile Members tab uses `useGlobalSearchParams` (not
  `useLocalSearchParams`) to read `teamId` — the param sits on the
  parent `[teamId]/_layout.tsx` segment, so the local hook returns
  `undefined` from a child route. Same convention should apply to any
  future tab child that needs `teamId`.
- Logo asset: rendered via inline SVG XML + `SvgXml` from
  `react-native-svg` (matches `apps/mobile/src/components/auth/Wordmark.tsx`).
  No Metro/native-build changes needed.
- Haptics: light `Haptics.selectionAsync()` on a successful Copy link.
  `expo-haptics` installed via `expo install` (per project rule).
- No API changes; no new tests.
