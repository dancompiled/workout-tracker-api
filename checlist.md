# ✅ Production API Checklist (Fastify + TS)

## Architecture

- [ ] `app.ts` builds the Fastify instance only
- [ ] `server.ts` only boots the server
- [ ] Infra lives in plugins (`db`, `auth`, `security`)
- [ ] Features live in modules (`auth`, `users`, `workouts`, …)
- [ ] No business logic in routes
- [ ] No `process.env` usage outside `@config/env`

## API Design

- [ ] API is versioned (`/v1`)
- [ ] Consistent success & error response shape
- [ ] Pagination + filtering supported
- [ ] Idempotency for mobile-sensitive endpoints

## Validation & Types

- [ ] All request inputs validated (params, query, body)
- [ ] Responses typed and validated
- [ ] Schemas colocated with modules (`*.schemas.ts`)

## Authentication & Accounts

- [ ] JWT access tokens implemented
- [ ] Refresh token strategy planned
- [ ] Passwords hashed with bcrypt
- [ ] Rate limiting on auth endpoints
- [ ] Auth errors are generic (no user existence leaks)

## Security

- [ ] HTTPS enforced in production
- [ ] Helmet enabled
- [ ] CORS locked down (no `*`)
- [ ] Payload size limits configured
- [ ] Secrets never logged or committed

## Database

- [ ] Migrations tracked in git (Drizzle)
- [ ] Indexes added for hot queries
- [ ] Transactions used for multi-step writes
- [ ] Public IDs separate from internal IDs
- [ ] Schema compatible with future Postgres

## Performance & Reliability

- [ ] Timeouts set for all requests
- [ ] Graceful shutdown implemented
- [ ] No blocking work in request lifecycle
- [ ] Retry strategy for external services

## Observability

- [ ] Structured logging (requestId)
- [ ] Errors logged with context (no secrets)
- [ ] `/health` endpoint available
- [ ] Basic metrics planned or implemented

## Error Handling

- [ ] Global error handler configured
- [ ] No stack traces leaked in production
- [ ] HTTP status codes used correctly

## Testing & CI

- [ ] Service-level unit tests
- [ ] Route-level integration tests
- [ ] CI runs typecheck + tests
- [ ] Migrations run in test env

## Operational

- [ ] Separate config per environment
- [ ] Database backup strategy
- [ ] Dev seed script available
- [ ] Breaking changes tracked (semver / changelog)

## Mobile-Specific

- [ ] Designed for flaky networks
- [ ] Idempotent writes for retries
- [ ] Server timestamps as source of truth
- [ ] Responses minimized for mobile bandwidth
