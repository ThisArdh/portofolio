# PRD — Landing Page Portofolio

## Problem Statement

Saya perlu satu halaman web yang bisa saya tunjukkan/ajukan ke sekolah untuk memperlihatkan karya pengembangan aplikasi saya. Saat ini karya-karya itu (kode, README, plan) tersebar di beberapa repo lokal, tidak ada satu tampilan yang rapi, enak dilihat, dan menceritakan aplikasi saya dengan baik. Dua aplikasi yang ingin saya angkat — **PHANTOM** (IoT pemantauan toilet masjid) dan **Mutabaah Yaumiyah** (pencatatan amalan harian santri) — belum di-deploy, jadi tidak ada URL live yang bisa saya perlihatkan. Saya butuh sesuatu yang portabel, langsung bisa dibuka, dan terasa "saya".

## Solution

Sebuah **landing page portofolio satu halaman** berupa **satu file HTML mandiri** (`index.html`) yang:

- Bisa dibuka langsung dengan double-click di browser mana pun, dikirim lewat WhatsApp/USB, atau di-deploy ke Vercel kapan pun tanpa proses build.
- Ber-vibe **playful / modern gradient** (base terang, hero gradient ungu–indigo–fuchsia, animasi ringan) yang mewakili karakter saya.
- Menampilkan **dua aplikasi unggulan** secara mendalam: PHANTOM dan Mutabaah Yaumiyah, lengkap dengan deskripsi yang matang, dokumentasi (fitur, cara kerja, arsitektur, status), diagram arsitektur sederhana, dan **mockup UI** yang bisa dilihat (karena belum ada demo live).
- Menyediakan **placeholder yang mudah diedit** untuk data pribadi (nama, foto, tagline, bio, link kontak) yang akan saya isi sendiri nanti.

Framing halaman adalah **portofolio murni** (bukan dokumen laporan formal) — aspek "laporan kegiatan" bersifat implisit saat saya menyerahkannya. Bahasa **100% Bahasa Indonesia**.

## User Stories

**Pengunjung / pihak sekolah (pembaca)**
1. Sebagai pihak sekolah, saya ingin membuka satu halaman dan langsung memahami siapa pembuatnya dan apa saja karyanya, sehingga saya bisa menilai kegiatannya tanpa membuka banyak dokumen.
2. Sebagai pembaca, saya ingin melihat tampilan (mockup) tiap aplikasi, sehingga saya tahu wujud aplikasinya meski belum bisa mencobanya langsung.
3. Sebagai pembaca, saya ingin membaca deskripsi masalah dan solusi tiap aplikasi dengan bahasa yang jelas, sehingga saya paham manfaat dan konteks aplikasinya.
4. Sebagai pembaca, saya ingin melihat cara kerja/arsitektur aplikasi secara sederhana (alur/diagram), sehingga saya paham ini dibangun serius, bukan sekadar tampilan.
5. Sebagai pembaca, saya ingin tahu status kejujuran progres tiap aplikasi (mana yang sudah jadi, mana yang masih tahap awal), sehingga penilaian saya berdasar fakta.
6. Sebagai pembaca di HP, saya ingin halaman tetap rapi dan terbaca (responsif), sehingga saya bisa membukanya dari mana saja.

**Pemilik portofolio (saya)**
7. Sebagai pemilik, saya ingin data pribadi (nama, foto, tagline, bio, kontak) berupa placeholder yang jelas dan mudah dicari-ganti, sehingga saya bisa mengisinya sendiri tanpa menyentuh logika halaman.
8. Sebagai pemilik, saya ingin ada slot tempat menaruh screenshot asli aplikasi nanti, sehingga saya bisa mengganti mockup dengan tangkapan layar sungguhan begitu sempat.
9. Sebagai pemilik, saya ingin file-nya mandiri (satu file), sehingga saya bisa membukanya/mengirimnya tanpa install apa pun.
10. Sebagai pemilik, saya ingin halaman ini bisa di-deploy ke Vercel nanti tanpa perubahan struktur, sehingga saya bisa punya link publik saat dibutuhkan.
11. Sebagai pemilik, saya ingin navigasi antar-bagian mudah (navbar sticky, smooth scroll), sehingga saat presentasi saya bisa melompat ke bagian yang relevan.

## Implementation Decisions

