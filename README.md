<div align="center">
  <h1>Byline</h1>
  <p><strong>A durable, graph-powered AI knowledge base and bounded research engine for technical newsletters.</strong></p>
  <p>
    Ingest RSS feeds with step-level durability, extract quote-verified claims into a temporal knowledge graph, retrieve with 3-way Reciprocal Rank Fusion, run failure-driven evaluations, and expose everything over REST and MCP.
  </p>
  <p>
    <img src="https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white" alt="Python 3.12+" />
    <img src="https://img.shields.io/badge/FastAPI-0.141-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
    <img src="https://img.shields.io/badge/Inngest-Durable_Execution-6366F1" alt="Inngest" />
    <img src="https://img.shields.io/badge/PostgreSQL_+_pgvector-16-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL + pgvector" />
    <img src="https://img.shields.io/badge/Memgraph-Knowledge_Graph-7B2CBF" alt="Memgraph" />
    <img src="https://img.shields.io/badge/MCP-13_Tools-0F172A" alt="MCP Server" />
    <img src="https://img.shields.io/badge/Lint_%26_Types-Ruff_%7C_Mypy-16A34A" alt="Ruff and Mypy" />
  </p>
  <p>
    <a href="#architecture">Architecture</a> &middot;
    <a href="#engineering-decisions">Engineering Decisions</a> &middot;
    <a href="#hybrid-retrieval--knowledge-graph">Retrieval &amp; Graph</a> &middot;
    <a href="#evaluation-architecture">Evaluations</a> &middot;
    <a href="#bounded-research-agent--weekly-digest">Research Agent</a> &middot;
    <a href="#api-workflows--mcp-reference">API &amp; MCP</a> &middot;
    <a href="#quick-start">Quick Start</a> &middot;
    <a href="#acknowledgments">Acknowledgments</a>
  </p>
</div>

---

## Overview

Most RAG demos stop at the happy path: fetch text, chunk, embed, call an LLM, print the answer. **Byline** focuses on the systems layer that determines whether an AI pipeline keeps working reliably when feeds change, APIs rate-limit, processes crash mid-flight, or models hallucinate.

Given an allowlist of technical newsletters (`publications.yaml`), Byline:

