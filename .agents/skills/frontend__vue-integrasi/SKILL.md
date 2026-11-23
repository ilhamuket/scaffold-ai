---
name: vue-integrasi
description: Konvensi frontend repo integrasi HR (FE-HOST-APP-INTEGRASI host dan FE-INTEGRASI-HR remote hr-app) — Vue 3.5, Vite module federation, Pinia, Tailwind, axios. Gunakan saat mengubah halaman, komponen, store, route, atau service worker di repo tersebut.
metadata:
  domain: frontend
  triggers: Vue, Vite, module federation, FE-INTEGRASI-HR, FE-HOST-APP-INTEGRASI, hr-app, Pinia, Tailwind
  scope: implementation
---

# Vue Integrasi

## Struktur
- **Host** (`FE-HOST-APP-INTEGRASI`, port 7001): login, layout, router, service worker. Meng-expose `./router`, `./shared`, `./pinia`, `./assets`.
- **Remote** `hr-app` (`FE-INTEGRASI-HR`, port 7003): `src/views/<modul>`, `src/routes`, `src/stores`, `src/hooks`, `src/utils`.
- Perubahan di `shared`/`router` host berdampak ke semua remote. Cek remote lain sebelum mengubah kontrak.

## Konvensi (ikuti yang sudah ada)
- **API:** pakai `@/utils/api` (axios instance). Jangan membuat axios baru. Pesan error lewat `@/utils/errorMessage`.
- **UI:**
  - Komponen dasar dari `@/components/base` dan `@/components/common`.
  - Modal lewat `@/utils/modal`.
  - Styling Tailwind.
- **User dan izin:**
  - Data user dari `@/stores/me`.
  - Role dari `@/utils/role`.
  - Permission dari `src/hooks/useHasPermission.js`.
  - Sembunyikan aksi yang tidak diizinkan. Validasi tetap terjadi di BE.
- **Query/filter:** pakai `@/utils/parseQuery`. Filter periode harus sinkron dengan BE (cutoff).
- **State:** loading, error, dan kosong wajib ditangani di setiap list atau form.
- **Response terbaru menang:** abaikan respons lama ketika periode atau filter berganti (pola request token / abort).
- **Tampilan mobile:** tabel lebar diberi versi card.
- **Format:**
  - Tanggal seragam di seluruh tab (ikuti helper yang ada).
  - Angka jam lembur dibulatkan sesuai aturan HR.
- **Jangan hard-code** ID, URL, atau company. Gunakan `import.meta.env.VITE_*`.

## Verifikasi
- Belum ada unit test FE. Verifikasi dengan `npm run build` lalu buka halaman di browser preview (host 7001 + remote 7003 + BE 3000). Cek console, network, tampilan mobile, dan dark mode bila relevan.
- **Service worker host:** perubahan yang perlu memaksa reload memakai pola `FORCE_RELOAD_ID` yang sudah ada.
