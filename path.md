# Data Engineering & AI Engineering Learning Path
### March → June 2026 | Interview-Ready in 4 Months

---

## How to Use This Plan

```
Rule 1: Learn → immediately apply to a project. Never learn in isolation.
Rule 2: 1.5-2 hours/day on weekdays, 3-4 hours on weekends = ~60h/month
Rule 3: Thesis runs in parallel — don't let either fully block the other
Rule 4: A concept you can explain simply > a concept you half-understand deeply
```

---

## Target Stack

```
CORE:           Python (clean code) · SQL (advanced) · dbt · Dagster
STORAGE:        Azure / AWS · Parquet · Delta Lake · Databricks
AI-SPECIFIC:    RAG pipeline · Vector DB (pgvector / ChromaDB) · LangChain / LlamaIndex
INFRA BASICS:   Docker · Git/GitHub (clean commits, PRs, READMEs)
```

---

## Portfolio Projects

| Project | Stack | Status |
|---|---|---|
| **SaaS Metrics Pipeline & Dashboard** | Python · DuckDB · dbt · Dagster · GitHub Actions · Streamlit | 🔲 |
| **Databricks Lakehouse Pipeline** | Python · PySpark · Delta Lake · SQL · Databricks Community Edition | 🔲 |
| **Mini-RAG API** | Python · LangChain · ChromaDB · FastAPI · Docker · Railway | 🔲 |

---

# MONTH 1 — MARCH
## Theme: Engineering Foundations

---

### 1. Python — Write Code Like a Professional

**Target level**: Clean, testable, modular Python. Not "it works on my machine" Python.

#### What to learn:
```
├── Code structure & modularity (functions, classes, modules)
├── Error handling (try/except, custom exceptions, logging)
├── Pydantic v2 (data validation — critical in DE/AI pipelines)
├── Type hints (everywhere — this is industry standard now)
├── Virtual environments & dependency management (uv or poetry)
├── Testing basics (pytest — at least unit tests for your pipelines)
└── Python project structure (src layout, pyproject.toml)
```

#### Resources:
| Resource | Why | Cost |
|---|---|---|
| **ArjanCodes (YouTube)** | Best channel for clean Python patterns. Watch: "Python Project Structure", "Stop Writing Bad Python" | Free |
| **Pydantic official docs** | Just do the tutorial section — 2h max | Free |
| **"Python Testing with pytest" — Brian Okken** | Short, practical, directly applicable | ~$30 or library |
| **uv docs (astral.sh)** | Modern Python package management — know this | Free |

#### ✅ Output by end of March W2:
- Rewrite one existing messy script using proper structure, type hints, Pydantic validation, logging, and at least 3 unit tests

---

### 2. SQL — Advanced, Not Just Functional

**Target level**: Solve any SQL problem in an interview without hesitation and optimize queries in production.

#### What to learn:
```
├── Window functions (ROW_NUMBER, RANK, LAG, LEAD, PARTITION BY)
├── CTEs (simple + recursive)
├── Aggregations & GROUP BY edge cases
├── JOINs (all types + performance implications)
├── Subqueries vs CTEs vs temp tables (when to use what)
├── Query execution plans (EXPLAIN / EXPLAIN ANALYZE)
├── Indexes (what they do, when to use them, cost tradeoffs)
└── Date/time manipulation (constantly tested)
```

#### Resources:
| Resource | Why | Cost |
|---|---|---|
| **Mode Analytics SQL Tutorial** | Best structured SQL curriculum for DE roles | Free |
| **StrataScratch** | Real interview SQL questions from real companies | Free tier sufficient |
| **pgexercises.com** | Practical Postgres SQL exercises | Free |
| **"Learning SQL" — Alan Beaulieu** | Best SQL book for solid mental model | ~$40 or library |

#### ✅ Output by end of March W2:
- Solve 15 medium/hard problems on StrataScratch. Document the ones you struggled with.

---

### 3. dbt — Transformation Layer

**Target level**: Build a production-quality dbt project with models, tests, docs, and staging/marts structure.

#### What to learn:
```
├── dbt project structure (models, sources, seeds, snapshots)
├── Model materializations (table, view, incremental, ephemeral)
├── Testing (not_null, unique, accepted_values, relationships)
├── Documentation (schema.yml, descriptions)
├── Staging → Intermediate → Marts layer pattern
├── Jinja templating basics in dbt
└── dbt Core vs dbt Cloud (know the difference)
```

#### Resources:
| Resource | Why | Cost |
|---|---|---|
| **dbt Learn (courses.getdbt.com)** | Official, free, best-in-class. Do "dbt Fundamentals" + "Jinja, Macros, Packages" | Free |
| **dbt documentation (docs.getdbt.com)** | Use as reference constantly | Free |
| **"The dbt Viewpoint" (dbt blog)** | 20min read. Crucial mental model for why dbt exists | Free |