- **Ingests and stays fresh safely** via conditional HTTP polling (`ETag` / `Last-Modified`), exact-host allowlisting, per-publication concurrency caps, global rate throttling, and queue-jumping priority.
- **Survives crashes without double-billing** by executing ingestion, claim extraction, evaluation, research, and digest generation as memoized [Inngest](https://www.inngest.com/) durable steps.
- **Preserves citation history across edits** through temporal supersession (`valid_from` / `valid_to`) in both PostgreSQL and Memgraph.
- **Verifies every extracted claim** against a verbatim quote span in Python before it is allowed into storage.
- **Retrieves with 3-way Reciprocal Rank Fusion** combining Postgres BM25 full-text search, `pgvector` dense similarity, and 2-hop Memgraph claim traversal across shared `:Topic` hubs.
- **Evaluates against concrete failure modes (`FM-1`–`FM-6`)** using zero-cost deterministic assertions first and TPR/TNR-calibrated binary `PASS`/`FAIL` LLM judges second.
- **Runs a hard-bounded multi-hop research agent** capped by iteration count, USD spend, and zero-new-passage convergence, plus a scheduled weekly digest.
- **Separates fast reads from slow writes** across both the FastAPI REST surface and a 13-tool MCP server for Claude Code and Cursor.

---

## Architecture

```mermaid
flowchart LR
    subgraph Sources["Sources & Clients"]
        RSS["Allowlisted RSS Feeds<br/>(publications.yaml)"]
        HTTP["REST Clients<br/>(FastAPI :8000)"]
        MCP["MCP Clients<br/>(Claude Code / Cursor)"]
    end

    subgraph API["Interface Layer (Fast Read / Slow Write)"]
        FAST["Fast Reads<br/>/search, /ask, /sources,<br/>/evals/latest, /research/id, /digests/latest"]
        WRITE["Async Event Dispatch<br/>/publications, /articles,<br/>/evals/run, /research, /digests/run"]
        MCPSRV["kb-mcp Server<br/>(stdio, 13 tools)"]
    end

    subgraph Durable["Inngest Durable Orchestration (9 Functions)"]
        POLL["poll-feeds<br/>(cron */5m, ETag/304)"]
        BACKFILL["backfill-publication"]
        INGEST["ingest-article<br/>(concurrency + throttle + priority)"]
        ENRICH["extract-claims<br/>(quote-span guardrail)"]
        EVALS["evaluate-answer<br/>run-eval-suite"]
        RESEARCH["run-research-agent<br/>(max_iters, max_usd, convergence)"]
        DIGEST["generate-weekly-digest<br/>(cron Mon 08:00 UTC)"]
        OPS["handle-function-failed"]
    end

    subgraph Storage["Dual-Store Persistence"]
        PG[("PostgreSQL + pgvector<br/>13 tables, BM25 GIN, temporal valid_to")]
        MG[("Memgraph Graph<br/>5 node labels, 5 edge types")]
    end

    RSS --> POLL
    RSS --> BACKFILL
    HTTP --> FAST
    HTTP --> WRITE
    MCP --> MCPSRV
    MCPSRV --> FAST
    MCPSRV --> WRITE

    WRITE --> BACKFILL
    WRITE --> INGEST
    WRITE --> EVALS
    WRITE --> RESEARCH
    WRITE --> DIGEST
    POLL --> INGEST
    BACKFILL --> INGEST
    INGEST -->|"kb/article.ingested<br/>kb/article.updated"| ENRICH
    FAST -.->|"fire-and-forget<br/>kb/answer.produced"| EVALS
    Durable -.->|"inngest/function.failed"| OPS

    INGEST --> PG
    ENRICH --> PG
    ENRICH --> MG
    EVALS --> PG
    RESEARCH --> PG
    DIGEST --> PG
    OPS --> PG

    PG --> FAST
    MG --> FAST
```

---

## Engineering Decisions

Key architectural choices and trade-offs implemented in this repository:

| Decision | Why It Matters | Implementation |
| :--- | :--- | :--- |
| **Step-memoized durable execution** | A crash during embedding or graph sync should never re-fetch HTML, re-chunk text, or double-charge OpenAI/Anthropic calls. | All 9 workflows use Inngest `ctx.step.run(...)` (`kb/functions/`). `CostCaptureMiddleware` (`kb/inngest_client.py`) runs in `transform_output` only for newly executed steps, avoiding double-counted costs on replay. |
| **No Inngest `idempotency` key on ingestion** | A 24-hour event idempotency key would block re-submitting a publication to retry failed articles. | Deduplication is handled structurally by `backfill-publication` filtering known `canonical_id`s and by idempotent Postgres upserts (`kb/functions/ingest.py`). Verified by `scripts/replay_backfill.py`. |
| **Queue-level flow control & priority** | Bulk backfills must not hammer upstream origins, exhaust OpenAI embedding quotas, or starve urgent single-article requests. | `ingest-article` enforces per-publication `Concurrency` (`key="event.data.publication_id"`, default `3`), global `Throttle` (`50` starts/min matching batched embeddings), and time-shifted `Priority` (`+600s` manual vs `-600s` backfill — up to 20 minutes of head start). |
| **Fast-read / slow-write asymmetry** | Users and AI coding agents should not wait behind a workflow queue for queries, nor block HTTP connections waiting for multi-minute ingestion or research loops. | Read endpoints query Postgres/Memgraph directly. Write endpoints emit Pydantic-validated events (`kb/schemas/events.py`) and immediately return `{event_id, trace_url, status}`. The same contract governs `kb-mcp`. |
| **Conditional HTTP freshness polling** | Polling RSS feeds every 5 minutes should cost almost nothing when nothing has changed. | `poll-feeds` stores `ETag` and `Last-Modified` validators in `cursors` and sends `If-None-Match` / `If-Modified-Since`. `304 Not Modified` increments `not_modified_count` with zero feed parsing or downstream work. |
| **Non-destructive temporal versioning** | Editing an ingested article must update search results without silently breaking previously cited passage or claim IDs. | `passages` uses partial unique index `uq_passages_article_chunk WHERE valid_to IS NULL`; `claims` uses `ix_claims_article_active WHERE valid_to IS NULL` plus `supersedes_id` and Memgraph `:SUPERSEDES` edges. |
| **Hand-written agent layer (no frameworks)** | Avoid opaque abstractions and framework lock-in while keeping LLM calls type-safe, observable, and durably memoized. | `kb/agents/core.py` defines a minimal generic `Agent[T]` dataclass and `run_agent` / `run_agent_with_usage` helpers calling Anthropic's native JSON-schema `output_config` inside `ctx.step.run`, with deterministic fallbacks when `ANTHROPIC_API_KEY` is unset. |
| **Deterministic quote-span guardrail** | An LLM extractor can paraphrase, truncate, or fabricate a quote. | Before any claim hits Postgres or Memgraph, `kb/sources/quote_validator.py` verifies `quote_span` is an exact normalized substring (`>= 15` chars) of `article_text` and canonicalizes topics through `TOPIC_ALIASES` and `STOP_TOPICS`. Rejected spans are counted as `dropped_spans`. |
| **Exact-host allowlist & one writer per table** | Prevent SSRF-like ingestion drift, lookalike domains, and conflicting concurrent writes. | `kb/sources/allowlist.py` matches hosts exactly against `publications.yaml` (no subdomain wildcards) and raises `inngest.NonRetriableError` on rejection. Each Postgres table has a single owning writer function/path. |

---

## Hybrid Retrieval & Knowledge Graph

### Three-Way Reciprocal Rank Fusion (`kb/retrieval/hybrid.py`)

Single retrieval engines leave distinct blind spots:

- **Sparse (`sparse.py`)**: PostgreSQL `tsvector` (stored generated column + GIN index) ranked by `ts_rank` — strong on exact identifiers, flags, and API names.
- **Dense (`dense.py`)**: `pgvector` cosine similarity over `text-embedding-3-small` (1536 dims) — strong on paraphrases and conceptual queries.
- **Graph (`graph.py`)**: Memgraph 2-hop traversal over active claims (`c.valid_to IS NULL`) connected to canonicalized `:Topic` hubs — bridges cross-publication claims that share no lexical surface similarity and have no natural cosine score.

Because RRF uses only ordinal rank position, all three engines combine cleanly without score calibration:

$$\text{score}(d) = \sum_{e \in \{\text{sparse},\ \text{dense},\ \text{graph}\}} \frac{1}{k + \text{rank}_e(d)} \quad (k = 60)$$

Ties break deterministically by `passage_id`. On the runtime side, `hybrid_search` uses `asyncio.gather` to overlap the OpenAI query-embedding network call with the BM25 SQL query, then executes dense and graph queries sequentially to respect SQLAlchemy's single-query-per-`AsyncSession` constraint.

Every `POST /ask` call persists a full retrieval `Snapshot` (question, answer, inline citations, **all** fused candidates with per-engine ranks, and latency) before firing `kb/answer.produced` in the background, making downstream failures diagnosable between ingestion, retrieval, and generation.

### Locked 5-Node, 5-Edge Ontology (`kb/graph/ontology.py`)

<p align="center">
  <img src="static/week_4_ontology.svg" alt="Byline Memgraph ontology: Publication, Author, Article, Claim, and Topic nodes connected by PUBLISHED_IN, WRITTEN_BY, ASSERTS, ABOUT, and SUPERSEDES edges" width="760" />
</p>

- **Nodes**: `:Publication`, `:Author`, `:Article`, `:Claim` (`opinion` | `measurement` | `prediction`), `:Topic`
- **Edges**: `:PUBLISHED_IN`, `:WRITTEN_BY`, `:ASSERTS`, `:ABOUT`, `:SUPERSEDES`
- **Canonicalization**: `TOPIC_ALIASES` merges variants (e.g., `rag`, `retrieval-augmented generation` -> `rag`; `rrf` -> `reciprocal-rank-fusion`), `_depluralize_token` handles simple technical plurals, and `STOP_TOPICS` drops overly generic nouns (`ai`, `data`, `system`) to avoid supernode hairballs.

Example Cypher query (run in Memgraph Lab at `http://localhost:3000`) to find cross-author claims on the same topic:

```cypher
MATCH (a1:Author)<-[:WRITTEN_BY]-(art1:Article)-[:ASSERTS]->(c1:Claim)-[:ABOUT]->(t:Topic)<-[:ABOUT]-(c2:Claim)<-[:ASSERTS]-(art2:Article)-[:WRITTEN_BY]->(a2:Author)
WHERE c1.valid_to IS NULL AND c2.valid_to IS NULL AND a1.slug <> a2.slug
RETURN a1, art1, c1, t, c2, art2, a2 LIMIT 25;
```

---

## Evaluation Architecture

Rather than scoring answers with uncalibrated 1–5 "helpfulness" rubrics, Byline implements a bottom-up failure-driven evaluation pipeline inspired by error analysis (open coding -> axial coding -> tiered evaluators).

<p align="center">
  <img src="static/week_5_taxonomy.svg" alt="Axial failure taxonomy: FM-1 phantom or dangling citation, FM-2 stale revision cited, FM-3 ungrounded speculation, FM-4 unfaithful or epistemic inflation, FM-5 missed disagreement, FM-6 retrieval miss" width="760" />
</p>

### Tiered Evaluators

1. **Level 1 — Deterministic Code Assertions (`kb/evals/deterministic.py`)** — 0 USD, `<1ms`, run first:
   - `citation_bounds_valid` (`FM-1`): every inline `[k]` is within bounds and present in `citations`.
   - `citations_subset_of_retrieved` (`FM-1`): every cited `passage_id` exists in `snapshots.retrieved`.
   - `no_superseded_sources_cited` (`FM-2`): no cited passage or claim has `valid_to` set.
   - `abstain_or_cite_discipline` (`FM-3`): empty retrieval must abstain with zero citations; non-empty non-abstain answers must cite at least one source.
2. **Level 2 — Narrow Binary LLM Judges (`kb/evals/judges.py`)**:
   - Strict `PASS` / `FAIL` schema (`BinaryVerdict`) with mandatory `critique` generated **before** `verdict`.
   - Separate single-purpose judges: `faithfulness-judge` (`FM-3` / `FM-4`, including detecting opinion/prediction inflated into measurement) and `disagreement-judge` (`FM-5`, triggered only when retrieved candidates span >= 2 authors or publications).
   - Built-in deterministic heuristic fallback allows CI and offline calibration without an Anthropic key.
3. **Judge Calibration (`scripts/calibrate_judges.py`)**:
   - Evaluates against 20 human-labeled traces in `evals/labeled_traces.jsonl`.
   - Enforces `EVAL_MIN_TPR >= 0.90` (sensitivity on catching `FAIL` traces) and `EVAL_MIN_TNR >= 0.90` (specificity on clearing `PASS` traces); exits non-zero if unaligned.
4. **Multi-Variant Retrieval Benchmark (`evals/golden_benchmark.yaml`)**:
   - Self-contained `golden_v1` fixture (7 corpus passages, 6 cases across `exact_identifier`, `semantic_paraphrase`, and `cross_pub_disagreement`).
   - `run-eval-suite` compares `sparse_bm25`, `dense_pgvector`, `hybrid_2way_rrf_k60`, and `hybrid_3way_rrf_k60` on Recall@5, MRR, and cross-publication coverage, and replays recorded `failures` rows from `inngest/function.failed`.

---

## Bounded Research Agent & Weekly Digest

### `run-research-agent` (`kb/functions/research.py`, `kb/agents/roles/researcher.py`)

Multi-hop research runs directly on durable Inngest steps using three specialized roles (`query_planner_agent`, `coverage_critic_agent`, `research_synthesizer_agent`) and three explicit stopping guardrails:

```mermaid
flowchart LR
    INIT["record-research-start"] --> PLAN["plan-subqueries<br/>(Query Planner)"]
    PLAN --> RET["hop-i-retrieve<br/>(3-way RRF + dedup)"]
    RET --> GATE{"Guardrails:<br/>new passages == 0?<br/>iter >= max_iterations?<br/>cost >= max_usd?"}
    GATE -->|"continue"| CRITIC["hop-i-reflect<br/>(Coverage Critic)"]
    CRITIC -->|"followup_queries"| RET
    CRITIC -->|"sufficient"| SYNTH["synthesize-report<br/>(inline citations)"]
    GATE -->|"stop"| SYNTH
    SYNTH --> EVAL["evaluate-report<br/>(FM-1..FM-5 checks & judges)"]
    EVAL --> SAVE["persist-research-run<br/>-> kb/research.completed"]
```

- **Hard iteration cap**: `max_iterations` (default `3`, clamped to `1..5`).
- **Hard USD spend cap**: `max_usd` (default `$0.25`, MCP range `0..$2.00`), tracked cumulatively across planning, reflection, synthesis, and judge calls.
- **Convergence cap**: stops immediately when a follow-up hop returns zero new unique passages (`newly_added == 0` for `iteration > 1`).
- **Self-evaluation gate**: reports pass through the same Level 1 deterministic checks and Level 2 binary judges before persisting to `research_runs`.

### `generate-weekly-digest` (`kb/functions/digest.py`)

- Dual-triggered by cron (`DIGEST_CRON`, default `0 8 * * 1` — Mondays 08:00 UTC) and on-demand `POST /digests/run`.
- Summarizes articles, active verified claims, and cross-publication `:Topic` disagreements across the lookback window (default `7` days), runs deterministic citation checks, and writes to `digests` using a deterministic UUIDv5 keyed by `(window_start_date, window_end_date)` so same-day re-runs update in place.

---

## API, Workflows & MCP Reference

### HTTP Endpoints (`kb/main.py`)

FastAPI also mounts the Inngest serve handler at `/api/inngest`.

| Method | Path | Pattern | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Read | Isolated connectivity checks for Postgres, Inngest, and Memgraph plus entity counts |
| `POST` | `/publications` | Async write | Emit `kb/publication.added` for an allowlisted RSS feed; returns `{event_id, trace_url, status}` |
| `POST` | `/articles` | Async write | Queue a manual single article with `via="manual"` priority offset (`+600s`) |
| `GET` | `/jobs/{event_id}` | Read | Merge local `jobs` progress (with read-repair) and live Inngest run status |
| `GET` | `/search?q=...&mode=hybrid\|sparse\|dense&limit=5` | Read | Passage search with no LLM call; compare all three retrieval modes on one query |
| `POST` | `/ask` | Read + side-effect | 3-way hybrid retrieval + cited answer; writes `snapshots` and fires `kb/answer.produced` |
| `GET` | `/sources/{claim_or_passage_id}` | Read | Full provenance, verbatim `quote_span`, epistemic `claim_type`, topics, and temporal validity |
| `POST` | `/evals/run` | Async write | Queue `run-eval-suite` multi-variant benchmark and failure replay |
| `GET` | `/evals/latest?limit=10` | Read | Latest eval report, `FM-1`–`FM-6` counts, recent critiques, and benchmark metrics |
| `POST` | `/research` | Async write | Queue `run-research-agent` with optional `max_iterations` and `max_usd` |
| `GET` | `/research/{research_id}` | Read | Fetch hop trace, cited markdown report, cost, latency, and eval summary |
| `POST` | `/digests/run` | Async write | Trigger `generate-weekly-digest` on demand |
| `GET` | `/digests/latest` | Read | Fetch the latest weekly digest briefing and stats |

### Inngest Durable Functions (`kb/functions/`)

| Function ID | Trigger | Flow Control / Retries | Role |
| :--- | :--- | :--- | :--- |
| `backfill-publication` | `kb/publication.added` | `retries=3` | Validate allowlist, fetch RSS, skip known `canonical_id`s, fan out batches of 25 |
| `ingest-article` | `kb/article.discovered` | Concurrency `3`/pub, throttle `50`/min, priority `+600`/`-600s`, `retries=3` | 8-step fetch/parse/diff/chunk/embed/persist/emit pipeline (+ conditional `emit-for-enrichment`) |
| `extract-claims` | `kb/article.ingested`, `kb/article.updated` | Concurrency `1`/article, `2` global, `retries=3` | Extract claims, validate verbatim quote spans, persist to Postgres, `MERGE` into Memgraph |
| `poll-feeds` | Cron `*/5 * * * *`, `kb/feed.poll` | — | Conditional `ETag` / `Last-Modified` polling (`304` short-circuit) |
| `handle-function-failed` | `inngest/function.failed` | — | Persist runtime errors into `failures` for downstream eval replay |
| `evaluate-answer` | `kb/answer.produced` | Concurrency `2`, `retries=2` | Score snapshots with deterministic checks + binary judges; populate `snapshots.confidence` |
| `run-eval-suite` | `kb/eval.run` | Concurrency `1`, `retries=2` | Compare 4 retrieval variants on `golden_benchmark.yaml` + replay `failures` |
| `run-research-agent` | `kb/research.requested` | Concurrency `2`, `retries=2` | Bounded multi-hop plan -> retrieve -> reflect -> synthesize -> evaluate loop |
| `generate-weekly-digest` | Cron `0 8 * * 1`, `kb/digest.requested` | `retries=2` | Compile and citation-check the weekly cross-publication digest |

### MCP Server (`kb-mcp`, 13 Tools)

Defined in `kb/mcp/server.py` and `kb/mcp/tools.py` with explicit `ToolAnnotations` (`read_only_hint`, `idempotent_hint`, `destructive_hint`):

- **Fast read tools (9):** `kb_health`, `kb_search`, `kb_ask`, `kb_job_status`, `kb_list_publications`, `kb_sources`, `kb_eval_report`, `kb_research_result`, `kb_weekly_digest`
- **Async write tools (4):** `kb_add_publication`, `kb_backfill`, `kb_sync`, `kb_research`

> **Transport note:** `kb-mcp` currently serves over `stdio` (`--http` is reserved as a no-op flag).

Connect from Claude Code, Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "byline": {
      "command": "uv",
      "args": ["--directory", "/absolute/path/to/Byline", "run", "kb-mcp"]
    }
  }
}
```

Inspect interactively with:

```bash
npx @modelcontextprotocol/inspector uv run kb-mcp
```

---

## Database Schema & Tech Stack

### PostgreSQL + `pgvector` (13 Tables, 7 Alembic Migrations)

| Domain | Tables |
| :--- | :--- |
| **Corpus & Ingestion** | `publications`, `articles`, `passages` (1536-dim `vector`, generated GIN `tsvector`, `valid_from`/`valid_to`), `cursors`, `jobs`, `costs` |
| **Knowledge Graph Lineage** | `claims` (`quote_span`, `claim_type`, `entities`, `valid_from`/`valid_to`, `supersedes_id`) |
| **Observability & Evals** | `snapshots` (append-only retrieval traces + `confidence`), `failures`, `eval_results`, `eval_runs` |
| **Agent & Publishing** | `research_runs` (plan, hops, citations, cost, eval summary), `digests` |

### Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language & Tooling** | Python 3.12+, `uv`, Pydantic v2, `ruff`, `mypy` (strict `disallow_untyped_defs`), `pytest` + `respx` |
| **API & MCP** | FastAPI, Uvicorn, `mcp` Python SDK (`MCPServer`, stdio) |
| **Orchestration** | Inngest (`inngest[connect]`, local Dev Server `v1.45.1` or Cloud Connect) |
| **Storage & Search** | PostgreSQL 16 + `pgvector:0.8.6-pg16`, SQLAlchemy 2 (async) + `asyncpg`, Alembic, Memgraph (`memgraph-mage`) + Neo4j Bolt driver |
| **Content Processing** | `httpx`, `feedparser`, `trafilatura`, `beautifulsoup4`, PyYAML |
| **Models (defaults)** | OpenAI `text-embedding-3-small` (1536 dims), Anthropic `claude-haiku-5-5` (configurable; keyless deterministic fallbacks built in for extraction, eval judges, research, and digest) |
| **Containers** | Docker Compose (`infra/docker-compose.yml` & `infra/docker-compose.prod.yml`), `Dockerfile` |

---

## Quick Start

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) running
- [uv](https://docs.astral.sh/uv/) installed
- `OPENAI_API_KEY` (for `text-embedding-3-small` embeddings)
- `ANTHROPIC_API_KEY` *(optional)* — enables live Claude synthesis, claim extraction, binary LLM judges, research agent, and weekly digest. Without it, `/ask` returns retrieved passages and the extraction, eval, research, and digest pipelines run via deterministic fallbacks.

### 1. Clone, configure, and start

```bash
git clone https://github.com/Satyamk001/Byline.git
cd Byline
cp .env.example .env   # add OPENAI_API_KEY (and optional ANTHROPIC_API_KEY)
make start
```

`make start` launches PostgreSQL (`:5433`), Adminer (`:8081`), Inngest Dev Server (`:8288`), Memgraph (`:7687`), and Memgraph Lab (`:3000`), runs `alembic upgrade head`, and starts FastAPI (`:8000`) in the foreground.

### 2. Exercise the pipeline (second terminal)

```bash
# Check all subsystems + entity counts
curl localhost:8000/health

