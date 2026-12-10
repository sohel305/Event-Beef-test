# Pehla Kadam — Fresher Job Feed

Live Frontend (GitHub Pages): https://sohel305.github.io/Event-Beef-test/

A cleaned fresher-only job feed built on `data/jobs.json` (325 posts) with a FastAPI backend (`GET /jobs`) and a mobile-first glassmorphism frontend (`index.html`).

## Run Tests
```bash
pip install pytest
pytest -q
```

## Run Backend + Frontend Locally
```bash
pip install -r requirements.txt
uvicorn app:app --reload
```
- UI: `http://127.0.0.1:8000/`
- API: `http://127.0.0.1:8000/jobs?city=Pune&q=analyst`

See [NOTES.md](NOTES.md) for what broke, what changed, and limits.
