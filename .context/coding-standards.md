# Coding Standards

## ⚠️ Important: Use Latest Stable Versions

This project uses modern, up-to-date tooling.  
Do NOT assume older versions or legacy patterns.

- Next.js → v16 (App Router, Server Components available)
- Tailwind CSS → v4 (@theme, CSS-first config)
- Prisma → v7
- Zod → v4
- React → v19
- Expo → v55 (use Expo Router)

---

### Critical Rules

- Do NOT use Tailwind v3 config patterns on **web** (use the v4 `@theme`
  block in CSS). On **mobile** (NativeWind v4 on Tailwind v3), the CJS
  `tailwind.config.js` with `theme.extend` is the right pattern — that
  exception is intentional.
- Do NOT use deprecated Next.js Pages Router patterns
- Do NOT use outdated Prisma or Zod APIs

---

## TypeScript

- Strict mode enabled
- No `any` types - use proper typing or `unknown`
- Define interfaces for all props, API responses, and data models
- Use type inference where obvious, explicit types where helpful
- If there are zod schemas available, infer types from them

---

## React

- Functional components only (no class components)
- Use hooks for state and side effects
- Keep components focused - one job per component
- Extract reusable logic into custom hooks
- Use React 19 with React Compiler - usually there should be no need for useMemo or useCallback.

---

# 🧱 Monorepo Architecture

The Monorepo will be managed by pnpm

## Structure

```bash
apps/
    web/ # Next.js app
    mobile/ # Expo app
    api/ # Express API
packages/
    api-client/ # typed API client
    validation/ # shared Zod schemas
    design-system/ # tokens (CSS + TS)
```

---

## Core Principles

- API is the single source of truth
- Web and mobile are just clients
- Shared logic lives in packages/
- Avoid framework-specific coupling

---

# 🌐 Next.js (Web App)

## Philosophy

Treat Next.js primarily as a React app shell, not as the backend.

---

## Component Strategy

Server Components:

- optional
- used for public pages or initial fetch

Client Components:

- default for app logic - all interactivity, forms, state

---

## Pattern

```tsx
// Server Component
export default function Page() {
  return <ClientScreen />;
}
```

```tsx
"use client";
export function ClientScreen() {
  // full app logic here
}
```

---

## Data Fetching

### Reads

Option A (preferred): - TanStack Query in client
Option B: - SSR fetch + hydrate into TanStack Query

---

### Writes

- Always via API
- Use TanStack Query mutations
- Use optimistic updates where needed

---

## State Management

Server state:

- TanStack Query

Client state:

- React Context

Do NOT store server data in Context.

---

## Forms

- React Hook Form
- Zod validation (shared)
- API calls via api-client

Avoid Server Actions for shared features.

---

# 📱 Mobile (Expo)

## Adding dependencies

For any package that's part of the Expo or React Native ecosystem
(`expo-*`, `react-native-*`, `@react-native/*`, `@react-navigation/*`,
or any known native module), **use `expo install`** — not `pnpm add` /
`npm install`.

```bash
# from workspace root:
pnpm --filter @teamshaker/mobile dlx expo install <pkg>

# or from inside apps/mobile:
npx expo install <pkg>
```

For pure JS deps that aren't part of the RN/Expo ecosystem (e.g.
`@tanstack/react-query`, `zod`), plain `pnpm add` is fine.

### Why

`expo install` resolves to the version that's been tested with the
installed Expo SDK (the same compatibility matrix `expo-doctor` checks).
`pnpm add` / `npm install` resolve to the latest semver-satisfying
version, which is often ahead of what the SDK was built against and
causes cascading peer-dep mismatches.

### After any mobile dep change

Run from `apps/mobile`:

```bash
pnpm dlx expo-doctor
```

If it flags version mismatches, fix with:

```bash
npx expo install --fix
```

---

# 🔐 Authentication

## Strategy

- short-lived access token (JWT)
- refresh token

---

## Web

Access Token:

- stored in memory
- sent via Authorization header

Refresh Token:

