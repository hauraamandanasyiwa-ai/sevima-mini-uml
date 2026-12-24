# Dokumentasi & Laporan — Minggu 9: Modul Nilai, Audit Trail, Kalkulator IPK, & Transkrip

## 1. Tujuan Minggu 9
Membangun **Modul Nilai & Transkrip** yang mencakup input/revisi nilai dengan **Audit Trail**, perhitungan **IPS & IPK**, ekspor transkrip multi-format (**PDF**, **HTML**, **CSV**), serta **Portal Web Dosen**.

## 2. Artefak & Struktur Branch minggu-9
- pp/models/grade.py & sql/migration_minggu_9.sql: tabel riwayat perubahan nilai (grade_history) untuk keterlacakan audit.
- pp/services/grade_service.py: pengelolaan nilai mata kuliah dengan pencatatan audit otomatis.
- pp/services/gpa_calculator.py: kalkulasi IPS per semester dan IPK kumulatif (termasuk aturan mata kuliah diulang).
- pp/services/transcript_pdf.py (ReportLab) & pp/services/transcript_html.py: generator transkrip resmi PDF, HTML, dan CSV.
- pp/routers/grades.py & pp/static/grades_portal.html: API dan Portal Web Dosen.
- docs/ADR-005-grade-gpa-transcript-audit.md, docs/OPAR-MINGGU-9.md, 	ests/test_minggu_9.py (12+ skenario IPK).

## 3. Ringkasan Hasil
- Setiap perubahan nilai tercatat dalam audit trail, perhitungan IPK terverifikasi oleh beragam kasus uji, dan transkrip dapat diunduh langsung dalam format PDF, HTML, maupun CSV.