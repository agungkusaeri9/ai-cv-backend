# AICV Backend (`aicv-backend`)

Layanan Backend FastAPI dan modul AI (`process_ai`) untuk pemeringkatan CV semantik (`SentenceTransformer`), baseline `TF-IDF`, dan pelatihan model *Human-in-the-Loop*.

Repository ini terhubung dengan repository frontend **`aicv-frontend`**.

## Struktur Folder

```text
aicv-backend/
├── docker-compose.yml               # Menjalankan container aicv-api (+ network aicv-network)
├── .dockerignore
├── .env.example
├── .gitignore
├── README.md
├── docs/                            # Dokumentasi arsitektur & operasional
├── api/                             # Layanan FastAPI
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── __init__.py
│   ├── main.py                      # Entrypoint FastAPI (lifespan load model)
│   └── schemas.py                   # Pydantic schemas
└── process_ai/                      # Modul inti AI, training, & penyimpanan data
    ├── __init__.py
    ├── config.py                    # Path & konfigurasi model/chunk_size
    ├── preprocess.py                # Cleaning teks & loader Excel
    ├── file_extractor.py            # Ekstraksi teks PDF, DOCX, TXT
    ├── chunking.py                  # Token inspection & text chunking
    ├── ranker.py                    # CVRanker (SentenceTransformer) & TF-IDF
    ├── run_logger.py                # Pencatatan log perhitungan JSON
    ├── feedback_store.py            # Penyimpanan rating HRD untuk training
    ├── training/
    │   ├── train.py                 # Fine-tuning model
    │   ├── evaluate.py              # Evaluasi NDCG@K -> process_ai/data/outputs/
    │   └── benchmark.py             # Benchmark latency -> process_ai/data/outputs/
    ├── data/
    │   ├── raw/                     # Dataset mentah
    │   ├── processed/               # Dataset feedback HRD & pasangan training
    │   └── outputs/                 # Output Excel (.xlsx) evaluasi & benchmark
    ├── models/                      # Artefak model hasil fine-tuning lokal
    └── logging/                     # Arsip log perhitungan JSON
```

## Menjalankan dengan Docker Compose (WSL2)

Jalankan dari dalam folder `aicv-backend/`:
```powershell
wsl docker compose up -d --build
```
- FastAPI Docs (Swagger): `http://127.0.0.1:8000/docs`
- Network Docker `aicv-network` dibuat otomatis agar container `aicv-frontend` dapat berkomunikasi langsung dengan `api:8000`.
- Hentikan container: `wsl docker compose down`

## Menjalankan Secara Lokal (Tanpa Docker)

Dari dalam folder `aicv-backend/`:

### 1. Buat Virtual Environment & Install Dependencies
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -r api/requirements.txt
```

### 2. Evaluasi, Benchmark, & Training CLI
```bash
python -m process_ai.training.evaluate
python -m process_ai.training.benchmark
python -m process_ai.training.train --epochs 3 --batch-size 4
```
Model hasil training disimpan ke `process_ai/models/cv-ranker-finetuned/` dan otomatis diprioritaskan oleh API saat startup (kecuali `AICV_MODEL_NAME` di-set manual).

### 3. Jalankan FastAPI
```bash
uvicorn api.main:app --host 0.0.0.0 --port 8000 --reload
```
