# RBI Circulars Knowledge Agent

A governed Data + AI pipeline on Databricks that transforms public Reserve Bank of India (RBI) regulatory circulars into a lineage-tracked Medallion Lakehouse powering a citation-backed RAG assistant.

> **Status:** Active Development (Phase 0 — Corpus Collection & Architecture)

## Overview

Regulatory circulars are published as dense, unstructured PDFs that frequently amend or supersede earlier guidelines. This project treats Retrieval-Augmented Generation (RAG) as a **Data Engineering problem first**: ensuring clean text extraction, structured metadata enrichment, reproducible chunking, and end-to-end lineage from every generated answer back to its source PDF.

## Architecture

```text
RBI Website (Public PDFs)
   │  (Idempotent Python Downloader)
   ▼
Unity Catalog Volumes / Cloud Storage
   │  (Databricks Auto Loader)
   ▼
Bronze: rbi.bronze.raw_documents        ──► Immutable raw files + ingestion metadata
   │  (Lakeflow Pipeline + PDF Parsing)
   ▼
Silver: rbi.silver.parsed_pages         ──► Cleaned text, circular ID, date, topic + quarantine table
   │  (Section-Aware Chunking + Embeddings)
   ▼
Gold:   rbi.gold.document_chunks        ──► Retrieval-ready chunks + vector embeddings
   │  (Delta Sync)
   ▼
Databricks AI Search Index              ──► Hybrid search + metadata filtering
   │
   ▼
RAG Agent + MLflow Evaluation           ──► Citation-enforced answers + groundedness tracking

```

## Tech Stack

* **Platform & Governance:** Databricks, Unity Catalog (Volumes, Lineage, Tags)
* **Ingestion & Processing:** Python, Databricks Auto Loader, Lakeflow Declarative Pipelines, PySpark
* **AI & Retrieval:** Databricks AI Search (Vector Search), Foundation Model APIs, MLflow Tracing & Evaluation
* **Deployment:** Databricks Asset Bundles (DABs), GitHub Actions

## Repository Structure

```text
rbi-knowledge-agent/
├── downloader/        # Idempotent RBI circular scraper & manifest tracker
├── pipelines/         # Bronze, Silver, and Gold Lakeflow pipeline definitions
├── agent/             # RAG retrieval logic, citation prompts, and evaluation suite
├── bundles/           # Databricks Asset Bundles (DABs) configuration
├── docs/              # Architecture diagrams and chunking/evaluation notes
└── README.md

```

## Roadmap

* [x] Repository setup and initial architecture design
* [ ] **Phase 0:** Idempotent downloader and initial corpus (200–300 RBI circulars)
* [ ] **Phase 1–2:** Auto Loader Bronze ingestion and Silver PDF parsing with quarantine handling
* [ ] **Phase 3–4:** Gold chunking experiments, embeddings, and Delta-synced AI Search index
* [ ] **Phase 5–7:** Citation-enforced RAG agent, MLflow LLM-judge evaluation, and DABs CI/CD

## Author

**Aditya Kumar** — [GitHub](https://github.com/aditya-kr86) · [Portfolio](https://ankus.dev)