**Bentuk & tata letak**
- Satu berkas `index.html` mandiri di `C:\Users\LENOVO\AI Apps\portofolio\`. Styling via Tailwind CDN + font web; JS ringan (vanilla) untuk animasi/smooth-scroll/marquee. Tidak ada langkah build.
- Struktur satu halaman scroll dengan section ber-anchor: Navbar sticky → Hero → Tentang Saya → Proyek Unggulan → Tech Stack strip → Kontak/Footer.
- Deploy-ready ke Vercel sebagai static site (tidak butuh konfigurasi khusus).

**Visual (playful / modern gradient — opsi D)**
- Base terang; hero gradient **ungu–indigo–fuchsia**; sudut rounded; animasi ringan (fade/slide on-scroll, gradient bergerak, marquee).
- Aksen warna per proyek: **PHANTOM = cyan/teal**, **Mutabaah = emerald/hijau**. Setiap kartu proyek mengadopsi aksennya sendiri agar punya identitas.

**Konten proyek — tiap aplikasi memakai template 8-poin**
1. Nama + tagline
2. Latar belakang / masalah
3. Solusi & fitur utama
4. Cara kerja / arsitektur (dengan diagram sederhana berbasis HTML/CSS, bukan gambar eksternal)
5. Tech stack (badge)
6. Status & roadmap (jujur apa adanya)
7. Demo/mockup (mockup UI dalam frame HP/browser + slot untuk screenshot asli)
8. Peran saya (placeholder/opsional, bisa diedit)

**Materi PHANTOM — Pantau Higienitas Toilet Masjid**
- Deskripsi: sistem IoT pemantauan kebersihan toilet masjid. Node ESP32 bertenaga baterai membaca sensor bau VOC (SGP40 + SHT31), reed switch per bilik, PIR okupansi, level tandon air, dan probe banjir → kirim ke Supabase → notifikasi Telegram ke marbot dengan tombol konfirmasi → dashboard Next.js untuk pengurus → halaman publik ber-QR untuk jamaah.
- Diagram alur: **ESP32 → Supabase (Edge Function `ingest`) → Telegram marbot → Dashboard pengurus / Halaman QR publik.**
- Tech stack yang ditampilkan: ESP32 / PlatformIO, Supabase (Postgres, Edge Functions, Realtime), Next.js, TypeScript, Tailwind, Telegram Bot API.
- Status jujur: **Fase 1** (tracer bullet: simulator → ingest → dashboard live). Roadmap 13 fase termasuk firmware PlatformIO saat hardware tiba.

**Materi Mutabaah Yaumiyah — Adzkia Islamic School**
- Deskripsi: aplikasi web mobile-first untuk pencatatan amalan harian (mutabaah yaumiyah) santri. Siswa mengisi mutabaah harian, guru memantau & memverifikasi, admin mengelola. Single-tenant. Otorisasi via RLS; role disimpan di `app_metadata` JWT; login menerima username atau email.
- Diagram alur: **Siswa (isi harian) → Supabase (Postgres + Auth + Storage, RLS) → Guru (pantau & verifikasi) / Admin (kelola)**.
- Tech stack yang ditampilkan: Next.js 16 (App Router), TypeScript, Tailwind CSS v4, Supabase (Postgres + Auth + Storage).
- Status jujur: **MVP 9 fase selesai** (auth, dashboard per-role, pengisian mutabaah, bukti foto, verifikasi guru, admin koreksi entri, dll.).

**Placeholder & editabilitas**
- Semua data pribadi ditandai jelas (mis. komentar `<!-- GANTI: ... -->` dan teks placeholder seperti "Nama Anda", "tagline Anda") agar mudah ditemukan dan diganti.
- Slot screenshot asli disiapkan di area mockup tiap app (mudah menukar mockup HTML dengan `<img>`).
- Kontak (Email, GitHub, WhatsApp) berupa placeholder link — **tanpa** tombol "Kode di GitHub" / "Coba Demo" pada kartu proyek untuk versi ini.

**Responsif & aksesibilitas dasar**
- Layout responsif (mobile-first ke desktop); navbar sticky dengan smooth-scroll ke anchor; kontras teks memadai di atas gradient.

## Out of Scope

- Proyek selain PHANTOM & Mutabaah (Restaurant POS, Quizly, Sekolah Beasiswa, dll.) — Sekolah Beasiswa dan lainnya milik klien dan **tidak** ditampilkan.
- Demo/aplikasi live yang bisa diklik — tidak ada deploy aplikasi dalam PRD ini; PHANTOM tak mungkin demo live (butuh hardware).
- Framing/chrome laporan formal (sampul dokumen, blok tanda tangan/pengesahan, kop sekolah, logo) — diputuskan memakai portofolio murni.
- Tombol link "Kode di GitHub" / "Dokumentasi" / "Coba Demo" pada kartu proyek.
- Bilingual (EN) — halaman 100% Bahasa Indonesia.
- Backend, form kontak yang benar-benar mengirim, CMS, atau proses build/bundler.
- Penulisan bio/identitas oleh Claude — bagian pribadi diisi sendiri oleh pemilik (placeholder saja).

## Further Notes

- "PHANTOM" ditampilkan sebagai nama + tagline "Pantau Higienitas Toilet Masjid" (backronym longgar, tidak dipaksakan huruf per huruf).
- Deskripsi & dokumentasi aplikasi ditulis oleh Claude berdasarkan README, PRD, dan plan di masing-masing repo (`AI Apps/toilet`, `AI Apps/mutabaah-yaumiyah`).
- Follow-up terbuka: bila Mutabaah sudah di-deploy ke Vercel, tambahkan tombol "Coba Demo Live"; bila pemilik sudah punya screenshot asli, ganti mockup dengan gambar; opsi deploy landing page ke Vercel untuk mendapat link publik.
- Aset yang perlu disiapkan pemilik kelak: foto profil, screenshot kedua aplikasi, link kontak (email/GitHub/WhatsApp).
