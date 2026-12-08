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

- **Infra:** Colima + container `mysql` dan `redis` (Makefile di `~/dev`). Matikan setelah selesai.
- **Launch config** ada di `.claude/launch.json` root scaffold: `be-integrasi-hr` 3000, `auth-service` 5050, `fe-host-app`/`fe-host-dev` 7001, `fe-hr-remote`/`fe-hr-dev` 7003. Stub company 5060 dan stub s3 5070 belum ada (perlu dibuat ulang bila dibutuhkan).
- **File bantu QA lokal** ada di `.local/` (di-ignore git, lihat `.local/README.md`): `run-be-hr.sh [dir]` untuk menjalankan BE atau worktree-nya dengan Admin DB lokal, `qa-token.sh <email>` untuk mengambil token, dan password QA. Password jangan ditampilkan di chat.
- **Tes role HR lokal** butuh env `DATABASE_ADMIN_SERVICE_*` yang mengarah ke `db_admin_service` lokal. Env ini sudah diisi oleh `run-be-hr.sh`; tanpa env ini, role kosong.
- **Akun QA:** `qa.hr.full` (user 99007, employee 979, company 51 RIN unit, dept 298, role "supervisor hrd administrasi - rin1"). Password **tidak** dicatat di repo mana pun.
- **Jest:** per file dengan `--runInBand`. Beberapa spec lama (health, asset-assignments, e2e) memang error tipe sejak awal; abaikan bila tidak terkait. Di BE juga ada satu test di `attendance-employee.grid.spec` (`generates full days range…`) yang memang gagal di master.

### Tes lokal (alur yang terbukti jalan)

1. **Infra.** Jalankan `colima start` lalu `docker start mysql redis`.
2. **Kode branch fitur.** Buat worktree di scratchpad dengan `git worktree add --detach <dir> origin/<branch>`. Symlink `node_modules` dan `.env` dari repo utama ke worktree; jangan membaca isi `.env`.
3. **Launch config sementara.** Tambahkan entri ke `.claude/launch.json` (backup dulu, pulihkan setelah selesai), lalu jalankan lewat `preview_start`. Jangan menjalankan dev server lewat Bash.
   - BE: `DB_HOST=127.0.0.1 DB_PORT=3306 .local/run-be-hr.sh <worktree>`. `DB_HOST` dipaksa supaya pasti ke DB lokal.
   - FE host: `VITE_HR_API_URL=http://localhost:3000 VITE_AUTH_API_URL=http://localhost:5050/auth npx vite --port 7001` dari worktree FE.
   - Migration branch: `DB_HOST=127.0.0.1 npm run migration:run` di worktree, dengan env dari `.local/be-local.env`.
4. **API.** Ambil token dengan `.local/qa-token.sh <email>`, lalu `curl -H "Authorization: Bearer $T"`. Simpan token di variabel, jangan dicetak.
5. **UI tanpa password.** Set cookie `token=<access_token>` lewat `javascript_tool` di tab localhost:7001, lalu navigate. Laporan Kehadiran ada di `/time-sheet/time-report-kehadiran`. Kamera diblokir di panel browser, jadi submit yang wajib foto dites lewat API. GPS bisa disimulasikan dengan override `navigator.geolocation`.
6. **Data uji lokal.**
   - Akun QA: `qa.hr.full` (HR, employee 979) dan `qa.staff` (employee 976, sudah diberi jadwal pola 16 sejak 2026-12-01).
   - Cabang 493 sudah diberi koordinat -7.3274, 108.2207.
   - Akun `qa.direksi` (980) sedang berstatus resign di lokal, karena reaktivasi gagal akibat komponen payroll default `@overtime` belum ada di DB lokal.
   - Akun `qa.it.lead` (user 99011, employee 982, company 51, role "team leader it") untuk tes akses IT. Script idempotent: `.local/qa-it-lead.sql`.
   - SQL root lokal tanpa melihat password: `docker exec -i mysql sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot'`. Data `employees` lama berisi tanggal `0000-00-00`, jadi saat menyalin baris pakai `SET SESSION sql_mode=''`. Data biasa tetap lebih aman disiapkan lewat API (misalnya `PUT /branches`, `POST /employee-schedules/assign`).
   - Sesi Redis akun QA lokal tidak berisi `company_id`/`company_type`, jadi scope company **tidak berlaku** di lokal (HR maupun non-HR bisa lintas company). Untuk menguji scope, isi kedua field itu ke `auth:<token>` di Redis (pertahankan TTL).
7. **Service lain.**
   - Admin Service bisa diganti stub Python kecil di port 5999 (`ADMIN_SERVICE_BASE_URL=http://127.0.0.1:5999`).
   - `SYNC_USER_SHARED_SECRET` tidak ada di env lokal. Isi nilai dummy di launch config sementara bila jalur sync dites dengan stub.
8. **Selesai.** Jalankan `preview_stop`, pulihkan `launch.json`, hapus worktree, lalu `docker stop mysql redis` dan `colima stop`.

## Deploy

- **Branch:** `staging` untuk uji, lalu PR ke `master`/`main` (reviewer adimustofa).
- **Urutan umum fitur lintas repo:** migration/BE (HR, ADMIN, AUTH) → FE-HOST → FE remote. Tulis urutan dan env baru dengan huruf **tebal** di PR, dan tambahkan env baru ke `.env.example`.