- HTTP-only cookie

CSRF:

- required for /refresh (double submit)

---

## Mobile

Access Token:

- memory

Refresh Token:

- SecureStore / Keychain
- sent in request body or header

CSRF:

- not required

---

## API Endpoints

- POST /auth/register
- POST /auth/login
- POST /auth/refresh
- POST /auth/logout
- GET /auth/me

---

## OAuth (Future)

### Data Model

- users
- auth_accounts (provider-based)

### Rule

External providers (Google, Apple) ONLY verify identity. API ALWAYS issues its own tokens.

---

# 🎨 Styling & Design System

## Stack

- Web: Tailwind CSS v4 (`@theme`, CSS-first config)
- Mobile: NativeWind v4 on Tailwind v3 config
- Shared: `@teamshaker/design-system` — single source of truth

The brand spec lives in `design/claude-handoff/design-system/` (see
`README.md` and `reference/BRAND.md`). Implementation lives in
`packages/design-system/src/`. **The brand spec is the source of truth
when the implementation and the spec disagree.**

---

## Core Principle

Design system = semantic tokens + utilities, named the same on web and
mobile so engineers and designers speak one vocabulary.

---

## Tokens (Single Source of Truth)

Tokens live in `packages/design-system/src/`:

- `tokens.css` — Tailwind v4 `@theme` block, consumed by web
- `tokens.ts` — same values as a TS tree, consumed by mobile's
  `tailwind.config.js` and any non-Tailwind code

Both files must stay in sync. When adding a token, add it to **both**.

### Color families

`pitch` (50–950) · `paper` (100–500) · `turf` (100–700) · `safety`
(100–700) · `sky` (300–700) · `status` (`win` / `loss` / `tie`).

If you need a new value, extend the existing scale (e.g. `paper-600`)
rather than introducing a new family.

### Semantic aliases

Always prefer semantic over raw — semantics flip cleanly between
light and dark, raw stops do not:

| Use | Not |
| --- | --- |
| `bg-bg`, `bg-bg-elevated`, `bg-bg-sunken`, `bg-bg-inverse` | `bg-paper-200`, `bg-pitch-800` |
| `text-fg`, `text-fg-muted`, `text-fg-subtle` | `text-pitch-900`, `text-pitch-600` |
| `text-fg-ondark` (always cream, on dark surfaces like a `tone="photo"` Card) | hardcoded paper |
| `text-fg-onaccent` (always pitch, on `bg-accent`) | hardcoded pitch |
| `text-fg-oninverse` (flips with `bg-bg-inverse`) | hardcoded paper/pitch |
| `bg-accent`, `bg-accent-hover`, `bg-accent-press`, `ring-accent-ring` | `bg-turf-400`, `ring-turf-400` |
| `bg-warm`, `bg-warm-hover`, `text-warm-hover` | `bg-safety-500`, `text-safety-700` |
| `border-border`, `border-border-strong`, `border-border-ondark` | `border-pitch-900/10` |

Reach for raw color stops only:
- Inside the design-system package itself (token definitions, swatches
  in the `/design-system` demo that *document* the raw scale).
- For a one-off accent that is genuinely orthogonal to the brand and
  won't recur — and even then, prefer `status-win`/`loss`/`tie`.

### Type, radius, spacing, shadow

- Type: `font-display` (Instrument Serif), `font-body` (Inter),
  `font-mono` (JetBrains Mono). **Never bold the serif.** Display sizes
  use `tracking-tight`; eyebrows/labels use `tracking-caps`.
- Radius: `rounded-xl` (28px) is the signature card radius; `rounded-pill`
  is the canonical CTA shape; `rounded-md` (14px) for inputs.
- Spacing: 4px base. Card interior padding rarely below 20px on phone,
  28px on desktop.
- Shadow: `shadow-sm` for most cards, `shadow-md` for modals/floaters,
  `shadow-lg` only on hero. Dark surfaces use `shadow-card-dark`. Don't
  stack shadows for "depth".

---

## Light / Dark mode

