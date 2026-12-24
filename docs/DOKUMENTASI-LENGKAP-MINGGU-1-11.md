# Dokumentasi Teknis Lengkap — SIMAK Mini (SEVIMA Mini)
## Cakupan: Minggu 1 sampai Minggu 11

Dokumen ini merupakan dokumentasi teknis terpadu untuk proyek **SIMAK Mini (SEVIMA Mini)** yang dikembangkan secara bertahap dari **Minggu 1 hingga Minggu 11** menggunakan **Python 3.12**, **FastAPI**, **SQLAlchemy 2.0**, **Pydantic v2**, **Alembic**, **ReportLab**, **APScheduler**, **Pytest**, dan **Hypothesis**.

---

## 1. Peta Evolusi Proyek per Minggu (Branch Repository)

Repository: `https://github.com/hauraamandanasyiwa-ai/sevima-mini-uml`

| Branch | Fokus Modul | Komponen & Artefak Utama |
| :--- | :--- | :--- |
| `minggu-1` | Analisis Domain & UML Awal | Analisis domain akademik, Use Case Diagram, Class Diagram awal, ADR awal, AI Usage Log. |
| `minggu-2` | Penyempurnaan UML & SOLID | Class Diagram *before/after*, Sequence Diagram PMB & KRS, ADR-001 s.d. ADR-007, Final UML PDF. |
| `minggu-3` | Modul PMB (Bagian 1) | Skema `CalonMahasiswa`, `JalurMasuk`, `ProgramStudi`, `NimCounter`, Alembic migration, `seed.py`, endpoint pendaftaran. |
| `minggu-4` | Modul PMB (Bagian 2) | Approval PMB idempoten, `NIMGenerator` anti *race condition* (`with_for_update`), `test_nim_generator.py`, `test_pmb_api.py`. |
| `minggu-5` | Modul KRS (Bagian 1) | 4 tabel KRS (`mata_kuliah`, `prerequisites`, `krs`, `krs_detail`) + `skala_nilai`, `KRSManager`, *Chain of Responsibility* 4 validator, query `NOT EXISTS` + `EXPLAIN`. |
| `minggu-6` | Modul KRS (Bagian 2) | State Machine 4 status (`draft`/`submitted`/`approved`/`revision`), otorisasi 2 lapis (`403`/`409`), transaksi ACID + Optimistic Locking `version`, Hypothesis 1.000 contoh, `KRSRecommender` (CSP). |
| `minggu-7` | Modul Jadwal & Ruang (Bagian 1) | Model `Ruangan`, `Dosen`, `Kelas`, `Jadwal`, detektor bentrok 3D (Naive + Grouping Sort-and-Sweep), `SchedulingService` + lock `Ruangan→Dosen` + `check_capacity`, API Polimorfik, Differential Testing. |
| `minggu-8` | Modul Jadwal & Ruang (Bagian 2) | Observer Pattern + Transactional Outbox (`outbox_dispatcher.py`), 3 kanal log notifikasi, integrasi KRS `system→revision` (`krs_invalidator.py`), AI Rescheduler 4-stage, Conflict Resolver UI, iCalendar `.ics`. |
| `minggu-9` | Modul Nilai & Transkrip | `GradeService` + Audit Trail `grade_history`, `GPACalculator` (IPS & IPK), Transkrip PDF (ReportLab), HTML & CSV, Portal Web Dosen (`grades_portal.html`). |
| `minggu-10` | Acceptance Testing E2E | Pengujian *End-to-End* lintas modul (`test_acceptance_e2e.py`): KRS → Jadwal & Notifikasi → Nilai & Audit Trail → GPA → Transkrip PDF/HTML/CSV, laporan `ACCEPTANCE-TEST-REPORT.md`. |
| `minggu-11` | Modul Keuangan & SPP | Skema `billing.py`, `BillingService` + `APScheduler`, pemblokiran KRS bagi mahasiswa menunggak SPP, verifikasi HMAC Webhook + Email Receipt, Dashboard Keuangan (`finance_dashboard.html`), AI Financial Insights. |

---

## 2. Arsitektur Aplikasi (Status Final Minggu 11)

Aplikasi menerapkan **Layered Architecture** agar setiap lapisan memiliki tanggung jawab tunggal (*Single Responsibility Principle*):

```text
app/
├── main.py                         # Entry point FastAPI, lifespan seeding, single polymorphic exception handlers
├── database.py                     # Engine SQLAlchemy 2.0, SessionLocal, DeclarativeBase
├── runtime.py                      # Konfigurasi runtime & scheduler lifecycle
├── exceptions.py                   # Hierarki exception polimorfik (KRSError, ScheduleError, dll.)
├── models/                         # ORM SQLAlchemy 2.0 (Mahasiswa, KRS, Schedule, Outbox, Grade, Billing)
├── queries/                        # Query SQL teroptimasi (prerequisite.py — NOT EXISTS + skala_nilai)
├── validators/                     # Chain of Responsibility (Duplicate, SKS, Conflict, Prerequisite)
├── observers/                      # Observer Pattern + Transactional Outbox (events, subject, channels, dispatcher)
├── services/                       # Logika bisnis bebas HTTP (KRSManager, SchedulingService, GradeService,
│                                   # GPACalculator, BillingService, AI Rescheduler, AI Financial Report, dll.)
├── schemas/                        # Kontrak validasi input/output Pydantic v2
├── routers/                        # Endpoint HTTP tipis (krs, schedule, conflict_resolver, grades, billing)
└── static/                         # Portal Web (conflict_resolver.html, grades_portal.html, finance_dashboard.html)
```

