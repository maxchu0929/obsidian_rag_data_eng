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