# Backfill an allowlisted publication (returns event_id immediately)
curl -X POST localhost:8000/publications \
  -H "Content-Type: application/json" \
  -d '{"feed_url": "https://theneuralmaze.com/feed"}'

# Compare sparse (BM25), dense (pgvector), and 3-way hybrid (RRF)
curl "localhost:8000/search?q=durable%20execution&mode=sparse"
curl "localhost:8000/search?q=durable%20execution&mode=dense"
curl "localhost:8000/search?q=durable%20execution&mode=hybrid"

# Ask with inline citations & trigger online evaluation
curl -X POST localhost:8000/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "How do durable execution engines handle failure recovery?"}'

# Inspect verbatim quote provenance & temporal validity
curl localhost:8000/sources/<claim_or_passage_id>

# Trigger multi-variant benchmark + failure replay
curl -X POST localhost:8000/evals/run -H "Content-Type: application/json" \
  -d '{"suite_name": "golden_v1", "include_failures_table": true}'
curl localhost:8000/evals/latest

# Queue a bounded multi-hop research run
curl -X POST localhost:8000/research -H "Content-Type: application/json" \
  -d '{"question": "How do durable execution, hybrid RRF, and knowledge graphs complement each other?", "max_iterations": 3, "max_usd": 0.25}'
curl localhost:8000/research/<research_id>