#### ✅ Output by end of March W4:
- Project 1 (SaaS Pipeline): dbt models with staging/marts structure, tests, and generated docs

---

# MONTH 2 — APRIL
## Theme: Production-Grade Pipelines

---

### 4. Orchestration — Dagster (Primary) + Airflow Awareness

**Pick Dagster** — more modern, better for AI pipelines, better developer experience. Know Airflow exists and why companies still use it.

#### What to learn (Dagster):
```
├── Assets vs Ops mental model (think in assets — this is the modern way)
├── Jobs, Schedules, Sensors
├── Partitioned assets (for incremental data loading)
├── Resource configuration (connecting to DBs, APIs)
├��─ Logging & observability built-in
└── Running locally + basic deployment understanding
```

#### Resources:
| Resource | Why | Cost |
|---|---|---|
| **Dagster Docs — "Tutorial" section** | Best starting point, hands-on | Free |
| **Dagster University (dagster.io/university)** | Free structured course from Dagster team | Free |
| **Astronomer Academy (for Airflow awareness)** | If a job requires Airflow specifically | Free |

#### ✅ Output by end of April W6:
- Orchestrate Project 1 SaaS pipeline with Dagster — scheduled runs, asset materialization, basic alerting

---

### 5. Cloud — Azure (Priority for Stuttgart) + AWS Basics

**Target level**: Comfortable enough to build and deploy a pipeline on cloud storage and compute. Not a cloud architect.

#### What to learn:
```
Azure (priority for Stuttgart automotive):
├── Azure Blob Storage (storing data files)
├── Azure Data Factory basics (ETL service — you'll encounter it)
├── Azure Databricks (connects to Project 2)
└── Basic IAM (service principals, access keys)

AWS (for Munich / Switzerland):
├── S3 (object storage — must know)
├── IAM basics
└── Lambda basics (event-driven ingestion)
```

#### Resources:
| Resource | Why | Cost |
|---|---|---|
| **Microsoft Learn — Azure Data Fundamentals (DP-900)** | Free, structured, gives you the mental model | Free |
| **A Cloud Guru or Adrian Cantrill (AWS)** | For AWS if targeting Switzerland/Munich | Paid but worth it |
| **Azure free tier account** | Just build things — theory is useless without hands-on | Free |

#### ✅ Output by end of April W7:
- Store Project 1 pipeline outputs in Azure Blob Storage or S3 as Parquet files

---

### 6. Docker — Containerize Everything

**Target level**: Can Dockerize any Python application. Understands why containers matter for reproducibility.

#### What to learn:
```
├── Dockerfile anatomy (FROM, COPY, RUN, CMD, ENTRYPOINT)
├── docker-compose for multi-container setups
├── Volumes and environment variables
├── Building + tagging + pushing images
└── Docker networking basics
```

#### Resources:
| Resource | Why | Cost |
|---|---|---|
| **Docker official "Getting Started" docs** | Actually very good — don't overcomplicate this | Free |
| **TechWorld with Nana — Docker Tutorial (YouTube)** | Best visual explanation of Docker concepts | Free |
| **"Docker Deep Dive" — Nigel Poulton** | Short book, very clear | ~$15 |

#### ✅ Output by end of April W8:
- Dockerize Project 1 completely. `docker-compose up` should run the entire pipeline.

---

# MONTH 3 — MAY
## Theme: AI Data Engineering — Your Differentiator

---

### 7. Data Warehousing & Lakehouse Architecture

**Target level**: Can design and explain a medallion architecture. Knows why Delta Lake exists.

#### What to learn:
```
├── Medallion Architecture (Bronze/Silver/Gold — deeply)
├── OLAP vs OLTP (and why it matters for DE)
├── Columnar storage (Parquet, why it's fast)
├── Delta Lake (ACID transactions, time travel, schema evolution)
├── Databricks architecture (clusters, notebooks, jobs, Unity Catalog)
├── PySpark fundamentals (DataFrames, transformations, actions)
└── Partitioning & Z-ordering (query optimization in Databricks)
```

#### Resources:
| Resource | Why | Cost |
|---|---|---|
| **Databricks Academy — "Data Engineering with Databricks"** | Official, free with community edition, directly applicable to Project 2 | Free |
| **Delta Lake documentation (delta.io)** | Reference for all Delta-specific operations | Free |
| **"Fundamentals of Data Engineering" — Joe Reis & Matt Housley** | Read Ch. 1-3, 5-7 only. Dense but foundational. | ~$50 or O'Reilly |
| **The Data Engineering Cookbook — Andreas Kretz** | Free PDF, practical real-world DE overview | Free |

