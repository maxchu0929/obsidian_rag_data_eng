# preliminary idea
- my obsidian vault is my personal knowledge management (PKM) system. it houses my school notes, planners, habit tracking, notes about people/events/conversations in my life, and anything and everything else in my mind.
- a RAG model could collate my notes extremely efficiently. it would excel at filtering information through vague prompts which cannot be filtered via simple metadata. sample question: "tell me all the times I traveled somewhere to see a friend."
- to build a RAG model, I need a database. I will use snowflake to store my obsidian vault and utilize dbt to transform the data into some useful metadata marts as well as other things that I'll come up with that will for sure definitely 100% be useful. I just have to brainstorm a bit more.
- this is primarily a resume project.

# fleshing out idea with an LLM
- the database as a retrieval-ready feature and document store feeding your RAG pipeline
- Never commit your real vault: Your personal journals and notes about friends cannot live on public GitHub
. Build a lightweight synthetic vault generator (scripts/generate_sample_vault.py) that outputs 60–100 realistic Markdown notes—complete with YAML frontmatter, [[Wikilinks]] to people/places, daily habit checkboxes, and intentional edge cases (broken links, malformed dates, duplicate tags)—so anyone (and GitHub Actions) can run the full pipeline out of the box. (I did think of this already. I was going to use a subset of notes devoid of PII)
- can't use snowflake free trial bc the entire thing dies once it ends lol
- Use dbt Core + DuckDB as your default local and GitHub Actions CI target, and add Snowflake as a secondary target in profiles.yml.

    Why DuckDB for CI & Docker: Zero external credentials, runs in seconds inside GitHub Actions, and guarantees your green CI badges and docker compose up demo work permanently for $0.

    How you still get Snowflake on your resume: Write standard ANSI SQL in your dbt models so they compile cleanly on both adapters. Spin up a 30-day Snowflake trial once your models are done, point dbt run --target snowflake at it, capture the Snowflake query profile / lineage screenshot for your README, and document the multi-target setup.

    When you hit Phase 2 (RAG): You can either run hybrid search directly inside DuckDB (vss + fts extensions) or point Phase 2 at Neon PostgreSQL (pgvector + tsvector) if you want a persistent cloud API backend

## Architecture & dbt Data Model (Phase 1: DE/AE)

Instead of inventing arbitrary marts, design every layer around two concrete downstream consumers: **your future RAG retriever** and **personal/graph analytics**.

README.md

### 1. Python Incremental Ingestion (`src/ingest.py`)

- Walk the vault directory, compute a **SHA-256 content hash** for every `.md` file, and compare it against an ingestion manifest table so only new or modified notes get re-parsed (a strong parallel to your Gale Visa caching/integrity pattern).
    
- Parse each file into four raw tables: `raw_notes` (file path, raw frontmatter JSON, body text, modified timestamp, content hash), `raw_links` (extracted `[[wikilinks]]`), `raw_tags` (frontmatter + inline `#tags`), and `raw_tasks` (Markdown checkboxes `- [x]` / `- [ ]`).
    

### 2. dbt Transformation Layers

|Layer|Models|Purpose & Engineering Signal|
|---|---|---|
|**Staging (`stg_`)**|`stg_notes`, `stg_links`, `stg_tags`, `stg_tasks`|Cast types, standardize inconsistent frontmatter dates (`created` vs. `date`), normalize tag casing, deduplicate links, and strip Markdown noise.|
|**Intermediate (`int_`)**|`int_note_graph_edges`, `int_note_chunks`, `int_daily_habits`|Resolve `[[wikilinks]]` into `source_note_id → target_note_id` edges (flagging dangling/broken links); split notes by `##` headings into deterministic RAG chunks with token counts; unpivot daily habit logs.|
|**Marts (`mart_`)**|`mart_rag_documents`, `mart_knowledge_graph`, `mart_habit_analytics`|Serve clean, tested tables directly to downstream apps and analytics.|

**Why these three marts are genuinely useful:**

