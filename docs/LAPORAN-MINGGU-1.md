# Dokumentasi & Laporan — Minggu 1: Analisis Domain & Perancangan UML Awal

## 1. Tujuan Minggu 1
Melakukan analisis domain Sistem Informasi Akademik Mini (**SIMAK Mini / SEVIMA Mini**), memetakan aktor, kebutuhan fungsional, serta menyusun rancangan UML awal (*Use Case Diagram* dan *Class Diagram*).

## 2. Artefak & Struktur Branch minggu-1
- docs/domain-analysis.md: analisis entitas domain akademik (Calon Mahasiswa, Mahasiswa, Mata Kuliah, KRS, Jadwal, Dosen).
- diagrams/: *Use Case Diagram* dan *Class Diagram* tahap awal.
- docs/ADR-architecture-decisions.pdf: catatan awal keputusan arsitektur.
- prompts/ai-usage-log.md: log penggunaan AI sesuai *AI-First Charter*.

## 3. Ringkasan Hasil
- Relasi inti antar aktor (Calon Mahasiswa, Mahasiswa, Dosen PA, Admin Akademik) dan modul sistem berhasil dipetakan.
- Pemecahan relasi *many-to-many* antara Mahasiswa dan Mata Kuliah diidentifikasi sebagai fondasi modul KRS pada minggu selanjutnya.