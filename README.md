# Audit Toko · Halaman pembungkus (iframe)

Halaman statis yang menampilkan Web App Google Apps Script **Audit Toko** layar penuh lewat iframe, lengkap dengan meta SEO, Open Graph, kartu X/Twitter, ikon, dan manifest.

## Isi

| File | Fungsi |
|---|---|
| `index.html` | Halaman utama: iframe Apps Script, layar memuat, meta SEO & sosmed, data terstruktur |
| `og-image.png` | Gambar pratinjau saat link dibagikan (1200×630) |
| `favicon.svg`, `favicon-32.png` | Ikon tab browser |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest` | Ikon saat ditambahkan ke layar utama HP |
| `robots.txt`, `sitemap.xml` | Untuk mesin pencari |

## Mengaktifkan GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
Alamatnya: `https://santrimanofficial26-oss.github.io/APLIKASI-MONITORING-V2/`

## Syarat di Apps Script

`doGet()` di `kode.gs` harus memakai `HtmlService.XFrameOptionsMode.ALLOWALL`. Tanpa itu Google menolak menampilkan aplikasi di dalam iframe dan halaman ini kosong.
Setelah mengubah kode: **Terapkan → Kelola deployment → ikon pensil → Versi: Versi baru → Terapkan**, supaya URL `/exec` tetap sama.

## Mengganti alamat

- URL Apps Script: variabel `APP_URL` di bagian bawah `index.html` (dan link di `<noscript>`).
- Pindah domain (misalnya Vercel atau domain sendiri): ganti semua `https://santrimanofficial26-oss.github.io/APLIKASI-MONITORING-V2/` di `index.html`, `robots.txt`, dan `sitemap.xml`.
