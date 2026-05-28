# Feature: Mobile Login Form

Implement the mobile sign-in screen specified in
`design/claude-handoff/login-forms/` (the `LoginPhotoHero` variant in
`login-screens.jsx` / `Login.html` is the source of truth for visuals and
copy). Wire it into the existing Expo app and the existing `/auth/*` API.

## Goals

### Visual / layout (per handoff)

- New route `apps/mobile/app/login.tsx` outside `(tabs)`, rendered
  full-bleed (no tab bar, no safe-area gutters at top/bottom of background).
- Layered photo hero, back to front:
  1. `soccer-night.jpg` background, `cover` / `center`.
  2. Uniform darken layer `rgb(28 35 22 / 0.55)` — load-bearing for
     legibility, do not omit.
  3. Bottom gradient
     `linear-gradient(180deg, rgb(28 35 22 / 0.15) 0%,
      rgb(28 35 22 / 0) 30%, rgb(28 35 22 / 0.5) 75%,
      rgb(28 35 22 / 0.85) 100%)`.
- Brand wordmark top-left (`teamshaker-logo-dark.svg`), 24px from edges,
  ~64px from top (respect safe-area inset).
- Editorial block above the form card:
  - Eyebrow "Sunday-league sized" — `font-body` 11px / weight 600 /
    `tracking-caps` / uppercase / `text-accent` (turf-400) /
    margin-bottom 10.
  - Headline "Find a side. \n *Shake* the lineup." — `font-display`
    44 / line-height 1.02 / `tracking-tight` / `text-fg-ondark` (paper-100).
    "Shake" wraps in italic + `text-accent`. Apply text-shadow
    `0 2px 24px rgb(28 35 22 / 0.55), 0 1px 2px rgb(28 35 22 / 0.4)`
    (use RN `textShadow*` props since CSS shadow won't work on `<Text>`).
- Frosted form card, `bottom: 36`, horizontal 16:
  - Background `rgb(251 248 239 / 0.82)` over `expo-blur` `BlurView`
    (`intensity` ≈ 50, `tint="light"`, plus `experimentalBlurMethod="dimezisBlurView"`
    on Android if needed). RN has no `backdrop-filter`.
  - `borderRadius: 28`, padding `24 / 22 / 22`, shadow
    `0 24px 60px rgb(0 0 0 / 0.35)` (RN `shadow*` + Android `elevation`).
  - Title "Welcome back." — `font-display` 28 / line-height 1.1 /
    `text-fg`.
  - Subtitle "Sign in to see Wednesday's squad." — body 13 /
    `text-fg-muted`.
  - Email field: `Mail` icon (lucide-react-native, stroke 1.75, 18px) +
    text input. Container `bg-bg-elevated` (paper-100), `border-border-strong`
    1px, `rounded-md` (14), padding 14.
  - Password field: same shape, `Lock` icon, `Eye` / `EyeOff` toggle on
    the right that flips `secureTextEntry`.
  - "Forgot?" link right-aligned above CTA — body 12 / weight 500 /
    `text-fg-muted` (pitch-700).
  - Primary CTA: full-width pill (`rounded-pill`), padding 16,
    `bg-accent`, `text-fg-onaccent`, body 15 / weight 600. Label "Sign in"
    + `ArrowRight` icon.
  - Divider "or" — hairline rules with the word centered, body 11 /
    `tracking-caps` / uppercase / `text-fg-subtle`.
  - Social row: two equal pills "Apple" / "Google" side-by-side — paper
    background, `border-border-strong` 1px stroke. **See behavior below.**
- Press motion `scale-[0.97]` over 120ms on every tappable.
- Sentence case everywhere; brand voice on errors (no "Oops!").

### Behavior

- `react-hook-form` + zod for validation.
- Reuse / add a shared `loginSchema` in `packages/validation/`. API and
  client must validate against the same shape.
- Email validated RFC-style on blur; password non-empty for sign-in
  (defer length rules to backend per the handoff).
- Inline errors only after first submit attempt; live-clear on edit.
- Submit → `POST /auth/login` via `packages/api-client`, mobile semantics
  (refresh token in body, access in memory).
- States covered: default, focused (2px `accent` outline at 30% alpha,
  no layout shift), filled, error (1px `border-warm` + helper text),
  disabled, loading (CTA spinner + label "Signing in…").
- Top-level error band when the API returns a non-field error
  (network / 401), copy in brand voice.

### Auth plumbing (minimum to make the form useful)

- `apps/mobile/src/lib/auth/AuthProvider.tsx` — context exposing
  `{ user, accessToken, isLoading, login, logout }`.
- `apps/mobile/src/lib/auth/storage.ts` — `expo-secure-store` wrapper for
  the refresh token. Install via `expo install expo-secure-store`.
- Cold-start hydration: on mount, if a refresh token exists in
  SecureStore, call `/auth/refresh` then `/auth/me`; show a splash while
  this resolves.
- Route guard in `apps/mobile/app/_layout.tsx`: unauthed → `/login`,
  authed → `(tabs)`.
- Successful login → navigate to `(tabs)` (Play tab is index).
- TanStack Query `useMutation` for the login call, not bare `fetch`.

### Register screen (in scope — locked decision)

A minimal "Create account" sibling route so new users can reach the
app without an API client.

- New route `apps/mobile/app/register.tsx`, also outside `(tabs)`.
- Same visual idiom as login: photo hero (`soccer-night.jpg`) + darken
  + bottom gradient + cream wordmark top-left, frosted form card at
  the bottom. Reuse the same primitives — do not fork.
- Editorial block copy: eyebrow "New club night" / headline
  "Make your first squad." (placeholder — confirm tone before commit).
- Card title "Create your account." subtitle "Takes a minute."
- Fields: email + password only. **No confirm-password** (the API
  validates length / strength; surface backend errors inline). Do
  enforce the shared `registerSchema` from `packages/validation/`
  — add it there alongside `loginSchema` if missing.
- Primary CTA "Create account" + `ArrowRight`.
- Footer line under the social-equivalent area:
  "Already a member? Sign in" — links back to `/login`.
- Submit → `POST /auth/register` via `packages/api-client`. The API
  returns the same `{ accessToken, refreshToken, user }` shape as
  login (verify in `apps/api/src/features/auth/` before relying on
  this — if it doesn't, either change it there or call `/auth/login`
  immediately after register).
- On success: persist refresh token to SecureStore and navigate to
  `(tabs)` — same path as login.
- Linked from login: footer line under the social row reading
  "New here? Create an account" → `/register`.

### Out of scope (deferred)

- Forgot-password flow (backend endpoint doesn't exist) — render
  "Forgot?" link with a "Coming soon" alert on tap.
- Apple / Google OAuth (per coding standards, OAuth is "Future"; the
  auth API was scoped to email/password only) — render the Apple +
  Google pills with a "Coming soon" alert on tap.
- "Remember me" — desktop-only in the handoff.
- Email verification.
- Web login form (separate feature; the desktop variant in the handoff
  is for a future web feature).

## Locked decisions

1. **Apple / Google buttons** — render visually per the design;
   tapping shows a "Coming soon" alert. Same handler for both for now.
2. **"Forgot?" link** — render visually; tap shows the same
   "Coming soon" alert.
3. **Sign-up** — add a minimal "Create account" sibling screen
   (specced above). Linked from login as "New here? Create an account".
4. **Hero photo** — copy `soccer-night.jpg` into
   `apps/mobile/assets/photos/soccer-night.jpg` and reference via
   `require()` from the bundler.

## Implementation notes

- `BlurView` from `expo-blur` is the only way to get the frosted card
  effect on RN. Wrap the card content in `BlurView`; place the
  translucent paper fill on top of it (or use `BlurView`'s `tint` plus
  a translucent overlay).
- Text shadow on the headline: use the RN `textShadowColor`,
  `textShadowOffset`, `textShadowRadius` style props directly, not a
  Tailwind class.
- Lucide icons: import from `lucide-react-native`, stroke 1.75. Add via
  `pnpm add` (it's a pure-JS package, not Expo-managed).
- Status bar over the photo should be light content
  (`<StatusBar style="light" />` in this route only — the rest of the
  app is theme-driven).
- Run `pnpm dlx expo-doctor` after dep installs.
- Smoke-test golden path + a wrong-password attempt in Expo Go before
  commit.
