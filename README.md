# api-mock-ai-studio

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/api-mock-ai-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/api-mock-ai-studio/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Deterministic JSON mock data generator exposed via **FastAPI** (`mock_ai/api.py`) that produces repeatable `random.Random`-seeded payloads for `order`, `product`, and `item` schemas.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `2` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
mock_ai/ (__init__.py, api.py, generator.py)
pyproject.toml
requirements.txt
tests/ (test_mock.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn mock_ai.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `GET /api/v1/mock/{schema_name}`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
