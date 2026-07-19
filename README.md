# MiSistemaVentas

API de ejemplo (FastAPI + PostgreSQL) para la práctica de Control de cambios (Git) + Migración BD.

## Requisitos
- Python 3.10+
- PostgreSQL en localhost:5432 (BD `fran_db`, usuario `postgres`)

## Uso
```
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload
```
