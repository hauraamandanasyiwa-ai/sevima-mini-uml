# Dokumentasi & Laporan — Minggu 7: Modul Jadwal & Ruang (Detektor 3D & Scheduling Service)

## 1. Tujuan Minggu 7
Memisahkan jadwal dari tabel mata_kuliah menjadi model domain Ruangan, Dosen, Kelas, dan Jadwal, membangun algoritma deteksi bentrok 3 dimensi (*waktu × ruang × dosen*), serta SchedulingService dengan *capacity check* dan penguncian anti-*deadlock*.

## 2. Artefak & Struktur Branch minggu-7
- pp/models/schedule.py & sql/migration_minggu_7.sql: Ruangan, Dosen, Kelas, Jadwal dengan CHECK CONSTRAINT (hari 1..6, jam_mulai < jam_selesai) dan 2 indeks gabungan (idx_jadwal_hari_ruangan, idx_jadwal_hari_dosen).
- pp/services/conflict_detector.py: interval setengah terbuka [jam_mulai, jam_selesai), versi Naif ((n^2)$, itertools.combinations) sebagai *oracle* dan versi Teroptimasi ((n \log n + k)$, *Grouping + Sort-and-Sweep*).
- pp/services/scheduling_service.py: create_jadwal, update_jadwal (mengecualikan diri sendiri), delete_jadwal, get_all_conflicts, check_capacity (max(kuota, terdaftar) <= kapasitas), dan kunci berurutan Ruangan → Dosen.
- pp/exceptions.py & pp/routers/schedule.py: error polimorfik ScheduleConflictError.body() dan 4 endpoint utama.
- 	ests/test_conflict_detector.py, 	ests/test_schedule_properties.py (Hypothesis + *differential testing*), 	ests/test_scheduling_service.py, 	ests/test_schedule_api.py (73/73 PASSED).
- docs/ADR-003-conflict-detection-algorithm.md, docs/OPAR-MINGGU-7.md, docs/AI-USAGE-LOG-MINGGU-7.md.

## 3. Ringkasan Hasil
- Seluruh 5 bug klasik deteksi bentrok terjaga permanen oleh unit test dan *differential testing*, dan endpoint GET /schedules/conflicts siap memasok data untuk dashboard admin.