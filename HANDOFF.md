# Handoff: Portofolio + Arsip Cahaya

Ringkasan untuk siapa saja yang melanjutkan proyek ini: kamu sendiri nanti, developer lain, atau sesi AI baru. Isinya apa yang sudah dikerjakan, untuk apa, kondisinya sekarang, dan apa yang perlu dikerjakan berikutnya.

Dokumen ini pelengkap `CONTEXT.md`. Handoff menjelaskan **riwayat dan alasan**, sedangkan CONTEXT menjelaskan **cara kerja teknisnya**. Baca handoff dulu, lalu CONTEXT kalau mau mengubah kode.

Diperbarui: 27 November 2026.

---

## 1. Proyek ini apa

Website pribadi seorang mahasiswa Sistem Informasi yang juga suka memotret. Website ini punya dua tujuan:

1. **Portofolio kerja** (`/id/`, `/en/`): menunjukkan proyek web, UI/UX, data, dan aplikasi mobile ke perekrut atau klien, dalam dua bahasa.
2. **Arsip Cahaya** (`/foto/`): galeri foto pribadi dengan konsep "proses memotret" (lembar kontak film, spidol merah, jendela bidik kamera).

Keduanya ada dalam **satu aplikasi Next.js** di `apps/portfolio`. Masing-masing punya tampilan dan CSS sendiri supaya tidak saling bocor.

**Status:** fitur dan tampilan sudah jadi dan berjalan. Yang belum adalah **isi asli** (nama, email, kampus, proyek, dan foto masih contoh) dan **deploy**.

## 2. Apa saja yang sudah dikerjakan, dan kenapa

Urut dari awal. Kode commit bisa dicek dengan `git show <kode>`.