- **`mart_rag_documents` (The RAG Bridge):** One row per heading-level chunk, pre-joined with note date, folder category, normalized tags, linked people/location entities, and backlink count. When you later ask _"tell me all the times I traveled somewhere to see a friend,"_ your Phase 2 retriever doesn't rely solely on fuzzy vector similarity—it can combine semantic search with graph-resolved `people` and `travel` metadata.
    
    README.md
    
- **`mart_knowledge_graph` (Graph Analytics):** Node-level metrics per note/person/topic—in-degree (most referenced people/concepts), out-degree, orphan note detection, and link density. (Bonus: ties neatly into your Spring OMSCS Network Science class.)
    
- **`mart_habit_analytics` (SQL Window Functions):** Daily/weekly completion rates, rolling 7-day averages, and habit streaks computed via SQL window functions (`LAG`, `SUM() OVER (...)`).
    

### 3. Automated dbt Data Quality Contracts (Enforced in GitHub Actions CI)

- **Schema & uniqueness tests:** `unique` and `not_null` on all primary keys (`note_id`, `chunk_id`, `edge_id`); `accepted_values` on note categories and task statuses.
    
- **Referential integrity:** `relationships` tests verifying every chunk in `mart_rag_documents` maps to a valid `stg_notes` record, plus a custom singular test alerting on broken `[[wikilinks]]` (set to `severity: warn` so it surfaces vault hygiene issues without failing the build).
    
- **Custom data contracts:** Assert zero empty chunks (`char_count > 20`), valid date ranges, and `dbt source freshness` checks on `raw_notes`.
    

## 10-Day Build & Commit Plan (Dec 29 – Jan 8)

This schedule keeps you to 1–2 real atomic commits per day, gets your Track A resume artifact ready in time for the **Jan 5** Q1 application launch, and sets up Phase 2 cleanly.

|Dates|Daily Milestone|GitHub Commits & Hygiene|
|---|---|---|
|**Dec 29 (Today)**|Repo scaffold (`src/`, `dbt/`, `sample_vault/`, `Dockerfile`, `Makefile`) + `generate_sample_vault.py`|2 commits: project scaffold + synthetic vault generator with messy edge cases|
|**Dec 30 – 31**|Python incremental parser (`src/ingest.py`) with SHA-256 hash diffing + DuckDB raw load + `pytest` unit tests|2–3 commits: parser logic, incremental hash state, unit tests|
|**Jan 1 – 2**|Initialize dbt project (`dbt_project.yml`, `profiles.yml`) + build `stg_*` and `int_*` models|2–3 commits: staging models + intermediate chunking & graph-edge SQL|
|**Jan 3 – 4**|Build `mart_*` models + full dbt test suite (`schema.yml` + custom singular tests) + GitHub Actions CI workflow|Open a feature PR so your repo shows a real green CI check running `pytest` + `dbt build` on the synthetic vault|
|**Jan 5 – 6**|Add Mermaid architecture diagram + "Trade-offs & Failure Modes" section to `README.md`; add Project 1 to **Track A resume**|1–2 commits: docs polish + dbt docs/lineage export|
|**Jan 7 – 8**|_(Optional Snowflake bonus)_ Add Snowflake target to `profiles.yml`, run `dbt build --target snowflake` on a free trial, document dual-target setup|1–2 commits: Snowflake profile config + README verification note|

