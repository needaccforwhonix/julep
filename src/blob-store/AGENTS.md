# AGENTS.md - blob-store

This directory contains the blob storage service configuration using SeaweedFS for S3-compatible object storage.

Key Uses
- Bash commands:
  - cd blob-store
  - docker-compose up seaweedfs
  - docker-compose -f docker-compose-ha.yml up  # High availability mode
- Core files:
  - `docker-compose.yml` for single-instance deployment
  - `docker-compose-ha.yml` for high-availability deployment
  - `entrypoint.sh` for container initialization
  - `s3.json.template` for S3 API configuration
- Configuration guidelines:
  - Set `S3_ACCESS_KEY` and `S3_SECRET_KEY` environment variables
  - Use `DEBUG=true` for troubleshooting (prints config in logs)
- Testing instructions:
  - Health check: `curl http://localhost:9333/cluster/healthz`
  - S3 API test: `curl http://localhost:8333/`
- Repository etiquette:
  - Don't commit actual S3 credentials to version control
- Developer environment:
  - Requires Docker and Docker Compose
- Unexpected behaviors:
  - SeaweedFS data persists in named Docker volume `seaweedfs_data`

# Blob Store Service

## Overview
The blob-store service provides S3-compatible object storage using SeaweedFS, serving as the file storage backend for the Julep platform. It handles file uploads, downloads, and storage for agents, tasks, and user content.

## Architecture
- **Storage Engine**: SeaweedFS distributed file system
- **API Interface**: S3-compatible REST API
- **Data Persistence**: Docker volume-backed storage
- **Deployment**: Containerized with Docker Compose

## Key Components

### SeaweedFS Services
- **Master**: Cluster coordination and metadata (port 9333)
- **Volume**: Data storage and replication (port 28080) 
- **Filer**: File system interface (port 8888)
- **S3 Gateway**: S3-compatible API (port 8333)

### Configuration Files
- `s3.json.template`: S3 API configuration template
- `entrypoint.sh`: Container startup script with validation
- `docker-compose.yml`: Single-instance deployment
- `docker-compose-ha.yml`: High-availability deployment

## Storage Features
- S3-compatible API for seamless integration
- Distributed storage with automatic replication
- Horizontal scaling support
- Built-in data integrity and consistency
- Metrics endpoint for monitoring (port 9321)

## Environment Variables
- `S3_ACCESS_KEY`: S3 API access key (required)
- `S3_SECRET_KEY`: S3 API secret key (required)
- `DEBUG`: Enable debug logging (optional, default: false)
- `TAG`: Docker image tag (optional, default: dev)

## API Endpoints
- `http://localhost:8333/`: S3-compatible API
- `http://localhost:9333/cluster/healthz`: Health check
- `http://localhost:8888/`: Filer web interface
- `http://localhost:9321/metrics`: Prometheus metrics

## Deployment Modes
1. **Single Instance**: Basic deployment for development
2. **High Availability**: Multi-node deployment for production
3. **External Volume**: Persistent data storage across container restarts

## Integration Points
- Used by `agents-api` for file storage via S3 client
- Integrates with file upload/download endpoints
- Supports large payload storage for Temporal workflows
- Provides persistent storage for agent knowledge bases

## Monitoring
- Health checks via HTTP endpoints
- Prometheus metrics for storage and performance monitoring
- Docker container health checks with automatic restart
- Volume usage and replication status monitoring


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
