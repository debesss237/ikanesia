# IKANESIA

Frontend ensiklopedia ikan Indonesia berbasis React + Vite.

## Menjalankan secara lokal

```bash
npm install
npm run dev
```

## Build produksi

```bash
npm run build
npm run preview
```

## Struktur utama

- `src/data/fish.js` — data katalog 25 spesies.
- `src/services/identify.js` — simulasi identifikasi (bukan AI).
- `src/components/` — layout, navigasi, kartu spesies, ilustrasi ikan.
- `src/pages/` — halaman beranda, identifikasi, hasil, katalog, detail, tentang.
- `src/styles.css` — desain responsif.

## Catatan identifikasi

Fitur identifikasi saat ini sengaja diberi label DEMO. Fungsi `simulateIdentification` memilih spesies berdasarkan metadata file secara deterministik dan tidak menganalisis piksel foto. Integrasikan model computer vision melalui backend/API aman untuk identifikasi sebenarnya. Jangan meletakkan API key rahasia di frontend.

## Deployment Vercel

Impor folder/repository ini sebagai proyek Vite di Vercel. Framework preset: Vite; Build command: `npm run build`; Output directory: `dist`. `vercel.json` menyediakan fallback SPA untuk React Router.
