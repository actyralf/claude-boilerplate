# Data structure for event creation

## Goals

Admins should be able to create events for the team. An event can be one-time or recurring (usual options).
Team members should be able to opt in for the event.
Besides the usual values (date, time, duration, title), an event should also have a minimum and maximum number of participants (both optional) and a deadline for opting in.

Create the data structure for events and event participations/opt-ins in the prisma schema.

## Resolved design (`/feature discuss` — 2026-05-22)

Scope: **Prisma schema only** — three new models plus back-relations, the
migration, and a client regenerate. No API routes, validation schemas,
services, or UI.

### Recurrence — "Series + occurrences"

`EventSeries` holds the recurrence rule; every occurrence is its own
concrete `Event` row. A one-time event is just an `Event` with
`seriesId = null` (no series row at all). A later API feature owns the
"generation step" that expands a series rule into `Event` rows — this
feature only provides the schema to hold the rule.

- `frequency`: string — `"daily" | "weekly" | "monthly"`.
- `interval`: int, default 1 (weekly + interval 2 = every two weeks).
- `until`: nullable DateTime — `null` = open-ended.

### Event content lives on each Event row

Title, timing, caps and deadline live on `Event`, not `EventSeries`, so a
single occurrence can later be edited or cancelled independently. The
series row is purely the recurrence rule + grouping handle.

- `title`: string
- `startsAt`: DateTime — one instant (date + time combined)
- `durationMinutes`: int
- `minParticipants` / `maxParticipants`: nullable int (both optional)
- `optInDeadline`: nullable DateTime
- `teamId`: required — one-time events have no series, so the team link is
  always direct on `Event`
- `createdById`: the admin who created it
- `seriesId`: nullable — `null` = one-time

### Opt-ins — `EventParticipation` with a status

Join row keyed `@@id([eventId, userId])` (one opt-in per member per
event). Carries `status` (`"going" | "waitlisted" | "cancelled"`, default
`"going"`) so a waitlist works once `maxParticipants` is reached and
cancellations keep history. `optedInAt` timestamp for first-come ordering.

### Conventions (match the existing schema)

- `@id @default(cuid())`, `createdAt @default(now())`, `updatedAt @updatedAt`.
- snake_case plural `@@map`: `event_series`, `events`, `event_participations`.
- Enum-like fields are **validated strings, not Prisma enums** — matches
  `TeamMember.role` and `TeamApplication.status`.
- `onDelete`: `Event.team`, `EventSeries.team`, `Event.series`,
  `EventParticipation.event`, `EventParticipation.user` → `Cascade`;
  `Event.createdBy` → `Restrict` (matches `Team.createdBy`).

### Proposed models

```prisma
model EventSeries {
  id        String    @id @default(cuid())
  teamId    String
  frequency String                      // "daily" | "weekly" | "monthly"
  interval  Int       @default(1)
  until     DateTime?                    // null = open-ended
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt

  team   Team    @relation(fields: [teamId], references: [id], onDelete: Cascade)
  events Event[]

  @@index([teamId])
  @@map("event_series")
}

model Event {
  id              String    @id @default(cuid())
  teamId          String
  createdById     String
  seriesId        String?                  // null = one-time event
  title           String
  startsAt        DateTime
  durationMinutes Int
  minParticipants Int?
  maxParticipants Int?
  optInDeadline   DateTime?
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt

  team           Team                 @relation(fields: [teamId], references: [id], onDelete: Cascade)
  createdBy      User                 @relation("EventCreator", fields: [createdById], references: [id], onDelete: Restrict)
  series         EventSeries?         @relation(fields: [seriesId], references: [id], onDelete: Cascade)
  participations EventParticipation[]

  @@index([teamId])
  @@index([seriesId])
  @@map("events")
}

model EventParticipation {
  eventId   String
  userId    String
  status    String   @default("going")   // "going" | "waitlisted" | "cancelled"
  optedInAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  event Event @relation(fields: [eventId], references: [id], onDelete: Cascade)
  user  User  @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@id([eventId, userId])
  @@index([userId])
  @@map("event_participations")
}
```

Back-relations to add to existing models:

- `User`: `createdEvents Event[] @relation("EventCreator")` and
  `eventParticipations EventParticipation[]`
- `Team`: `events Event[]` and `eventSeries EventSeries[]`
