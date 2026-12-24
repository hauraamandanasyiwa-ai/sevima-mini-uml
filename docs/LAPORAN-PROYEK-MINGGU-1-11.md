# Laporan Proyek Pemrograman Berorientasi Objek
## Pengembangan Sistem Informasi Akademik Mini (SIMAK Mini / SEVIMA Mini) — Minggu 1 sampai Minggu 11

---

## Ringkasan Eksekutif

Laporan ini menyajikan rangkaian lengkap analisis, perancangan, implementasi, optimasi, serta pengujian sistem **SIMAK Mini (SEVIMA Mini)** yang dibangun secara inkremental dari **Minggu 1 hingga Minggu 11**. Sistem dikembangkan sebagai satu kesatuan terintegrasi yang mencakup enam fase utama: perancangan UML & arsitektur (Minggu 1–2), Modul Penerimaan Mahasiswa Baru/PMB (Minggu 3–4), Modul Kartu Rencana Studi/KRS (Minggu 5–6), Modul Jadwal & Ruang beserta Observer Pattern & AI Rescheduler (Minggu 7–8), Modul Nilai, IPK, Transkrip & Pengujian End-to-End (Minggu 9–10), serta Modul Keuangan SPP, Webhook HMAC, & AI Financial Insights (Minggu 11).

Seluruh pengembangan menggunakan **Python 3.12**, **FastAPI**, **SQLAlchemy 2.0**, **Pydantic v2**, **Alembic**, **ReportLab**, **APScheduler**, **Pytest**, dan **Hypothesis**, dengan dokumentasi keputusan arsitektur (**ADR-001 s.d. ADR-006**), catatan proses (**OPAR**), dan **AI Usage Log** yang transparan.

---

## Bab 1: Pendahuluan

### 1.1 Latar Belakang
Pengelolaan akademik perguruan tinggi menuntut konsistensi data yang tinggi di antara proses bisnis yang saling terhubung: calon mahasiswa yang diterima di PMB memperoleh NIM; NIM menjadi syarat pengisian KRS; KRS bergantung pada jadwal, ruang, dosen, serta status bebas tunggakan SPP; perubahan jadwal harus memberi tahu seluruh pihak terdampak; dan hasil belajar bermuara pada perhitungan IPS/IPK serta penerbitan transkrip resmi yang dapat diaudit.

### 1.2 Tujuan Proyek
1. Menerapkan prinsip **OOP & SOLID** (*Single Responsibility*, *Open/Closed*, *Dependency Injection*, enkapsulasi, dan polimorfisme) pada arsitektur backend modern.
2. Menerapkan pola desain (*Design Patterns*): **Chain of Responsibility**, **Template Method**, **State Machine**, **Observer + Transactional Outbox**, dan **Constraint Satisfaction Problem (CSP)**.
3. Menjamin integritas data di bawah akses bersamaan melalui **ACID Transaction**, *pessimistic locking* (`FOR UPDATE`), dan *optimistic locking* (`version`).
4. Membuktikan keandalan sistem melalui piramida pengujian otomatis: *unit test*, *integration test*, *API test*, *property-based testing* (`Hypothesis`), *differential testing*, dan *acceptance test end-to-end*.

---

## Bab 2: Analisis Domain & Perancangan UML (Minggu 1 – Minggu 2)

- **Minggu 1 (`minggu-1`):** Melakukan analisis domain akademik, memetakan aktor utama (Calon Mahasiswa, Mahasiswa, Dosen PA, Dosen Pengampu, Admin Akademik, Bagian Keuangan), serta menyusun *Use Case Diagram* dan *Class Diagram* awal.
- **Minggu 2 (`minggu-2`):** Melakukan penyempurnaan *Class Diagram* (*before/after*) dengan memecah relasi *many-to-many* menjadi kelas perantara (`KRS` & `KRSDetail`), menyusun *Sequence Diagram* alur PMB dan validasi KRS, serta mendokumentasikan keputusan arsitektur awal dalam **ADR-001 s.d. ADR-007** (`docs/ADR-architecture-decisions.pdf` & `docs/Final-UML-diagram.pdf`).

