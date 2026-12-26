# Hi, I'm Boldizsár Nagy 👋

**Data Engineer at Bosch · Competitive Powerlifter & Coach**

[Website](https://pb-webapp-kappa.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/nagy-boldizsar0518)

I work with data at Bosch and coach powerlifters outside of work. Both have given me plenty of reasons to build software.

At Bosch, I develop data pipelines, automate reporting workflows and build internal tools for engineering teams. One of my projects reduced a recurring metrics calculation from **30 minutes to 5 minutes** using Python, Polars and SQL.

I'm particularly interested in data infrastructure, database internals, stream processing and the engineering behind reliable data systems.

I'm studying Business Informatics at **Corvinus University of Budapest** and am spending the spring 2027 semester at **University College Dublin**.

## Selected projects

### [Third Attempts](https://github.com/boldizsarnagy0518/powerlifting-data-platform) — Powerlifting data platform

How often do powerlifters make their third attempt, and how does that vary with the weight they add after their second?

A weekly data pipeline processes public OpenPowerlifting results, covering more than **4.2 million third attempts**. An independent implementation checks the calculations before publication. If the checks fail, the last verified version stays online.

The results describe historical outcomes without making causal claims about attempt selection.

`Python` `SQL` `DuckDB` `dbt` `Polars` `GitHub Actions`

[Live analysis ↗](https://boldizsarnagy0518.github.io/powerlifting-data-platform/) · [Source code](https://github.com/boldizsarnagy0518/powerlifting-data-platform)

### [outage-ledger](https://github.com/boldizsarnagy0518/outage-ledger) — Bitemporal data platform

What did the electricity market know about a power plant outage at a particular moment, before later revisions changed the picture?

A data platform built on public British electricity market data, preserving historical revisions and reconstructing point-in-time views across **5 million records**.

The dataset fits comfortably in DuckDB. I chose Spark, Delta Lake and Dagster to explore distributed processing, temporal data modelling and orchestration on a real dataset.

`Python` `PySpark` `Delta Lake` `Dagster` `Docker`

[Source code](https://github.com/boldizsarnagy0518/outage-ledger)

### [Weir](https://github.com/boldizsarnagy0518/weir-stream-engine) — Event-time stream processing in Rust

What happens when sensor readings arrive late, out of order or more than once?

Weir is a single-process stream processing engine for industrial telemetry. It implements event-time windows, watermarks, deduplication, bounded queues and backpressure.

The engine is tested against a separate Python reference implementation. A central design requirement is that every input record must be accounted for.

This is also the project I'm using to study Rust, concurrency and systems engineering.

`Rust` `Tokio` `Python` `Stream Processing`

[Source code](https://github.com/boldizsarnagy0518/weir-stream-engine) · [Architecture](https://github.com/boldizsarnagy0518/weir-stream-engine/blob/main/docs/ARCHITECTURE.md) · [Benchmarks](https://github.com/boldizsarnagy0518/weir-stream-engine/blob/main/docs/BENCHMARKS.md)

### [SetPrism](https://github.com/boldizsarnagy0518/coaching) — Training analytics for strength coaches

A missing training log and a missed workout mean two very different things to a coach.

SetPrism grew out of my own coaching experience. It explores how coaches can review training across multiple athletes, identify deviations from prescribed effort and trace findings back to individual sets.

The project includes a Django training journal with validated CSV ingestion and a separate interactive demonstration using **2,400 prescribed sets** across eight weeks of synthetic training data.

`Python` `Django` `SQLite` `JavaScript` `Data Visualisation`

[Source code](https://github.com/boldizsarnagy0518/coaching) · [Visual walkthrough](https://github.com/boldizsarnagy0518/coaching/blob/main/docs/visual-review.md)

### [ContentOps](https://github.com/boldizsarnagy0518/LinkedIn-Content-Creator) — Personal knowledge and editorial workspace

I wanted a way to turn professional experiences into writing while keeping track of the evidence behind each idea.

ContentOps stores dated observations, decisions, sources and draft revisions. External AI assistants can access explicitly authorised records through MCP, while editorial approval remains tied to the exact text being reviewed.

The application runs locally and keeps AI access and publication permissions separate.

`Python` `FastAPI` `TypeScript` `Next.js` `SQLite` `MCP`

[Source code](https://github.com/boldizsarnagy0518/LinkedIn-Content-Creator)

## Technical background

| Area | Technologies |
|---|---|
| **Languages** | Python, SQL, TypeScript, JavaScript |
| **Data Engineering** | Polars, DuckDB, Pandas, ETL/ELT |
| **Databases** | SQL Server, PostgreSQL, SQLite |
| **Backend** | FastAPI, Django, REST APIs |
| **Infrastructure** | Docker, Linux, Azure, OpenShift, Jenkins, GitHub Actions |
| **Frontend** | React, Next.js |
| **AI & Automation** | MCP, LangChain, LangGraph |

Currently exploring **Rust, Apache Spark, Delta Lake, Dagster and dbt** through my own projects, with a particular interest in how data systems behave under failure, concurrency and changing inputs.

## Beyond engineering

I've been competing in powerlifting and coaching strength athletes since 2023.

I've coached multiple national champions, and one of my athletes joined the **Hungarian national team**.

My competition bests:

| Squat | Bench Press | Deadlift | Total |
|:---:|:---:|:---:|:---:|
| 190 kg | 160 kg | 230 kg | **580 kg** |

Some of my favourite engineering problems started in a spreadsheet at the gym.
