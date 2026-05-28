# Feature: Auth API

## Goals

Create and test the relevant endpoints for the authentication system described in coding-standards.md. Create a feature folder `src/features/auth` to hold relevant routers, controllers and services.

Build these endpoints:

    - `POST /auth/register`
    - `POST /auth/login`
    - `POST /auth/logout`
    - `POST /auth/refresh`
    - `GET /auth/me`

Make sure to handle mobile clients and web clients differently:

Refresh token comes with HTTP only cookie for web and with request body for mobile.

Write relevant tests.

Don't handle any OAuth providers yet, handle only the email/password case.

Don't send verification emails yet, we will add this later.
