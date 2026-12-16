# api-mock-ai-studio

[English](README.md) · [Українська](README.uk.md)

Детермінований генератор JSON-моків на **FastAPI** (`mock_ai/api.py`), який формує повторювані структури даних для схем `order`, `product` і `item` на базі `random.Random`.

---

## Ендпоїнти

- `GET /health` — Перевірка стану сервісу
- `GET /api/v1/mock/{schema_name}` — Згенерувати мокові JSON-записи (`count`, `seed`)

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn mock_ai.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
