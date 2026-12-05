# ProfitSyncAI — AI-Powered Dynamic Pricing & Demand Forecasting Platform

ProfitSyncAI is a full-stack platform that uses machine-learning-based demand forecasting and heuristic optimization to support dynamic pricing decisions based on demand patterns, inventory constraints, and anomaly signals.

Machine-learning models are trained offline in Google Colab. The application loads pre-trained model artifacts and performs inference only.

## Tech stack

- **Frontend:** React + Vite, custom CSS
- **Backend:** FastAPI, Motor (MongoDB Async), Pydantic Settings
- **Background processing:** Custom worker process
- **Machine learning:** NumPy, Pandas, Scikit-learn, XGBoost, Prophet, SciPy
- **Database:** MongoDB 7.0
- **Containerization:** Docker and Docker Compose

## Repository structure

```text
backend/    FastAPI web server, worker, and pre-trained model artifacts
frontend/   React + Vite frontend
ml/         Inference-only machine-learning logic
docs/       Project documentation and specifications
```

## Features

- FastAPI backend with health-check endpoints
- React + Vite frontend
- MongoDB integration through Motor
- Background worker process
- Pre-trained model artifact loading and inference
- Docker Compose-based local orchestration

## Prerequisites

- Python 3.12 or 3.13
- Node.js 22+
- Docker and Docker Compose, optional for local development

## Local setup

### Backend

```bash
cd backend
cp .env.example .env
python -m venv .venv
# Windows
.\.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Open:

- http://localhost:8000/
- http://localhost:8000/health

### Background worker

```bash
cd backend
python -m app.worker.main
```

### Frontend

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Open: http://localhost:5173/

## Docker setup

```bash
docker compose up --build
```

Services:

- Frontend: http://localhost:5173
- Backend: http://localhost:8000
- MongoDB: localhost:27017

Stop and remove containers:

```bash
docker compose down -v
```

## Environment variables

Copy the provided example files and fill in local values:

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

Key backend variables include:

- `MONGODB_URL`
- `JWT_SECRET`

Never commit real `.env` files or credentials.

## Development workflow

- Feature branches: `feature/<module>`
- Bug fixes: `bugfix/<issue-name>`
- Hotfixes: `hotfix/<description>`

See `CONTRIBUTING.md` for contribution guidelines.
