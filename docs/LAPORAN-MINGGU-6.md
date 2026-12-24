# Dokumentasi & Laporan — Minggu 6: State Machine KRS, Transaksi ACID, & Property-Based Testing

## 1. Tujuan Minggu 6
Melengkapi Modul KRS dengan **State Machine** 4 status, otorisasi 2 lapis, manajemen transaksi **ACID** (*pessimistic* + *optimistic locking*), **Property-Based Testing** menggunakan Hypothesis, dan tantangan opsional rekomendasi KRS.

## 2. Artefak & Struktur Branch minggu-6
- pp/models/krs.py: tabel transisi KRS_TRANSITIONS (draft, submitted, pproved, evision), enkapsulasi check_transition() & 	ransition(), kolom ersion (*optimistic locking*), KRSApprovalLog, dan Notifikasi.
- pp/services/krs_manager.py: submit_krs, pprove_krs, evise_krs dengan otorisasi peran (409) + kepemilikan Dosen PA (403) dan transaksi atomik 4 operasi.
- pp/services/krs_recommender.py: rekomendasi KRS berbasis **CSP Backtracking** dengan *guardrail* validator.
- 	ests/test_state_machine.py (32 kombinasi exhaustive), 	ests/test_property_based.py (Hypothesis 1.000 contoh SKS & 500 contoh jadwal), 	ests/test_krs_transactions.py (ACID rollback & optimistic locking), 	ests/test_api.py (61/61 PASSED).
- docs/ADR-002-state-machine.md, docs/OPAR-MINGGU-6.md, docs/AI-USAGE-LOG.md.

## 3. Ringkasan Hasil
- Transisi ilegal seperti draft → approved mustahil terjadi, persetujuan dosen PA bersifat atomik 100%, dan seluruh aturan teruji terhadap ribuan kombinasi acak.