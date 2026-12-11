# FOODORA – FastAPI, Gemini and RAG backend

This package keeps the supplied FOODORA frontend files and styling. The backend is in `backend/` and provides a FastAPI service, SQLite for local development, PostgreSQL support, JWT authentication, catalog/order APIs, Gemini chatbot, persistent ChromaDB retrieval and generated knowledge PDF/TXT.

## 1. Requirements
- Python 3.11 or newer (3.12 recommended)
- A Google Gemini API key for live chatbot responses
- For the RAG embedding model, first startup downloads `sentence-transformers/all-MiniLM-L6-v2` (internet access required once)

## 2. Local setup (Windows PowerShell)
```powershell
cd backend
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```
Open `backend/.env` and set `GEMINI_API_KEY`. Keep this file private. The default SQLite database and Chroma data are stored under `backend/`.

Start the API from the project root:
```powershell
python -m uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```
API docs: http://127.0.0.1:8000/docs . Health: http://127.0.0.1:8000/api/health . Serve the frontend using VS Code Live Server or another static web server. The frontend API base defaults to `http://127.0.0.1:8000` on localhost. For deployment, set `window.FOODORA_API_BASE` in `api-config.js` to your Render API URL.

## 3. Implemented API routes
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
- `GET/PATCH /api/users/me`
- `GET/POST /api/restaurants`, `GET /api/restaurants/{id}`
- `GET/POST /api/foods`, `GET/PUT/DELETE /api/foods/{id}`
- `GET /api/offers`
- `GET/PUT/DELETE /api/cart/{session_id}`
- `POST /api/orders`, `GET /api/orders`, `GET /api/orders/{public_id}`, `PATCH /api/orders/{public_id}/status?status=...`
- `POST /api/chat` (Gemini + RAG; send `{ "message": "...", "history": [] }`)
- `POST /api/knowledge/upload` (multipart field `file`), `POST /api/knowledge/sync`, `POST /api/knowledge/regenerate`, `GET /api/knowledge/pdf`

The catalog seed is copied from the actual restaurant/food arrays in the supplied `script.js`; offers and fee rules follow the supplied cart logic. Support phone/email and live delivery details in the original frontend are marked as demo information in the knowledge PDF. Payment methods are simulated only.

## 4. Knowledge base
Place PDF/TXT/MD/JSON documents in `backend/data/`. Use `POST /api/knowledge/sync` to index changed files. SHA-256 content hashes avoid re-indexing unchanged documents; removed source files are removed from Chroma. The app regenerates `FOODORA_KNOWLEDGE.pdf` and `.txt` at startup from the database. `POST /api/knowledge/regenerate` regenerates both and synchronizes Chroma. Chroma persistence is in `backend/chroma_db/`.

## 5. Render deployment
1. Push this project to GitHub.
2. Create a Render **Web Service** with the repository root as the project root.
3. Build command: `pip install -r backend/requirements.txt`
4. Start command: `uvicorn backend.main:app --host 0.0.0.0 --port $PORT`
5. Create a Render PostgreSQL database and set `DATABASE_URL` to its internal connection URL.
6. Set `GEMINI_API_KEY`, `GEMINI_MODEL=gemini-2.5-flash-lite`, `CORS_ORIGINS=https://your-frontend-domain`, `CHROMA_PATH=/var/data/chroma_db`, `FOODORA_DATA_PATH=/var/data/foodora_data`, and a strong random `JWT_SECRET`.
7. Attach a Render persistent disk mounted at `/var/data`. ChromaDB is persisted there. Uploaded knowledge files and generated PDF/TXT are persisted at `FOODORA_DATA_PATH`; point it to `/var/data/foodora_data` on the attached disk.
8. Set `window.FOODORA_API_BASE` in the frontend `api-config.js` to the deployed API URL, then publish the static frontend.

## 6. Important prototype limitations
The original frontend is a client-side demo: cart, wishlist, favorites and profile state were implemented in `localStorage`; its order tracker was time-simulated; the payment UI explicitly says demo. This delivery preserves the UI and supplies server APIs plus a Gemini-connected chatbot. It does not silently represent simulated payments or rider tracking as live services. Full production checkout requires a payment provider, and real delivery tracking requires a logistics integration.

## 7. Security notes
- Never commit `.env`, database files, uploaded private documents or Chroma persistence.
- Use HTTPS in production and set a strong `JWT_SECRET`.
- The catalog and order APIs are demo-level; before public production, add admin authorization/role checks, per-user order authorization, rate limiting and payment verification.