# Generate and inspect the weekly digest
curl -X POST localhost:8000/digests/run -H "Content-Type: application/json" -d '{"lookback_days": 7}'
curl localhost:8000/digests/latest
```

### Local Observability UIs

| Tool | URL | Purpose |
| :--- | :--- | :--- |
| **Swagger UI** | `http://localhost:8000/docs` | Interactive REST API explorer |
| **Inngest Dev Server** | `http://localhost:8288` | Step-by-step run timelines, retries, memoized outputs, and queues |
| **Memgraph Lab** | `http://localhost:3000` | Visual Cypher explorer for the 5-node knowledge graph |
| **Adminer** | `http://localhost:8081` | Postgres inspector (System: PostgreSQL, Server: `postgres`) |

### Verification Demos

Quick ways to verify the systems guarantees locally:

1. **Crash & resume mid-step**: Kill `make start` (`Ctrl+C`) while `ingest-article` is inside `embed`, restart, and inspect Inngest (`:8288`) — only `embed` re-runs.
2. **Idempotent replay proof**:
   ```bash
   uv run python scripts/replay_backfill.py --verify
   uv run python scripts/replay_backfill.py --all
   uv run python scripts/replay_backfill.py --verify   # counts & embedding_calls remain identical
   ```
3. **Conditional polling (`304 Not Modified`)**:
   ```bash
   curl -X POST localhost:8288/e/local -H "Content-Type: application/json" \
     -d '{"name": "kb/feed.poll", "data": {}}'
   # Run twice: first returns 200 and stores ETag/Last-Modified; second returns 304.
   ```