---

## Bab 3: Implementasi Sistem per Modul (Minggu 3 – Minggu 11)

### 3.1 Modul PMB — Penerimaan Mahasiswa Baru (Minggu 3 – Minggu 4)
- **Skema & Migrasi (`minggu-3`):** Membangun tabel `program_studi`, `jalur_masuk`, `calon_mahasiswa`, dan `nim_counter` menggunakan SQLAlchemy 2.0 dan **Alembic**, lengkap dengan skrip `seed.py` dan endpoint pendaftaran calon mahasiswa.
- **Approval Idempoten & NIM Generator (`minggu-4`):** Mengimplementasikan `NIMGenerator` yang aman dari *race condition* memakai tabel `nim_counter` dan *row-level lock* (`with_for_update()`), memastikan aksi `approve` bersifat idempoten, serta mengujinya melalui `test_nim_generator.py` dan `test_pmb_api.py`. NIM yang dihasilkan menjadi *foreign key* sekaligus tiket masuk ke Modul KRS.

### 3.2 Modul KRS — Kartu Rencana Studi (Minggu 5 – Minggu 6)
- **Skema 4 Tabel & Validasi (`minggu-5`):**
  - Membangun tabel `mata_kuliah`, `prerequisites` (*self-referencing many-to-many* dengan `primaryjoin`/`secondaryjoin` eksplisit), `krs` (`UNIQUE(nim, semester)`), `krs_detail` (`UNIQUE(krs_id, kode_mk)`), dan `skala_nilai` (menghindari bug perbandingan string `nilai >= 'C'`).
  - Menerapkan pola **Chain of Responsibility** dengan 4 validator: `DuplicateValidator` → `SKSValidator` (`MAX_SKS = 24`) → `ConflictValidator` (irisan interval ketat `<`) → `PrerequisiteValidator` (query single-query `NOT EXISTS` bebas N+1 dengan bukti optimasi indeks `EXPLAIN`).
  - Membangun `KRSManager` bebas HTTP dengan *Dependency Injection*, `with_for_update()`, dan *single transaction*.
- **State Machine, Otorisasi 2 Lapis, ACID & CSP (`minggu-6`):**
  - Menerapkan State Machine 4 status (`draft`, `submitted`, `approved`, `revision`) melalui tabel transisi eksplisit dan method terenkapsulasi `KRS.check_transition()` & `KRS.transition()`.
  - Memisahkan otorisasi menjadi 2 lapis: peran (`409 TransitionError`) dan kepemilikan Dosen PA (`403 ForbiddenError`).
  - Membungkus `approve_krs` dan `revise_krs` (status + timestamp + `krs_approval_log` + `notifikasi` DB) dalam 1 transaksi ACID dan menambahkan kolom `version` (*optimistic locking*) + `krs.touch()`.
  - Menambahkan fitur bonus **`KRSRecommender`** (CSP Backtracking) dengan *guardrail* wajib lolos seluruh validator.

### 3.3 Modul Jadwal & Ruang, Observer, & AI Rescheduler (Minggu 7 – Minggu 8)
- **Model Domain, Detektor 3D & Scheduling Service (`minggu-7`):**
  - Memisahkan jadwal dari `mata_kuliah` menjadi `Ruangan`, `Dosen`, `Kelas`, dan `Jadwal` dengan `CHECK CONSTRAINT` (`hari 1..6`, `jam_mulai < jam_selesai` bertipe `TIME`) dan 2 *composite index* (`idx_jadwal_hari_ruangan`, `idx_jadwal_hari_dosen`).
  - Membangun 2 versi detektor bentrok 3 dimensi (`room_conflict` & `lecturer_conflict`) dengan interval setengah terbuka `[jam_mulai, jam_selesai)`: versi naif ($O(n^2)$ dengan `itertools.combinations`) sebagai *oracle* dan versi teroptimasi ($O(n \log n + k)$ dengan *Grouping + Sort-and-Sweep*).
  - Membangun `SchedulingService` (`create`, `update` mengecualikan diri sendiri, `delete`, `get_all_conflicts`) dengan penguncian berurutan `Ruangan → Dosen` anti-*deadlock*, `check_capacity` (`max(kuota, terdaftar) <= kapasitas`), dan error polimorfik `ScheduleConflictError.body()`.
