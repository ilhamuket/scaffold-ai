# Peta Sistem Integrasi HR

Baca ini sebelum menelusuri kode lintas repo. Tanpa secret: nilai sebenarnya ada di `.env` masing-masing repo, jangan disalin ke sini.
Perbarui bila ada fakta yang berubah (port, service baru, alur baru).

## Repo (`development/`)

| Repo | Stack | Peran | Port lokal |
|---|---|---|---|
| BE-INTEGRASI-HR | NestJS, TypeORM (MySQL), Jest, Bull/Redis | API HR: karyawan, absensi, time sheet/lembur, izin, laporan, aset, dinas luar | 3000 (`PORT`) |
| AUTH-SERVICE | NestJS, TypeORM, Jest | Login, session/token, `/auth` | 5050 di launch config (`NEST_PORT`); contoh di BE: `AUTH_SERVICE_ENDPOINT=http://localhost:5000/auth` |
| ADMIN-SERVICE | NestJS, TypeORM, Jest | Master menu, role/permission, user, revoke session | `NEST_PORT` |
| BE-INTEGRASI-NOTIFICATION | NestJS, Jest, Redis | Notifikasi WA (Chatwoot per company, WAHA, Twilio), email SMTP; dedupe, suppression, circuit breaker, DLQ (`/dlq`) | HTTP 3002 (`HTTP_PORT`), TCP 3001 (`MICRO_PORT`) |
| BE-SERVICE-FORM-ONLINE | NestJS, Jest | Form online, prefix `/api` | 3203 (`PORT`) |
| FE-HOST-APP-INTEGRASI | Vue 3 + Vite, module federation **host** | Shell aplikasi: login, layout, router, service worker; meng-expose `router`, `shared`, `pinia`, `assets` | 7001 |
| FE-INTEGRASI-HR | Vue 3 + Vite, **remote** `hr-app` | Halaman HRM yang dimuat oleh host | 7003 |

Remote lain yang dimuat host (di luar workspace ini): `production-app`, `dashboard-app`, `proyek-app`.
Monolith v1 (Laravel, `VITE_MONOLITH_URL`): masih dipakai. Logout massal v1 dilakukan dengan mengganti `SESSION_COOKIE` lalu `php artisan config:cache`.

## Alur

- **Gateway:** `api-integrasi.ayosatu.my.id/{hr,auth,produksi}` meneruskan ke BE-INTEGRASI-HR / AUTH-SERVICE / service produksi.
- **FE:** host (`VITE_AUTH_API_URL`) → remote hr-app (`VITE_APP_API_URL` = gateway `/hr`).
- **BE-INTEGRASI-HR:**
  - → AUTH-SERVICE (`AUTH_SERVICE_ENDPOINT`): validasi token.
  - → ADMIN-SERVICE (`ADMIN_SERVICE_BASE_URL`) dan **baca langsung Admin DB** (`DATABASE_ADMIN_SERVICE_*`, `getUserRoleNamesCached`) untuk nama role. Deteksi HR/HRD/direksi diambil dari nama role.
  - → DB integrasi lama (`DB_*_INTEGRASI`): user/status v1. `INTEGRASI_MONOLITH_SALT` sama dengan nilai di ADMIN-SERVICE.
  - → BE-INTEGRASI-NOTIFICATION, dua jalur:
    - Redis Stream `payload_notification_stream` (`notification-dispatch.service.ts` → `stream.consumer.ts`). Ini jalur utama, dengan Redis yang sama di kedua service.
    - TCP `NOTIFICATION_CLIENT` (`NOTIFICATION_SERVICE_HOST`/`NOTIFICATION_SERVICE_PORT`, default 3001) → `@MessagePattern('send-notification')`.