#### ✅ Output by end of May W10:
- Project 2 complete: Full medallion Bronze→Silver→Gold pipeline on Databricks Community Edition with Delta Lake, PySpark transformations, data quality checks

---

### 8. RAG & LLM Data Pipelines — The Core AI DE Skill

**Target level**: Can build, deploy, and explain a production RAG pipeline. Knows what's happening underneath the abstractions.

#### What to learn:
```
CONCEPTUAL (understand deeply before coding):
├── How LLMs work at a high level (tokens, context window, embeddings)
├── What RAG solves and why (hallucination, knowledge cutoff)
├── Chunking strategies (fixed, semantic, hierarchical)
├── Embedding models (OpenAI, sentence-transformers — what they produce)
├── Vector similarity search (cosine similarity, HNSW index)
└── Retrieval strategies (naive, MMR, hybrid search)

PRACTICAL:
├── Vector databases: pgvector (Postgres-based) + ChromaDB (lightweight)
├── Embedding pipeline: document → chunk → embed → store
├── Retrieval pipeline: query → embed → search → retrieve → LLM
├── FastAPI: building an API around your RAG system
├── Evaluation: retrieval relevance, answer faithfulness (RAGAs framework)
└── LangChain/LlamaIndex: use them but understand what they abstract
```

#### Resources:
| Resource | Why | Cost |
|---|---|---|
| **LlamaIndex docs — "Understanding" section** | Best conceptual explanation of RAG components | Free |
| **RAGAs documentation (ragas.io)** | Industry-standard RAG evaluation — directly ties to your thesis | Free |
| **"Building RAG from scratch" — LlamaIndex blog** | Teaches you what's under the hood | Free |
| **Andrej Karpathy — "Intro to LLMs" (YouTube)** | 1h video. Best mental model for how LLMs work | Free |
| **Full Stack Deep Learning (fullstackdeeplearning.com)** | LLM Bootcamp section specifically | Free |
| **FastAPI official docs — Tutorial** | Clean, fast to get through | Free |

#### ✅ Output by end of May W12:
- Project 3 complete: RAG API deployed (Railway or Fly.io), with evaluation layer using RAGAs, Dockerized, clean README with architecture diagram

---

### 9. Data Quality & Observability

**Target level**: Knows why data quality matters for AI and can implement basic checks.

#### What to learn:
```
├── Great Expectations OR dbt tests (extend dbt tests knowledge)
├── Data contracts concept (what they are, why teams use them)
├── Logging vs monitoring vs alerting (know the difference)
├── Data drift basics (why it breaks ML models)
└── Schema validation with Pydantic in pipelines
```

