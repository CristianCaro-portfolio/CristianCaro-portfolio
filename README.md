# Cristian Caro

**AI & Data Engineer** with 8+ years designing and shipping production data and AI systems for banking, retail tech, health and consulting clients. Currently at Cuesta Partners working with US clients; previously Scotiabank, Rappi, Banco Galicia and PwC.

I build the boring parts well: reliable pipelines, clean data models, agents with guardrails, and infrastructure that a team can run without me.

[LinkedIn](https://www.linkedin.com/in/cristian-andres-c-542369138) · [Email](mailto:cristian.caro93@hotmail.com)

## Featured projects

| Project | What it is | Stack |
|---|---|---|
| [retail-vision-analytics](https://github.com/CristianCaro-portfolio/retail-vision-analytics) | Multi-camera retail analytics: person detection, tracking, cross-camera re-identification, employee identification and zone events (entries, dwell time, shelf interactions). Edge-first pipeline with cloud analytics, a synthetic store simulator and identity metrics in CI. | Python, YOLO, ONNX Runtime, Kalman/Hungarian tracking, FastAPI, DuckDB, Docker |
| [spark-self-heal](https://github.com/CristianCaro-portfolio/spark-self-heal) | Self-healing AWS data pipeline. When a Glue job fails, an agent reads the logs, diagnoses the failure against a documented catalog, patches the code and opens a PR for human review. | PySpark, AWS Glue, Athena, S3, Airflow, Terraform, LLM tool use, GitHub Actions |
| [sentinel-memory](https://github.com/CristianCaro-portfolio/sentinel-memory) | Unified memory layer for an AI security analyst agent: RAG, semantic + transactional joins, episodic and long-term memory, SCD2 temporal queries, native CDC and an immutable audit log on a single Postgres + pgvector substrate. | Postgres 16, pgvector, FastAPI, Docker Compose |
| [pulsocero-pipeline](https://github.com/CristianCaro-portfolio/pulsocero-pipeline) | Agentic news-to-video content pipeline: monitoring, scoring, script writing, TTS, rendering and YouTube publishing, split into independent services with human approval gates on Telegram. | Python, LLMs, ElevenLabs, moviepy, Supabase, Railway |
| [latam-challenge-de](https://github.com/CristianCaro-portfolio/latam-challenge-de) | Data engineering challenge: time-optimized and memory-optimized implementations over a 400 MB tweet dataset, with profiling and trade-off analysis. | Python, pandas, memory profiling |
| [GlobantCodeChallenge](https://github.com/CristianCaro-portfolio/GlobantCodeChallenge) | Data pipeline that ingests CSV data through an API into a SQL database and exposes analytical endpoints. | FastAPI, SQLAlchemy, SQL |

## What I work with

**Data engineering:** Python, SQL, Spark, Databricks, Snowflake, dbt, Airflow, Postgres, BigQuery, DuckDB, data modeling (Kimball, SCD2), data quality and observability.

**AI engineering:** LLM applications and agents in production (tool use, RAG, MCP, memory, evals, guardrails), computer vision (detection, tracking, re-identification), MLOps.

**Cloud and platform:** AWS (S3, Glue, Athena, Lambda), GCP, Azure, Terraform, Docker, GitHub Actions, CI/CD, Power BI.

**Architecture:** lakehouse and warehouse design, event-driven pipelines, cost and performance optimization, ADRs and documentation that people actually read.

## How I work

Production-shaped from day one: tests, CI, infrastructure as code and an ADR for every non-obvious decision. Humans stay in the loop wherever an automated system can do damage.

Open to senior remote roles in data engineering and AI engineering.
