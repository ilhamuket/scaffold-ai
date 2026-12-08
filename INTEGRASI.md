# INTEGRASI.md — Scaffold Integrasi (Lite Mode)

Workspace kerja tim integrasi HR. Repo target ada di `development/`, masing-masing repo Git sendiri.
Peta sistem ada di `docs/INTEGRASI_SYSTEM_MAP.md`. Baca itu sebelum menelusuri kode lintas repo.
Aturan di file ini mengalahkan aturan proses di `AGENTS.md` untuk pekerjaan mode Lite.

## Mode kerja

**Lite (default)** untuk pekerjaan harian: bugfix, feedback atau review PR, perubahan kecil–sedang di modul yang sudah ada, pertanyaan, investigasi, dan konflik merge.
- Langsung kerjakan. Tidak perlu I1/I2, plan-first, interview, cek kuota, konfirmasi Y/N per langkah, activity log, atau routing log.
- Minta konfirmasi hanya untuk aksi berisiko: merge ke staging atau master, push ke branch orang lain, perubahan data massal, migration live, dan aksi yang tidak bisa dibatalkan.
- Catat satu baris di `artifacts/operations/SESSION_LOG.md`: tanggal, repo, ringkasan, dan PR.
- Baca kode secara terarah dengan grep berdasarkan route, symbol, atau modul. Jangan scan seluruh repo.

**Full** mengikuti `AGENTS.md` dan `COMMANDS.md`. Mode ini hanya dipakai bila:
- user meminta `start` atau langkah resmi (I1, P1–P7, B*, R*); atau
- pekerjaannya modul atau fitur baru yang besar, seperti menu baru, tabel baru, atau alur approval baru.

Di mode Full, baca hanya bagian yang relevan, bukan seluruh file.

## Alur Lite wajib (setiap perubahan kode)

Lite berarti tanpa gate dan konfirmasi. Langkah kualitas di bawah tetap wajib supaya hasilnya konsisten:

1. **Muat skill repo dulu.** BE: `backend__nestjs-integrasi`. FE: `frontend__vue-integrasi`. Satu kali per sesi per repo.
2. **Telusuri terarah.** Grep route atau symbol, lalu baca pemanggil, konsumen FE, dan pola yang sudah ada. Gunakan worktree dari `origin/<default>`; jangan mengganggu branch kerja user.
3. **Implementasi** dengan pola dan helper yang sudah ada, perubahan minimal. Untuk query, cek index di migration, hindari N+1 dan JOIN yang melipatgandakan baris, dan patuhi ONLY_FULL_GROUP_BY. Index baru dibuat lewat migration.
4. **Bug hunt diri sendiri sebelum commit.** Cek:
   - nilai null, 0, kosong, `NaN` (`Number(undefined)`), dan ID tidak valid;
   - zona waktu;
   - scope company dan IDOR;
   - double submit;
   - error yang seharusnya 4xx tapi jadi 500, dan `catch` yang diam;
   - data pribadi di log;
   - kontrak response untuk FE;
   - semua jalur kode yang menghasilkan data yang sama (misalnya sel laporan dari jalur izin dan jalur hadir).
5. **Spec** untuk logika baru, termasuk failure path dan edge case. Jalankan per file dengan `--runInBand`, lalu `tsc --noEmit`. Untuk FE, `vite build`.
6. **Cek lokal** bila perubahannya terlihat dari API atau UI. Wajib sebelum merge staging, dan dianjurkan sebelum PR. Gunakan curl dengan token, plus browser preview untuk UI. Cara lengkapnya ada di `docs/INTEGRASI_SYSTEM_MAP.md` bagian "Tes lokal".
7. **PR ke `adimustofa`**, catat di SESSION_LOG, lalu matikan service dan Colima.
8. **Laporkan** apa yang belum terverifikasi. Jangan mengklaim lulus kalau tidak dijalankan.

**Hemat token**
- Baca potongan file (`sed -n`, grep `-n`), bukan file besar utuh.
- Jangan scan seluruh repo atau menjalankan suite test penuh.
- Jangan mengulang hal yang sudah ditemukan di sesi yang sama.
- Compact di batas fase (selesai investigasi, selesai debug), bukan di tengah implementasi. Lihat `system__strategic-compact`.

**Routing model (otomatis, tanpa perlu diminta)**
- `claude-fast-worker` (haiku): tugas mekanis yang jelas dan berisiko rendah, misalnya grep/inventaris lintas banyak file, edit berulang di 1 file, merangkum log panjang. Beri path yang boleh ditulis.
- `claude-deep-reviewer` (opus, read-only): review berisiko tinggi sebelum merge staging (migration, data massal, auth/scope, konkurensi, lintas repo), atau bug yang buntu setelah 2 hipotesis gagal.
- Sisanya dikerjakan langsung di sesi utama. Jangan pakai subagent untuk hal yang beberapa tool call selesai.
- Sebut di laporan bila memakai subagent dan modelnya.
- Bug sulit: ikuti `qa__diagnosing-bugs` (feedback loop dulu, baru hipotesis).

## Wajib di semua mode

- **Kode**
  - Ikuti konvensi yang sudah ada. Cari polanya dulu dengan grep.
  - Buat perubahan seminimal mungkin dan jangan refactor di luar scope.
  - Untuk rule data (status aktif, scope company), pakai helper yang sudah ada. Jangan membuat versi baru.
- **Test**
  - Tambah atau ubah spec untuk logika baru, terutama failure path, scope atau permission, dan edge case (null, 0, kosong, ID tidak valid).
  - Jalankan jest per file dengan `--runInBand`, hanya untuk file yang terdampak. Jangan jalankan suite penuh atau banyak job paralel, karena laptop mudah lag.
  - Jalankan tes lokal end-to-end sebelum merge ke staging bila perubahannya terlihat dari API atau UI.
- **Security**
  - Endpoint baru wajib punya guard dan scope company atau HR.
  - Cegah IDOR: mengganti ID di request tidak boleh membuka data user lain.
  - Validasi input numerik sebagai bilangan bulat positif yang aman.
  - Jangan menulis secret, token, atau data pribadi ke log, commit, atau artifact.
  - Jangan baca atau salin isi `.env`. Gunakan `.env.example`.
- **Data massal, script, dan migration**
  - Wajib ada dry-run yang menampilkan jumlah baris dan sampel.
  - Wajib batching, rollback, dan idempotent.
  - Tunggu persetujuan eksplisit sebelum menyentuh data live.
- **Git**
  - Commit dari folder repo target, bukan dari root scaffold.
  - Buat branch dari default branch.
  - Buka PR ke reviewer `adimustofa`.
  - Tulis langkah DevOps dengan **huruf tebal** di deskripsi PR, beserta urutan deploy bila melibatkan beberapa repo.
- **Review PR:** pakai skill `qa__code-reviewer`.
- **Selesai kerja:** matikan service lokal dan Colima.

## Skill utama

- `backend__nestjs-integrasi`: konvensi backend NestJS, TypeORM, dan Jest di repo integrasi.
- `frontend__vue-integrasi`: konvensi frontend Vue (host dan remote module federation).
- `qa__code-reviewer`: checklist review PR IT-RIN-AYOSATU.

Bahasa ke user: Indonesia, singkat, to the point.
