# Dokumentasi & Laporan — Minggu 2: Penyempurnaan UML, Prinsip SOLID, & ADR

## 1. Tujuan Minggu 2
Menyempurnakan rancangan UML Minggu 1 dengan menerapkan prinsip **OOP & SOLID** (*Single Responsibility*, *Open/Closed*, *Dependency Inversion*), menyusun *Sequence Diagram*, dan memfinalisasi *Architecture Decision Records* (ADR-001 s.d. ADR-007).

## 2. Artefak & Struktur Branch minggu-2
- diagrams/before-after/: perbandingan *Class Diagram* Minggu 1 (*before*) vs Minggu 2 (*after*).
- diagrams/class-diagram.mmd, usecase-diagram.mmd, sequence-pmb.mmd, sequence-krs.mmd: diagram Mermaid lengkap.
- docs/Final-UML-diagram.pdf & docs/ADR-architecture-decisions.pdf: dokumen final rancangan arsitektur.

## 3. Ringkasan Hasil
- Setiap kelas memiliki tanggung jawab tunggal dan batas lapisan (*service*, *repository*, *model*) yang jelas.
- Alur pendaftaran PMB dan validasi KRS dimodelkan dalam *Sequence Diagram* sebagai cetak biru implementasi Minggu 3–6.