- **BE-INTEGRASI-NOTIFICATION:**
  - Chatwoot: account/token/inbox per company (`CHATWOOT_*_<CAKRA|MEGA|SERA|AYOSATU>`). Company lain fallback ke AYOSATU, dicocokkan lewat field `company` di payload.
  - Juga ada endpoint HTTP `POST /send-notification`.
  - **Hati-hati menjalankan lokal:** consumer langsung membaca stream dan mengirim WA/email sungguhan bila `.env` lokal berisi kredensial asli. Untuk tes, pakai Redis lokal dan kosongkan kredensial channel.
- **ADMIN-SERVICE** → DB integrasi (`INTEGRASI_DB_*`).
- **Menu FE** dikelola di admin Master Menu (contoh: HRM → Pengajuan, slug `business-trip`).

## Konvensi data penting

- **Status aktif user integrasi:** `COALESCE(u.is_active, u.active_status)` (`is_active` menang). Jangan pakai `OR`.
- **Scope company:** `resolveCompanyScope` (unit atau holding).
  - User unit dibatasi company dan departemen sendiri, kecuali direksi, HR RAK, dan HR unit yang memfilter team (helper `team-view-scope.util.ts`).
  - Filter `company_id` hanya boleh dipakai holding.
- **Laporan kehadiran punya dua pipeline:** `attendance-employee.service.ts` (`listAllAttendances`) dan `timesheet.service.ts` (`getDailyReport`). Perubahan scope harus diterapkan di keduanya.
- **Pembulatan jam lembur** adalah requirement HR, bukan bug.

## Pitfall infra (staging dan live)

- **MaxScale:** read-after-write yang harus melihat data terbaru butuh `/* maxscale route to master */`.
- **REPEATABLE READ:** snapshot read setelah locking read bisa basi. Pakai `update()` dan jangan `save()` untuk baris yang sudah ada.
- **Migration:**
  - Harus idempotent dengan cek `INFORMATION_SCHEMA`. `typeorm_metadata` tidak ada di staging/live.
  - DDL MySQL langsung commit, jadi migration harus bisa dijalankan ulang.
- **Akses live:** tidak bisa `CREATE TABLE` atau `DELETE`. Tandai di PR bila perubahan butuh langkah DevOps.
- **ONLY_FULL_GROUP_BY:** aktif.
- **Log live:** hanya level error.

## Lokal

- **Infra:** Colima + container `mysql` dan `redis_local` (Makefile di `~/dev`). Matikan setelah selesai.
- **Launch config** ada di `.claude/launch.json` root scaffold: `be-integrasi-hr` 3000, `auth-service` 5050, `fe-host-app`/`fe-host-dev` 7001, `fe-hr-remote`/`fe-hr-dev` 7003. Stub company 5060 dan stub s3 5070 belum ada (perlu dibuat ulang bila dibutuhkan).
- **File bantu QA lokal** ada di `.local/` (di-ignore git, lihat `.local/README.md`): `run-be-hr.sh [dir]` untuk menjalankan BE atau worktree-nya dengan Admin DB lokal, `qa-token.sh <email>` untuk mengambil token, dan password QA. Password jangan ditampilkan di chat.
- **Tes role HR lokal** butuh env `DATABASE_ADMIN_SERVICE_*` yang mengarah ke `db_admin_service` lokal. Env ini sudah diisi oleh `run-be-hr.sh`; tanpa env ini, role kosong.
- **Akun QA:** `qa.hr.full` (user 99007, employee 979, company 51 RIN unit, dept 298, role "supervisor hrd administrasi - rin1"). Password **tidak** dicatat di repo mana pun.
- **Jest:** per file dengan `--runInBand`. Beberapa spec lama (health, asset-assignments, e2e) memang error tipe sejak awal; abaikan bila tidak terkait.

## Deploy

- **Branch:** `staging` untuk uji, lalu PR ke `master`/`main` (reviewer adimustofa).
- **Urutan umum fitur lintas repo:** migration/BE (HR, ADMIN, AUTH) → FE-HOST → FE remote. Tulis urutan dan env baru dengan huruf **tebal** di PR, dan tambahkan env baru ke `.env.example`.
