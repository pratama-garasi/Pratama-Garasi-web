# Context Proyek: Website Pratama Garasi

## 1. Tujuan & Bisnis
- Showroom mobil bekas di Klaten (area Klaten–Jogja–Solo).
- Fokus unit terawat, sistem cash / tukar tambah (tanpa kredit).
- Masalah: Penjualan masih manual di IG/FB/TikTok/OLX.
- Tujuan: Website katalog + Sistem Rekomendasi mobil (berbasis budget & estimasi biaya perawatan/TCO) + konversi ke WhatsApp.

## 2. Fase Saat Ini
- [x] Persiapan konsep awal
- [ ] Tahap 1: Definisi fitur MVP & alur Sistem Rekomendasi
- [ ] Tahap 2: Sitemap & User Flow (FigJam/Figma)
- [ ] Tahap 3: Wireframe Low-Fidelity
- [ ] Tahap 4: Design System & High-Fidelity UI
- [ ] Tahap 5: Koding Frontend & Backend

## 3. Keputusan yang Sudah Fix (Update Tahap 1)
- Sistem Rekomendasi mengadopsi paper: Content-Based Filtering + Cosine Similarity + Hard Filter (Anggaran & Toleransi Risiko).
- Input user (4 kriteria): Anggaran Maks, Transmisi, Tipe Bodi, Toleransi Risiko (Rendah/Sedang/Tinggi).
- Output utama: Top-5 Rekomendasi, skor kemiripan, % Kondisi, Estimasi Risiko Biaya (Rp), dan status 12 komponen.
- Fitur pendukung di Detail Unit: "Mobil Serupa" & tombol konversi WhatsApp.

## 4. Tech Stack / Tools
- Desain UI/UX: Figma (FigJam untuk alur, 8-point grid)
- Coding / IDE: Antigravity IDE
- Server & Database Lokal: XAMPP (Apache / MySQL)
- Version Control & Dokumentasi: GitHub (plus file PROJECT_CONTEXT.md)
- Catatan Tambahan: Orca (belum diinstal / masih eksplorasi, tidak wajib di tahap awal)

## 5. Tugas Berikutnya (Next Step)
- (Tulis 1 tugas yang sedang dikerjakan sekarang)
