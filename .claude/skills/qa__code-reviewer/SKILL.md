---
name: code-reviewer
description: Review PR GitHub di repo IT-RIN-AYOSATU (BE-INTEGRASI-HR, FE-INTEGRASI-HR, FE-HOST-APP-INTEGRASI, ADMIN-SERVICE, AUTH-SERVICE, BE-INTEGRASI-NOTIFICATION, dll) secara konsisten — baca diff penuh dan pemanggilnya, terapkan checklist, posting inline comment, lalu approve atau request changes. Gunakan saat user memberi link PR dan bilang "review", "cek pr", "katanya udah diresolve", atau minta re-review.
metadata:
  domain: qa
  triggers: review PR, cek PR, code review, re-review, GitHub pull request
  scope: review
---

# Code Reviewer (IT-RIN-AYOSATU)

Komentar GitHub ditulis dalam bahasa Indonesia, singkat dan konkret: apa yang salah, skenario rusaknya, dan saran perbaikan.

## 1. Konteks (selalu)
1. `gh pr view <url> --json title,body,headRefOid,baseRefName,files,reviews,comments,mergeable` dan `gh pr diff <url>`.
2. Baca file yang berubah secara utuh, beserta pemanggil dan konsumennya (grep endpoint di repo FE).
3. **Re-review:** lihat hanya commit setelah review terakhir, lalu cek tiap komentar lama: fixed, partial, atau belum.
4. **Fitur lintas repo:** review sebagai satu sistem. Periksa kontrak, urutan deploy, env, dan Redis/DB bersama (`docs/INTEGRASI_SYSTEM_MAP.md`).
5. Cocokkan logika baru dengan konvensi yang sudah ada (grep).

## 2. Checklist
- **Semantik data**
  - Kondisi atau query baru harus memakai rule yang sama dengan sistem. Contoh: `COALESCE(is_active, active_status)`, bukan `OR`.
  - JOIN 1-ke-banyak tidak boleh melipatgandakan baris.
- **Script massal, backfill, migration**
  - Berapa baris di live yang tersentuh? Wajib ada dry-run (count + sampel), rollback, batching, dan gate.
  - Migration harus idempotent (`INFORMATION_SCHEMA`) dan aman dijalankan ulang.
  - Tandai bila butuh `CREATE TABLE` atau `DELETE` di live.
- **Auth dan scope**
  - Ada guard dan scope company/HR.
  - Cek IDOR dengan mengganti ID di request.
  - Input yang lolos validasi tapi tidak membatasi hasil, seperti `0`, ID terlalu besar, atau array employee_id, tidak boleh melonggarkan scope.
  - Tidak ada secret atau data pribadi di log.
  - Request antar service yang ditandatangani: cek replay window dan shared secret yang sama.
- **Correctness**
  - Race condition dan double submit.
  - REPEATABLE READ dan `save()`.
  - MaxScale read-after-write.
  - ONLY_FULL_GROUP_BY.
  - `catch {}` yang diam-diam.
  - `Promise.all` tanpa batas.
  - Edge case: null/kosong, zona waktu, pagination, periode. Pembulatan jam lembur adalah requirement HR, jangan dipermasalahkan.
- **Kontrak API dan FE**
  - Bentuk response berubah? Cek semua konsumen FE.
  - FE: state loading/error/kosong, efek samping interceptor, tidak ada hard-code.
- **Test dan ops**
  - Ada spec untuk logika baru dan failure path?
  - Env baru sudah masuk `.env.example`?
  - Urutan deploy tertulis di PR?
  - Level log sesuai (live hanya error).

## 3. Posting
- Inline comment hanya di baris yang berubah (selain itu GitHub mengembalikan 422). Sisanya taruh di body review.
- `commit_id` harus memakai `headRefOid` asli.
- Label tiap poin dengan **[blocking]** atau **[non-blocking]**.
- **APPROVE** bila tidak ada blocking. Taruh catatan dan urutan deploy di body.
- **REQUEST_CHANGES** bila ada blocking, terutama data loss, bypass auth, mutasi massal, atau ketidakcocokan semantik.
- Jangan approve PR yang membawa script massal tanpa dry-run dan count.

## 4. Laporan ke user
Singkat: verdict dan link, poin blocking, catatan non-blocking, urutan deploy, dan env yang dibutuhkan.

## Pelajaran
- ADMIN-SERVICE#66: backfill dengan kondisi `OR` menonaktifkan hampir semua user live dan me-revoke session mereka. Selalu bandingkan dengan konvensi yang ada dan minta dry-run count.
- BE#583: `filter_team=0` lolos regex sehingga scope company HR unit lepas tanpa pembatasan team. Cek nilai batas (0, ID terlalu besar, array kosong).
