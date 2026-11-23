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
