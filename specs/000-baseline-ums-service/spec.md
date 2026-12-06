# Feature Specification: 000 — Baseline ums-service (Brownfield)

**Feature Branch**: `docs/sdd-baseline`
**Created**: 2026-12-07
**Status**: Baseline — describes behavior already implemented at `1e03c8b`; no runtime change in this slice
**Input**: Brownfield freeze of existing behavior. Sources (in precedence order):
`src/modules/**/*.controller.ts` + `prisma/schema.prisma` + `contracts/openapi.json`
(authoritative), then `docs/00-prd.md`, `docs/01-data-model.md`, `docs/02-patterns.md`,
`docs/03-operations.md`, `.specify/memory/constitution.md` v1.0.0, `AGENTS.md`.

## User Scenarios & Testing

### User Story 1 - Authenticate and maintain my session (Priority: P1)

A registered user can log in, call protected endpoints, refresh transparently, and
log out everywhere — without the platform ever trusting a token this service did
not issue.

**Acceptance Scenarios**:

1. **Given** valid credentials, **When** `POST /api/auth/login` is called, **Then**
   an RS256 access token (claims include `sub`, `email`, `name`, `roles`, `orgs`;
   `iss='ums-service'`, `azp='ums-web'`, header `kid` = RFC 7638 thumbprint) is
   returned and an opaque refresh token is set as HttpOnly cookie
   `ums_refresh_token` (path `/api/auth`), stored server-side only as SHA-256.
2. **Given** an expired access token with a valid refresh cookie, **When**
   `POST /api/auth/refresh` is called, **Then** tokens rotate (`replacedByHash`
   recorded); reusing an already-rotated token revokes the whole session family.
3. **Given** no/invalid bearer token on a protected route, **When** the request
   arrives, **Then** the guard rejects it without any DB lookup for verification
   (stateless claim mapping).
4. **Given** an authenticated caller, **When** `GET /api/auth/me` is called,
   **Then** their profile is returned; `PATCH /api/auth/me` updates `name`,
   `avatarUrl`, `phone` (central identity fields).

### User Story 2 - Recover access and prove email ownership (Priority: P1)

**Acceptance Scenarios**:

1. **Given** a registered email, **When** `POST /api/auth/forgot-password` (`@Public()`)
   is called, **Then** a single-use reset token is issued (hashed, expiring) and
   delivered via the notification outbox topic `notification.email.requested`
   with template `auth-password-reset`.
2. **Given** a valid reset token, **When** `POST /api/auth/reset-password` is
   called, **Then** the password is replaced with an argon2id hash and the token
   cannot be reused.
3. **Given** a verification token, **When** `POST /api/auth/verify-email` is
   called, **Then** `emailVerifiedAt` is set; `POST /api/auth/resend-verification`
   re-issues delivery via template `auth-email-verification`.

### User Story 3 - Manage my sessions (Priority: P1)

**Acceptance Scenarios**:

1. **Given** two logins, **When** `GET /api/auth/sessions` is called, **Then** only
   active (non-revoked, non-expired) sessions return, newest first, with exactly
   one `current: true` (resolved against the presented refresh cookie) and no
   internal chain fields (`refreshHash`/`replacedByHash`/`family`).
2. **Given** an owned session id, **When** `DELETE /api/auth/sessions/:id` is
   called, **Then** its whole family is revoked (`200`, `data: null`); a missing
   or foreign id returns the same shared `404` message.

### User Story 4 - Administer the platform (Priority: P1)

**Acceptance Scenarios**:

1. **Given** a caller without `ums:admin`, **When** any admin route is called,
   **Then** access is denied from claims alone (no DB role lookup in the guard).
2. **Given** `ums:admin`, **When** admin CRUD is used, **Then** users (incl.
   assign roles, list/revoke user sessions), roles (+ `PUT /:id/permissions`),
   permissions (+ `POST /register` manifest), organizations (+ members),
   domains, API clients (+ revoke), webhooks (+ test ping), federation IdPs,
   security policies (`GET/PATCH`), and audit logs (`GET`, `POST purge`) work as
   routed under `/api`.
3. **Given** a client/webhook/domain created with a generated secret, **When** the
   create call returns, **Then** the raw secret is shown exactly once; only its
   hash (client/webhook) is stored.

