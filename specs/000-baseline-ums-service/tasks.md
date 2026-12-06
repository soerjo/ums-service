# Tasks: 000 — Baseline ums-service (Brownfield Freeze)

**Feature Branch**: `docs/sdd-baseline`

## 1. Freeze current behavior as spec

- [X] 1.1 Write `spec.md` (auth, sessions, admin, federation/OAuth/MFA, events, platform contracts)
- [X] 1.2 Write `plan.md` (derivation sources + precedence + verification)
- [X] 1.3 Write `checklists/requirements.md` (quality checklist, all checked)

## 2. Reconcile Tier-1 docs with code

- [X] 2.1 Correct model/enum counts (21/4) in `AGENTS.md` + `docs/01-data-model.md`
- [X] 2.2 Complete route surface in `AGENTS.md` (clients/oauth/webhooks/domains/federation/mfa/security-policies/audit/sessions)
- [X] 2.3 Correct helmet debt line (helmet registered in `src/main.ts`)
- [X] 2.4 Record per-domain email uniqueness in `docs/01-data-model.md`
- [X] 2.5 Add `docs/04-paired-changes.md` + index entry in `docs/README.md`

## 3. Verify

- [X] 3.1 Gates: `bunx tsc --noEmit` bersih (`--incremental false`, `dist/` root-owned), lint 0 error/4 warning lama; `bun run build` terblokir EACCES di `dist/` root-owned (lingkungan, bukan kode) — bukti compile: emit-check `tsc -p tsconfig.build.json` ke scratch sukses
- [X] 3.2 Targeted tests: `bunx jest --config jest.config.js` auth (service + jwt-rs256) — 2 suites, 24 tests passed
- [X] 3.3 OpenAPI drift check: `bun run docs:openapi` → drift nyata (42→45 paths, +4/-1 schemas); file generated dipertahankan (committed contract sebelumnya stale)