---

## 3. Diagram Relasi Entitas Terpadu (ERD)

```mermaid
erDiagram
    PROGRAM_STUDI ||--o{ CALON_MAHASISWA : menerima
    JALUR_MASUK ||--o{ CALON_MAHASISWA : melalui
    MAHASISWA ||--o{ KRS : mengisi
    MAHASISWA ||--o{ TAGIHAN_SPP : memiliki
    TAGIHAN_SPP ||--o{ PEMBAYARAN : dilunasi
    KRS ||--o{ KRS_DETAIL : berisi
    KRS ||--o{ KRS_APPROVAL_LOG : mencatat
    KRS ||--o{ NOTIFIKASI : memicu
    MATA_KULIAH ||--o{ PREREQUISITES : mensyaratkan
    MATA_KULIAH ||--o{ KELAS : membuka
    KELAS ||--o{ JADWAL : memiliki
    KELAS ||--o{ KRS_DETAIL : diikuti
    RUANGAN ||--o{ JADWAL : ditempati
    DOSEN ||--o{ JADWAL : mengampu
    KRS_DETAIL ||--o{ GRADE_HISTORY : diaudit
    SKALA_NILAI ||--o{ KRS_DETAIL : memetakan_bobot
    OUTBOX_EVENT ||--o{ NOTIFIKASI : diproses_ke
```

---

## 4. Pola Desain OOP & Mekanisme Inti

1. **Chain of Responsibility + Template Method (`app/validators/`):**
   - `Validator.validate()` memanggil `check()` dan meneruskan ke `_next` (fail-fast pada `add_course`), sedangkan `validate_krs()` memanggil `check()` tiap validator untuk mengumpulkan semua error sekaligus.
2. **State Machine Terenkapsulasi (`app/models/krs.py`):**
   - Tabel transisi eksplisit `KRS_TRANSITIONS` (`draft`, `submitted`, `approved`, `revision`). Hanya `KRS.transition()` yang boleh mengubah status.
3. **Observer Pattern + Transactional Outbox (`app/observers/`):**
   - Event perubahan jadwal disimpan ke tabel `outbox` dalam transaksi yang sama, lalu didispatch ke 3 kanal notifikasi dan memicu `krs_invalidator` (`system → revision`) bila diperlukan.
4. **Concurrency Control & ACID:**
   - *Pessimistic Locking* (`SELECT ... FOR UPDATE`) pada `NIMGenerator`, `KRSManager`, dan `SchedulingService` (urutan kunci tetap `Ruangan → Dosen` untuk mencegah *deadlock*).
   - *Optimistic Locking* (`version_id_col`) pada `KRS` dengan `krs.touch()` untuk mencegah *stale screen*.
5. **Polimorfisme Exception (`app/exceptions.py`):**
   - `KRSError` dan `ScheduleError` membawa `status_code` dan method `body()` yang dapat ditimpa turunannya (mis. `ScheduleConflictError.body()` menyertakan daftar konflik terstruktur), sehingga FastAPI cukup memiliki satu exception handler per kelas dasar.
6. **Keamanan & Integrasi Keuangan (`app/services/billing_service.py`):**
   - Verifikasi *HMAC signature* untuk webhook pembayaran, penjadwalan otomatis denda/tagihan lewat `APScheduler`, serta pemblokiran pengisian KRS bagi mahasiswa yang memiliki tunggakan SPP.

---

## 5. Daftar Grup Endpoint API & Portal Web

| Modul | Prefix Endpoint | Fitur Utama |
| :--- | :--- | :--- |
| **PMB (Minggu 3–4)** | `/pmb` | Pendaftaran calon mahasiswa, approval idempoten, generate NIM aman race condition. |
| **KRS (Minggu 5–6)** | `/krs` | `add_course`, `remove_course`, `validate_krs`, `submit`, `approve`, `revise`, `recommend` (CSP). |
| **Jadwal & Ruang (Minggu 7–8)** | `/schedules` | `POST/PUT/DELETE`, `GET /conflicts`, AI Rescheduler 4-stage, ekspor iCalendar `.ics`. |
| **Nilai & Transkrip (Minggu 9)** | `/grades` | Input & ubah nilai dengan audit trail `grade_history`, hitung IPS/IPK, ekspor transkrip PDF/HTML/CSV. |
| **Keuangan SPP (Minggu 11)** | `/billing` | Generate tagihan, webhook pembayaran terverifikasi HMAC, cek tunggakan, AI Financial Insights. |
| **Portal Web (Static UI)** | `/static/...` | `conflict_resolver.html`, `grades_portal.html`, `finance_dashboard.html`. |

---

## 6. Panduan Menjalankan Proyek

```powershell
python -m pip install -r requirements.txt
python -m pytest -v
python -m uvicorn app.main:app --reload --port 8000
```

Dokumentasi interaktif Swagger UI dapat diakses di `http://127.0.0.1:8000/docs`.
