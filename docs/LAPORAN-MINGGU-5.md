# Dokumentasi & Laporan — Minggu 5: Modul KRS (Skema, Chain of Responsibility, & Query Prasyarat)

## 1. Tujuan Minggu 5
Membangun fondasi **Modul Kartu Rencana Studi (KRS)** meliputi skema 4 tabel, layanan KRSManager, rantai validasi pola **Chain of Responsibility**, query prasyarat NOT EXISTS, serta optimasi indeks.

## 2. Artefak & Struktur Branch minggu-5
- pp/models/krs.py & sql/schema_mysql.sql: mata_kuliah, prerequisites (*self-referencing many-to-many*), krs (UNIQUE(nim, semester)), krs_detail (UNIQUE(krs_id, kode_mk)), dan skala_nilai.
- pp/validators/: DuplicateValidator → SKSValidator (MAX_SKS = 24) → ConflictValidator (irisan interval <) → PrerequisiteValidator.
- pp/queries/prerequisite.py & sql/explain_benchmark.sql: single-query NOT EXISTS dengan bobot nilai >= 2.00 (minimal C) bebas N+1 dan bukti indeks EXPLAIN.
- pp/services/krs_manager.py: dd_course, emove_course, alidate_krs dengan with_for_update() dan satu transaksi.
- 	ests/test_validators.py, 	ests/test_krs_manager.py (16/16 PASSED), serta docs/ADR-001-validation-chain.md, docs/QUERY-PRASYARAT-EXPLAIN.md.

## 3. Ringkasan Hasil
- Aturan bisnis KRS terenkapsulasi rapi dalam 4 validator independen, bebas jebakan perbandingan string huruf nilai, dan aman terhadap *race condition* penambahan SKS paralel.