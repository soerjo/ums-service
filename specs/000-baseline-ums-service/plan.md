# Technical Plan: 000 — Baseline ums-service (Brownfield Freeze)

**Feature Branch**: `docs/sdd-baseline`
**Feature Directory**: `specs/000-baseline-ums-service`
**Created**: 2026-12-07

## Overview

Documentation-only freeze: no `src/` or `prisma/` changes. The baseline is
derived top-down from code (controllers → schema → generated OpenAPI), then
cross-checked against Tier-1 docs and the constitution. Where docs conflicted
with code, code won and the doc was fixed in the same change (model/enum counts,
missing routes, helmet status, per-domain email uniqueness).

## Sources & precedence

1. `src/modules/**/*.controller.ts` (route surface, guards, public/admin)
2. `prisma/schema.prisma` (21 models, 4 enums, multiSchema, uniques)
3. `contracts/openapi.json` (generated contract; regenerate-check in verify step)
4. `src/events/ums.events.ts` (outbox topics/payloads)
5. `docs/00–03`, constitution v1.0.0, `AGENTS.md` (corrected where stale)

## Alignment

- **Contract Ownership (V)**: baseline references the generated contract; it
  does not fork it.
- **Spec Before Code (VIII)**: this baseline + FE baseline precede any new
  feature spec; paired changes follow `docs/04-paired-changes.md`.
- **Cross-repo**: FE mirror is `ums-fe/specs/000-baseline-ums-console/`
  (same branch name `docs/sdd-baseline`).

## Verification (this change)

- `bunx tsc --noEmit`, `bun run lint`, `bun run build` (docs-only, but gate kept)
- `bunx jest --config jest.config.js` targeted (auth/sessions) if runnable
- `bun run docs:openapi` drift check via `git status` on `contracts/openapi.json`
  (revert if the run only reformat/noise; report drift honestly if real)
