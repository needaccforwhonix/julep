# AGENTS.md - analytics

This directory contains the Metabase analytics service for the Julep platform.

Key Uses
- Bash commands:
  - cd analytics
  - docker compose up analytics
  - docker buildx bake analytics
- Core files:
  - `docker-compose.yml` for service deployment
  - `Dockerfile` for Metabase container
  - `README.md` for detailed documentation
- Configuration guidelines:
  - Set `MEMORY_STORE_PASSWORD` for database access
  - Configure `JULEP_HOST` for proper URL generation
  - Uses same PostgreSQL instance as agents-api
- Testing instructions:
  - Health check: `curl http://localhost:3001/api/health`
  - Access dashboard: `http://localhost:3001` or `https://<host>/analytics`
- Repository etiquette:
  - Don't commit Metabase database files
  - Keep sensitive configuration in environment variables
- Developer environment:
  - Requires Docker and Docker Compose
  - Connects to memory-store PostgreSQL service
- Unexpected behaviors:
  - First run shows setup wizard (this is normal)
  - Metabase creates its own database for metadata

# Analytics Service

## Overview
The analytics service provides business intelligence capabilities using Metabase, allowing users to create dashboards, run queries, and analyze data from the Julep platform's PostgreSQL database.

## Architecture
- **Analytics Engine**: Metabase (open-source BI tool)
- **Database**: Shared PostgreSQL instance with agents-api
- **Routing**: Exposed via Traefik at `/analytics` path
- **Authentication**: Metabase's built-in user management

## Key Components

### Metabase Configuration
- **Application Database**: Stores Metabase metadata in PostgreSQL
- **Data Source**: Connects to Julep's main PostgreSQL database
- **Site URL**: Configured for proper link generation
- **SSL**: Handled by Traefik gateway

### Environment Variables
- `MEMORY_STORE_PASSWORD`: PostgreSQL password
- `JULEP_HOST`: Host domain for URL configuration
- `TAG`: Docker image tag for versioning

## Integration Points
- **PostgreSQL**: Direct connection to memory-store service
- **Traefik Gateway**: Reverse proxy with SSL termination
- **Docker Network**: Shares julep-network with other services

## Security Features
- User authentication via Metabase
- SSL/TLS via Traefik
- Database credentials in environment variables
- Network isolation via Docker

## Development Workflow
1. Build image: `docker buildx bake analytics`
2. Deploy service: `docker compose up -d analytics`
3. Access dashboard: Navigate to `/analytics`
4. Complete setup wizard on first run
5. Connect to Julep database

## Monitoring
- Health endpoint at `/api/health`
- Container health checks every 30s
- Logs available via Docker

## AIDEV-NOTE: Metabase service for Julep analytics and reporting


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
