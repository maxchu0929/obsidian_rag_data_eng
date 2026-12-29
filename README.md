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