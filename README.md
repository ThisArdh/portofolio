# Portofolio — Syamil Al Hafizh Ardhianto

Landing page portofolio satu halaman (single-file `index.html`) yang menampilkan dua aplikasi unggulan:

- **PHANTOM** — sistem IoT pemantauan higienitas toilet masjid (ESP32 + Supabase + Telegram).
- **Mutabaah Yaumiyah** — aplikasi web pencatatan amalan harian santri Adzkia Islamic School (Next.js + Supabase).

Dibuat dengan HTML + Tailwind CSS (via CDN) — **tanpa proses build**. Cukup buka `index.html` di browser.

## Menjalankan secara lokal

Cukup **double-click `index.html`**, atau jalankan server statis kecil:

```bash
python -m http.server 4325
# buka http://127.0.0.1:4325
```

> Butuh koneksi internet saat pertama load (untuk memuat Tailwind & font dari CDN).

## Deploy ke Vercel

Situs ini 100% statis, jadi **tanpa konfigurasi build**. Tiga cara:

### 1. Drag & drop (paling cepat)
1. Buka <https://vercel.com/new>.
2. Tarik **folder `portofolio`** ini ke area upload (atau cukup file `index.html`).
3. Klik **Deploy** — selesai, langsung dapat link publik.

### 2. Vercel CLI
```bash
npm i -g vercel
cd "portofolio"
vercel            # ikuti prompt; framework preset: Other, build command: kosong
vercel --prod     # untuk deploy produksi
```

### 3. Import dari Git
1. Push folder ini ke sebuah repo GitHub.
2. Di Vercel: **Add New → Project → Import** repo tersebut.
3. Framework Preset: **Other**, Build Command: **(kosong)**, Output Directory: **(default)** → Deploy.

Folder `plans/` diabaikan saat deploy (lihat `.vercelignore`) agar situs publik hanya berisi `index.html`.

## Yang masih perlu diisi sendiri (opsional)

Semua data teks sudah terisi. Beberapa slot media/link menunggu bahan Anda — cari kata `GANTI` di `index.html`:

- Screenshot asli **PHANTOM** (dashboard) dan **Mutabaah** (dashboard siswa) — ganti mockup / tempel `<img>`.
- Link kontak: **Email** (`mailto:`), **GitHub**, **WhatsApp** (`https://wa.me/62...`) di bagian footer.
