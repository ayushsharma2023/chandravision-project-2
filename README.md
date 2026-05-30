# ChandraVision

AI-powered lunar crater detection platform with enhancement, detection, DEM overlays, analytics, and Docker deployment.

## Project structure

- `backend/` FastAPI + AI pipeline + MongoDB integration
- `frontend/` React + Tailwind UI
- `models/` training and inference utilities
- `datasets/` sample dataset documentation
- `weights/` model placeholders
- `docker/` Docker configuration
- `docs/` implementation notes

## Run locally

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Docker

```bash
docker compose up --build
```

## Key features

- JWT auth
- lunar image upload
- Zero-DCE enhancement
- YOLOv8 crater detection
- DEM-derived depth/slope estimation
- analytics and result history
- Swagger docs at `/docs`
