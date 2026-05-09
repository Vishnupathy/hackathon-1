# Simple Production Deployment

This project is set up for a minimal hackathon-friendly deployment:

- Frontend: Vercel
- Backend: Render
- Storage: local JSON files
- AI: local GPT-2 Medium files in `gpt/`

No container platform, database infrastructure, authentication layer, or external model provider is required.

## Frontend on Vercel

The frontend lives in `frontend/`.

1. Push the repository to GitHub.
2. Create a Vercel project and set the root directory to `frontend`.
3. Add the environment variable:

```bash
NEXT_PUBLIC_API_URL=https://backend-url.onrender.com
```

4. Deploy.

Local frontend setup:

```bash
cd frontend
npm install
npm run build
npm run dev
```

## Backend on Render

The backend lives in `backend/`.

Render start command:

```bash
cd backend && uvicorn app.main:app --host 0.0.0.0 --port 10000
```

Render build command:

```bash
cd backend && pip install -r requirements.txt
```

Environment variables:

```bash
PYTHON_VERSION=3.13.7
CORS_ORIGINS=http://localhost:3000,https://your-vercel-app.vercel.app
STORAGE_DIR=storage
MODEL_PATH=../gpt
```

The optional `render.yaml` contains the same settings.

## API Endpoints

- `POST /chat`
- `POST /analyze`
- `POST /scrape`
- `POST /competitor-analysis`
- `POST /patch-analysis`
- `POST /generate-report`
- `GET /health`

The backend also keeps compatibility routes used by the frontend:

- `GET /analysis`
- `POST /analysis`
- `GET /reports`
- `GET /chat`
- `POST /competitors`

## JSON Storage

Temporary data is stored locally in:

```text
backend/storage/chats.json
backend/storage/reports.json
backend/storage/analyses.json
backend/storage/scraped_data.json
```

Files are created automatically if missing, and reads fall back to empty arrays.