4. **Calibrate binary judges**:
   ```bash
   uv run python scripts/calibrate_judges.py --mode offline   # or --mode live with ANTHROPIC_API_KEY
   ```

---

## Testing & Useful Commands

Unit tests (`tests/test_*.py` and `tests/unit/`) require no Docker, database, or API keys. Integration tests (`tests/integration/`) run against the live stack from `make start` and skip otherwise.

```bash
make check     # ruff check . + mypy + pytest
make lint      # ruff + mypy (strict untyped-def ban)
make test      # pytest
make stop      # docker compose down (preserves volumes)
make db-clear  # destructive: truncate app tables & empty Memgraph, keep schema
make reset     # destructive: docker compose down -v (drops all data)
make nuke      # destructive: reset + kill stray repo-rooted process on LAB_PORT
```

---

## Production Deployment

Production packaging is provided in [`Dockerfile`](Dockerfile) and [`infra/docker-compose.prod.yml`](infra/docker-compose.prod.yml).

Setting `INNGEST_DEV=0` (with `INNGEST_EVENT_KEY` and `INNGEST_SIGNING_KEY`) switches `kb/main.py` to **Inngest Cloud Connect** (`inngest.connect`), opening an outbound WebSocket worker connection so Inngest Cloud invokes all 9 functions without ngrok or public ingress exposure. Note that internal package/default identifiers (`substack-brain`, `substack_brain`, `kb-mcp`) are preserved from the original project layout.

