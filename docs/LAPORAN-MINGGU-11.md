# Dokumentasi & Laporan — Minggu 11: Modul Keuangan SPP, Webhook HMAC, Scheduler, & AI Finance

## 1. Tujuan Minggu 11
Membangun **Modul Keuangan & SPP** yang terintegrasi langsung dengan hak pengisian KRS, dilengkapi penjadwalan otomatis tagihan, verifikasi keamanan **HMAC Webhook**, **Dashboard Keuangan real-time**, dan **AI Financial Insights**.

## 2. Artefak & Struktur Branch minggu-11
- pp/models/billing.py & sql/migration_minggu_11.sql: skema tagihan SPP, status pembayaran, dan riwayat transaksi.
- pp/services/billing_service.py & pp/services/billing_scheduler.py: layanan tagihan + penjadwalan otomatis berbasis **APScheduler** + pemblokiran KRS otomatis bagi mahasiswa menunggak SPP.
- pp/routers/billing.py: endpoint billing, verifikasi **HMAC Webhook** pembayaran, dan penerbitan *Email Receipt*.
- pp/static/finance_dashboard.html: Dashboard Keuangan real-time.
- pp/services/ai_financial_report.py: ringkasan dan *insight* keuangan berbasis AI.
- docs/ADR-006-billing-webhook-scheduler-ai-finance.md, docs/OPAR-MINGGU-11.md, docs/AI-USAGE-LOG-MINGGU-11.md, 	ests/test_minggu_11.py.

## 3. Ringkasan Hasil
- Integrasi keuangan menutup siklus penuh SIMAK Mini: mahasiswa dengan tunggakan SPP diblokir otomatis pada pengisian KRS hingga pembayaran terverifikasi lewat webhook HMAC.