# AGENTS.md - memory-store

This directory contains PostgreSQL and TimescaleDB schema definitions and migrations for the `memory-store` service.

Key Uses
- Bash commands:
  - cd memory-store
  - poe check
- Core directories:
  - `migrations/` for database schema changes.
- Code style guidelines:
  - SQL formatted to 96 chars per line.
  - Follow naming conventions for hypertables.
- Testing instructions:
  - Run `poe test` if tests exist.
  - Validate SQL with `poe check`.
- Repository etiquette:
  - Increment migration version per change.
- Developer environment:
  - Configure `DATABASE_URL` in `.env`.
- Unexpected behaviors:
  - TimescaleDB hypertable creation nuances.

# Memory Store

## Overview
Memory-store is Julep's PostgreSQL-based persistent storage layer for agents, sessions, tasks, and related data. It uses TimescaleDB with advanced vector search capabilities for document storage and retrieval.

## Architecture
- **Database**: TimescaleDB (PostgreSQL extension) with vector search capabilities
- **Vector Search**: Uses pgvector, vectorscale and OpenAI embeddings for semantic search
- **Migrations**: Uses golang-migrate for schema management
- **Hypertables**: Time-series optimized tables for transitions and execution data

## Key Components

### Core Data Models
- `developers`: Root entity for multi-tenancy
- `projects`: Organizational units for grouping related resources
- `users`: End-users who interact with agents
- `agents`: AI agent configurations with model settings and instructions
- `tools`: Functionality exposed to agents (API integrations, etc.)
- `tasks`: Workflow definitions for agent execution
- `workflows`: Step-by-step execution plans for tasks
- `sessions`: Conversation contexts for users and agents
- `executions`: Task execution instances
- `transitions`: State transitions in workflow execution (hypertable)
- `files`: Stored files for agent consumption
- `docs`: Knowledge base documents for agents with vector embeddings

### Search Capabilities
- **Vector Search**: Semantic similarity using OpenAI embeddings (1024 dimensions)
- **Text Search**: Full-text search with tsquery and trigram matching
- **Hybrid Search**: Combined vector and text search with configurable weights
- **Multiple Languages**: Support for various languages with specialized text configurations

### Schema Design Patterns
1. **Timescale Hypertables**: Time-partitioned tables for high-volume data
2. **Compound Keys**: (developer_id, entity_id) pattern for multi-tenancy
3. **JSON Metadata**: Flexible metadata fields as JSONB type
4. **Triggers**: Automatic timestamp and validation management
5. **Domain Validation**: Constraints and triggers enforce data integrity
6. **Deferred Constraints**: Handles circular references between tools and tasks

## Search Implementation
- **Text-based**: Uses tsvector/tsquery with custom language configurations and unaccent
- **Vector-based**: Uses pgvector with DiskANN indexing for ANN (Approximate Nearest Neighbor) search
- **Hybrid Search**: Distribution-Based Score Fusion (DBSF) for combining text and vector scores
- **Document Processing**: Recursive chunking with smart separators to handle large documents

## Optimization Features
- **GIN Indexes**: For JSONB metadata and full-text search
- **Trigram Indexes**: For fuzzy text matching
- **Compression**: For large text fields and hypertables
- **Partitioning**: Time-based and hash-based for transitions table
- **Continuous Views**: For derived data like execution status

## Technical Details
1. **Connection String**: `postgres://postgres:PASSWORD@0.0.0.0:5432/postgres?sslmode=disable`
2. **Text Processing**: Uses unaccent, pg_trgm, and language-specific dictionaries
3. **Vectorization**: Uses TimescaleDB's pgai vectorizer-worker service
4. **Migration Path**: Sequential migrations for incremental schema updates
5. **State Machine**: Strict transition validation with defined state flows

## Docker Components
- `memory-store`: TimescaleDB container with vector extensions
- `vectorizer-worker`: Processes document embedding generation
- `migration`: Applies DB schema migrations

## Migration Patterns
- Migration numbers (000001 to 000032+) represent sequential schema evolution
- Each migration has reversible up/down scripts for safe deployments
- Progressive enhancement pattern with feature flags and backward compatibility



## 🛡️ Strict Embedding Separation, Zero-Fallback Law & 24/7 Dual-GPU Invariant
- **Reference**: 