### User Story 5 - Federate identity and second factors (Priority: P2)

**Acceptance Scenarios**:

1. **Given** a configured domain/IdP, **When** OIDC start/callback
   (`GET /api/auth/oidc/:idpId/start|callback`, `@Public()`) runs, **Then** the
   verified external identity is bound/provisioned per domain rules.
2. **Given** an authorized client, **When** OAuth authorize/token
   (`GET /api/oauth/authorize`, `POST /api/oauth/token`, Authorization Code +
   PKCE S256) completes, **Then** codes/tokens follow the frozen OAuth contract.
3. **Given** an enrolled MFA factor, **When** enroll/confirm/challenge/disable
   (`/api/mfa/*`) is used, **Then** TOTP factors are managed without ever
   exposing factor secrets in responses.

### User Story 6 - Downstream consumers verify and react (Priority: P1)

**Acceptance Scenarios**:

1. **Given** any downstream service, **When** it fetches `GET
   /api/.well-known/jwks.json` (`@Public()`, raw `{keys:[...]}`, not enveloped),
   **Then** it can verify access tokens locally by `kid`.
2. **Given** a lifecycle change, **When** user/role/session events occur, **Then**
   transactional-outbox events publish on `ums.user.created|updated|suspended`,
   `ums.role.changed`, `ums.session.revoked` (plus
   `notification.email.requested` for mail templates).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST be the sole access-token issuer (RS256, ≥2048-bit key
  from `UMS_JWT_PRIVATE_KEY[_PATH]`; public `kid` derived, never a separate env).
- **FR-002**: Token verification and `RolesGuard` MUST be stateless (claims
  only); admin gate is exactly the `ums:admin` role claim.
- **FR-003**: Modules MUST follow Controller→Service→Repository; controllers
  MUST NOT call Prisma; repositories own all DB access.
- **FR-004**: Passwords MUST be argon2id hashes; refresh tokens MUST be opaque
  32-byte values stored only as SHA-256 with rotation + family revocation on reuse.
- **FR-005**: Success responses MUST use envelope
  `{statusCode,message,data,timestamp,path}`; exceptions MUST normalize via
  `AllExceptionsFilter`. Exceptions to envelope: JWKS (raw) and `GET /metrics`
  (raw, outside `/api`).
- **FR-006**: HTTP contract MUST be generated from Swagger annotations into
  `contracts/openapi.json` (`bun run docs:openapi`); never hand-edited.
- **FR-007**: Identity uniqueness is per-domain: `@@unique([email, domainId])`
  (same email may exist in different domains / global `domainId=null`).
- **FR-008**: Sensitive chain/secret fields MUST NOT leave the service layer
  (whitelist DTO mapping, e.g. sessions).
- **FR-009**: `bun` is the only package manager (`bun.lock`); relative imports
  MUST use `.js` extensions (NodeNext).

### Key Entities *(multi-schema Prisma: identity/auth/security/integration)*

User, Domain, Organization, OrgMember, Role, Permission, RolePermission,
UserRole (identity); Session, AuthToken, AuthorizationCode (auth); MfaFactor,
PasswordHistory, LoginAttempt, SecurityPolicy, AuditLog (security); ApiClient,
WebhookEndpoint, WebhookDelivery, IdentityProvider, OutboxEvent (integration).
21 models, 4 enums — `prisma/schema.prisma` is authoritative; see `docs/01-data-model.md`.

## Success Criteria *(mandatory)*

- **SC-001**: Every routed endpoint above traces to a controller + OpenAPI entry.
- **SC-002**: Baseline introduces zero runtime/code changes (docs/specs only).
- **SC-003**: Known debts are recorded, not hidden: jest config conflict
  (`bun run test` fails; use `bunx jest --config jest.config.js`), legacy env
  validation (`JWT_*_SECRET`, `GOOGLE_*`), refresh default `7d` vs design `30d`,
  thin test coverage, opt-in e2e needing a live DB.

## Assumptions

- `docs/platform/PLATFORM.md` digest is in sync (verified 2026-12-07: sha256 matches `.digest-sha256`).
- Pre-existing Spec Kit slices (`001-*`, `002-*`) remain historical/feature specs;
  this baseline supersedes them as the "current behavior" reference. Their
  `tasks.md` checkboxes were never maintained (0 done) — status is read from code.
