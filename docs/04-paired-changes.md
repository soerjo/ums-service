# Paired Changes — ums-service ↔ ums-fe

Konvensi perubahan berpasangan BE↔FE. Dokumen pasangannya di FE:
`ums-fe/docs/05-paired-changes.md`. Sumber kebenaran kontrak tetap di repo ini
(Swagger → `contracts/openapi.json`); dokumen ini hanya mengatur urutan kerja.

## Kapan paired?

Berpasangan wajib bila perubahan mengubah endpoint (path/method/shape/envelope/
error), alur auth/sesi/MFA/OIDC, klaim/role, atau permukaan admin yang
dikonsumsi `ums-fe`. Perubahan internal BE tanpa dampak kontrak cukup spec BE.

## Urutan (contract-first)

1. **Epic/intent satu fitur** ditulis sekali (repo `soerjo/platform-docs`
   untuk lintas platform, atau spec BE sebagai jangkar yang ditautkan FE).
2. **BE dulu:** spec (`specs/<nnn>-<slug>/`) → clarify → plan → tasks →
   implement → regenerate `contracts/openapi.json` via `bun run docs:openapi`
   → gate BE hijau (`bunx tsc --noEmit`, `bun run lint`, `bun run build`,
   `bunx jest --config jest.config.js`).
3. **FE kedua:** spec dengan slug identik merujuk kontrak BE yang beku →
   sesuaikan `API_ROUTES` persis → implement → gate FE hijau.
4. **Bukti lintas repo** direkam di kedua PR; PR FE tidak merge sebelum
   kontrak BE tersedia.

## Penamaan

- Slug identik di kedua repo: `specs/<nnn>-<slug>/` (nomor mengikuti urutan
  lokal masing-masing repo).
- Body PR menautkan PR pasangan + commit BE / tanggal generate `openapi.json`.
- Endpoint raw non-envelope (`.well-known/jwks.json`, `/metrics`) disebut
  eksplisit di spec kedua repo bila tersentuh.

## Baseline

Perilaku saat ini dibekukan di `specs/000-baseline-ums-service/` (BE) dan
`specs/000-baseline-ums-console/` (FE). Baseline bersifat deskriptif
(brownfield) — perubahan perilaku berikutnya selalu berupa spec fitur baru.
