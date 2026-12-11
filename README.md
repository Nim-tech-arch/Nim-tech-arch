<div align="center">

# Nimrode Ainga

### Python Backend Engineer · Data Engineer · GTM Engineer · Founder, Ainga Data Labs

**I build backend systems, data pipelines, and revenue intelligence workflows that turn fragmented external information into reliable data and actionable business opportunities.**

[Website](https://aingadatalabs.com) · [GitHub](https://github.com/Nim-tech-arch) · [ADL GitHub](https://github.com/aingadatalabs) · [Email](mailto:hello@aingadatalabs.com)

[![Backend Engineering](https://img.shields.io/badge/FOCUS-Python%20Backend-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/Nim-tech-arch)
[![Data Engineering](https://img.shields.io/badge/FOCUS-Data%20Engineering-2563EB?style=for-the-badge)](https://github.com/Nim-tech-arch)
[![GTM Engineering](https://img.shields.io/badge/FOCUS-GTM%20Engineering-7C3AED?style=for-the-badge)](https://github.com/aingadatalabs)
[![Founder](https://img.shields.io/badge/FOUNDER-Ainga%20Data%20Labs-111827?style=for-the-badge)](https://aingadatalabs.com)

</div>

---

## About

I am a **Backend, Data, and GTM Engineer** with five years of experience across backend development, data engineering, automation, software quality, API integration, and hands-on B2B go-to-market infrastructure.

I build dependable systems for collecting, validating, transforming, enriching, storing, and serving data. I also apply those systems to commercial workflows: discovering target accounts, detecting business signals, enriching company records, qualifying prospects against ideal customer profiles (ICPs), and preparing actionable intelligence for outreach.

My work connects three disciplines:

- **Backend Engineering:** APIs, integrations, event-driven services, and reliable application components.
- **Data Engineering:** ingestion, transformation, validation, enrichment, storage, and data quality.
- **GTM Engineering:** prospect discovery, market intelligence, buying-signal detection, ICP qualification, account prioritization, and revenue workflow automation.

**External Sources → Ingestion → Validation → Normalization → Enrichment → ICP Qualification → Intelligence Delivery → GTM Workflows**

My core technical toolkit includes Python, SQL, FastAPI, PostgreSQL, DuckDB, Docker, Linux, automated testing, and data formats such as JSONL and Apache Parquet. I also build supporting interfaces with React and TypeScript when a project requires a user-facing layer.

I am the founder of **Ainga Data Labs (ADL)**, where I build data infrastructure and intelligence systems for B2B market research, prospect intelligence, and revenue operations. My work spans both engineering the underlying systems and applying their outputs to real GTM workflows.

> **Engineering principle:** Don't collect data without a clear purpose for using it.

---

## What I Work On

| Area | Focus |
|---|---|
| **Backend Engineering** | Python services, FastAPI, REST APIs, request validation, webhooks, integrations, health checks |
| **Data Engineering** | ETL/ELT workflows, ingestion, transformation, normalization, enrichment, incremental processing |
| **GTM Engineering & Revenue Intelligence** | Prospect and account discovery, company research, hiring/funding/expansion signals, multi-source enrichment, ICP scoring, account qualification, segmentation, and outbound data preparation |
| **Data Quality** | Schema validation, deduplication, entity resolution, testing, data integrity |
| **Web Data Acquisition** | API-based collection, HTML extraction, Playwright, Selenium, browser automation |
| **Data Storage & Modeling** | PostgreSQL, DuckDB, SQLite, JSONL, CSV, Parquet, Bronze/Silver/Gold organization |
| **Workflow Reliability** | Checkpoints, retries, exponential backoff, idempotency, structured logging, recovery |
| **Frontend Integration** | React, TypeScript, JavaScript, Vite, Tailwind CSS |
| **Engineering Quality & Delivery** | pytest, unittest, Mypy, Flake8, Bandit, Docker, Linux, GitHub Actions, CI/CD |

---

## Featured Projects

### 1. ADL-SignalForge — Revenue Intelligence & Lead Operations

**Python · FastAPI · DuckDB · PostgreSQL · Parquet · JSONL**

[Repository](https://github.com/aingadatalabs/ADL-SignalForge)

ADL-SignalForge is a modular B2B intelligence pipeline built to discover organizations, collect company information and business signals, normalize and enrich records, qualify accounts against defined ideal customer profiles (ICPs), and prepare structured outputs for downstream sales and agency workflows.

**Core engineering work**
- Built modular ingestion and processing stages for collecting company and market intelligence from external sources.
- Implemented normalization, deduplication, and organization-level entity resolution.
- Developed enrichment and configurable ICP qualification/scoring workflows.
- Structured data processing and storage with DuckDB, PostgreSQL, JSONL, and Parquet.
- Added incremental execution patterns, checkpoints, validation, and operational safeguards.
- Developed FastAPI components and health checks to support internal workflows and downstream data access.
- Organized shared pipeline capabilities so different campaigns can use distinct target-account criteria.
- Connected engineering outputs to practical GTM workflows, including target-account research, segmentation, prioritization, and founder-level prospecting.
- Designed the pipeline around commercial use cases rather than data collection in isolation.

**Recent implementation: YC company intelligence**
- Processed a dataset of **843 YC companies** through the qualification workflow.
- Identified **101 qualified companies** in the current target segment: 55 Tier 1 and 46 Tier 2.
- Expanded the qualified company set into **213 founder-level outreach records** for targeted research and prospecting.
- Used the resulting dataset to support signal-led account selection and personalized founder outreach.

The counts above describe a project dataset snapshot, not a claim about the total YC company population.

---

### 2. ADL Intelligence Listener — Event-Driven Signal Ingestion

**Python · REST APIs · Webhooks · Event-Driven Processing**

An integration component designed to receive external updates, validate and normalize event payloads, and route structured business signals into ADL's downstream intelligence workflows.

**Engineering focus**
- Webhook and API-based event ingestion.
- Payload validation and normalization.
- Structured error handling.
- Routing signals into enrichment and account-qualification stages.
- Reusable integration components for connecting additional data sources.

---

### 3. SSIP — Shopify Intelligence Pipeline

**Python · Pandas · FastAPI · Docker · Parquet · Webhooks**

[Repository](https://github.com/Nim-tech-arch/Shopify-Intelligence-Pipeline)

A multi-store data pipeline for collecting, processing, and organizing Shopify store and product information for downstream analysis.

**Engineering focus**
- Multi-source ingestion and structured data processing.
- Store-aware processing and separation of store datasets.
- Snapshot tracking and change detection across ingestion runs.
- Data normalization and layered Silver/Gold transformations.
- Webhook handling and API delivery.
- Retries, idempotency, delivery logs, and endpoint health checks.

---

### 4. HIP — Housing Intelligence Pipeline

**Python · Playwright · Selenium · JSONL · Parquet**

[Repository](https://github.com/Nim-tech-arch/Housing-Intelligence-Pipeline)

A multi-source property-data collection system covering dynamic listing platforms including Property24, PigiaMe, and BuyRentKenya.

**Engineering focus**
- Browser automation and extraction from dynamic web pages.
- Configurable collection and checkpoint-based incremental runs.
- Normalization and deduplication of property records.
- Caching, retries, and backoff to improve collection reliability.
- Structured JSONL and Parquet outputs.
- Bronze, Silver, and Gold data organization for downstream use.

---

## Professional Experience

### Founder & Backend / Data Engineer — Ainga Data Labs (ADL)
**2026 – Present**

Building Python-based backend services, data pipelines, and revenue intelligence products for B2B go-to-market workflows.

- Design modular backend components and FastAPI services.
- Build asynchronous ingestion workflows using Python `asyncio` and HTTPX.
- Integrate external APIs and web-based data sources.
- Develop normalization, deduplication, entity-resolution, enrichment, and qualification workflows.
- Manage structured and analytical data with PostgreSQL, DuckDB, JSONL, and Parquet.
- Implement incremental processing, checkpoints, retries, idempotency, validation, and structured logging.
- Maintain Docker/Linux development environments, GitHub repositories, and CI workflows.
- Integrate backend services with React and TypeScript interfaces where required.
- Translate commercial targeting requirements into data collection, enrichment, qualification, and prioritization workflows.
- Support signal-driven prospect research and outbound campaigns by turning company activity and market information into structured account intelligence.
- Develop reusable intelligence workflows for agency and B2B use cases.

### Certified Technical Engineer — micro1
**2025 – Present**

Contribute to technical evaluation and software-quality workflows involving Python applications, backend systems, data-processing logic, and AI-generated code.

- Review Python code and backend implementations for correctness, readability, and maintainability.
- Evaluate data-processing workflows, API implementations, and transformation logic.
- Examine application architecture, data structures, and schema definitions.
- Assess asynchronous Python implementations and error-handling behavior.
- Develop and review tests covering normal execution, edge cases, invalid inputs, and unexpected behavior.
- Identify logical errors, insecure patterns, missing validation, and weaknesses in AI-generated code.
- Provide structured technical feedback on implementation quality and reliability.

### Software QA, Automation & Data Engineer — Compassion International
**2022 – 2025**

Worked across software quality assurance, Python automation, data validation, and application integration.

- Developed Python automation scripts for data validation and repeatable testing.
- Built JSON/YAML validation routines for required fields, data types, and schema consistency.
- Created API, integration, and regression checks.
- Used pytest and Selenium-based browser automation to verify application behavior.
- Investigated defects, data discrepancies, and unexpected API behavior.
- Worked with Linux and Docker-based environments.
- Supported CI workflows and applied Bandit, Mypy, and Flake8 for code-quality checks.

---

## Technical Stack

### Languages & Data Processing
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

Python libraries and tools: `asyncio`, `httpx`, Pandas, Polars, NumPy, Pydantic.

### Backend & APIs
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![REST](https://img.shields.io/badge/REST%20APIs-2563EB?style=flat-square)
![Webhooks](https://img.shields.io/badge/Webhooks-555555?style=flat-square)

### Databases & Storage
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Parquet](https://img.shields.io/badge/Apache%20Parquet-808080?style=flat-square)

Also: JSON, JSONL, CSV, relational schema design, indexing, data normalization, and analytical storage.

### GTM Engineering & Revenue Intelligence

Capabilities include company and account discovery, market research automation, hiring/funding/expansion signal detection, multi-source company enrichment, entity resolution, ICP scoring, account segmentation, buying-readiness assessment, and structured prospect-data delivery.

### Data Acquisition & Automation
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)

### Frontend
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

### Infrastructure & Quality
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

Also: `unittest`, Mypy, Flake8, Bandit, CI/CD, Cloudflare DNS, SPF, and DKIM.

---

## Engineering Principles

I approach engineering as the design of systems that need to remain understandable and dependable as inputs, integrations, and requirements change.

- **Reliability:** bounded retries, timeouts, idempotency, checkpoints, and recoverable processing.
- **Data quality:** validation, normalization, deduplication, entity resolution, and provenance awareness.
- **Clear architecture:** separation of ingestion, processing, persistence, APIs, and interfaces.
- **Maintainability:** modular code, typing, tests, and useful documentation.
- **Operational visibility:** structured logs, health checks, and actionable error handling.
- **Business relevance:** data collection and processing should serve a defined analytical or operational need.
- **GTM alignment:** intelligence should help answer who to target, why now, and what evidence supports prioritizing an account.

---

## Education & Certifications

- **B.Sc. in Software Development & Automation Engineering** — 2017–2021
- **Certified Technical Program Support** — micro1, May 2026
- **ICDL Profile Certificate** — ICDL Africa, May 2026

---

## Connect

- **Website:** [aingadatalabs.com](https://aingadatalabs.com)
- **Personal GitHub:** [github.com/Nim-tech-arch](https://github.com/Nim-tech-arch)
- **ADL GitHub:** [github.com/aingadatalabs](https://github.com/aingadatalabs)
- **Email:** [hello@aingadatalabs.com](mailto:hello@aingadatalabs.com)
- **Location / work preference:** East Africa (EAT, UTC+3) · Remote and distributed teams

<div align="center">

**Backend Engineering · Data Engineering · GTM Engineering**

*Building reliable systems that turn fragmented data into actionable intelligence and revenue opportunities.*

</div>
