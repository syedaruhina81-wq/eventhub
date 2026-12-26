# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

EventHub is a full-stack event ticket booking platform built for QA training. Each user operates in an isolated sandbox: they see the shared static events plus only their own events and bookings.

- **Frontend** (`frontend/`, port 3000): Next.js 14 App Router, React 18, TypeScript/JSX mix, Tailwind, React Query v5
- **Backend** (`backend/`, port 3001): Express (CommonJS JavaScript), Prisma 5, MySQL 8+, JWT auth
- **Tests** (`tests/`): Playwright E2E, Chromium only. There are no unit or API test suites.

## Commands

Run from the repo root unless noted.

```bash
npm install && npm run setup   # Root deps (Playwright, concurrently), then backend + frontend
npm run db:push                # Push Prisma schema to the DB (non-interactive)
npm run migrate                # prisma migrate dev (interactive, creates migration files)
npm run seed                   # Upsert static events + test users
npm run dev                    # Start frontend + backend
npm run build                  # Production build of the frontend

npm run test                                               # All Playwright tests
npx playwright test tests/<file>.spec.js --reporter=line   # One file
npx playwright test -g "TC-001" --reporter=line            # One test by title
npm run test:ui                                            # Playwright UI mode
docker compose up --build                                  # Tests in the Playwright container
```

Setup needs `backend/.env` and `frontend/.env.local`; copy the adjacent `.example` files. Swagger UI is at http://localhost:3001/api/docs.

`npm run lint` uses `next/core-web-vitals`. CI has no separate lint step, but `next build` runs lint and fails on errors, so lint errors block PRs and deploys. The checks PRs must pass are:

```bash
cd frontend && npx tsc --noEmit && npm run build
cd backend && npx prisma validate && npx prisma format   # CI fails if format changes schema.prisma
```

**`npm run seed` deletes every user-created event in the database**, along with its bookings. Static events are upserted by title.

## Tests run against production

`playwright.config.ts` sets `baseURL` to `https://eventhub.rahulshettyacademy.com`, the existing spec hardcodes the same URL, and there is no `webServer`. Tests therefore do not exercise local code changes unless both are pointed at `http://localhost:3000`. They share one real account, and some clear all of its bookings, so keep them serial.

## Backend architecture

Routes → Controllers → Services → Repositories → Prisma

- Controllers are thin: they pass `req.user.userId` to the service and forward errors with `next(err)`. Business rules and ownership checks live in services.
- Services throw the domain errors in `src/utils/errors.js`; `src/middleware/errorHandler.js` maps those and Prisma error codes to HTTP statuses. Responses are `{ success, data, pagination? }` or `{ success: false, error, details? }`.
- All `/api/events` and `/api/bookings` routes require a Bearer token. Swagger docs are JSDoc comments in the route files, so update them with the route.
- In `bookingRoutes.js`, `/ref/:ref` must stay above `/:id`.

### Seat availability is computed per user

`Event.availableSeats` in the DB is normally not changed by booking or cancelling. The API returns the stored value minus the current user's booked quantity (`withPersonalSeats` in `eventService.js`; the same calculation is in `bookingService.createBooking`). Cancelling deletes the booking row, which restores the seats implicitly, so do not add an increment.

The exception: when a user at the booking limit has bookings only for the event being booked, the oldest one is pruned and `availableSeats` is permanently decremented so that the visible count still drops.

## Frontend architecture

- `lib/providers.jsx` wires up auth, React Query and toasts. `AuthGuard` redirects unauthenticated users client-side. The JWT is stored in `localStorage` under `eventhub_token`.
- Pages fetch through the hooks in `lib/hooks/`; booking mutations invalidate both the `bookings` and `events` query keys.

**`lib/api/` contains two parallel clients.** The `.js` files are the live one: `client.js` (axios) attaches the JWT, unwraps `response.data` and redirects to `/login` on 401, and the hooks use `eventsApi.js` / `bookingsApi.js`. `client.ts` (fetch, no auth) backs `events.ts` / `bookings.ts`. Both are imported as `./client`: webpack resolves `.js` first, while TypeScript type-checks against `.ts`. At runtime even the `.ts` modules therefore use axios, and deleting or renaming `client.js` would silently drop authentication.

## Business rules

- Max 6 user-created events; creating another deletes the oldest (and, by cascade, its bookings)
- Max 9 bookings per user; booking again deletes the oldest, preferring one for a different event
- Booking ref is `<first letter of event title, uppercase>-XXXXXX`
- Static (seeded) events cannot be edited or deleted
- Viewing another user's booking returns 403, shown in the UI as "Access Denied"
- Refund eligibility is client-side only: quantity 1 is eligible, more than 1 is not

## Testing conventions

- Name files `tests/<feature-name>.spec.js`, written in JavaScript with step comments
- Locator priority: data-testid > role > label/placeholder > ID > CSS class. Not every element has a test ID (`booking-ref` and `confirm-booking-btn` are CSS classes); the README lists both cases
- No `page.waitForTimeout()`; use web-first assertions such as `expect().toBeVisible()`
- Tests must be self-contained (login → action → assert)
- Test account: `rahulshetty1@gmail.com` / `Magiclife1!`

## Skills

In `.claude/skills/`. User-invoked: `/create-scenarios <area>`, `/test-strategy <scenarios>`, `/generate-tests <feature>`, `/review-tests <file>`. Reference material: `eventhub-domain` (API, rules, selectors, user flows) and `playwright-best-practices`. Scenario and strategy documents are in `docs/`.

## Deployment

Pushing to `main` deploys to production (`.github/workflows/deploy.yml`) after the CI checks pass. Migrations are not run automatically: run `npx prisma migrate deploy` on the server before deploying a schema change. CI also checks the PR's schema for drift against the server database.

## Code style

- Backend: JavaScript with JSDoc
- Frontend: TypeScript for new code, function components with hooks, Tailwind utility classes
