# Plan: Landing Page Portofolio

> Source PRD: `plans/prd-landing-page-portofolio.md`

## Architectural decisions

Keputusan durable yang berlaku di semua fase:

- **Bentuk**: satu berkas `index.html` mandiri di root proyek. Styling via **Tailwind Play CDN** + font web (Google Fonts). JS vanilla ringan inline. **Tanpa build/bundler**; deploy-ready ke Vercel sebagai static site.
- **Struktur section (anchor id)**: `#beranda` (Hero) · `#tentang` · `#proyek` · `#kontak`. Navbar sticky dengan smooth-scroll ke anchor.
- **Tema**: playful/modern gradient, base terang. Hero gradient **ungu–indigo–fuchsia**. Aksen per proyek via CSS var: **PHANTOM = cyan/teal**, **Mutabaah = emerald**. Sudut rounded, animasi ringan.
- **Bahasa**: 100% Bahasa Indonesia.
- **Data pribadi**: placeholder jelas bertanda `<!-- GANTI: ... -->`; tidak diisi Claude.
- **Kartu proyek**: template 8-poin (nama+tagline, latar belakang, solusi & fitur, cara kerja/arsitektur + diagram HTML/CSS, tech stack badge, status & roadmap jujur, mockup UI + slot screenshot, peran saya). Tanpa tombol link (GitHub/Demo) untuk versi ini.
- **Validasi**: render di browser (bukan typecheck/vitest — tidak ada TS/Node).

---

## Phase 1: Kerangka & Tema (tracer bullet)

**User stories**: 1, 6, 9, 10, 11

### What to build

Satu `index.html` yang bisa langsung dibuka di browser: seluruh section hadir (Navbar sticky, Hero, Tentang, Proyek, Tech Stack, Kontak/Footer) — konten masih stub/placeholder. Tailwind Play CDN + font web terpasang, token warna gradient (ungu-indigo-fuchsia) dan CSS var aksen per-proyek terdefinisi, smooth-scroll antar-anchor jalan, layout responsif HP↔desktop, struktur siap-deploy Vercel.

### Acceptance criteria

- [x] `index.html` terbuka di browser tanpa error, semua section tampil berurutan.
- [x] Navbar sticky dengan link Beranda/Tentang/Proyek/Kontak; klik → smooth-scroll ke section yang benar.
- [x] Tema gradient ungu-indigo-fuchsia terlihat di hero; CSS var aksen PHANTOM (cyan) & Mutabaah (emerald) terdefinisi.
- [x] Responsif: rapi di lebar HP (~375px) dan desktop.
- [x] Semua slot data pribadi bertanda `<!-- GANTI: ... -->`.

---

## Phase 2: Hero & Tentang Saya

**User stories**: 1, 7, 11

### What to build

Hero final (nama besar + tagline + tombol CTA + gradient animatif) dan section Tentang Saya (bio + baris keahlian). Semua data pribadi placeholder jelas. Animasi on-scroll ringan.

### Acceptance criteria

- [x] Hero menampilkan nama/tagline/CTA (placeholder) di atas gradient animatif; CTA menuju `#proyek` & `#kontak`.
- [x] Section Tentang berisi bio + keahlian (placeholder), rapi & responsif.
- [x] Animasi on-scroll muncul halus, tidak mengganggu.

---

## Phase 3: Kartu Proyek — PHANTOM

**User stories**: 2, 3, 4, 5, 8

### What to build

Kartu penuh PHANTOM dengan 8-poin, aksen cyan/teal, mockup UI dashboard dalam frame browser, diagram arsitektur (ESP32 → Supabase → Telegram → dashboard/QR), status jujur Fase 1, slot screenshot asli.

### Acceptance criteria

- [x] Kartu memuat semua 8-poin dengan konten dari repo `AI Apps/toilet`.
- [x] Diagram arsitektur HTML/CSS tampil benar; badge tech stack lengkap.
- [x] Mockup UI dashboard dalam frame + slot screenshot bertanda.
- [x] Aksen cyan/teal konsisten di kartu.

---

## Phase 4: Kartu Proyek — Mutabaah Yaumiyah

**User stories**: 2, 3, 4, 5, 8

### What to build

Kartu penuh Mutabaah dengan 8-poin, aksen emerald, mockup UI form mutabaah dalam frame HP, diagram alur (Siswa → Supabase RLS → Guru/Admin), status MVP 9 fase, slot screenshot asli.

### Acceptance criteria

- [x] Kartu memuat semua 8-poin dengan konten dari repo `AI Apps/mutabaah-yaumiyah`.
- [x] Diagram alur HTML/CSS tampil benar; badge tech stack lengkap.
- [x] Mockup UI mobile dalam frame HP + slot screenshot bertanda.
- [x] Aksen emerald konsisten di kartu.

---

## Phase 5: Tech Stack, Kontak & Poles Akhir

**User stories**: 6, 7, 9, 10

### What to build

Tech stack strip (marquee badge), section Kontak/Footer (placeholder Email/GitHub/WhatsApp), lalu QA akhir: animasi, responsif HP↔desktop menyeluruh, penanda placeholder konsisten, cek siap-deploy Vercel.

### Acceptance criteria

- [x] Tech stack strip marquee tampil halus & responsif.
- [x] Section Kontak/Footer dengan placeholder link + copyright.
- [x] QA lulus: tidak ada overflow di HP, animasi mulus, semua placeholder bertanda, file tetap satu berkas mandiri.
