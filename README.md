# Инженерия больших языковых моделей - практики

Практические задания по курсу «Инженерия больших языковых моделей» (УрФУ, 3 семестр).

## Содержание

| Практика | Тема | Ноутбук с решением |
|---|---|---|
| 1 | Работа с LLM по API, Structured Output | [practic_1_work_with_LLM.ipynb](notebooks/practic_1_work_with_LLM.ipynb) |
| 2 | Langfuse: трейсинг, версионирование промптов, эксперименты | [practic_2_work_with_Langfuse.ipynb](notebooks/practic_2_work_with_Langfuse.ipynb) |
| 3 | Парсинг документов, Qdrant и ChromaDB, GigaChat и OpenRouter | [practic_3_VectorDB.ipynb](notebooks/practic_3_VectorDB.ipynb) |
| 4 | Advanced RAG: reranking и гибридный поиск | [practic_4_Advanced_RAG.ipynb](notebooks/practic_4_Advanced_RAG.ipynb) |

Ноутбуки с решениями лежат в папке `notebooks/`. Тексты заданий перенесены в них дословно из исходных ноутбуков занятий.
Папки `p3_work/` и `p4_work/` (тестовые документы практик 3 и 4) ноутбуки создают сами при запуске.

## Запуск

Нужен [uv](https://docs.astral.sh/uv/) и Python 3.14.

```bash
uv sync                      # создать .venv и установить зависимости
cp .env.example .env         # затем вписать свои ключи в .env
```

Откройте ноутбук из папки `notebooks/` в VS Code или Jupyter и выберите ядро из `.venv`. Файл `.env` ищется в корне проекта.

Для распознавания сканов в практике 3 (unstructured, стратегия `hi_res`) нужен [Tesseract OCR](https://github.com/UB-Mannheim/tesseract/wiki) с русским языком - необязательно.

## Ключи API

Ключи хранятся в файле `.env` (в git не попадает), шаблон - [.env.example](.env.example).

| Переменная | Где взять | Для чего |
|---|---|---|
| `OPENROUTER_API_KEY` | [openrouter.ai/keys](https://openrouter.ai/keys) | все запросы к моделям (OpenAI-совместимый API) |
| `GIGACHAT_CREDENTIALS` | [developers.sber.ru/studio](https://developers.sber.ru/studio) → проект GigaChat API → «Настройки API» | задания с GigaChat |
| `GIGACHAT_SCOPE` | `GIGACHAT_API_PERS` для физлиц | задания с GigaChat |
| `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` | [cloud.langfuse.com](https://cloud.langfuse.com) → проект → Settings → API Keys | практика 2 |
| `LANGFUSE_BASE_URL` | `https://cloud.langfuse.com` (EU) или `https://us.cloud.langfuse.com` (US) | практика 2 |
| `QDRANT_URL`, `QDRANT_API_KEY` | [cloud.qdrant.io](https://cloud.qdrant.io) или локальный Docker `http://localhost:6333` | практика 3, необязательно: сервер Qdrant |
