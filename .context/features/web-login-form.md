# Feature: Web Login Form

Implement web sign-in / sign-up with feature parity to the just-shipped
mobile login. Use `design/claude-handoff/login-forms/` as the visual
source of truth — the bundle includes the desktop variant
(`Login Desktop.html` / `login-desktop.jsx` → `LoginDesktop`). No
small-screen design exists; we propose mirroring the mobile photo-hero
composition below the `md` breakpoint.

## Goals

### Visual / layout

- New top-level routes `apps/web/src/app/login/page.tsx` and
  `register/page.tsx` (no `(auth)/` group). They sit outside `(app)`
  so the sidebar doesn't render; each page owns its own photo-hero
  shell, no shared `layout.tsx` needed.
- **Desktop (`md` and up)** — two-column per the handoff's
  `LoginDesktop`:
  - Left column (~53% width, `minmax(0, 1.05fr)`): full-bleed
    `soccer-night.jpg` cover/center, uniform 0.55 dark wash, diagonal
    gradient (`linear-gradient(135deg, rgb(28 35 22 / 0.35) 0%,
    rgb(28 35 22 / 0.05) 35%, rgb(28 35 22 / 0.55) 100%)`), faint
    pitch-marking SVG decoration (900×900, opacity 0.06, anchored
    `left: -160px`, vertically centered). Brand mark + wordmark
    top-left at 40 / 56. Editorial moment bottom-left at 56 / 56,
    max-width 640: eyebrow "Sunday-league sized", H1 88px display
    "Find a side. *Shake* the lineup. Play.", body para 17px paper-100
    @ 0.82 alpha, max-width 460.
  - Right column (~47% width, `minmax(0, 0.95fr)`): page background
    `--paper-200`, padding 40 / 56. Centered form, max-width 420,
    margin auto. Eyebrow "Sign in" body 12 / 0.14em / uppercase /
    pitch-600. H2 "Welcome back." 56px display. Lead para 16 /
    pitch-600. Labelled email + password fields, "Forgot?" right of
    password label. Primary CTA "Sign in" full-width pill, body 16 /
    weight 600. Divider "OR". Social row Apple + Google equal pills.
    Footer row at bottom: "© 2026 Teamshaker" left, "New here? Create
    an account" link right (replace handoff's "Terms / Privacy / Help"
    + "Start a squad" with the simpler mobile parity).
- **Below `md`** — mirror the mobile photo-hero composition (no
  desktop design exists, this is our proposal): full-bleed
  `soccer-night.jpg` photo hero with the uniform 0.55 darken + bottom
  gradient, cream wordmark top-left, frosted card pinned to the bottom
  with "Welcome back." + form. Same fields, same CTAs, same links.
  Web has real `backdrop-filter: blur(24px) saturate(140%)` so the
  frosted card uses a CSS class — no `BlurView`.
- **Skip** the live-ticker pill, "EN · GBP" locale toggle, "Start a
  squad" outline pill, remember-me checkbox, "Terms / Privacy / Help"
  footer links, and the editorial body paragraph below the H1 on
  mobile breakpoint. We ship the same scope as mobile.
- Press motion `scale-[0.97]` over 120ms on every tappable. Sentence
  case throughout. Brand voice on errors (no "Oops!").

### Behavior

- `react-hook-form` + zod against shared
  `LoginRequestSchema` / `RegisterRequestSchema` from
  `@teamshaker/validation` — no new schema needed.
- RFC email validated on blur, password non-empty for sign-in.
  Inline errors only after first submit, live-clear on edit.
- Submit → `POST /auth/login` (or `/auth/register`) via
  `packages/api-client`, **web semantics** (refresh token in
  `HttpOnly` cookie, access token in memory, CSRF double-submit on
  `/auth/refresh`). TanStack Query `useMutation`.
- `⌘+Enter` / `Ctrl+Enter` submits (web ergonomic). Field tab order
  top-to-bottom.