| # | Pekerjaan | Kenapa | Commit |
|---|---|---|---|
| 1 | Versi pertama: portofolio dua bahasa dengan animasi dan konten lokal (JSON/MDX) | Titik awal, dibuat dengan GPT dari PRD | `9836c42` |
| 2 | **Maskot karakter dihapus**, portofolio dirombak dengan animasi yang lebih berani: preloader, nama muncul per huruf, pita marquee, scroll horizontal untuk karya, kursor custom, progress bar | Versi pertama dinilai "kurang wah", animasinya sedikit, dan karakternya tidak diinginkan | `3cdf9eb` (sudah masuk `main` lewat PR #1) |
| 3 | Riset tema untuk situs foto, lalu dibuat **Arsip Cahaya** sebagai app kedua dalam monorepo | Ingin galeri foto terpisah yang anti-mainstream, beranimasi, tapi ringan | `0deeadb` |
| 4 | Jemuran foto (dibuat 3D), lalu **diganti Orbit**: cincin foto 3D yang berputar, bisa diseret, dan bereaksi ke kursor | Mengikuti gambar referensi "Halden / Archive" yang disukai pemilik | `1ea0497`, `f80cf4c`, `8ed413b` |
| 5 | **Copy ditulis ulang** supaya tidak terdengar seperti AI: orang pertama, fakta bukan slogan, tanpa em dash, tanpa daftar tiga hal | Teks lama penuh slogan generik ("Logika bertemu rasa ingin tahu") | `c6e3bff` |
| 6 | Audit UX/UI dengan bukti terukur (kontras, fokus, target sentuh, paritas ID/EN) | Mencari masalah aksesibilitas dan kegunaan sebelum deploy | (laporan, tanpa commit) |
| 7 | `CONTEXT.md` pertama | Kredit cloud hampir habis, perlu dokumen serah terima | `7997c97` |
| 8 | **Dua app digabung jadi satu website.** Arsip Cahaya pindah ke `/foto/`, galeri lama berisi 4 ilustrasi dihapus, `/id/photography/` dialihkan ke `/foto/`. Arsip Cahaya diberi lapisan GSAP (intro rana, kursor reticle, judul "dicuci", strip film, jendela bidik yang mencari fokus). Orbit diubah: foto yang di-hover tetap di cincin tapi menghadap depan dan membesar. Transisi halaman portofolio diganti tirai dua panel | Pemilik ingin satu website, bukan dua. Juga minta animasi foto lebih banyak, dan transisi lama ternyata bug (hanya berkedip) | `b6b7a80` |
| 9 | Perbaikan dari audit `/impeccable critique` (skor 22/32): bahasa ikut terbawa saat pindah ke dan dari `/foto/`, tanda ✳ dipakai di dua sisi, hero dirapikan, panah ↗ hanya untuk link keluar, judul h2 di `/projects/`, **tombol "Jeda animasi"**, geser antar-foto di HP, teks minimal 11px | Hasil audit: dua sisi website terasa tidak nyambung, dan ada beberapa masalah aksesibilitas | `664ed90` |
| 10 | Skrip `test:content` diperbaiki (masih membaca `content/photography.json` yang sudah dihapus di #8). Handoff ini ditulis | Test rusak sejak penggabungan | commit handoff ini |

Keputusan yang sengaja **tidak** diambil:
- Remotion tidak dipakai, karena itu untuk render video, bukan animasi halaman.
- WebGL/three.js tidak dipakai untuk 3D. Orbit cukup dengan CSS 3D + JS kecil, dan three.js kira-kira sama beratnya dengan seluruh JS situs ini.
- Domain terpisah untuk foto tidak diperlukan lagi, karena sudah satu website (`namakamu.com/foto/`).

## 3. Kondisi sekarang

**Git**
- Semua pekerjaan ada di branch **`claude/animation-character-improvements-hyq6p3`**.
- **`main` masih tertinggal**: isinya baru sampai pekerjaan #2 (PR #1). Semua pekerjaan #3 sampai #10 belum di-merge.

**Pemeriksaan** (27 Nov 2026, di container cloud)

| Cek | Hasil |
|---|---|
| `npm run typecheck` | lolos |
| `npm run lint` | lolos |
| `npm run validate` | lolos (3 proyek, 2 bahasa, MDX valid) |
| `npm run test:content` | lolos 7/7, setelah diperbaiki di #10 |
| Test e2e Playwright (`portfolio.spec.ts`, `foto.spec.ts`) | **belum dijalankan ulang di sesi ini**. Jalankan di laptop sebelum merge (cara di bagian 5) |

**Isi yang masih contoh**

| Yang perlu diisi | Di mana |
|---|---|
| Nama (masih `[Nama Kamu]`) | `apps/portfolio/content/profile.json` |
| Email, `siteUrl` | `apps/portfolio/content/profile.json` |
| Bio dengan `[nama kampus]` | `apps/portfolio/content/profile.json` |
| 3 proyek contoh (Ruang, Saku, Pola) berlabel "Contoh" | `apps/portfolio/content/projects.json` + `content/projects/<slug>/` |
| 18 foto contoh hasil generate dalam 3 rol | `apps/portfolio/public/photos/` + `content/foto/rolls.json` |

`npm run build:release` **sengaja gagal** selama nama, email, `siteUrl`, atau bio masih placeholder. Itu pengaman supaya placeholder tidak ikut tayang.

## 4. Yang perlu dikerjakan berikutnya

Urut dari yang paling penting:

1. **Tarik branch ke laptop dan jalankan test e2e.** Kalau semua lolos, buat pull request dan **merge ke `main`**.
2. **Isi data asli** di `profile.json`, ganti proyek contoh dengan proyek asli, dan ganti foto contoh dengan foto asli. EXIF foto (kamera, lensa, ƒ, ISO) dibaca otomatis dari file JPG.
3. **Tambahkan cek rilis yang menolak rol foto `sample: true`** di `scripts/build-foto-catalog.ts`. Sekarang foto contoh masih bisa ikut tayang.
4. **Deploy ke Vercel:** satu project, Root Directory `apps/portfolio`, build command `npm run build:release`. Lalu pasang domain (`.my.id` paling murah; `.com` sekitar Rp150–250 ribu per tahun, cek harga perpanjangannya).
5. Perbaikan yang masih terbuka (rinciannya di `CONTEXT.md` bagian 8):
   - `/foto/` belum ada versi bahasa Inggris;
   - orbit memotong foto lanskap jadi potret (kartu 4:5);
   - ukuran font portofolio masih terlalu banyak (±28);
   - label "contoh" berulang di setiap kartu;
   - badge berputar di hero kadang terpotong di tepi bawah.

## 5. Cara melanjutkan di laptop

Butuh Node.js 22 dan Google Chrome (untuk test e2e).

```sh
git fetch origin
git checkout claude/animation-character-improvements-hyq6p3
git pull
npm ci
npm run dev        # buka http://127.0.0.1:3000/id/ dan http://127.0.0.1:3000/foto/
```

Pemeriksaan sebelum merge:

```sh
npm run typecheck && npm run lint
cd apps/portfolio
npm run validate && npm run test:content
npm run build:preview && npm run start:preview   # biarkan jalan, lalu di terminal lain:
npm run test:e2e
```

Kalau ada folder lama (`apps/photography`, atau `node_modules`/`.next` dari versi sebelumnya), hapus dulu sebelum `npm ci`.

## 6. Peta dokumen

| File | Isi |
|---|---|
| `HANDOFF.md` | Dokumen ini: riwayat, alasan, status, langkah berikutnya |
| `CONTEXT.md` | Detail teknis: struktur folder, cara kerja animasi, aturan yang gampang bikin error |
| `apps/portfolio/README.md` | Panduan mengisi konten, panduan menulis teks, deploy |
| `.impeccable/critique/2026-11-03T07-51-48Z__apps-portfolio.md` | Hasil audit desain 3 Nov 2026 |
| `PRD-Portofolio-Kreatif.md`, `MASTER-PROMPT.md` | Brief awal proyek (sejarah, sebagian sudah tidak berlaku) |
| Riset tema foto | https://claude.ai/artifact/Ts5hvpMvAPfkYo3tLdCXt5 |

## 7. Prompt untuk sesi AI baru

Salin teks ini ke sesi baru:

```
Aku melanjutkan proyek di repo i7i7s/Portofolio-Daffa, branch
claude/animation-character-improvements-hyq6p3. Baca HANDOFF.md lalu CONTEXT.md
di root repo sebelum mengubah apa pun. Ini Next.js 16 (berbeda dari versi lama;
cek node_modules/next/dist/docs/ sebelum memakai API Next). Satu app di
apps/portfolio: portofolio dua bahasa di /id/ /en/ dan Arsip Cahaya di /foto/.
Tulis teks dalam bahasa Indonesia yang natural, jangan terdengar seperti AI.
Tugas berikutnya: [tulis di sini].
```
