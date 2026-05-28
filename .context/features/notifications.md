# Feature: Notification service

The API should have a notification service (in /features)

For now, notifications should be sent by email, later we might add additional channels
like SMS (or WhatsApp - is that possible?).

Notifications could be:

- Registration: email verification

- User applies for team membership

- New chat message

- New event notification

- etc.

We need a structure that allows to create templates for different types of notifications for multiple channels.

It should be possible to "plug in" additional channels (like SMS) later.

Later, users should be able to configure notification settings, but I don't think that should be part of the notification service itself (topic for discussion)

For email notification, I want to use the resend API (https://resend.com/docs/introduction)

Resend has a template system that can use react email (https://react.email/) templates.

I don't need fancy templates but a reliable clean layout that transports teamshakers brand identity would be nice.

I have no experience with react email, this is also topic for discussion.

## Decisions (from /feature discuss, 2026-05-10)

### Framing

This feature ships **infrastructure**: a robust notification system that
future features (chat, events, team applications, email verification,
etc.) will plug into. It is intentionally not a feature that ships
notifications — it ships the *system* that ships notifications.

### Scope

- **The only triggered notification in this feature:** welcome email
  on successful `POST /auth/register`. Included as proof that the
  pipeline works end-to-end, not as user-facing value beyond a "you
  registered" pat on the back.
- **Out of scope (each lands as its own future feature):** every other
  notification trigger (team join request, chat message, event
  created, email verification, etc.), notification preferences,
  in-app notifications, non-email channels (SMS, WhatsApp),
  persistence / log tables, async queue / job runner.
- **Test of whether the architecture is clean enough:** adding a new
  notification *type* later should be (1) a new template component,
  (2) one new entry in the per-(type, channel) renderer table in
  `dispatch.ts`, (3) one `sendNotification(...)` call from wherever
  the trigger lives. Adding a new *channel* later should be (a) one
  new key in `ChannelArgs` in `channel.ts`, (b) a new file in
  `channels/` registering against the existing `Channel` interface,
  and (c) optionally a new renderer entry on existing notification
  defs that should also fire on the new channel. One-line touches in
  the core files — small, but not literally zero.

### Architecture

- **Pluggable channel registry.** A `Channel` interface lives in the
  notifications feature folder; a module-level registry maps channel
  keys to implementations. `EmailChannel` (Resend) is the only one
  registered for v1. Adding `SmsChannel` or `WhatsAppChannel` later
  is a new file in `notifications/channels/`, not a refactor.
- **Templates per `(type, channel)`.** Each notification type has one
  template per channel it supports. v1 ships `WelcomeEmail`; an
  eventual SMS welcome would be a separate `WelcomeSms` template.
- **Shared React Email layout.** `<EmailLayout>` owns logo, hero
  band, body container, and footer; per-notification components
  contribute body content only. Standard React Email pattern,
  consistent brand, lower drift risk.
- **Visual baseline.** Light body (paper-200 bg, pitch-900 text) with
  a dark hero band at the top (pitch-900 bg, paper-100 wordmark).
  Primary CTA matches the `<Button variant="primary">` brand
  (turf-400 bg, pitch onaccent text, rounded-pill). Outlook
  desktop + Gmail dark-mode are unaffected by the light body; the
  hero band tolerates the auto-flip because it's already dark.
- **Reserved preferences hook.** `userPrefersChannel(userId, type,
  channel) → boolean` lives in `notifications/preferences.ts` with
  a `return true` default. The future preferences feature swaps the
  implementation without touching the dispatch core.
- **Synchronous dispatch in v1.** The registration handler `await`s
  `sendNotification(userId, 'welcome')`. Resend p50 ~200ms is
  acceptable on a one-off signup. A queue (BullMQ / pg-boss / etc.)
  arrives when a high-volume notification (chat) ships.
- **Resend failure ≠ registration failure.** If Resend errors,
  registration still returns 201; the email failure is logged
  server-side via `console.error` for now. Worst case: user
  registers but doesn't get a welcome — they're already logged in.
- **No `notification_log` table in v1.** Resend's dashboard provides
  delivery audit externally; idempotency isn't needed for a one-shot
  welcome. Add a DB log when we have notifications that need retry
  or dedupe.

### Folder layout

```
apps/api/src/features/notifications/
  index.ts              # public exports
  channel.ts            # Channel interface + module registry
  channels/
    email.ts            # ResendEmailChannel impl (wraps `resend` SDK)
  dispatch.ts           # sendNotification(userId, type, payload?)
  preferences.ts        # userPrefersChannel hook (return true default)
  templates/
    EmailLayout.tsx     # shared React Email layout
    WelcomeEmail.tsx    # v1 template
  __tests__/
    dispatch.test.ts    # mocks Resend SDK, verifies dispatch flow
    channel.test.ts     # registry behavior
```

### Resend / config

- **API key:** `RESEND_API_KEY` env var, documented in `.env.example`.
  User will create the key.
- **From address:** `EMAIL_FROM` env var (e.g.
  `noreply@yourdomain.com`). User will verify a sending
  domain/address in Resend before merge — kept open in the spec
  until then. Tests don't depend on it.
- **Local dev fallback:** if `RESEND_API_KEY` is unset, the
  `EmailChannel` short-circuits to `console.info` instead of
  throwing, so signup still works in environments without a key.
  No real network call happens unless a real key is provided.

### Test approach

- Unit-test `dispatch.ts` with a stubbed `EmailChannel` — verifies
  the right template renders, the right `to` is computed, and the
  preferences hook is honored.
- Unit-test the registry's `register` / `get` semantics.
- Integration-style test in `auth.test.ts`: register a user, assert
  the (mocked) email channel was called with `type: 'welcome'`. The
  Resend SDK itself is mocked at the module level via
  `vi.mock('resend', ...)`.