---

## Project Structure

```text
byline/
├── kb/
│   ├── main.py              # FastAPI endpoints, Inngest serve & Cloud Connect lifespan
│   ├── config.py            # Typed Pydantic Settings (no inline magic numbers)
│   ├── inngest_client.py    # Inngest client + CostCaptureMiddleware
│   ├── health.py            # Isolated Postgres, Inngest & Memgraph health checks
│   ├── functions/           # 9 durable Inngest workflows + ask.py fast-read path
│   ├── agents/              # Hand-written Agent[T] runner, Anthropic wrapper & role specs
│   ├── sources/             # Allowlist, fetcher, RSS/HTML parsers, chunker, embedder, quote validator
│   ├── retrieval/           # Sparse (BM25), dense (pgvector), graph (Memgraph), 3-way RRF, snapshots
│   ├── graph/               # Locked 5-node/5-edge ontology, topic canonicalizer & Bolt/Cypher client
│   ├── evals/               # Level 1 deterministic checks, Level 2 binary judges, TPR/TNR & benchmark metrics
│   ├── db/                  # SQLAlchemy async models (13 tables), session & query helpers
│   ├── mcp/                 # kb-mcp stdio server & 13 annotated tools
│   └── schemas/             # Pydantic event contracts, claim entities & deterministic IDs
├── evals/                   # taxonomy.yaml, labeled_traces.jsonl (20), golden_benchmark.yaml (golden_v1)
├── alembic/                 # 7 schema migrations
├── infra/                   # docker-compose.yml (local) & docker-compose.prod.yml (prod)
├── scripts/                 # replay_backfill.py & calibrate_judges.py
├── tests/                   # Unit tests (no infra/keys) & integration tests
├── docs/                    # Detailed stage-by-stage architecture notes (week-1.md..week-6.md)
├── publications.yaml        # Exact-host RSS allowlist
├── Dockerfile               # Production container image
└── Makefile                 # Dev, check, lint, test & cleanup targets
```

---

## Acknowledgments

Byline was built by following the **Substack Brain** engineering tutorial/course series from [The Neural Maze](https://www.theneuralmaze.com/) (Miguel Otero Pedrido & Antonio Zarauz Moreno, [YouTube](https://www.youtube.com/@TheNeuralMaze)). Detailed walkthrough notes from each stage of the build are kept in [`docs/`](docs/):

- [`docs/week-1.md`](docs/week-1.md) — Durable RSS ingestion & sparse vs. dense retrieval
- [`docs/week-2.md`](docs/week-2.md) — Backfill flow control (concurrency, throttle, priority), 2-way RRF & snapshots
- [`docs/week-3.md`](docs/week-3.md) — Conditional `ETag`/`Last-Modified` polling, temporal supersession & MCP
- [`docs/week-4.md`](docs/week-4.md) — Locked Memgraph ontology, quote-span guardrail & 3-way RRF
- [`docs/week-5.md`](docs/week-5.md) — Error analysis taxonomy, deterministic checks, TPR/TNR binary judges & benchmarks
- [`docs/week-6.md`](docs/week-6.md) — Bounded research agent, weekly digest, expanded MCP & production packaging
