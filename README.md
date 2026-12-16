# api-mock-ai-studio

[English](README.md) · [Українська](README.uk.md)

Deterministic JSON mock data generator exposed via **FastAPI** (`mock_ai/api.py`) that produces repeatable `random.Random`-seeded payloads for `order`, `product`, and `item` schemas.

---

## Endpoints

- `GET /health` — Service health check
- `GET /api/v1/mock/{schema_name}` — Generate deterministic mock JSON records (`count`, `seed`)

## Quick Start

```bash
pip install -r requirements.txt
uvicorn mock_ai.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
