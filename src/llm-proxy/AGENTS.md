# AGENTS.md - llm-proxy

This directory contains the LLM proxy service using LiteLLM for unified model access.

Key Uses
- Bash commands:
  - cd llm-proxy
  - docker-compose --profile self-hosted-db up  # With local database
  - docker-compose --profile managed-db up      # With external database
- Core files:
  - `docker-compose.yml` for service deployment
  - `litellm-config.yaml` for model configuration
  - `.keys/` directory for API key files (gitignored)
- Configuration guidelines:
  - Set API keys for each model provider via environment variables
  - Configure `LITELLM_MASTER_KEY` for proxy authentication
  - Set database and Redis URLs for persistence and caching
- Testing instructions:
  - Health check: `curl http://localhost:4000/health`
  - Model list: `curl http://localhost:4000/models`
  - Chat completion: `curl -X POST http://localhost:4000/chat/completions`
- Repository etiquette:
  - Don't commit API keys or secrets to version control
  - Store keys in `.keys/` directory or environment variables
- Developer environment:
  - Requires Docker and Docker Compose
  - Optional: PostgreSQL and Redis services
- Unexpected behaviors:
  - Model routing uses simple-shuffle strategy
  - Caching enabled by default with Redis backend

# LLM Proxy Service

## Overview
The LLM proxy service provides unified access to multiple Large Language Model providers through a single OpenAI-compatible API using LiteLLM. It handles model routing, caching, rate limiting, and request/response transformation.

## Architecture
- **Proxy Engine**: LiteLLM with OpenAI-compatible API
- **Model Router**: Load balancing across multiple providers
- **Caching Layer**: Redis-based response caching
- **Database**: PostgreSQL for logging and analytics
- **Workers**: Multi-worker deployment for performance

## Key Components

### LiteLLM Configuration
- **Model List**: Centralized model definitions and routing
- **Router Settings**: Load balancing and fallback strategies
- **Cache Settings**: Redis configuration for response caching
- **General Settings**: Authentication and database configuration

### Supported Providers
1. **OpenAI**: GPT-4, GPT-4 Turbo, GPT-4o, o1, o3 models
2. **Anthropic**: Claude 3.5 Sonnet, Claude 3 Opus/Sonnet/Haiku
3. **Google**: Gemini 1.5 Pro, Gemini 2.0 Flash, Gemini 2.5 Pro Preview
4. **Groq**: Llama 3.1 70B/8B models
5. **OpenRouter**: Mistral, Qwen, DeepSeek, Meta Llama models
6. **Cerebras**: Llama 3.1/3.3/4 Scout models
7. **Voyage**: Embedding models
8. **Local Models**: Text embeddings inference service

### Model Categories
- **Paid Models**: Premium models requiring API keys and billing
- **Free Models**: Models with free tiers or no cost
- **Embedding Models**: Text embedding and vector generation

## Environment Variables
- `LITELLM_MASTER_KEY`: Master authentication key for the proxy
- `DATABASE_URL`: PostgreSQL connection string for logging
- `REDIS_URL`: Redis connection string for caching
- **Provider API Keys**:
  - `OPENAI_API_KEY`
  - `ANTHROPIC_API_KEY`
  - `GEMINI_API_KEY`
  - `GROQ_API_KEY`
  - `OPENROUTER_API_KEY`
  - `VOYAGE_API_KEY`
  - `CEREBRAS_API_KEY`
  - And others for additional providers

## Deployment Profiles
1. **Self-hosted DB**: Complete local deployment with PostgreSQL and Redis
2. **Managed DB**: Use external database and Redis services
3. **Development**: File watching for configuration hot reload

## API Features
- **OpenAI Compatibility**: Drop-in replacement for OpenAI API
- **Model Routing**: Automatic selection and load balancing
- **Response Caching**: Redis-based caching with configurable TTL
- **Request Logging**: Comprehensive logging to database
- **Error Handling**: Automatic retries and fallback routing
- **Rate Limiting**: Per-user and per-model rate limits

### Router Configuration
- **Strategy**: Simple shuffle for load distribution
- **Retries**: 3 attempts with exponential backoff
- **Fallback**: Automatic failover to alternative models
- **Health Checks**: Model availability monitoring

### Caching System
- **Backend**: Redis with namespace separation
- **Key Strategy**: Request content and parameters
- **TTL**: Configurable cache expiration
- **Namespace**: `litellm_caching` for organization

## Performance Features
- **Multi-worker**: 8 workers for concurrent request handling
- **Connection Pooling**: Database and Redis connection reuse
- **Async Processing**: Non-blocking request handling
- **Resource Limits**: Memory and CPU constraints

## Monitoring & Observability
- Health check endpoints for service monitoring
- Request/response logging to PostgreSQL
- Performance metrics and analytics
- Model usage tracking and billing
- Error rates and latency monitoring

## Integration Points
- **Agents API**: Primary consumer for model requests
- **Chat Service**: Real-time conversation handling
- **Task Execution**: Model calls during workflow steps
- **Embedding Service**: Vector generation for document search

## Security Features
- Master key authentication for API access
- Per-user API key management
- Request validation and sanitization
- Rate limiting and abuse prevention
- Audit logging for compliance

## Development Tools
- Configuration hot reload during development
- Debug logging for troubleshooting
- Model testing endpoints
- Performance profiling capabilities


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
