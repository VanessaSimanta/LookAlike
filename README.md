# LookAlike

LookAlike adalah sistem rekomendasi pakaian berbasis gambar. Pengguna mengunggah foto pakaian, lalu sistem mencarikan produk lain yang memiliki kemiripan visual. Fitur visual setiap gambar diekstrak dengan model deep learning EfficientNet-B0. Kemiripan antar-produk dihitung dengan cosine similarity. Kemudian jika terdapat kriteria preferensi bahan pakaian dan harga maka diurutkan ulang dengan metode SAW (Simple Additive Weighting).

Aplikasinya dibangun dengan Next.js + Mantine untuk frontend, FastAPI untuk backend, dan PostgreSQL + pgvector untuk menyimpan serta mencari vektor fitur gambar.


# LookAlike — Panduan Instalasi

Panduan setup project **LookAlike** (sistem rekomendasi pakaian) untuk development lokal.

| Bagian   | Stack                                                        |
| -------- | ------------------------------------------------------------ |
| Frontend | Next.js, React, Mantine UI                                   |
| Backend  | FastAPI, SQLAlchemy, Alembic                                 |
| Database | PostgreSQL + ekstensi **pgvector**                           |

> Struktur folder di panduan ini diasumsikan `frontend/` dan `backend/`. Sesuaikan kalau nama foldernya beda.

---

## Prasyarat

Pastikan sudah terinstal:

- **Node.js** (LTS, ≥ 18) + npm
- **Miniconda / Anaconda**
- **PostgreSQL** (≥ 14)
- **pgvector**
- **Git**


## 1. Clone repo

clone repository LookAlike kemudian buka di VsCode.

## 2. Setup database

Buat database dan aktifkan pgvector:

```bash
psql postgres
```

```sql
CREATE DATABASE lookalike;
\c lookalike
CREATE EXTENSION IF NOT EXISTS vector;
\q
```

## 3. Setup backend

```bash
cd backend
conda create -n lookalike python=3.11 -y
conda activate lookalike
pip install -r requirements.txt
```

Buat file `backend/.env`:

```env
DATABASE_URL=postgresql://<user>:<password>@localhost:5432/lookalike
```

Download file feature extractor dari Google Drive (`<link-drive>`), lalu taruh di `backend/<path-model>/`. File ini tidak ada di Git.

## 4. Jalankan migration

```bash
alembic upgrade head
```

Kalau ada perubahan model dan perlu bikin migration baru:

```bash
alembic revision --autogenerate -m "pesan migration"
alembic upgrade head
```

## 5. Jalankan seed

```bash
conda run -n lookalike python -m app.seed
```

## 6. Jalankan backend

```bash
conda activate lookalike
uvicorn app.main:app --reload
```

Buka http://localhost:8000/docs

## 7. Jalankan frontend

```bash
cd frontend
npm install
npm run dev
```

Buka http://localhost:3000
