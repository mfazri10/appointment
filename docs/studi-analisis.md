# 📋 Studi & Analisis: Aplikasi Penomoran Surat Otomatis + Penjadwalan + Notifikasi WhatsApp

> **Nama Project:** Appointment
> **Repository:** https://github.com/mfazri10/appointment
> **Tanggal:** 24 Juni 2026
> **Analisis:** Fazri (mfazri10)

---

## 📌 Daftar Isi

1. [Latar Belakang & Problem Statement](#1-latar-belakang--problem-statement)
2. [Tujuan & Sasaran](#2-tujuan--sasaran)
3. [Analisis Kebutuhan](#3-analisis-kebutuhan)
4. [Fitur Utama](#4-fitur-utama)
5. [User Persona](#5-user-persona)
6. [Analisis Teknis](#6-analisis-teknis)
7. [Arsitektur Sistem](#7-arsitektur-sistem)
8. [Database Design](#8-database-design)
9. [API Design](#9-api-design)
10. [Integrasi WhatsApp](#10-integrasi-whatsapp)
11. [Model Bisnis](#11-model-bisnis)
12. [Risiko & Mitigasi](#12-risiko--mitigasi)
13. [Roadmap Pengembangan](#13-roadmap-pengembangan)
14. [Estimasi Biaya](#14-estimasi-biaya)

---

## 1. Latar Belakang & Problem Statement

### Problem
Banyak organisasi (pemerintah, perusahaan, sekolah, rumah sakit) masih mengelola surat masuk dan surat keluar secara **manual**:
- Penomoran surat dilakukan manual → rawan **duplikasi** dan **salah format**
- Penjadwalan tindak lanjut surat tidak terstruktur → surat **terlambat direspon**
- Notifikasi ke pihak terkait masih via **telepon/email manual** → **komunikasi lambat**
- Pencarian arsip surat memakan waktu → **inefisien**
- Tidak ada tracking status surat → **tidak transparan**

### Dampak yang Diharapkan
- ✅ Penomoran otomatis → **tidak ada duplikasi**
- ✅ Penjadwalan + notifikasi WA → **tindak lanjut tepat waktu**
- ✅ Arsip digital terstruktur → **pencarian cepat**
- ✅ Tracking status real-time → **transparansi**
- ✅ Dashboard analytics → **insight pengelolaan surat**

---

## 2. Tujuan & Sasaran

### Tujuan Utama
Membangun aplikasi web yang mengotomatiskan:
1. **Penomoran surat** masuk dan keluar sesuai format yang dapat dikustomisasi
2. **Penjadwalan** tindak lanjut, deadline, dan reminder surat
3. **Notifikasi WhatsApp** otomatis ke user terkait

### Sasaran Terukur
| Sasaran | Metrik | Target |
|---|---|---|
| Penomoran otomatis | Tingkat duplikasi | 0% duplikasi |
| Kecepatan input surat | Waktu input per surat | < 2 menit |
| Notifikasi tepat waktu | Notifikasi terkirim sebelum deadline | ≥ 95% |
| Pencarian arsip | Waktu cari surat | < 5 detik |
| User adoption | Aktif user bulanan | ≥ 80% target user |

---

## 3. Analisis Kebutuhan

### Kebutuhan Fungsional (Functional Requirements)

| ID | Kebutuhan | Prioritas | Deskripsi |
|---|---|---|---|
| FR-01 | Penomoran Surat Otomatis | **P0** | Sistem generate nomor surat otomatis sesuai format configurable |
| FR-02 | Input Surat Masuk | **P0** | Form input surat masuk (pengirim, perihal, tanggal, lampiran) |
| FR-03 | Input Surat Keluar | **P0** | Form input surat keluar (tujuan, perihal, tanggal, penandatangan) |
| FR-04 | Template Nomor Surat | **P0** | Konfigurasi format: `{kode}/{no_urut}/{bulan}/{tahun}` |
| FR-05 | Upload Dokumen | **P0** | Upload scan/file surat (PDF, JPG, PNG) |
| FR-06 | Penjadwalan | **P0** | Set deadline, reminder, dan tindak lanjut surat |
| FR-07 | Notifikasi WhatsApp | **P0** | Kirim notifikasi otomatis ke user via WA |
| FR-08 | Dashboard | **P1** | Overview surat masuk/keluar, status, statistik |
| FR-09 | Pencarian & Filter | **P1** | Cari surat berdasarkan nomor, tanggal, perihal, status |
| FR-10 | Export Laporan | **P1** | Export rekap surat ke PDF/Excel |
| FR-11 | Manajemen User | **P1** | CRUD user dengan role (admin, operator, viewer) |
| FR-12 | Disposisi | **P2** | Teruskan surat ke pihak lain dengan catatan |
| FR-13 | Arsip Digital | **P2** | Penyimpanan dan manajemen arsip surat |
| FR-14 | Template Surat | **P2** | Template surat keluar yang dapat dikustomisasi |
| FR-15 | Multi-Unit/Departemen | **P2** | Support beberapa unit kerja |

### Kebutuhan Non-Fungsional

| ID | Kebutuhan | Spesifikasi |
|---|---|---|
| NFR-01 | Performa | Response time < 500ms untuk semua operasi |
| NFR-02 | Ketersediaan | Uptime ≥ 99.5% |
| NFR-03 | Keamanan | Autentikasi JWT, HTTPS, input validation |
| NFR-04 | Skalabilitas | Support 100+ concurrent users |
| NFR-05 | Backup | Auto backup database harian |
| NFR-06 | Responsive | Bisa diakses dari desktop dan mobile |
| NFR-07 | Audit Trail | Log semua aktivitas user |

---

## 4. Fitur Utama

### 4.1 Penomoran Surat Otomatis

```
Format: {KODE_UNIT}/{NO_URUT}/{ROMAN_BULAN}/{TAHUN}

Contoh:
  Surat Masuk:  SM/001/VI/2026
  Surat Keluar: SK/045/VI/2026
  Disposisi:    DISP/012/VI/2026

Fitur:
- Auto-increment per tahun (reset setiap 1 Januari)
- Per-kategori surat (masuk/keluar/disposisi)
- Per-unit kerja (bisa punya kode berbeda)
- Format configurable via admin panel
- Prevent duplikasi dengan database constraint
- Preview nomor sebelum simpan
```

### 4.2 Manajemen Surat Masuk

```
Data yang diinput:
- Nomor surat (auto-generated)
- Tanggal surat (dari pengirim)
- Tanggal terima
- Pengirim
- Perihal
- Klasifikasi (biasa/penting/rahasia)
- Lampiran (file upload)
- Keterangan
- Disposisi ke (opsional)

Status: Diterima → Didisposisi → Ditindaklanjuti → Selesai
```

### 4.3 Manajemen Surat Keluar

```
Data yang diinput:
- Nomor surat (auto-generated)
- Tanggal surat
- Tujuan
- Perihal
- Penandatangan
- Isi ringkas
- Lampiran (file upload)
- Template (opsional)

Status: Draft → Review → Ditandatangani → Dikirim → Diterima
```

### 4.4 Penjadwalan & Reminder

```
Jenis Jadwal:
- Deadline tindak lanjut surat
- Reminder sebelum deadline (1 hari, 3 hari, 7 hari)
- Jadwal rapat/audiensi terkait surat
- Follow-up surat yang belum direspon

Fitur:
- Calendar view (harian/mingguan/bulanan)
- Drag-and-drop untuk reschedule
- Auto-reminder via WhatsApp
- Recurring schedule (surat berkala)
```

### 4.5 Notifikasi WhatsApp

```
Trigger Notifikasi:
- Surat masuk baru diterima → notifikasi ke admin/unit terkait
- Deadline tindak lanjut besok → reminder ke PIC
- Surat didisposisi → notifikasi ke penerima disposisi
- Status surat berubah → notifikasi ke pihak terkait
- Jadwal hari ini → reminder pagi

Template Notifikasi:
─────────────────────────────
📩 *SURAT MASUK BARU*

Nomor: SM/001/VI/2026
Dari: Dinas Pendidikan
Perihal: Undangan Rapat Koordinasi
Tanggal: 24 Juni 2026
Klasifikasi: Penting

Segera lakukan tindak lanjut.
Buka: https://appointment.sangtech.biz.id/surat/SM001
─────────────────────────────
```

---

## 5. User Persona

### Persona 1 — "Pak Budi, Admin Tata Usaha"
- **Usia:** 35-50 tahun
- **Role:** Admin yang menginput dan mendistribusikan surat
- **Pain Point:** Input manual memakan waktu, sering salah nomor, lupa follow-up
- **Need:** Penomoran otomatis, reminder otomatis, pencarian cepat
- **Tech Savvy:** Rendah-sedang (biasa pakai WhatsApp, Excel)

### Persona 2 — "Bu Sari, Kepala Bagian"
- **Usia:** 40-55 tahun
- **Role:** Atasan yang menerima disposisi dan mengambil keputusan
- **Pain Point:** Tidak tahu surat mana yang belum ditindaklanjuti, sering terlewat deadline
- **Need:** Dashboard overview, notifikasi WA langsung, mobile-friendly
- **Tech Savvy:** Rendah (hampir selalu pakai HP)

### Persona 3 — "Mas Rizal, Operator"
- **Usia:** 25-35 tahun
- **Role:** Operator yang menindaklanjuti surat
- **Pain Point:** Tidak ada reminder, lupa deadline, sulit track progress
- **Need:** Jadwal harian, notifikasi deadline, checklist tindak lanjut
- **Tech Savvy:** Sedang (aktif di smartphone)

---

## 6. Analisis Teknis

### Tech Stack yang Direkomendasikan

| Layer | Teknologi | Alasan |
|---|---|---|
| **Frontend** | Next.js 16 + TypeScript + Tailwind CSS 4 | Sudah familiar, SSR, responsive |
| **Backend** | FastAPI (Python) + SQLAlchemy | Sudah ada di server, cepat, async |
| **Database** | PostgreSQL 16 (Docker) | Sudah ada di server, robust |
| **Auth** | JWT (python-jose) + bcrypt | Sudah terbukti di CMS project |
| **File Storage** | Local + Cloudflare R2 (opsional) | Simpel untuk awal |
| **Notifikasi WA** | Fonnte / WA Gateway API | Murah, mudah, support Indonesia |
| **Scheduler** | APScheduler / Celery + Redis | Background job untuk reminder |
| **PDF Export** | WeasyPrint / ReportLab | Generate laporan PDF |
| **Deploy** | Systemd + Apache reverse proxy | Sudah ada di server |

### Mengapa Tidak Pakai WhatsApp Business API Resmi?
| Metode | Harga | Kemudahan | Fitur |
|---|---|---|---|
| **WA Business API (Meta)** | $0.05-0.10/pesan | Sulit (butuh verifikasi bisnis) | Official, template message |
| **Fonnte** | Rp 50.000/bulan (unlimited) | Sangat mudah | Gateway, auto-reply |
| **Wablas** | Rp 100.000/bulan | Mudah | Gateway, broadcast |
| **WA Web.js** | Gratis | Sedang | Unofficial, rawan banned |

**Rekomendasi:** Fonnte untuk MVP (murah, mudah, support Indonesia). Bisa upgrade ke WA Business API resmi nanti.

---

## 7. Arsitektur Sistem

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENT (Browser)                       │
│          Next.js 16 · TypeScript · Tailwind              │
│          Desktop + Mobile Responsive                     │
└──────────────┬──────────────────────┬────────────────────┘
               │                      │
               ▼                      ▼
┌──────────────────────┐  ┌─────────────────────────────┐
│   Apache Reverse     │  │   Fonnte WA Gateway         │
│   Proxy (HTTPS)      │  │   (External API)            │
└──────────┬───────────┘  └──────────────┬──────────────┘
           │                              │
           ▼                              │
┌──────────────────────────────────────────┐
│         API LAYER (FastAPI)              │
│  Auth · Surat · Jadwal · Notifikasi     │
└────┬──────────┬──────────┬──────────────┘
     │          │          │
     ▼          ▼          ▼
┌─────────┐ ┌─────────┐ ┌──────────────┐
│PostgreSQL│ │  Redis  │ │  APScheduler │
│ (Docker) │ │ (Cache) │ │  (Reminder)  │
└─────────┘ └─────────┘ └──────────────┘
```

---

## 8. Database Design

### Entity Relationship Diagram

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────┐
│    users     │     │   letters        │     │  schedules   │
│──────────────│     │──────────────────│     │──────────────│
│ id (ULID PK) │     │ id (ULID PK)     │     │ id (ULID PK) │
│ name         │     │ letter_type      │     │ letter_id FK │
│ email        │◄────│ number           │     │ user_id FK   │
│ phone (WA)   │     │ date             │     │ title        │
│ role         │     │ subject          │     │ description  │
│ unit_id FK   │     │ sender/recipient │     │ due_date     │
│ is_active    │     │ classification   │     │ reminder_at  │
│ created_at   │     │ status           │     │ status       │
└──────────────┘     │ file_url         │     │ notified     │
       │             │ user_id FK       │     │ created_at   │
       │             │ unit_id FK       │     └──────────────┘
       │             │ notes            │
       ▼             │ disposition_to   │     ┌──────────────┐
┌──────────────┐     │ created_at       │     │ notifications│
│    units     │     │ updated_at       │     │──────────────│
│──────────────│     └──────────────────┘     │ id (ULID PK) │
│ id (ULID PK) │                              │ user_id FK   │
│ name         │     ┌──────────────────┐     │ type         │
│ code         │     │ number_sequences │     │ channel(wa)  │
│ parent_id    │     │──────────────────│     │ message      │
│ created_at   │     │ id (ULID PK)     │     │ phone        │
└──────────────┘     │ unit_id FK       │     │ status       │
                     │ letter_type      │     │ sent_at      │
                     │ year             │     │ error_msg    │
                     │ prefix           │     │ created_at   │
                     │ next_number      │     └──────────────┘
                     │ format_template  │
                     └──────────────────┘
```

### Tabel Detail

#### `users` — Pengguna sistem
```sql
CREATE TABLE users (
    id          VARCHAR(26) PRIMARY KEY,  -- ULID
    name        VARCHAR(255) NOT NULL,
    email       VARCHAR(255) UNIQUE NOT NULL,
    phone       VARCHAR(20),             -- Nomor WhatsApp
    password    VARCHAR(255) NOT NULL,
    role        VARCHAR(50) NOT NULL,    -- admin, operator, viewer
    unit_id     VARCHAR(26) REFERENCES units(id),
    is_active   BOOLEAN DEFAULT true,
    created_at  TIMESTAMP DEFAULT NOW(),
    updated_at  TIMESTAMP DEFAULT NOW()
);
```

#### `letters` — Surat masuk & keluar
```sql
CREATE TABLE letters (
    id              VARCHAR(26) PRIMARY KEY,
    letter_type     VARCHAR(20) NOT NULL,  -- 'incoming', 'outgoing'
    number          VARCHAR(50) NOT NULL UNIQUE,  -- SM/001/VI/2026
    date            DATE NOT NULL,
    received_date   DATE,                  -- Untuk surat masuk
    sender          VARCHAR(255),          -- Untuk surat masuk
    recipient       VARCHAR(255),          -- Untuk surat keluar
    subject         VARCHAR(500) NOT NULL,
    classification  VARCHAR(20) DEFAULT 'biasa',  -- biasa, penting, rahasia
    status          VARCHAR(50) NOT NULL,
    file_url        TEXT,
    notes           TEXT,
    disposition_to  VARCHAR(26) REFERENCES users(id),
    signatory       VARCHAR(255),          -- Penandatangan (surat keluar)
    user_id         VARCHAR(26) REFERENCES users(id),
    unit_id         VARCHAR(26) REFERENCES units(id),
    created_at      TIMESTAMP DEFAULT NOW(),
    updated_at      TIMESTAMP DEFAULT NOW()
);
```

#### `number_sequences` — Penomoran otomatis
```sql
CREATE TABLE number_sequences (
    id              VARCHAR(26) PRIMARY KEY,
    unit_id         VARCHAR(26) REFERENCES units(id),
    letter_type     VARCHAR(20) NOT NULL,  -- 'incoming', 'outgoing', 'disposition'
    year            INT NOT NULL,
    prefix          VARCHAR(20) NOT NULL,  -- 'SM', 'SK', 'DISP'
    next_number     INT DEFAULT 1,
    format_template VARCHAR(100) NOT NULL, -- '{prefix}/{no:03d}/{bulan_romawi}/{year}'
    created_at      TIMESTAMP DEFAULT NOW(),
    UNIQUE(unit_id, letter_type, year)
);
```

#### `schedules` — Penjadwalan
```sql
CREATE TABLE schedules (
    id              VARCHAR(26) PRIMARY KEY,
    letter_id       VARCHAR(26) REFERENCES letters(id),
    user_id         VARCHAR(26) REFERENCES users(id),
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    due_date        TIMESTAMP NOT NULL,
    reminder_at     TIMESTAMP,             -- Kapan reminder dikirim
    reminder_days   INT DEFAULT 1,         -- H-berapa reminder
    status          VARCHAR(50) DEFAULT 'pending',  -- pending, reminded, completed, overdue
    notified        BOOLEAN DEFAULT false,
    created_at      TIMESTAMP DEFAULT NOW(),
    updated_at      TIMESTAMP DEFAULT NOW()
);
```

#### `notifications` — Log notifikasi
```sql
CREATE TABLE notifications (
    id          VARCHAR(26) PRIMARY KEY,
    user_id     VARCHAR(26) REFERENCES users(id),
    type        VARCHAR(50) NOT NULL,  -- new_letter, reminder, disposition, status_change
    channel     VARCHAR(20) DEFAULT 'whatsapp',
    title       VARCHAR(255),
    message     TEXT NOT NULL,
    phone       VARCHAR(20),
    status      VARCHAR(20) DEFAULT 'pending',  -- pending, sent, failed
    sent_at     TIMESTAMP,
    error_msg   TEXT,
    created_at  TIMESTAMP DEFAULT NOW()
);
```

#### `units` — Unit kerja / departemen
```sql
CREATE TABLE units (
    id          VARCHAR(26) PRIMARY KEY,
    name        VARCHAR(255) NOT NULL,
    code        VARCHAR(20) NOT NULL UNIQUE,  -- 'SET', 'KEU', 'OPS'
    parent_id   VARCHAR(26) REFERENCES units(id),
    created_at  TIMESTAMP DEFAULT NOW()
);
```

---

## 9. API Design

### Authentication
| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/api/auth/register` | Registrasi user baru |
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/refresh` | Refresh token |
| GET | `/api/auth/me` | Info user |

### Surat Masuk
| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/api/letters/incoming` | Tambah surat masuk (auto-generate nomor) |
| GET | `/api/letters/incoming` | List surat masuk (filter, search, pagination) |
| GET | `/api/letters/incoming/{id}` | Detail surat masuk |
| PATCH | `/api/letters/incoming/{id}` | Update surat masuk |
| DELETE | `/api/letters/incoming/{id}` | Hapus surat masuk |

### Surat Keluar
| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/api/letters/outgoing` | Tambah surat keluar (auto-generate nomor) |
| GET | `/api/letters/outgoing` | List surat keluar |
| GET | `/api/letters/outgoing/{id}` | Detail surat keluar |
| PATCH | `/api/letters/outgoing/{id}` | Update surat keluar |
| DELETE | `/api/letters/outgoing/{id}` | Hapus surat keluar |

### Penomoran
| Method | Endpoint | Deskripsi |
|---|---|---|
| GET | `/api/numbers/preview?type={incoming\|outgoing}` | Preview nomor berikutnya |
| GET | `/api/numbers/sequences` | List semua sequence |
| PATCH | `/api/numbers/sequences/{id}` | Update format/reset nomor |

### Penjadwalan
| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/api/schedules` | Buat jadwal baru |
| GET | `/api/schedules` | List jadwal (filter tanggal, status) |
| GET | `/api/schedules/{id}` | Detail jadwal |
| PATCH | `/api/schedules/{id}` | Update jadwal |
| PATCH | `/api/schedules/{id}/complete` | Tandai selesai |
| GET | `/api/schedules/calendar` | Calendar view (bulan/minggu) |
| GET | `/api/schedules/today` | Jadwal hari ini |

### Notifikasi WhatsApp
| Method | Endpoint | Deskripsi |
|---|---|---|
| GET | `/api/notifications` | Log notifikasi |
| POST | `/api/notifications/send` | Kirim notifikasi manual |
| POST | `/api/notifications/test` | Test kirim WA ke nomor |

### Disposisi
| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/api/letters/{id}/disposition` | Disposisi surat ke user lain |
| GET | `/api/letters/dispositions` | List surat yang didisposisi ke saya |

### Dashboard & Laporan
| Method | Endpoint | Deskripsi |
|---|---|---|
| GET | `/api/dashboard/stats` | Statistik surat (total, per bulan, per status) |
| GET | `/api/dashboard/overview` | Overview untuk dashboard |
| GET | `/api/reports/letters` | Laporan surat (filter tanggal, type) |
| GET | `/api/reports/export/pdf` | Export PDF |
| GET | `/api/reports/export/excel` | Export Excel |

### Unit & User Management
| Method | Endpoint | Deskripsi |
|---|---|---|
| CRUD | `/api/units/*` | Manajemen unit kerja |
| CRUD | `/api/users/*` | Manajemen user |

---

## 10. Integrasi WhatsApp

### Flow Notifikasi

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   Event     │────▶│  Scheduler   │────▶│  Fonnte API │
│   Trigger   │     │  (Check)     │     │  (Send WA)  │
└─────────────┘     └──────────────┘     └──────┬──────┘
                                                │
                                                ▼
                                         ┌─────────────┐
                                         │  User's WA  │
                                         │  (Received) │
                                         └─────────────┘
```

### Fonnte API Integration

```python
# Contoh kirim notifikasi via Fonnte
import httpx

async def send_whatsapp(phone: str, message: str) -> bool:
    """Kirim pesan WhatsApp via Fonnte API."""
    response = await httpx.AsyncClient().post(
        "https://api.fonnte.com/send",
        headers={"Authorization": "YOUR_FONNTE_TOKEN"},
        data={
            "target": phone,       # 6281234567890
            "message": message,
            "typing": False,
        }
    )
    result = response.json()
    return result.get("status") == True
```

### Template Notifikasi

```python
TEMPLATES = {
    "new_incoming_letter": """
📩 *SURAT MASUK BARU*

Nomor: {number}
Dari: {sender}
Perihal: {subject}
Tanggal: {date}
Klasifikasi: {classification}

Segera lakukan tindak lanjut.
""",
    "new_outgoing_letter": """
📤 *SURAT KELUAR BARU*

Nomor: {number}
Tujuan: {recipient}
Perihal: {subject}
Tanggal: {date}
Status: {status}
""",
    "disposition": """
📋 *DISPOSISI SURAT*

Nomor: {number}
Dari: {from_user}
Perihal: {subject}
Catatan: {notes}

Silakan tindaklanjuti.
""",
    "reminder_deadline": """
⏰ *REMINDER DEADLINE*

Surat: {number}
Perihal: {subject}
Deadline: {due_date}
Status: {status}

Segera selesaikan sebelum deadline!
""",
    "schedule_today": """
📅 *JADWAL HARI INI*

{schedule_list}

Semangat! 💪
""",
}
```

---

## 11. Model Bisnis

### Target Market
| Segmen | Contoh | Jumlah Potensial |
|---|---|---|
| **Pemerintah Desa/Kelurahan** | Desa, Kelurahan, Kecamatan | ~83.000 di Indonesia |
| **Sekolah/Universitas** | SD-SMA, Kampus | ~400.000 di Indonesia |
| **UMKM/Perusahaan Kecil** | CV, PT kecil | Jutaan |
| **Rumah Sakit/Klinik** | RSUD, Puskesmas, Klinik | ~30.000 |
| **Organisasi/LSM** | Yayasan, Ormas | Ratusan ribu |

### Pricing

| Paket | Harga | Surat/bulan | User | WA Notifikasi | Fitur |
|---|---|---|---|---|---|
| **Gratis** | Rp 0 | 50 surat | 2 user | 20 notifikasi | Dasar |
| **Basic** | Rp 99.000/bln | 500 surat | 5 user | 200 notifikasi | + Export PDF/Excel |
| **Pro** | Rp 299.000/bln | Unlimited | 15 user | 1000 notifikasi | + Multi-unit, Disposisi |
| **Enterprise** | Rp 799.000/bln | Unlimited | Unlimited | Unlimited | + Custom, API, SLA |

### Break-even Analysis
| Asumsi | Nilai |
|---|---|
| Target user bulan 6 | 100 pelanggan |
| Rata-rata paket | Basic (Rp 99.000) |
| Revenue bulan 6 | Rp 9.900.000/bulan |
| Biaya operasional | Rp 5.000.000/bulan |
| **Break-even** | **Bulan 4-5** |

---

## 12. Risiko & Mitigasi

| Risiko | Dampak | Probabilitas | Mitigasi |
|---|---|---|---|
| Fonnte API down | Notifikasi gagal | Sedang | Retry + fallback ke SMS/email |
| Duplikasi nomor surat | Kredibilitas rendah | Rendah | DB unique constraint + transaction lock |
| User tidak paham teknologi | Adopti lambat | Tinggi | UI sangat simpel, onboarding wizard |
| Server down | Layanan terhenti | Rendah | Auto-restart systemd + monitoring |
| Data surat sensitif bocor | Masalah hukum | Rendah | HTTPS + auth + backup terenkripsi |
| Fonnte harga naik | Biaya naik | Sedang | Abstraction layer (ganti provider mudah) |

---

## 13. Roadmap Pengembangan

### Fase 1 — MVP (Minggu 1-3)
- ✅ Setup project (FastAPI + Next.js + PostgreSQL)
- ✅ Auth (register, login, JWT)
- ✅ CRUD Surat Masuk + Surat Keluar
- ✅ Penomoran otomatis (format configurable)
- ✅ Upload lampiran
- ✅ Dashboard statistik dasar

### Fase 2 — Penjadwalan & Notifikasi (Minggu 4-5)
- ✅ Penjadwalan (CRUD + calendar view)
- ✅ Reminder otomatis via WhatsApp (Fonnte)
- ✅ Notifikasi surat masuk baru
- ✅ Notifikasi deadline
- ✅ Disposisi surat

### Fase 3 — Laporan & Admin (Minggu 6-7)
- ✅ Export PDF/Excel
- ✅ Pencarian & filter lanjutan
- ✅ Manajemen user & role
- ✅ Manajemen unit kerja
- ✅ Audit trail

### Fase 4 — Polish & Launch (Minggu 8)
- ✅ Landing page
- ✅ Onboarding wizard
- ✅ Testing & bug fixing
- ✅ Deploy production
- ✅ Dokumentasi user

---

## 14. Estimasi Biaya

### Biaya Pengembangan (Self-hosted)

| Item | Biaya/bulan | Keterangan |
|---|---|---|
| Server (sudah ada) | Rp 0 | Pakai server existing |
| Domain (sudah ada) | Rp 0 | Pakai sangtech.biz.id |
| Fonnte (WA Gateway) | Rp 50.000 | Paket unlimited |
| PostgreSQL (Docker) | Rp 0 | Sudah ada |
| SSL (Let's Encrypt) | Rp 0 | Gratis |
| **Total** | **Rp 50.000/bulan** | |

### Biaya Jika Scale Up

| Item | Biaya/bulan | Trigger |
|---|---|---|
| Server upgrade (4GB→8GB RAM) | Rp 200.000 | > 50 concurrent users |
| Fonnte Pro | Rp 150.000 | > 1000 notifikasi/hari |
| Backup storage | Rp 50.000 | > 10GB data |
| **Total** | **Rp 400.000/bulan** | |

---

## ✅ Kesimpulan

Project **Appointment** sangat layak untuk dikembangkan karena:

1. **Problem nyata** — banyak organisasi masih kelola surat manual
2. **Market besar** — 83.000+ pemerintah desa, 400.000+ sekolah di Indonesia
3. **Biaya rendah** — Rp 50.000/bulan untuk operasional
4. **Tech stack familiar** — menggunakan stack yang sama dengan CMS project
5. **Monetisasi jelas** — model subscription + tier
6. **Break-even cepat** — bulan 4-5 dengan 100 pelanggan

**Next step:** Mulai Fase 1 — setup project dan bangun MVP.

---

> Dokumen ini adalah analisis awal — akan di-update setelah validasi dengan stakeholder dan user testing.