#### Resources:
| Resource | Why | Cost |
|---|---|---|
| **Great Expectations docs — "Core Concepts"** | 1h read. Conceptual understanding is enough | Free |
| **"Data Quality Fundamentals" — Barr Moses (O'Reilly)** | Short, practical, highly relevant | O'Reilly subscription or library |
| **dbt tests documentation** | Extend to custom tests | Free |

---

# MONTH 4 — JUNE
## Theme: Interview Preparation + Applications

---

### 10. SQL Interview Prep — Dedicated Sprint

**2 weeks of focused SQL grinding:**

```
Week 1: 15 problems (medium/hard) on StrataScratch — DE-specific
Week 2: 10 problems on LeetCode (database section) + review all mistakes
```

| Resource | Focus |
|---|---|
| **StrataScratch** | Real company DE interview SQL |
| **LeetCode Database** | Window functions + complex joins |
| **DataLemur** | SQL + DE interview questions with explanations |

---

### 11. System Design for Data — Interview Critical

**Target level**: Can whiteboard a data pipeline architecture and defend your decisions.

#### What to study:
```
├── Design a data pipeline for X (practice this out loud)
├── Design a feature store
├── Design a RAG system for an enterprise
├── Tradeoffs: batch vs streaming, cost vs latency, SQL vs NoSQL
└── How to handle schema changes, late-arriving data, backfills
```

#### Resources:
| Resource | Why | Cost |
|---|---|---|
| **DataExpert.io — Zach Wilson (YouTube + course)** | Most practical DE system design content available | Free YouTube / Paid course |
| **"Designing Data-Intensive Applications" — Martin Kleppmann** | The bible of data systems. Read Ch. 1-3 now. | ~$50 or O'Reilly |
| **Blog: "The Data Engineering Weekly"** | Real industry patterns discussed weekly | Free |

---

### 12. Behavioral + Business Framing — Your PM Edge

#### Prepare answers for:
```
├── "Tell me about a data project you built end to end"
├── "How did you handle a data quality issue?"
├── "How would you prioritize which data pipeline to build first?"
├── "How do you communicate technical tradeoffs to non-technical stakeholders?"
└── "What would you do if the business requirements changed mid-pipeline?"
```

**Framework**: STAR (Situation, Task, Action, Result) — always end with **business impact**, not technical output.

---

# Complete Resource Stack Summary

```
PYTHON:
  ArjanCodes (YouTube) · Pydantic docs · "Python Testing with pytest" (Okken)

SQL:
  Mode Analytics · StrataScratch · DataLemur · pgexercises · LeetCode DB

DBT:
  dbt Learn (official) · dbt docs · "The dbt Viewpoint" (blog)

ORCHESTRATION:
  Dagster University · Dagster docs · Astronomer Academy (Airflow awareness)

CLOUD:
  Microsoft Learn DP-900 · Azure free account · A Cloud Guru (AWS)

DOCKER:
  Docker official docs · TechWorld with Nana (YouTube) · "Docker Deep Dive" (Poulton)

DATABRICKS / PYSPARK:
  Databricks Academy · Delta Lake docs

DATA WAREHOUSING:
  "Fundamentals of Data Engineering" — Joe Reis (selected chapters)
  The Data Engineering Cookbook — Andreas Kretz (free PDF)

RAG / LLM PIPELINES:
  LlamaIndex docs · RAGAs docs · Karpathy YouTube · Full Stack DL

DATA QUALITY:
  Great Expectations docs · "Data Quality Fundamentals" (Moses) · dbt tests

SYSTEM DESIGN:
  DataExpert.io (Zach Wilson) · "Designing Data-Intensive Applications" Ch. 1-3

INTERVIEW PREP:
  StrataScratch · DataLemur · LeetCode DB · Zach Wilson YouTube
```

---

# Weekly Time Budget

```
Thesis period (March–May):
  Weekdays:  1.5h learning + building
  Saturday:  3–4h building / projects
  Sunday:    2h reading / concepts + weekly review
  Total:     ~13–15h/week

June (thesis done or near done):
  Weekdays:  2–3h interview prep
  Weekends:  4–5h
  Total:     ~20–25h/week
```

---

# Monthly Milestone Checklist

## March
- [ ] Rewrite a messy Python script with type hints, Pydantic, logging, pytest
- [ ] Solve 15 medium/hard SQL problems on StrataScratch
- [ ] Complete dbt Fundamentals course
- [ ] Project 1: SaaS Pipeline — dbt models with staging/marts, tests, docs

## April
- [ ] Orchestrate Project 1 with Dagster (schedules, assets, alerting)
- [ ] Store pipeline outputs in Azure Blob or S3 as Parquet
- [ ] Dockerize Project 1 (`docker-compose up` runs full pipeline)
- [ ] Project 1: Complete, documented, containerized ✅

## May
- [ ] Project 2: Databricks Lakehouse — Bronze→Silver→Gold medallion pipeline
- [ ] Project 2: PySpark transformations + data quality checks ✅
- [ ] Study RAG conceptually before writing any code
- [ ] Project 3: RAG API — deployed, evaluated with RAGAs, Dockerized ✅
- [ ] All READMEs written + architecture diagrams added
- [ ] Portfolio website final version live

## June
- [ ] SQL interview sprint — 25+ problems solved
- [ ] System design: practice whiteboarding pipelines out loud
- [ ] CV + LinkedIn overhauled (project-first, metrics-driven)
- [ ] 20+ applications sent (Stuttgart + Munich first, Switzerland parallel)

---

# What "Interview-Ready" Looks Like

```
GitHub:
  ✅ Project 1: Clean ELT pipeline (dbt + Dagster + Docker)
  ✅ Project 2: Databricks Lakehouse (PySpark + Delta Lake + medallion arch)
  ✅ Project 3: RAG API (FastAPI + ChromaDB + RAGAs evaluation + deployed)
  ✅ Thesis referenced / linked

CV:
  ✅ 3 bullet points per project: what you built · what tech · what result
  ✅ No buzzword soup — concrete, specific, technical

Interviews:
  ✅ Can explain any pipeline architecture on a whiteboard
  ✅ Can write SQL window functions live under pressure
  ✅ Can discuss tradeoffs (cost, latency, scalability, maintainability)
  ✅ Can connect every technical decision to a business outcome
```

---

# Hard Truths

1. **You will not finish everything.** Prioritize in this order: SQL → Python → dbt → RAG pipeline → Databricks.
2. **The projects ARE the learning.** Debugging a failing PySpark job at 11pm teaches more than any course.
3. **Portfolio website must be live by June 1st.** Not June 15th. Not "almost ready." Live.
4. **Switzerland will likely require a take-home assessment.** Budget 6–8h for it during application season.
5. **Start applying June 1st.** Not when you feel ready. You never feel ready. Apply and let interviews show you the gaps.
6. **German hiring is slow.** 6–10 weeks from application to offer is normal. Start early.