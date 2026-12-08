# Cristian Caro

**AI & Data Engineer** with 8+ years designing and shipping production data and AI systems for banking, retail tech, health and consulting clients. Currently at Cuesta Partners working with US clients; previously Scotiabank, Rappi, Banco Galicia and PwC.

I build the boring parts well: reliable pipelines, clean data models, agents with guardrails, and infrastructure that a team can run without me.

[LinkedIn](https://www.linkedin.com/in/cristian-andres-c-542369138) · [Email](mailto:cristian.caro93@hotmail.com)

## Featured projects

| Project | What it is | Stack |
|---|---|---|
| [slopecast](https://github.com/CristianCaro-portfolio/slopecast) | Daily landslide alert levels for Colombian municipalities from open IDEAM rain gauges, with gauge QC, a GAM threshold model and a 2025 holdout against UNGRD reports. | Python, dlt, GAM, open data (IDEAM, UNGRD) |
| [pavecam](https://github.com/CristianCaro-portfolio/pavecam) | Can a road camera replace a pavement sensor? Iowa DOT cameras labeled by RWIS pavement sensors, with leave one site out evaluation. | Python, MobileCLIP2 on CPU, Prefect, MLflow |
| [aftershock-pulse](https://github.com/CristianCaro-portfolio/aftershock-pulse) | Aftershock catalog and forecast from citizen seismometers and open networks, measured on the M7.7 Panama earthquake of October 2026. | Python, ObsPy |
| [upstream-watch](https://github.com/CristianCaro-portfolio/upstream-watch) | Upstream river gauges as early warning: gauge graph, crest travel times and an agent with graph RAG and reviewed flood briefs, for the Potomac (USGS) and rio Cauca (IDEAM). | Python, LadybugDB, LangGraph, graph RAG, MCP |
| [pv-thermal-triage](https://github.com/CristianCaro-portfolio/pv-thermal-triage) | Thermal triage for solar PV drone inspections: nearest precedents, calibrated auto accept and work orders ranked by kWh at risk. | Python, PyTorch (CPU CNN), DuckDB |
| [pm-sensor-trust](https://github.com/CristianCaro-portfolio/pm-sensor-trust) | Quality control and humidity correction for citizen PM2.5 sensors in Stuttgart, scored against the official station. | Python, Delta Lake, Polars, Dagster, Pandera |
| [bridge-corrosion-triage](https://github.com/CristianCaro-portfolio/bridge-corrosion-triage) | Steel bridge corrosion triage: condition states from inspection photos on a CPU, site climate from NOAA, notes grounded in FHWA guidance and an engineer review loop. | Python, semantic segmentation, ONNX, RAG, LangGraph |
| [eudr-plot-screen](https://github.com/CristianCaro-portfolio/eudr-plot-screen) | Screens farm plots for forest loss after the EUDR cut-off using open satellite embeddings, with conformal triage that bounds missed deforestation. | Python, TESSERA embeddings, conformal prediction, LanceDB |
| [pqbatch](https://github.com/CristianCaro-portfolio/pqbatch) | Post-quantum signatures for event streams with Merkle batching, measured on real GitHub traffic. | Python, ML-DSA, Merkle trees |
| [lidar-line-clearance](https://github.com/CristianCaro-portfolio/lidar-line-clearance) | Drone LiDAR pipeline that finds vegetation too close to power lines: catenary fitting, clearance at design sag and wind, fail closed quality gates. | Python, Open3D, SciPy, Apache Iceberg |
| [retail-vision-analytics](https://github.com/CristianCaro-portfolio/retail-vision-analytics) | Multi-camera retail analytics: person detection, tracking, cross-camera re-identification, employee identification and zone events (entries, dwell time, shelf interactions). Edge-first pipeline with cloud analytics, a synthetic store simulator and identity metrics in CI. | Python, YOLO, ONNX Runtime, Kalman/Hungarian tracking, FastAPI, DuckDB, Docker |
| [spark-self-heal](https://github.com/CristianCaro-portfolio/spark-self-heal) | Self-healing AWS data pipeline. When a Glue job fails, an agent reads the logs, diagnoses the failure against a documented catalog, patches the code and opens a PR for human review. | PySpark, AWS Glue, Athena, S3, Airflow, Terraform, LLM tool use, GitHub Actions |
| [sentinel-memory](https://github.com/CristianCaro-portfolio/sentinel-memory) | Unified memory layer for an AI security analyst agent: RAG, semantic + transactional joins, episodic and long-term memory, SCD2 temporal queries, native CDC and an immutable audit log on a single Postgres + pgvector substrate. | Postgres 16, pgvector, FastAPI, Docker Compose |

## What I work with

**Data engineering:** Python, SQL, Spark, Databricks, Snowflake, dbt, Airflow, Postgres, BigQuery, DuckDB, data modeling (Kimball, SCD2), data quality and observability.

**AI engineering:** LLM applications and agents in production (tool use, RAG, MCP, memory, evals, guardrails), computer vision (detection, tracking, re-identification), MLOps.

**Cloud and platform:** AWS (S3, Glue, Athena, Lambda), GCP, Azure, Terraform, Docker, GitHub Actions, CI/CD, Power BI.

**Architecture:** lakehouse and warehouse design, event-driven pipelines, cost and performance optimization, ADRs and documentation that people actually read.

## How I work

Production-shaped from day one: tests, CI, infrastructure as code and an ADR for every non-obvious decision. Humans stay in the loop wherever an automated system can do damage.

Open to senior remote roles in data engineering and AI engineering.
