# api-mock-ai-studio

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/api-mock-ai-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/api-mock-ai-studio/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Детермінований генератор JSON-моків на **FastAPI** (`mock_ai/api.py`), який формує повторювані структури даних для схем `order`, `product` і `item` на базі `random.Random`.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `2` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
mock_ai/ (__init__.py, api.py, generator.py)
pyproject.toml
requirements.txt
tests/ (test_mock.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn mock_ai.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `GET /api/v1/mock/{schema_name}`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
