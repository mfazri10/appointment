# 📋 Appointment

> Aplikasi Penomoran Otomatis Surat Masuk/Keluar + Penjadwalan + Notifikasi WhatsApp

## 🎯 Tentang

**Appointment** adalah aplikasi web yang mengotomatiskan pengelolaan surat masuk dan surat keluar dengan:
- **Penomoran otomatis** — format configurable, zero duplikasi
- **Penjadwalan** — deadline, reminder, calendar view
- **Notifikasi WhatsApp** — otomatis ke user terkait via Fonnte API

## 🚀 Fitur Utama

### Penomoran Surat Otomatis
```
Format: {KODE}/{NO_URUT}/{BULAN_ROMAWI}/{TAHUN}
Contoh: SM/001/VI/2026, SK/045/VI/2026, DISP/012/VI/2026
```
- Auto-increment per tahun (reset setiap 1 Januari)
- Per-kategori: surat masuk, surat keluar, disposisi
- Per-unit kerja (kode berbeda per departemen)
- Format configurable via admin panel
- Preview nomor sebelum simpan

### Manajemen Surat
- **Surat Masuk:** input pengirim, perihal, klasifikasi, lampiran
- **Surat Keluar:** input tujuan, perihal, penandatangan, template
- **Disposisi:** teruskan surat ke pihak lain dengan catatan
- **Status tracking:** Draft → Review → Dikirim → Selesai
- **Upload dokumen:** PDF, JPG, PNG

### Penjadwalan & Reminder
- Deadline tindak lanjut surat
- Reminder otomatis via WhatsApp (H-1, H-3, H-7)
- Calendar view (harian/mingguan/bulanan)
- Jadwal rapat/audiensi terkait surat
- Recurring schedule untuk surat berkala

### Notifikasi WhatsApp (via Fonnte)
- 📩 Surat masuk baru → notifikasi ke admin/unit terkait
- ⏰ Deadline besok → reminder ke PIC
- 📋 Disposisi surat → notifikasi ke penerima
- 📊 Status berubah → notifikasi ke pihak terkait
- 📅 Jadwal hari ini → reminder pagi

### Dashboard & Laporan
- Statistik surat (total, per bulan, per status)
- Overview surat masuk/keluar terbaru
- Export laporan PDF/Excel
- Pencarian & filter lanjutan

## 🛠 Tech Stack

| Layer | Teknologi |
|---|---|
| Frontend | Next.js 16, TypeScript, Tailwind CSS 4 |
| Backend | FastAPI (Python), SQLAlchemy |
| Database | PostgreSQL 16 (Docker) |
| Auth | JWT (python-jose), bcrypt |
| Notifikasi | Fonnte API (WhatsApp Gateway) |
| Scheduler | APScheduler |
| Export | WeasyPrint (PDF), openpyxl (Excel) |
| Deploy | Systemd, Apache reverse proxy |

## 📦 Instalasi

### Backend
```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env dengan konfigurasi database dan Fonnte API key
alembic upgrade head
uvicorn main:app --host 0.0.0.0 --port 8001
```

### Frontend
```bash
cd frontend
pnpm install
echo "API_URL=http://127.0.0.1:8001" > .env.local
pnpm dev --port 3002
```

### Database
```bash
docker run -d --name postgres-appointment \
  -e POSTGRES_DB=appointment \
  -e POSTGRES_USER=appointment \
  -e POSTGRES_PASSWORD=appointment123 \
  -p 5433:5432 postgres:16
```

## 📁 Struktur Project

```
appointment/
├── docs/
│   └── studi-analisis.md    # Studi & analisis lengkap
├── backend/
│   ├── alembic/
│   ├── api/
│   │   ├── routers/
│   │   │   ├── auth.py
│   │   │   ├── letters.py
│   │   │   ├── schedules.py
│   │   │   ├── notifications.py
│   │   │   └── dashboard.py
│   │   └── main.py
│   ├── core/
│   │   ├── models/
│   │   ├── config.py
│   │   └── security.py
│   ├── services/
│   │   ├── letter_service.py
│   │   ├── number_service.py
│   │   ├── schedule_service.py
│   │   ├── notification_service.py
│   │   └── fonnte_service.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   └── features/
│   ├── package.json
│   └── tsconfig.json
└── README.md
```

## 🔌 API Endpoints

### Autentikasi
| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/api/auth/register` | Registrasi |
| POST | `/api/auth/login` | Login |

### Surat Masuk
| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/api/letters/incoming` | Tambah surat masuk |
| GET | `/api/letters/incoming` | List surat masuk |
| GET | `/api/letters/incoming/{id}` | Detail |
| PATCH | `/api/letters/incoming/{id}` | Update |
| DELETE | `/api/letters/incoming/{id}` | Hapus |

### Surat Keluar
| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/api/letters/outgoing` | Tambah surat keluar |
| GET | `/api/letters/outgoing` | List surat keluar |
| GET | `/api/letters/outgoing/{id}` | Detail |
| PATCH | `/api/letters/outgoing/{id}` | Update |
| DELETE | `/api/letters/outgoing/{id}` | Hapus |

### Penjadwalan
| Method | Endpoint | Deskripsi |
|---|---|---|
| POST | `/api/schedules` | Buat jadwal |
| GET | `/api/schedules` | List jadwal |
| GET | `/api/schedules/calendar` | Calendar view |
| GET | `/api/schedules/today` | Jadwal hari ini |
| PATCH | `/api/schedules/{id}/complete` | Tandai selesai |

### Notifikasi
| Method | Endpoint | Deskripsi |
|---|---|---|
| GET | `/api/notifications` | Log notifikasi |
| POST | `/api/notifications/test` | Test kirim WA |

### Dashboard
| Method | Endpoint | Deskripsi |
|---|---|---|
| GET | `/api/dashboard/stats` | Statistik |
| GET | `/api/dashboard/overview` | Overview |
| GET | `/api/reports/export/pdf` | Export PDF |
| GET | `/api/reports/export/excel` | Export Excel |

## 💰 Pricing

| Paket | Harga | Surat/bulan | User | WA Notifikasi |
|---|---|---|---|---|
| **Gratis** | Rp 0 | 50 | 2 | 20 |
| **Basic** | Rp 99.000/bln | 500 | 5 | 200 |
| **Pro** | Rp 299.000/bln | Unlimited | 15 | 1000 |
| **Enterprise** | Rp 799.000/bln | Unlimited | Unlimited | Unlimited |

## 📄 Lisensi

Proprietary — All rights reserved.

---

> **Appointment** — Mengelola surat dengan cerdas. 📋✨
