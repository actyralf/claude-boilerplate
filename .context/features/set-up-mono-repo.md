# Feature: Set up Monorepo

## Goals

Set up the Monorepo according to the architecture.
There should be:

- An Express API with TypeScript, connected to my local Postgres via Prisma
  - There should be a User model in the Prisma schema (see auth section in .context/coding-standards.md)
  - There should be a seed script that creates two users (a@test.com and b@test.com), hashes their (simple) passwords and stores them in DB
  - The API should have a `/health` route that connects to the database and checks if it can read the users table

- A boilerplate Next.js app with TypeScript and Tailwind

- A boilerplate Expo app with Expo Router and NativeWind.

- A shared folder with:
  - An API client that calls the `/health` route
  - A shared zod schema for the `GET /health` response
  - A minimal shared design system with just one combination of foreground/background color to test theming. We will work on the actual design system in a later feature.

- pnpm scripts to
  - Start the API
  - Start the Web app
  - Start the mobile app
  - Run database migrations
  - Run a DB reset script
  - Run the DB seed script
  - Run the linter
  - Run a TypeScript check
  - Run build
  - Run tests
