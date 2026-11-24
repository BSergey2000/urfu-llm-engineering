# Инженерия больших языковых моделей — практики

Практические задания по курсу «Инженерия больших языковых моделей» (УрФУ, 3 семестр).

## Содержание

| Практика | Тема | Ноутбук с решением |
|---|---|---|
| 1 | Работа с LLM по API, Structured Output | [practic_1_work_with_LLM.ipynb](notebooks/practic_1_work_with_LLM.ipynb) |
| 2 | Langfuse: трейсинг, версионирование промптов, эксперименты | [practic_2_work_with_Langfuse.ipynb](notebooks/practic_2_work_with_Langfuse.ipynb) |
| 3 | Парсинг документов, Qdrant и ChromaDB, GigaChat и OpenRouter | [practic_3_VectorDB.ipynb](notebooks/practic_3_VectorDB.ipynb) |
| 4 | Advanced RAG: reranking и гибридный поиск | [practic_4_Advanced_RAG.ipynb](notebooks/practic_4_Advanced_RAG.ipynb) |
| 5 | Агент на LangChain: инструменты, состояние, память, middleware, human-in-the-loop | [practic_5_Agent_middleware.ipynb](notebooks/practic_5_Agent_middleware.ipynb) |
| 6 | LangGraph: инструменты агента, защита от атак, middleware, расширение графа | [practic_6_LangGraph.ipynb](notebooks/practic_6_LangGraph.ipynb) |
| 7.1 | Agent Guardrails: кастомная детекция PII в middleware, сканеры LLM Guard | [practic_7_1_Agent_guards.ipynb](notebooks/practic_7_1_Agent_guards.ipynb) |
| 7.2 | Giskard: базовая оценка, LLM Scan, кастомные тесты, сравнение моделей, робастность | [practic_7_2_Giskard.ipynb](notebooks/practic_7_2_Giskard.ipynb) |
| 7.3 | GEPA (DSPy): подбор промптов, стратегии light/medium/heavy, сравнение провайдеров, обобщающая способность | [practic_7_3_GEPA.ipynb](notebooks/practic_7_3_GEPA.ipynb) |

Ноутбуки с решениями лежат в папке `notebooks/`. Тексты заданий перенесены в них дословно из исходных ноутбуков занятий.
Рабочие файлы ноутбуки создают сами при запуске: папки `p3_work/` и `p4_work/` (тестовые документы практик 3 и 4), файл `p5_agent_memory.sqlite` (память агента в практике 5) и папку `p73_work/` (результаты подбора промптов в практике 7.3). В git они не попадают.

## Запуск

Нужен [uv](https://docs.astral.sh/uv/) и Python 3.14.

```bash
uv sync                      # создать .venv и установить зависимости
cp .env.example .env         # затем вписать свои ключи в .env
```

Откройте ноутбук из папки `notebooks/` в VS Code или Jupyter и выберите ядро из `.venv`. Для практик 7.1 и 7.2 нужны ядра из отдельных окружений `.venv-guards` и `.venv-giskard` (см. ниже). Файл `.env` ищется в корне проекта.

Практика 7.1 использует библиотеку `llm-guard`, которая требует других версий `transformers`, поэтому для неё нужно отдельное окружение:

```bash
uv venv .venv-guards --python 3.12
uv pip install --python .venv-guards llm-guard langchain langgraph langchain-openai python-dotenv pandas ipykernel
uv pip install --python .venv-guards https://github.com/explosion/spacy-models/releases/download/en_core_web_sm-3.8.0/en_core_web_sm-3.8.0-py3-none-any.whl https://github.com/explosion/spacy-models/releases/download/zh_core_web_sm-3.8.0/zh_core_web_sm-3.8.0-py3-none-any.whl
```

Практика 7.2 использует `giskard` с большим набором собственных зависимостей; она выполнялась в отдельном окружении на Python 3.11:

```bash
uv venv .venv-giskard --python 3.11
uv pip install --python .venv-giskard "giskard[llm]" langchain-openai python-dotenv ipykernel
```

Практика 7.3 выполняется в основном окружении. Полный запуск ноутбука занимает чуть больше 2 часов и стоит примерно $4,5 на OpenRouter. Результаты подбора промптов сохраняются в `notebooks/p73_work/`, при повторном запуске они берутся оттуда.

Для распознавания сканов в практике 3 (unstructured, стратегия `hi_res`) нужен [Tesseract OCR](https://github.com/UB-Mannheim/tesseract/wiki) с русским языком — необязательно.

## Ключи API

Ключи хранятся в файле `.env` (в git не попадает), шаблон — [.env.example](.env.example).

| Переменная | Где взять | Для чего |
|---|---|---|
| `OPENROUTER_API_KEY` | [openrouter.ai/keys](https://openrouter.ai/keys) | все запросы к моделям (OpenAI-совместимый API) |
| `GIGACHAT_CREDENTIALS` | [developers.sber.ru/studio](https://developers.sber.ru/studio) → проект GigaChat API → «Настройки API» | задания с GigaChat в практиках 1 и 3 |
| `GIGACHAT_SCOPE` | `GIGACHAT_API_PERS` для физлиц | задания с GigaChat в практиках 1 и 3 |
| `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` | [cloud.langfuse.com](https://cloud.langfuse.com) → проект → Settings → API Keys | практика 2 |
| `LANGFUSE_BASE_URL` | `https://cloud.langfuse.com` (EU) или `https://us.cloud.langfuse.com` (US) | практика 2 |
| `QDRANT_URL`, `QDRANT_API_KEY` | [cloud.qdrant.io](https://cloud.qdrant.io) или локальный Docker `http://localhost:6333` | практика 3, необязательно: сервер Qdrant |