- **Observer + Outbox, Integrasi KRS, AI Rescheduler & iCalendar (`minggu-8`):**
  - Menerapkan **Observer Pattern + Transactional Outbox** (`app/observers/`) untuk menyebarkan event perubahan jadwal melalui 3 kanal notifikasi secara andal pasca-*commit*.
  - Mengintegrasikan perubahan jadwal dengan Modul KRS melalui `krs_invalidator.py` (otomatis mengembalikan status KRS terdampak via `system → revision`).
  - Menambahkan **AI Rescheduler 4-stage** (`ai_rescheduler.py`), antarmuka web **Conflict Resolver UI** (`conflict_resolver.html`), serta ekspor jadwal standar **iCalendar `.ics`** (`ical_exporter.py`).

### 3.4 Modul Nilai, Transkrip & Pengujian End-to-End (Minggu 9 – Minggu 10)
- **Nilai, Audit Trail, IPK & Transkrip (`minggu-9`):**
  - Membangun `GradeService` lengkap dengan audit trail `grade_history` setiap kali nilai diinput atau diubah.
  - Membangun `GPACalculator` untuk menghitung IPS per semester dan IPK kumulatif (diuji oleh 12+ skenario khusus termasuk pengulangan mata kuliah).
  - Menyediakan ekspor transkrip dalam 3 format: **PDF** (ReportLab, `transcript_pdf.py`), **HTML** (`transcript_html.py`), dan **CSV**, serta **Portal Web Dosen** (`grades_portal.html`).
- **Acceptance Testing End-to-End (`minggu-10`):**
  - Menyusun `tests/test_acceptance_e2e.py` yang menguji alur terpadu lintas seluruh modul: pengisian & persetujuan KRS → perubahan jadwal & notifikasi Outbox → input/revisi nilai & audit trail → kalkulasi IPS/IPK → pembuatan transkrip PDF/HTML/CSV, terdokumentasi di `docs/ACCEPTANCE-TEST-REPORT.md`.

### 3.5 Modul Keuangan & SPP (Minggu 11)
- **Billing, Scheduler, Webhook & AI Finance (`minggu-11`):**
  - Membangun skema tagihan & pembayaran (`app/models/billing.py`, `sql/migration_minggu_11.sql`) beserta `BillingService` dan penjadwalan otomatis via **APScheduler** (`billing_scheduler.py`).
  - Mengintegrasikan pemblokiran KRS otomatis bagi mahasiswa yang masih memiliki tunggakan SPP.
  - Menyediakan verifikasi **HMAC Webhook** untuk pembayaran otomatis beserta pembuatan *Email Receipt*, **Dashboard Keuangan real-time** (`finance_dashboard.html`), serta modul **AI Financial Insights** (`ai_financial_report.py`).

---

## Bab 4: Strategi & Hasil Pengujian