Once Jan 11 hits, **Phase 2 (AI Engineering #1)** snaps directly onto `mart_rag_documents`: you add a FastAPI + Pydantic hybrid retrieval service (vector + BM25 + graph metadata filtering) and a 50-question golden evaluation harness over `sample_vault/`.

Do you want to start right now by locking down the exact repo directory structure and the schema for `generate_sample_vault.py` so you can push today's first commits?

# synthetic vault structure
## 1. Synthetic Vault Folder Structure (~96 Markdown Notes)

Keep the exact top-level taxonomy from your vault, including `templates/` and `Images/` so the Python ingester can prove it filters out templates and non-Markdown assets.
```
sample_vault/
├── Images/
│   └── diagram_placeholder.png       # Non-MD file (must be ignored by ingestion)
├── templates/
│   └── daily_template.md             # Template file (must be excluded by ingestion config)
├── Journaling/
│   ├── daily/                        # 30 notes: YYYY-MM-DD.md (narrative + ## Habits checkboxes)
│   └── weekly/                       # 4 notes: YYYY-WXX.md (rollups linking to daily/event notes)
├── Notes/                            # 15 evergreen notes (ML, systems, reflections) with ## sections
├── People network/
│   ├── People/                       # 10 person entity notes (e.g., Ava Castro.md)
│   ├── Places/                       # 6 place entity notes (e.g., San Francisco.md)
│   ├── Events/                       # 8 event/trip notes linking People + Places
│   └── Conversations/                # 7 conversation notes linking People + Notes
├── School notes/                     # 10 course notes (e.g., cs 6601 midterm.md)
└── Tasks/
    ├── Personal/                     # 2 task notes with - [x] / - [ ] items
    ├── School/                       # 2 task notes
    └── Work/                         # 2 task notes
```

## 2. YAML Frontmatter Schemas by Folder

Every generated note includes a YAML frontmatter block. Keys with empty values (e.g., `important:`, `tags:`, `birthday:`) should be intentionally generated on a subset of notes to match Obsidian's default blank-property behavior.

| Folder | Required YAML Keys | Optional / Folder-Specific Keys | Notes for Copilot Generator |
| :--- | :--- | :--- | :--- |
| **`Journaling/` & `Notes/`** | `title`, `date`, `tags` | `important` (bool/null), `modified` (ISO-8601 w/ tz) | Use nested tags like `reflections/motivation` and flat tags like `machine-learning`. |
| **`People network/People/`** | `title`, `date`, `tags` | `alias`, `birthday`, `date met`, `residence`, `modified` | `residence` may be a plain string (`San Francisco`) or wikilink (`"[[San Francisco]]"`). |
| **`People network/Places/`** | `title`, `date`, `tags` | `place_type` (`city`/`park`/`cafe`), `region`, `modified` | Referenced by `Events/` and `Journaling/daily/` notes. |
| **`People network/Events/`** | `title`, `date`, `tags` | `event_type` (`trip`/`dinner`/`meetup`), `location`, `modified` | Must include 3–4 travel-to-visit-friend events linking `[[Person]]` and `[[Place]]`. |
| **`People network/Conversations/`** | `title`, `date`, `tags` | `participants` (list of `[[Person]]`), `modified` | Narrative body with `## Key Takeaways` and `## Follow-ups`. |
| **`School notes/`** | `title`, `date`, `tags` | `course`, `week`, `topics`, `quarter`, `modified` | Mix `week: "8"` (string) and `week: 8` (int) to test staging type-casting. |
| **`Tasks/*/`** | `title`, `date`, `tags` | `area` (`Personal`/`School`/`Work`), `status`, `modified` | Body consists of Markdown checkboxes `- [x]` and `- [ ]`. |

---

## 3. Body Conventions & Deliberate Data Messiness

To make your dbt staging layer and CI test suite demonstrate real data engineering rigor (instead of running on sterile toy data), instruct Copilot to bake these exact patterns into `generate_sample_vault.py`:

* **Heading-based structure for RAG chunking:** Multi-paragraph notes (`Notes/`, `School notes/`, `Events/`, `Journaling/daily/`) must use `##` H2 subheadings (2–4 sections per note) so `int_note_chunks` can split deterministically on heading boundaries while preserving parent note metadata.
* **Daily habit & task syntax:** Every `Journaling/daily/YYYY-MM-DD.md` note includes a `## Habits` section with 4 recurring checkboxes (`- [x] Exercise`, `- [ ] Read 20m`, `- [x] Meditate`, `- [x] Deep Work`) generated with realistic streaks and occasional missed days.
* **Missing `modified` timestamps (~40% of notes):** Omit `modified` on ~40% of older notes to replicate your real plugin rollout; `stg_notes` will coalesce to file `mtime` / `date` and set an `is_modified_inferred` boolean.
* **Wikilink edge cases:** Include standard links (`[[Ava Castro]]`), aliased links (`[[Ava Castro|Ava]]`), heading links (`[[San Francisco#Food]]`), and **5 intentional dangling/broken links** (`[[Unwritten Book Notes]]`) so your dbt singular test flags them as `severity: warn`.
* **Tag inconsistencies:** Mix frontmatter list tags and inline `#hashtags` in the body, with intentional casing/whitespace drift (`Machine-Learning` vs. `machine-learning`) for `stg_tags` to normalize.
* **Graph & chunk boundary cases:** Include **3 orphan notes** (zero inbound or outbound links) for `mart_knowledge_graph` detection, plus **2 stub notes** with empty bodies to verify that `mart_rag_documents` filters out empty chunks and passes its `char_count > 20` data contract.

---

## 4. How the Synthetic Vault Maps to Your 3 Marts

* **`mart_rag_documents`:** Heading-level chunks across all content folders, pre-joined with `folder_category`, normalized `tags` array, resolved `linked_people` (targets in `People network/People/`), resolved `linked_places` (targets in `People network/Places/`), and `backlink_count`.
* **`mart_knowledge_graph`:** One row per note/entity with `entity_type` (`person`, `place`, `event`, `conversation`, `school`, `journal`, `note`, `task`), `in_degree`, `out_degree`, `broken_outbound_count`, and `is_orphan`.
* **`mart_habit_analytics`:** Daily grain extracted from `Journaling/daily/` `## Habits` checkboxes (plus a summary rollup for `Tasks/`), computing daily completion rate, 7-day rolling average, and habit streaks via SQL window functions.

# What the End Product Should Look Like (Recommended Setup)

For maximum resume leverage without wasting time on frontend boilerplate, pair **FastAPI** with **Streamlit** (and optionally a tiny CLI):

- **The Core (`FastAPI`):** Exposes `/query` (accepts a natural-language question + optional filters like `person`, `date_range`, `tag`), `/graph/{note_id}` (pulls from `mart_knowledge_graph`), and `/health`. Keeping all retrieval, reranking, and Pydantic structured-output logic in FastAPI means your eval harness and any UI call the exact same contract.
    
- **The Portfolio UI (`Streamlit`):** A single-page, two-column app that calls FastAPI:
    
    - **Left sidebar:** Vault stats pulled from your dbt marts (total notes, chunks, habit streaks) + optional metadata filters (`People`, `Places`, `Tags`, `Date Range`).
        
    - **Main chat panel:** Natural-language Q&A box (e.g., _"Tell me all the times I traveled somewhere to see a friend"_) returning a grounded answer with clickable source citations (`Events/SF_Trip_2026.md § Day 2`).
        
    - **Expandable "Retrieval Trace" drawer:** Shows the exact top-$k$ chunks retrieved, their hybrid scores (BM25 + vector), graph entities matched, latency, and token cost. Hiring managers love seeing this because it proves you built an observable system, not a black-box wrapper.
        
- **Phase 2.5 Upgrade (`MCP Server`):** Once FastAPI is working, wrapping your `/query` and `/graph` endpoints in a ~100-line Python MCP server lets you talk to your vault directly from Claude Desktop or VS Code—a strong talking point for SF applied-AI interviews.

A production RAG system is not a single prompt wrapper—it is an **offline indexing pipeline** paired with a **multi-stage online retrieval harness**. Understanding every stage below will let you audit what GitHub Copilot generates and defend every architectural trade-off in technical interviews.

To make each component concrete, trace your sample query through the entire system: *"Tell me all the times I traveled somewhere to see a friend."*

# Guide on repo structure and RAG architecture

## 1. How the RAG Code Works (Stage by Stage)

### Stage 0: Offline Indexing (`rag/indexer.py`) — *The Bridge from dbt to Search*

Your dbt pipeline produces `mart_rag_documents`, where each row is a clean, heading-level chunk with metadata (`chunk_id`, `note_id`, `title`, `date`, `folder_category`, `tags`, `linked_people`, `linked_places`, `chunk_text`, `content_hash`). The indexer turns that SQL mart into a searchable store:

* **Incremental embedding via `content_hash`:** Before calling the embedding API, the indexer compares `mart_rag_documents.content_hash` against an existing `rag_chunk_embeddings` table in DuckDB. Only new or edited chunks get embedded, and deleted chunks get pruned. You never waste money re-embedding unchanged notes.
* **Context-enriched embedding strings:** Instead of embedding raw body text alone, prepend a compact metadata header to the text being embedded:
> `Title: SF Weekend | Folder: Events | Date: 2026-08-14 | People: Ava Castro | Places: San Francisco | Section: Day 2 — ...`


This ensures the vector encodes *who*, *where*, and *when*, not just isolated prose.
* **Dual search indexes inside DuckDB:**
1. **Dense Vector Column (`FLOAT[1536]`):** Stores embeddings (e.g., OpenAI `text-embedding-3-small`) in `rag_chunk_embeddings`.
2. **Sparse Lexical Index (BM25):** Built using DuckDB's native `fts` (Full-Text Search) extension over `chunk_text` and `title`.


* **Key engineering trade-off (Exact Cosine vs. HNSW):** For a personal vault of 500–5,000 chunks, brute-force exact cosine similarity (`array_cosine_similarity`) in DuckDB runs in **<5 ms with 100% recall** and avoids approximate-index drift. You only need an approximate nearest-neighbor index (DuckDB `vss` HNSW or Postgres `pgvector` HNSW) once you pass ~100K+ chunks.

### Stage 1: Query Planning & Metadata Extraction (`rag/query_planner.py`)

Naive vector search fails on vague longitudinal queries because a note saying *"Flew up to SFO and grabbed ramen with [[Ava Castro]]"* never uses the words *"traveled"* or *"friend."*

Before touching the database, a fast LLM call with **Pydantic Structured Outputs** parses the user's question into a typed `QueryPlan`:

```python
class QueryPlan(BaseModel):
    semantic_query: str                 # Rewritten for vector similarity: "travel trip visiting flying staying with friends"
    keyword_terms: list[str]            # Exact lexical hints for BM25
    folder_categories: list[str] | None # e.g., ["Events", "Journaling/daily"]
    people_filter: list[str] | None     # Explicit names if mentioned (e.g., ["Ava Castro"])
    places_filter: list[str] | None     # Explicit places if mentioned
    require_person_link: bool           # True for "see a friend" -> filters to chunks with non-empty linked_people
    require_place_link: bool            # True for "traveled somewhere" -> filters to chunks with non-empty linked_places
    date_start: date | None
    date_end: date | None

```

This is where your Phase 1 dbt modeling pays off: instead of forcing embeddings to guess entity relationships, SQL filters directly on the `linked_people` and `linked_places` arrays you resolved from `People network/`.

### Stage 2: Hybrid Retrieval & Reciprocal Rank Fusion (`rag/retriever.py`)

With the `QueryPlan` in hand, the retriever executes two complementary searches over the SQL-filtered candidate pool:

1. **Dense Vector Search:** Embeds `semantic_query` and ranks candidate chunks by cosine similarity (great for concepts like *"traveled"* $\leftrightarrow$ *"flew up / road trip"*).
2. **Sparse BM25 Search:** Scores candidate chunks by exact term frequency / inverse document frequency (great for exact entities like `cs 6601`, `Ava Castro`, or `reflections/motivation`).
3. **Reciprocal Rank Fusion (RRF):** Raw cosine scores ($[0, 1]$) and raw BM25 scores ($[0, \infty)$) live on incompatible scales, so averaging them directly is brittle. RRF merges both ranked lists purely by position:

$$\text{RRF}(d) = \frac{1}{k + \text{rank}_{\text{vector}}(d)} + \frac{1}{k + \text{rank}_{\text{bm25}}(d)}$$

With standard smoothing constant $k = 60$, a chunk that ranks near the top in *both* searches rises cleanly to #1.
4. **Fallback & Light Graph Expansion:**

* *Strict-filter fallback:* If the `QueryPlan` filters are too narrow and return fewer than 3 chunks, automatically relax optional filters (`require_place_link`, `folder_categories`) and log `filter_relaxed=True` in the trace so the user never hits a silent empty result.
* *1-hop graph boost:* Query `mart_knowledge_graph` for the top retrieved notes to pull their `backlink_count` (a lightweight centrality tiebreaker) and optionally attach metadata about linked person/place notes.

### Stage 3: Grounded Generation & Deterministic Citation Verification (`rag/generator.py`)

The top-$k$ fused chunks (e.g., $k = 8$, capped at a strict token budget) are formatted into numbered context blocks (`[C1]`, `[C2]`, ...) and sent to the LLM with a strict Pydantic response contract:

```python
class Citation(BaseModel):
    chunk_id: str        # Must match an actual retrieved chunk_id
    source_file: str
    heading: str
    supporting_quote: str

class RAGResponse(BaseModel):
    answer: str
    citations: list[Citation]
    confidence: Literal["high", "medium", "low", "insufficient_evidence"]
    missing_context_note: str | None

```

Then comes the **deterministic verification harness** (mirroring the verify-before-trust pattern from your Gale Visa project):

* Pure Python checks that every `chunk_id` in `response.citations` is a member of the exact top-$k$ set passed to the LLM (catching hallucinated citations).
* If the top retrieved RRF/cosine score falls below a minimum relevance threshold, the code overrides or flags `insufficient_evidence` instead of letting the LLM fabricate an answer from irrelevant notes.

### Stage 4: Observability & Automated Evaluation (`rag/pipeline.py` & `evals/`)

* **Trace object:** `RAGPipeline.query()` returns both `RAGResponse` and a `RetrievalTrace` containing the generated `QueryPlan`, every retrieved chunk's vector rank, BM25 rank, RRF score, latency per stage (ms), and token/USD cost. Streamlit renders this directly in an expandable drawer.
* **Offline Eval Harness (`evals/run_eval.py`):** Runs a golden set of 30–50 questions over `sample_vault/` (including unanswerable "trap" questions) and outputs a Markdown scorecard tracking:
* **Retrieval:** Recall@$k$ and Mean Reciprocal Rank (MRR) against known ground-truth `note_id`s.
* **Generation:** Deterministic citation validity rate (%), faithfulness/groundedness score, and refusal accuracy on trap questions.
* **Ops:** p50/p95 latency and average cost per query.

## 2. Repository Structure (Mapped to Every Piece)

This monorepo layout cleanly separates **Phase 1 (Data/Analytics Engineering)**, **Phase 2 (RAG + FastAPI + Streamlit + Evals)**, and **Phase 2.5 (MCP Server)** so every layer shares one typed Python package (`src/obsidian_rag/`).

```text
obsidian_rag_data_eng/
├── .github/
│   └── workflows/
│       └── ci.yml                       # Runs pytest + sample vault gen + ingest + dbt build on every PR
├── sample_vault/                        # Generated deterministically (96 notes + edge cases)
├── scripts/
│   ├── generate_sample_vault.py         # Deterministic synthetic vault generator (seed=42)
│   └── run_elt.py                       # CLI entrypoint: ingest vault -> dbt build -> index embeddings
├── dbt/                                 # PHASE 1: Analytics Engineering (dbt Core)
│   ├── dbt_project.yml
│   ├── profiles.yml                     # Default target: duckdb; secondary target: snowflake
│   ├── models/
│   │   ├── staging/
│   │   │   ├── _sources.yml             # Source definitions + freshness tests
│   │   │   ├── stg_notes.sql
│   │   │   ├── stg_links.sql
│   │   │   ├── stg_tags.sql
│   │   │   └── stg_tasks.sql
│   │   ├── intermediate/
│   │   │   ├── int_note_graph_edges.sql # Resolves [[wikilinks]] & flags broken targets
│   │   │   ├── int_note_chunks.sql      # Splits body on ## headings w/ char & token counts
│   │   │   └── int_daily_habits.sql     # Extracts daily ## Habits checkboxes
│   │   └── marts/
│   │       ├── _marts.yml               # Data contracts: unique, not_null, relationships, accepted_values
│   │       ├── mart_rag_documents.sql   # Primary RAG feature/document store
│   │       ├── mart_knowledge_graph.sql # Node degree, centrality, orphan detection
│   │       └── mart_habit_analytics.sql # Rolling 7-day rates & streaks via window functions
│   └── tests/
│       ├── warn_broken_wikilinks.sql    # Singular test (severity: warn) for vault hygiene
│       └── assert_valid_rag_chunks.sql  # Singular test ensuring zero empty/malformed chunks
├── src/
│   └── obsidian_rag/
│       ├── __init__.py
│       ├── config.py                    # Pydantic BaseSettings (VAULT_PATH, DB_PATH, OPENAI_API_KEY)
│       ├── ingestion/                   # PHASE 1: Python Incremental Ingestion
│       │   ├── parser.py                # YAML frontmatter, [[wikilinks]], #tags, checkboxes
│       │   ├── hasher.py                # SHA-256 content hashing & diff detection
│       │   └── loader.py                # Incremental upsert into DuckDB raw_* tables
│       ├── rag/                         # PHASE 2: Core Hybrid RAG Engine
│       │   ├── schemas.py               # Pydantic models: QueryPlan, RetrievedChunk, RAGResponse, RetrievalTrace
│       │   ├── indexer.py               # Incremental embedding generation + DuckDB FTS setup
│       │   ├── query_planner.py         # LLM structured filter + query extraction
│       │   ├── retriever.py             # Filtered vector + BM25 + RRF + 1-hop graph boost
│       │   ├── generator.py             # Grounded synthesis + deterministic citation verifier
│       │   └── pipeline.py              # Orchestrates Planner -> Retriever -> Generator + Trace
│       ├── api/                         # PHASE 2: FastAPI Service
│       │   ├── main.py                  # FastAPI app + lifespan DB initialization
│       │   └── routes.py                # POST /query, GET /graph/{note_id}, GET /stats, GET /health
│       ├── ui/                          # PHASE 2: Streamlit Portfolio Frontend
│       │   └── app.py                   # Chat UI + mart stats sidebar + Retrieval Trace drawer
│       └── mcp/                         # PHASE 2.5: Model Context Protocol Upgrade
│           └── server.py                # Exposes search_vault & get_note_graph tools wrapping RAGPipeline
├── evals/                               # PHASE 2: Automated Evaluation Harness
│   ├── golden_qa.json                   # 30–50 ground-truth Q&A pairs + unanswerable traps
│   ├── run_eval.py                      # Computes Recall@k, MRR, citation validity, faithfulness, cost
│   └── results/
│       └── latest_eval_report.md        # Committed benchmark table linked in README
├── tests/                               # Pytest Suite (runs offline in CI with mocked LLM calls)
│   ├── test_parser.py
│   ├── test_incremental_load.py
│   ├── test_rrf_retriever.py
│   ├── test_citation_verifier.py
│   └── test_api.py
├── data/                                # Gitignored local runtime artifacts (*.duckdb)
├── Dockerfile                           # Containerizes ELT + FastAPI/Streamlit
├── docker-compose.yml                   # Runs `api` (port 8000) and `ui` (port 8501) together
├── Makefile                             # One-command workflows: make elt, make test, make api, make ui, make eval
├── pyproject.toml                       # Dependencies (uv/pip), ruff, pytest config
├── .env.example                         # Template for API keys & target vault path
└── README.md                            # Architecture diagram, Snowflake dual-target notes, eval table

```

---

## 3. Three Design Rules to Keep This Clean (Especially with Copilot)

* **Zero business logic in Streamlit or FastAPI routes:** `ui/app.py` only makes HTTP requests to FastAPI, and `api/routes.py` only validates requests and delegates to `RAGPipeline`. When you add `mcp/server.py` in Phase 2.5, it imports the exact same `RAGPipeline`—zero duplicated code.
* **Phase 1 CI stays 100% free and offline:** GitHub Actions runs `generate_sample_vault.py` $\rightarrow$ `ingestion/loader.py` $\rightarrow$ `dbt build` $\rightarrow$ `pytest` (using mocked LLM/embedding fixtures in `tests/`). Your CI badge stays green forever without needing API credits or an active Snowflake trial.
* **Swapping to your real vault is a 1-line `.env` change:** Point `VAULT_PATH=/path/to/your/real/vault` and `DB_PATH=data/personal.duckdb` (both gitignored) to run the exact same pipeline privately on your real notes while keeping `sample_vault/` clean for public demos.

Ready to lock down the exact **Phase 1 technical spec** (the 4 raw DuckDB table schemas, dbt model SQL contracts, and a copy-pasteable Copilot prompt) so you can scaffold the repo and push your first commits today?