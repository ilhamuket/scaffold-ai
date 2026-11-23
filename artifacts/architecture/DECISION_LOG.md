# DECISION_LOG

## Usage
Record decisions that should persist across sessions.

## Template
### [DATE] Decision Title
- Status: proposed / approved / rejected / deprecated
- Context:
- Decision:
- Reason:
- Consequence:

### 2026-11-23 Scaffold Integrasi Lite Mode
- Context: Scaffold dipakai untuk maintenance harian 7 repo integrasi HR (NestJS + Vue). Gate penuh (plan-first, Y/N + cek kuota per langkah, I1/I2, interview, activity/routing log) dan bacaan wajib sekitar 96 KB per sesi memperlambat bugfix dan review PR.
- Decision: `INTEGRASI.md` (mode Lite) menjadi default untuk pekerjaan harian. `AGENTS.md`/`COMMANDS.md` (mode Full) hanya untuk `start`, langkah resmi, dan fitur besar. Aturan security, test, data massal, dan git tetap wajib di semua mode. Ditambah peta sistem (`docs/INTEGRASI_SYSTEM_MAP.md`), skill `nestjs-integrasi`, `vue-integrasi`, dan `code-reviewer`, serta settings yang memblokir `.env` repo target dan force push.
- Consequences: konteks awal sesi jauh lebih kecil dan pekerjaan harian tidak perlu menunggu gate. Risiko: fitur besar bisa salah masuk mode Lite, jadi `INTEGRASI.md` menyebut kriteria mode Full secara eksplisit.