- States: default · focused (2px `accent-ring` outline, no layout
  shift — match mobile's full-strength choice) · filled · error
  (1px `safety-500` border + helper text below field) · disabled
  · loading (CTA shows spinner + label "Signing in…").
- Top-level error band when the API returns a non-field error
  (network / 401 / `email_taken`) in brand voice.
- Hover (desktop CTA): translate-y -1px, shadow `0 8px 24px
  rgb(200 224 74 / 0.4)`, 160ms ease, per the handoff.

### Auth plumbing

- `apps/web/src/lib/auth/AuthProvider.tsx` — client context exposing
  `{ user, accessToken, isLoading, login, register, logout }`. Mirror
  the mobile shape so future code can consume the same interface.
- **No SecureStore on web** — refresh token persists in the
  `HttpOnly` cookie set by the API.
- Cold-start hydration: on mount, attempt `POST /auth/refresh`
  (sends the cookie + CSRF header); on success, call `/auth/me`
  to fetch the user; resolve with a splash state (`isLoading: true`)
  while in flight. `refreshWeb` already exists in `api-client`.
- CSRF token: read from the cookie set by the API (per existing
  cookies.ts in `apps/api`) and echo it in `X-CSRF-Token` on
  `/auth/refresh` + `/auth/logout`. The api-client's `refreshWeb`
  / `logoutWeb` already accept `csrfToken`. We just need a small
  `getCsrfToken()` helper that reads the cookie.
- Successful login → navigate to `/play`.
- Wire the provider in `apps/web/src/app/layout.tsx` next to the
  existing `QueryProvider` so the whole tree (auth + app routes)
  has access.

### Route guard

- A small client-side guard component used in either `(app)/layout.tsx`
  or as a wrapper in each `(app)` page: while `isLoading` show a
  centered spinner; once resolved, if `!user`, `router.replace('/login')`.
  Same logic, inverse on auth screens (if `user`, replace to `/play`).
- Top-level `app/page.tsx` becomes a client component that reads
  `useAuth` and renders a `<Redirect>` (or `router.replace`) to
  `/login` or `/play`. Mirrors the mobile pattern; the protected
  routes already need a client guard for hydration-aware splash, so
  staying client-side keeps the auth flow consistent. (No SSR cookie
  peek — that path is rejected.)

### Profile page — Sign out

- `apps/web/src/app/(app)/profile/page.tsx` already exists from the
  Web Navigation feature. Add:
  - Display the signed-in email.
  - "Sign out" ghost button bottom of the page that calls
    `useAuth().logout()`. After logout, route guard bounces to
    `/login`.

### Locked decisions

1. **Apple / Google buttons** render visually per the design;
   tapping shows a "Coming soon" toast / alert. Same handler for both.
2. **"Forgot?" link** renders; tap shows the "Coming soon" toast / alert.
3. **Sign-up** is a sibling page mirroring mobile: minimal email +
   password, no confirm-password (backend validates length / strength
   and surfaces errors), "Already a member? Sign in" link back.
4. **Hero photo** copy `soccer-night.jpg` to
   `apps/web/public/photos/soccer-night.jpg` (static-served; no
   require()). Reference via `/photos/soccer-night.jpg`.
5. **Auth screens always-light**, same call as mobile — the photo +
   cream-frosted-card composition is the brand moment. `tone="photo"`
   carve-out per CLAUDE.md. Use raw color stops or the `dark:` opt-out
   pattern; prefer raw stops for consistency with mobile.

### Out of scope (deferred — same as mobile)

- Forgot-password flow (no backend endpoint).
- Apple / Google OAuth (Future per coding-standards).
- Remember-me (the desktop handoff has it; we drop for parity).
- Email verification.
- Localization toggles, live ticker pill, footer link list.

## Notes

- **Source of truth** is `design/claude-handoff/login-forms/README.md`
  + the `LoginDesktop` prototype in `login-desktop.jsx`. Brand rules
  from the brand spec still apply (sentence case, one primary action,
  press 0.97 / 120ms, no "Oops!").
- **Web uses the existing api-client** (`login`, `register`,
  `refreshWeb`, `logoutWeb`, `getMe`). `clientType: 'web'` triggers
  cookie-based refresh-token semantics.
- **Sidebar should not render** on auth screens. Auth pages live as
  top-level routes outside `(app)`, which is where the Sidebar layout
  is registered.
- **Wordmark** — the web app already uses
  `/logo/teamshaker-logo-dark.svg` and `/logo/teamshaker-logo.svg`
  via `<picture>` / `<img>` in `Sidebar.tsx`. Reuse those assets.
  No SVG inlining needed (web has native SVG support).
- **Frosted card on web** uses CSS `backdrop-filter` directly — no
  `BlurView`, no extra dependency. Set
  `background: rgb(251 248 239 / 0.82)` over
  `backdrop-filter: blur(24px) saturate(140%)` (and the `-webkit-`
  fallback).
- **Decorative pitch-marking SVG** for the desktop hero — inline as
  a small JSX SVG component (not a separate asset). Keep stroke at
  2 / opacity 0.06 / `#fbf8ef`.
- **Smoke-test before commit**: golden path on desktop + mobile
  viewport, wrong password, register golden + duplicate email.
- **Coding standards reminder**: Tailwind v4 `@theme` (no v3
  config), Next.js 16 App Router, "use client" only where needed
  (form interactivity yes, brand SVG decoration no). React 19
  compiler — usually no `useMemo` / `useCallback`.
