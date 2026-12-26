![QueryForge — Ask a question. Follow the citation.](docs/queryforge.svg)

# QueryForge

QueryForge answers questions about your documents and points you to the passages behind each answer. It combines keyword and vector search, ranks the results, and checks whether the retrieved text is relevant before drafting a response.

[Quick start](#quick-start) · [Architecture](#architecture) · [Configuration](#configuration) · [Evaluation](#evaluation)

## Try a policy question

The [sample employee handbook](data/sample/northwind_employee_handbook.md#2-remote-work) sets a weekly limit and makes an exception for fully remote employees. A useful answer needs **both the rule and the exception**.

![Illustrated example. Full-time remote work requires written approval from the team lead and HR. The usual limit is three days per week.](docs/example.svg)

*Illustrative answer based on the fictional Northwind Labs handbook. The wording and citation format may vary.*

## Quick start

You'll need Python 3.11+, [uv](https://docs.astral.sh/uv/) and an OpenAI API key for the live example. Run these commands from the repository root. To explore without a key, skip to [Evaluation](#evaluation).

```sh
uv sync
cp .env.example .env
```

On Windows PowerShell, use `Copy-Item .env.example .env` for the second command. If you already have a `.env`, keep it and compare it with [the example](.env.example).

Set `OPENAI_API_KEY` in `.env`. Start with the bundled sample files.

> [!IMPORTANT]
> The default setup sends text to OpenAI for embeddings and generation, which can incur charges. Web search can also send queries to DuckDuckGo. Set `WEB_SEARCH=off` to disable web lookup. Authentication is off by default, so keep the demo local.

```sh
uv run python scripts/check_setup.py
uv run python -m app.cli ingest
uv run python -m app.cli ask "Can I work from home full time?" --trace
```

Compare the answer with section 2 of the handbook. The trace shows where the request spent time. For a follow-up, run `uv run python -m app.cli chat` and ask the same question, then ask **“Who needs to approve it?”**

### Run the web app

Start the FastAPI server in one terminal.

```sh
uv run python -m app.cli serve
```

Leave it running and start Streamlit in a second terminal.

```sh
uv run streamlit run ui/streamlit_app.py
```

Open [the chat interface](http://localhost:8501) or explore the [interactive API docs](http://127.0.0.1:8000/docs). The interface and package still use the original **DocuMind** name.

## Architecture

### How a document becomes searchable

```mermaid
flowchart LR
    A[Files] --> B[Parse and split]
    B --> C[Chunks with source metadata]
    C --> D[Embed text]
    D --> E[(Chroma or Qdrant)]
    C --> F[Keyword corpus]
```

The [ingestion pipeline](app/ingestion/) splits documents into passages and retains their source information. Run `ingest` again to skip unchanged files. For larger imports, [background workers](sections/17-ingestion-workers/README.md) can process queued jobs through Redis.

### How a question gets an answer

```mermaid
flowchart TD
    A[Question and chat history] --> B[Rewrite query]
    B --> C[Vector search]
    B --> D[BM25 keyword search]
    C --> E[Reciprocal rank fusion]
    D --> E
    E --> F[Rerank passages]
    F --> G{Relevant evidence?}
    G -->|Yes| H[Generate answer with citations]
    G -->|Retry available| B
    G -->|Retries exhausted| I[Fallback based on web settings]
    H --> J[Check output and grounding]
```

This diagram follows the document-search path. [Vector search and BM25](app/retrieval/hybrid.py) solve different problems. Vector search can connect “time off” to “paid leave,” while BM25 can find an exact term like “MFA.” Reciprocal rank fusion combines the two result lists by rank. The [reranker](app/retrieval/reranker.py) then compares the strongest candidates against the question.

The default [LangGraph workflow](app/graph/) follows a defined sequence. In agent mode, the model chooses among [tools](app/tools/) for document retrieval, SQL and web search within a step limit.

## Configuration

Change these settings in `.env` and restart the app. See [the complete configuration](.env.example) for provider credentials and optional services.

| Setting | Default | What to try |
| --- | --- | --- |
| `TOP_K` | `4` | Increase it when an answer spans several passages. |
| `RERANKER` | `llm` | Set it to `none` to compare latency and retrieval quality. |
| `ORCHESTRATION` | `workflow` | Use `agent` to experiment with tool selection. |
| `SESSION_STORE` | `sqlite` | Use Redis or PostgreSQL for shared conversation state. |
| `AUTH` | `off` | Follow the [tenant setup guide](sections/11-multi-tenant/README.md) before enabling access for multiple users. |

## Evaluation

Run the offline tests, retrieval evaluation and guardrail checks without an OpenAI key.

```sh
uv run pytest -q
uv run python -m evals.run --free
uv run python -m evals.attacks
```

For a simple regression check, change one retrieval setting at a time and compare the retrieved sources for the same questions. For the remote-work example, check that the answer names **both approvers** and cites the correct section.

Explore the [evaluation suite](evals/), [prompt versions](prompts/) and [observability guide](sections/16-observability/README.md) to investigate missing evidence, slow requests and user feedback.

## Credits and license

QueryForge is based on the [DocuMind AI System Design project](https://github.com/krishnaik06/AIsystemdesign/tree/17-ingestion-workers) by Krish Naik. The [original syllabus](syllabus.md) and [implementation guides](sections/) are included for reference.

Licensed under the [Apache License 2.0](LICENSE).
