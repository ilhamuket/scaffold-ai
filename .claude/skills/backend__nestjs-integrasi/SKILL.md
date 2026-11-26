---
name: nestjs-integrasi
description: Konvensi backend repo integrasi HR (BE-INTEGRASI-HR, AUTH-SERVICE, ADMIN-SERVICE, BE-INTEGRASI-NOTIFICATION, BE-SERVICE-FORM-ONLINE) — NestJS, TypeORM MySQL, Jest. Gunakan saat mengubah atau menambah endpoint, service, query, DTO, migration, atau spec di repo tersebut.
metadata:
  domain: backend
  triggers: NestJS, TypeORM, Jest, BE-INTEGRASI-HR, AUTH-SERVICE, ADMIN-SERVICE, BE-INTEGRASI-NOTIFICATION, notifikasi WA, Chatwoot, scope company, laporan kehadiran, time sheet
  scope: implementation
---

# NestJS Integrasi

Peta sistem ada di `docs/INTEGRASI_SYSTEM_MAP.md`.

## Sebelum menulis kode
1. Grep pola yang sudah ada untuk hal yang sama (scope, status aktif, export, guard). Ikuti pola itu, jangan membuat versi baru.
2. Cek semua pipeline yang terdampak. Contoh: laporan kehadiran ada di `attendance-employee.service.ts` dan `timesheet.service.ts`.
3. Grep endpoint di FE (`FE-INTEGRASI-HR`, `FE-HOST-APP-INTEGRASI`) bila bentuk response berubah.

## Aturan
- **Auth dan scope**
  - Endpoint wajib memakai guard.
  - Batasi data lewat `resolveCompanyScope` dan role dari Admin DB (`getUserRoleNamesCached`).
  - User unit tidak boleh memakai `company_id`.
  - ID yang dikirim user (team, employee, company) tidak boleh melonggarkan scope kecuali ID itu benar-benar membatasi hasil.
- **Validasi**
  - ID numerik harus bilangan bulat positif yang aman (`Number.isSafeInteger(n) && n > 0`). Kalau tidak valid, kembalikan 400. Jangan diam-diam diabaikan.
  - Hati-hati dengan cek truthy pada angka: nilai `0` lolos regex tapi gagal di `if (id)`.
- **Data**
  - Status aktif user integrasi: `COALESCE(is_active, active_status)`.
  - JOIN ke tabel 1-ke-banyak (employees, histories, company details) harus memakai subquery "latest" yang sudah ada supaya baris tidak berlipat.
- **Konkurensi**
  - Hindari double submit dengan `pessimistic_write`, unique key, atau idempotency.
  - Untuk baris yang sudah ada, pakai `update()`, bukan `save()`.
  - Read-after-write butuh `/* maxscale route to master */`.
  - Batasi paralelisme (batch atau limit). Jangan `Promise.all` untuk ratusan request.
- **Error**
  - Jangan pakai `catch {}` diam-diam untuk logika penting.
  - Panggilan lintas service perlu kompensasi bila gagal.
- **Query**
  - Patuhi ONLY_FULL_GROUP_BY.
  - Pagination dan filter periode memakai helper cutoff yang ada.
  - Zona waktu Asia/Jakarta.
- **Migration**
  - Harus idempotent dengan cek `INFORMATION_SCHEMA`.
  - Bisa dijalankan ulang setelah gagal di tengah.
  - Default kolom baru harus aman untuk baris lama.
  - Tidak boleh bergantung pada `CREATE TABLE` atau `DELETE` di live tanpa catatan DevOps.
- **Script massal**
  - Wajib dry-run (jumlah + sampel), batching, log, dan rollback.
  - Default-nya dry-run.
  - Eksekusi butuh konfirmasi eksplisit, misalnya field `confirm`.
- **Log**
  - Live hanya level error.
  - Jangan log user object, token, password, atau data pribadi.
- **Env baru** wajib masuk `.env.example` dan deskripsi PR (**tebal**).

## Test
- Spec ditaruh di samping file (`*.spec.ts`).
- Ekstrak logika keputusan (scope, validasi) ke helper murni yang mudah dites, lalu tambahkan minimal satu test level service untuk jalur penting. Contoh: hentikan query utama dengan sentinel, lalu periksa klausa WHERE.
- Wajib menguji failure path dan edge case: 0, kosong, ID terlalu besar, non-HR, holding vs unit.
- Jalankan per file: `npx jest <file> --runInBand`, lalu `npx tsc --noEmit -p tsconfig.json` (error di spec lama health/asset/e2e sudah ada sejak awal).