Both schemes are **system-driven** via `prefers-color-scheme`. There
is no manual toggle, no `.dark` class, no theme provider — the user's
OS setting wins, both web and mobile.

### How it flips

- **Web:** `packages/design-system/src/tokens.css` defines the light
  values inside `@theme` and overrides them inside
  `@media (prefers-color-scheme: dark) { :root { ... } }`. Tailwind v4
  utilities resolve as `var(--color-bg)` etc., so flipping the
  variables at runtime flips every instance — no `dark:` variants
  needed in components.
- **Mobile:** the same pattern in `apps/mobile/global.css` (NativeWind 4
  + react-native-css-interop honor CSS variables and the dark media
  query at runtime). `tailwind.config.js` references `var(--color-X)`
  for the semantic aliases. `app/_layout.tsx` reads `useColorScheme()`
  for the navigator's `contentStyle.backgroundColor` (the one place a
  literal color is required).

### Surface stack at a glance

| Alias | Light | Dark |
| --- | --- | --- |
| `bg` | paper-200 | pitch-900 |
| `bg-elevated` | paper-100 | pitch-700 (lifted card) |
| `bg-sunken` | paper-300 | pitch-950 (deeper than canvas) |
| `bg-inverse` | pitch-800 | paper-200 (true inversion) |
| `accent` | turf-400 | turf-300 (dimmer sibling) |
| `warm` | safety-500 | safety-300 (peach, not flame) |

### Rules

- Use semantic tokens (`bg-bg`, `text-fg`, `bg-accent`, `bg-warm`).
- Never `bg-white dark:bg-black` or other raw-color light/dark pairs.
- Never `dark:` variants for surface or accent colors — the alias
  flip handles it. `dark:` is for content-level decisions only (e.g.
  showing different copy or icons per scheme).
- Don't read `useColorScheme()` to switch styles — let the alias flip
  do the work. Read it only when you need a literal color outside the
  Tailwind/NativeWind layer (navigator `contentStyle`,
  `<StatusBar style="auto">`-style decisions, etc.).
- `tone="inverse"` on a Card means **inverse of canvas** — in light
  mode it's a pitch-800 sidebar block, in dark mode a paper-200 cream
  block. Children use `text-fg-oninverse`. Use `tone="photo"` (still
  always-dark) when you need a literal dark surface, e.g. as a
  backdrop for full-bleed imagery.

---

## Web specifics

- Fonts load via `next/font/google` in `apps/web/src/app/fonts.ts`. They
  expose `--font-display-loaded`, `--font-body-loaded`,
  `--font-mono-loaded` CSS variables on `<html>`. The `@theme` block
  references those with fallbacks, so adding a new app means: load the
  font, set the same variable names.
- `apps/web/src/app/globals.css` ships brand body defaults plus
  editorial helpers `.ts-display`, `.ts-h1`–`.ts-h4`, `.ts-lede`,
  `.ts-eyebrow`, `.ts-label`, `.ts-mono`, `.ts-caption`. Use these in
  prose / hero blocks; reach for Tailwind utilities for one-offs.
- The reference demo lives at `/design-system` — keep it current as the
  system grows.

---

## Mobile specifics (NativeWind)

- NativeWind needs a CJS `tailwind.config.js` and Tailwind v3-style
  `theme.extend`. This is the one place v3 patterns are correct;
  the rule against v3 patterns applies to **web**, not mobile.
- Fonts load via `expo-font` + `@expo-google-fonts/*` in
  `apps/mobile/src/lib/fonts.ts`. Each weight/style is a separate font
  family on RN, so use explicit utilities: `font-display`,
  `font-body-semibold`, `font-mono-medium`, etc. RN's `font-bold` /
  `font-semibold` (weight-only) won't switch families.
- Add `expo-font` and any Expo Google Fonts package via `expo install`.
- `Stack` `contentStyle.backgroundColor` etc. take literal colors —
  import from `@teamshaker/design-system` (`semanticColors.bg`) instead
  of hardcoding hex.
