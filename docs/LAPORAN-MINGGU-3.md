# Dokumentasi & Laporan — Minggu 3: Implementasi Modul PMB (Bagian 1)

## 1. Tujuan Minggu 3
Membangun fondasi backend **FastAPI + SQLAlchemy 2.0 + Alembic** untuk **Modul Penerimaan Mahasiswa Baru (PMB)**, meliputi pemodelan basis data, migrasi skema, seeding data awal, dan endpoint pendaftaran calon mahasiswa.

## 2. Artefak & Struktur Branch minggu-3
- pp/models/: program_studi.py, jalur_masuk.py, calon_mahasiswa.py, 
im_counter.py.
- lembic/ & lembic.ini: skrip migrasi skema basis data terkelola.
- seed.py: pengisian data awal program studi dan jalur masuk.
- pp/routers/pmb.py & pp/services/pmb_service.py: endpoint dan layanan pendaftaran PMB.

## 3. Ringkasan Hasil
- Skema PMB terbangun rapi dengan relasi foreign key ke program studi dan jalur masuk serta tabel 
im_counter untuk kesiapan pembangkitan NIM pada Minggu 4.