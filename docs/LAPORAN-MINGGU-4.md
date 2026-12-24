# Dokumentasi & Laporan — Minggu 4: Approval PMB, NIM Generator Anti-Race Condition, & Testing

## 1. Tujuan Minggu 4
Menyelesaikan alur persetujuan pendaftaran PMB (*approve*) secara **idempoten**, membangun NIMGenerator yang aman terhadap *race condition*, serta menambahkan pengujian unit dan API.

## 2. Artefak & Struktur Branch minggu-4
- pp/services/nim_generator.py: pembangkit NIM berbasis 
im_counter dengan *row-level lock* (SELECT ... FOR UPDATE).
- pp/services/pmb_service.py: alur pprove idempoten dalam satu transaksi.
- 	ests/test_nim_generator.py & 	ests/test_pmb_api.py: pengujian unit generator NIM dan endpoint PMB.
- docs/ADR-002-pmb-approve-nim-testing.md, docs/AI_USAGE_LOG.md, .github/pull_request_template.md.

## 3. Ringkasan Hasil
- Hanya pendaftar berstatus *approved* yang memperoleh NIM unik, yang kemudian menjadi tiket masuk untuk pengisian KRS di Minggu 5.