- Use NativeWind for 80–90% of UI; fall back to `StyleSheet` when a
  prop can't be expressed as a class.

---

## Components

Component primitives live next to their app: `apps/web/src/components/ui/`
and `apps/mobile/src/components/ui/`. They share **tokens, naming, and
variant API** but not implementation — web uses HTML elements + CSS
transitions, mobile uses `Pressable`/`Text`/`View`.

Variant API uses `class-variance-authority`:

```tsx
<Button variant="primary" size="md" />
<Badge tone="live" />
<Card tone="dark" />
```

Variant names are stable across platforms. If you add a `tone` or
`variant` value on web, add the equivalent on mobile.

### Brand rules to enforce in code

- **Sentence case everywhere** — buttons, headings, nav, settings.
  Never Title Case.
- **One primary action per screen.** Never two equal-weight filled
  buttons in one row.
- **Press motion is `scale-[0.97]` over 120ms.** Use `duration-120`,
  not the default `duration-150`.
- **Sparingly use emoji.** Operational only (⚽ ✅ ⏱️ 📍 🟢 🔴) and only
  in push/SMS, never in product UI.

### Iconography

Lucide React (web) at `strokeWidth={1.75}`. Sizes: 24 in nav, 20 inline
next to text, 16 in dense lists. Color matches surrounding text by
default; accent colors only for status. Never bold or fill a Lucide
stroke icon — pick a different icon.

---

## Tailwind layers

`@layer base` — body defaults, anchor styling, `::selection`.
`@layer components` — editorial helpers (`.ts-*`) and any extracted
component classes.

---

## Components Strategy

1. Start with utilities
2. Add small classes (.btn, .input)
3. Extract React components after repetition

---

## Variants

Use patterns like:

```tsx
<Button variant="primary" size="md" />
```

---

## Cross-Platform Rule

Shared:

- tokens
- naming
- concepts

Not shared:

- exact implementation
- interaction behavior

---

# Testing

# Testing Guidelines

## Philosophy

Write tests for behavior, business rules, edge cases, and regressions.

Do not write tests just to increase coverage. Avoid brittle tests that only mirror implementation details.

---

## Test Stack

Use modern tooling:

- Vitest for unit/integration tests
- React Testing Library for React components
- MSW for mocked API requests
- Supertest for Express API endpoint tests
- Storybook for complex UI scenarios and visual edge cases

---

## What to Test

### API

Test:

- services with business logic
- auth flows
- validation errors
- permission checks
- important repositories when query logic is non-trivial
- Express endpoints for critical flows

Examples:

- register/login/refresh/logout
- create event
- join event
- leave event
- prevent duplicate registrations
- reject unauthorized access

---

### Web / Next.js

Test:

- important client components
- forms
- validation behavior
- loading/error/empty states
- optimistic updates
- navigation-critical UI

Do not heavily test Server Components unless they contain meaningful logic.

---

### Mobile / Expo

Test:

- shared logic
- forms
- hooks
- important state transitions

Avoid over-testing native layout details.

---

### Shared Packages

Always test:

- Zod schemas
- API client behavior
- utility functions
- permission/business helpers

---

## Storybook

Use Storybook for complex UI scenarios:

- NavBar
- SearchBar
- TeamList
- EventCard
- PlayerAvatar
- forms with validation states

Each complex component should include stories for:

- default
- loading
- empty
- error
- long text
- missing images
- many items
- narrow/mobile layout
- light/dark theme

Storybook is not required for every primitive component.

---

## Testing Principles

Prefer user-facing tests:

Good:

- user types into form
- clicks submit
- sees validation error

Bad:

- test internal state variables
- test implementation details

---

# 🧠 Guiding Principles

- Keep things simple
- Prefer consistency over cleverness
- Share logic, not framework details
- Design for web + mobile from the start

---

## Final Summary

API → business logic + auth + DB
Next.js → web UI (mostly client)
Expo → mobile UI
Shared → validation + tokens + API client

This separation must always be maintained.

```

```