Pengujian dibangun berlapis di sepanjang seluruh minggu pengembangan:
1. **Unit Tests:** Validator KRS (duplikat, SKS, irisan interval, bobot nilai), 32 kombinasi exhaustive State Machine (`4 sah + 28 ilegal`), detektor bentrok 3D (6 kasus kunci pada versi naif & sweep), `NIMGenerator`, dan 12+ skenario `GPACalculator`.
2. **Property-Based & Differential Testing (`Hypothesis`):**
   - 1.000 kombinasi acak SKS dengan 2 assert (`total <= 24` dan setiap penolakan beralasan `total + sks > 24`).
   - 500 kombinasi acak jadwal KRS dengan verifikasi himpunan menit independen.
   - Uji acak jadwal 3D dengan `Counter` slot 1-jam independen serta *differential testing* yang memastikan versi *Sort-and-Sweep* identik 100% dengan versi *Naive*.
3. **Integration & Transaction Tests:** Rollback ACID pada `approve_krs`, *optimistic locking* (`version` basi → `409`), otorisasi 2 lapis (`403`), *capacity check*, Outbox & KRS invalidation, audit trail nilai, serta verifikasi HMAC webhook & blokir KRS tunggakan SPP.
4. **API & End-to-End Acceptance Tests:** Verifikasi penuh kode HTTP (`200`, `201`, `204`, `400`, `403`, `404`, `409`, `422`) melalui FastAPI `TestClient` dan skenario terpadu lintas modul pada `test_acceptance_e2e.py`.

---

## Bab 5: Ringkasan Keputusan Arsitektur (ADR) & Refleksi (OPAR)

| ADR | Keputusan Utama | Alasan Singkat |
| :--- | :--- | :--- |
| **ADR-001** | *Fail-fast* di `add_course`, *collect-all* di `validate_krs`; urutan `Duplicate → SKS → Conflict → Prerequisite` | Efisien saat menambah satu MK, ramah saat pemeriksaan menyeluruh sebelum submit. |
| **ADR-002** | Tabel transisi eksplisit dibanding library eksternal untuk State Machine KRS | 4 state & 4 transisi cukup transparan, mudah diuji exhaustive (32 kombinasi), nol dependensi ekstra. |
| **ADR-003** | *Grouping + Sort-and-Sweep* dibanding `intervaltree` untuk deteksi bentrok jadwal | Skala ~600 jadwal/semester menghasilkan 6–8 jadwal per kelompok ruang/hari; optimasi berbasis ukuran nyata. |
| **ADR-004** | Observer Pattern dengan Transactional Outbox & AI Rescheduler 4-stage | Menjamin notifikasi tidak pernah hilang atau terkirim saat transaksi di-rollback. |
| **ADR-005** | Audit trail `grade_history` + kalkulasi IPS/IPK deterministik + ekspor PDF/HTML/CSV | Menjamin integritas nilai akademik dan keterlacakan setiap perubahan nilai. |
| **ADR-006** | Billing otomatis via APScheduler, verifikasi HMAC Webhook, & AI Financial Insights | Mengamankan callback pembayaran dan menjaga konsistensi status tunggakan terhadap hak KRS. |

### Limitasi yang Dicatat secara Transparan (OPAR)
- Pengujian otomatis menggunakan SQLite in-memory yang mengabaikan `SELECT ... FOR UPDATE`, sehingga verifikasi penguncian pesimis di bawah beban paralel tetap direkomendasikan pada MySQL (InnoDB).
- Identitas aktor pada beberapa endpoint masih dikirim lewat payload selama modul autentikasi JWT terpusat belum digabungkan.

---

## Bab 6: Kesimpulan

Pengembangan **SIMAK Mini (SEVIMA Mini)** dari Minggu 1 sampai Minggu 11 telah menghasilkan sistem informasi akademik modular yang teruji menyeluruh, mencakup PMB, KRS, Jadwal & Ruang, Notifikasi Observer/Outbox, Nilai & Transkrip, hingga Keuangan SPP. Pemisahan lapisan arsitektur, penerapan pola desain OOP, manajemen transaksi ACID, serta pengujian berlapis (*unit*, *property-based*, *differential*, dan *end-to-end*) memastikan sistem mudah dipelihara, mudah diperluas, dan andal terhadap berbagai *edge case*.