### 1. Das Absolute Fallback-Verbot (Zero-Fallback Law)
Unter keinen Umständen, zu keinem Zeitpunkt und aus keinem Grund darf ein Fallback zwischen verschiedenen Embedding-Modellen stattfinden.
* **Geltende Aktion:** Fällt ein Embedding-Modell aus oder ist überlastet, MUSS die Operation sofort hart fehlschlagen () oder die Payload transaktional in einer Queue (NATS/SQLite) verharren, bis das exakte Modell bereit ist.
* **Verboten:** Kein stiller oder dynamischer Modellwechsel (weder Jina -> Gemma noch umgekehrt).

### 2. Warum ein Embedding-Fallback mathematisch & informationstheoretisch unmöglich ist
* **Topologische Inkompatibilität heterogener Vektorräume (Non-Isomorphism):**
  Jedes Modell 	heta: \mathcal{X} 	o \mathbb{R}^D$ projiziert Text in eine spezifische, gelernte Riemannsche Mannigfaltigkeit. Jina v5 (=256$) und EmbeddingGemma (=768$) spannen zwei völlig inkompatible geometrische Räume auf. Die Basisvektoren der semantischen Achsen sind ohne explizite Procrustes-Transformation nicht ausgerichtet.
* **Kollaps der Kosinus-Ähnlichkeit ($	ext{sim} pprox 0$):**
  Wird eine Suchanfrage mit Modell $ berechnet ( = f_B(q)$), während der Dokumentenkorpus mit Modell $ indiziert wurde ( = f_A(d)$), verhält sich das Skalarprodukt mathematisch wie das zweier rein zufälliger Vektoren auf einer hochdimensionalen Einheitssphäre:
  86306\mathbb{E}[	ext{sim}(u, v)] = 0 \quad 	ext{mit Varianz} \quad \sigma^2 = rac{1}{D}86306
  Der Nearest-Neighbor-Algorithmus (HNSW/k-NN) liefert stochastisches Rauschen. Das RAG-System erhält völlig falsche oder irrelevante Kontexte.
* **Irreversible Index-Vergiftung (Index Poisoning):**
  Wird auch nur ein einziger Vektor von Modell $ als 'Fallback' in den Index von Modell $ geschrieben, verunreinigt er die Distanzgraphen und Clusterzentren dauerhaft.
* **Das Gesetz des Fail-Fast:**
  Ein Ausfall muss hart abbrechen ().

### 3. Duale 24/7 Erfassungspflicht (GPU-Only)
* **GPU-Only Mandat:** Es läuft absolut nichts auf der CPU — GPU ONLY (NVIDIA GB10 CUDA) für ausnahmslos jedes Embedding-Modell.
* **24/7 Parallelität:** Sowohl  (256D, ~4,1 GB VRAM) als auch  (768D, ~1,2 GB VRAM) laufen dauerhaft 24/7 im VRAM (Summe ~5,3 GB VRAM).
* **Duale Erfassung:** Jeder zu indizierende Text/Chunk wird immer von beiden Modellen parallel eingebettet und getrennt persistiert.

### 4. Idioten- & Failsafe-Sicherung auf Datenbankebene
* **SQLite Schema CHECK-Constraints:**
   und  erzwingen atomare Abbrüche auf Engine-Ebene bei Modell-Mismatches.
* **Qdrant Collection Constraints:**
  Strikte Trennung in separate Collections ( vs ) mit fixierter Vektordimension.


## ⚡ High-Quality Systems Programming Languages Priority (No-Python Policy)
- **Reference**: `/home/m1st/.agents/rules/RULE_High_Quality_Systems_Programming_Languages.md`
- **Rule**:
  1. **Bevorzugte Sprachen:** High Quality **Golang (Go), Rust, C++, Zig, PowerShell, C** sind IMMER und AUSNAHMSLOS die bevorzugten Programmiersprachen.
  2. **Kein Python:** Python ist für neue Daemons, Watcher, Automatisierungen, APIs, CLI-Tools und Dienste strikt untersagt (GIL-Bottlenecks, Dependency-Drift, Speicherineffizienz).
  3. **Natives Systems-Engineering:** Alle Hintergrunddienste, Caching-Ebenen und Task-Runner müssen als native, speichersichere und nebenläufige Binaries kompiliert werden.
