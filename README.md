# Tidy Files: PDF and image tools

React (Vite) frontend + FastAPI backend. Files are processed in memory and never written to disk.

## Run it

**Backend** (Python 3.10+)
```bash
cd backend
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
API docs: http://localhost:8000/docs

**Frontend** (Node 18+)
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173. In dev, Vite proxies `/api` to port 8000.

## Tools

| PDF | Endpoint | Image | Endpoint |
|---|---|---|---|
| Compress | `POST /api/pdf/compress` | Compress (quality, target KB, max side) | `POST /api/image/compress` |
| Merge | `POST /api/pdf/merge` | Resize (pixels or %) | `POST /api/image/resize` |
| Split / keep pages | `POST /api/pdf/split` | Crop (drag selection) | `POST /api/image/crop` |
| Delete pages | `POST /api/pdf/delete-pages` | Rotate / flip | `POST /api/image/rotate` |
| Rotate pages | `POST /api/pdf/rotate` | Convert JPG / PNG / WebP | `POST /api/image/convert` |
| Watermark | `POST /api/pdf/watermark` | Brightness / contrast / B&W | `POST /api/image/adjust` |
| Password protect / remove | `POST /api/pdf/protect`, `/unlock` | | |
| PDF to images, images to PDF | `POST /api/pdf/to-images`, `/from-images` | | |
| Extract text | `POST /api/pdf/extract-text` | | |

Image tools accept several files at once and return a zip when there is more than one result.
Every response carries `X-Original-Size` and `X-Result-Size` headers, which the UI uses to show how much was saved.

## Adding a tool
1. Add an endpoint in `backend/main.py`.
2. Add one entry (endpoint, fields) to `frontend/src/tools.js`. The UI renders it automatically.

## Configuration
| Variable | Where | Default |
|---|---|---|
| `MAX_UPLOAD_MB` | backend | 50 |
| `ALLOWED_ORIGINS` | backend, comma-separated | `http://localhost:5173,http://127.0.0.1:5173` |
| `VITE_API_URL` | frontend build | empty (same origin / proxy) |

## Notes
- The watermark uses a built-in Latin font, so non-Latin text won't render.
- PDF compression recompresses embedded images; text-only PDFs shrink little. If the result isn't smaller, the original is returned.
- Before deploying publicly, add rate limiting and a reverse-proxy upload limit (nginx `client_max_body_size`).
