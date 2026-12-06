# specs/ — ums-service (Spec Kit)

| Folder | Isi | Status |
|---|---|---|
| `000-baseline-ums-service/` | Baseline brownfield: perilaku saat ini (freeze `1e03c8b`) | Current-behavior reference (2026-12-07) |
| `001-e2e-gate/` | E2E gate slice | Historical feature spec (checkbox tasks tidak terpelihara) |
| `001-password-reset-email-verification/` | Password reset + verifikasi email | Historical; tercakup baseline US2 |
| `001-slice1-password-reset/` | Slice 1 reset | Historical; tercakup baseline US2 |
| `001-slice2-verify-email/` | Slice 2 verify email | Historical; tercakup baseline US2 |
| `001-slice5-mail-module/` | Slice 5 mail/outbox notifikasi | Historical; tercakup baseline US6 |
| `002-session-manager/` | Session manager (4 endpoint) | Historical; tercakup baseline US3 |

Catatan: `tasks.md` slice lama tidak pernah dicentang (0 done) — jangan baca
status dari checkbox; baca dari kode + baseline. Fitur baru selalu berupa
folder `<nnn>-<slug>/` baru (specify → clarify → plan → tasks → implement →
converge); perubahan perilaku tidak boleh hanya mengedit baseline.
