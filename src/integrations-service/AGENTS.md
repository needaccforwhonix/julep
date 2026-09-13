# AGENTS.md - integrations-service

This directory provides adapters and routers for external service integrations.

Key Uses
- Bash commands:
  - cd integrations-service
  - source .venv/bin/activate
  - poe format
  - poe lint
  - poe test
  - poe check
- Core directories:
  - `integrations/` for integration modules and routers.
  - `tests/mocks/` for service mocks.
- Code style guidelines:
  - Follows root Python standards (async httpx clients, ruff formatting).
- Testing instructions:
  - Use pytest for integration tests.
  - Mock external services with fixtures in `tests/mocks/`.
- Repository etiquette:
  - Document external API versions and schema changes.
- Developer environment:
  - Set env vars in `.env` for service credentials.
- Unexpected behaviors:
  - Watch for rate limits; configure retry logic.

# Integrations Service Architecture

## Overview
The integrations-service is a FastAPI-based microservice that provides a unified API for executing various external integrations. It serves as a bridge between the Julep platform and third-party services, APIs, and tools.

## Key Components

### Core Framework
- `web.py` - FastAPI application setup with router registration
- `providers.py` - Registry of all available integration providers
- `models/base_models.py` - Core models defining provider structure
- `utils/execute_integration.py` - Unified execution framework for all integrations

### Provider Model
- `BaseProvider` - Core model defining integration interface
- `BaseProviderMethod` - Defines methods (operations) available on a provider
- `ProviderInfo` - Metadata about the integration (URL, docs, icon)
- Each provider has setup, arguments, methods, and outputs

### Integration Types
1. Web Services
   - `brave` - Brave search engine integration
   - `algolia` - Algolia search service
   - `wikipedia` - Wikipedia content retrieval
   - `arxiv` - arXiv research papers search

2. Browser/UI Automation
   - `browserbase` - Cloud browser infrastructure
   - `remote_browser` - Remote browser control via Playwright
   - `spider` - Web scraping/crawling

3. Media Processing
   - `ffmpeg` - Video/audio processing
   - `cloudinary` - Cloud media management
   - `llama_parse` - Document parsing
   - `unstructured` - Document parsing/extraction

4. Communications
   - `email` - Email sending capabilities
   - `mailgun` - Mailgun email service integration
   - `weather` - Weather information
   - `mcp` - Model Context Protocol client (stdio/http)

### API Structure
- `/execute/{provider}` - Execute default method for a provider
- `/execute/{provider}/{method}` - Execute specific method on a provider
- `/integrations` - List all available integrations
- `/integrations/{provider}` - Get provider details
- `/integrations/{provider}/tool` - Get provider as OpenAI tool format

## Integration Patterns
1. **Provider Registration**
   - Define in `providers.py` with setup, methods, arguments
   - Register in `available_providers` dictionary

2. **Method Implementation** 
   - Each provider has method implementations in `utils/integrations/`
   - Methods use `@beartype` for type validation and `@retry` for resilience
   - Async execution with consistent error handling
   - MCP specifics:
     - `mcp.list_tools` connects to the server and returns dynamic tool metadata
     - `mcp.call_tool` invokes a named MCP tool with JSON arguments
     - Supports `stdio` (via `command`/`args`) and `http` (via `http_url`/`http_headers`)


3. **Dynamic Loading**
   - Provider modules loaded using `importlib` based on provider name
   - Methods called via `getattr` to match the requested operation

4. **OpenAI Tool Conversion**
   - Integrations can be converted to OpenAI tool format
   - Function schemas automatically generated from Pydantic models

## Type Hierarchies
- `ExecutionSetup` - Union of all provider setup types
- `ExecutionArguments` - Union of all method argument types
- `ExecutionResponse` - Union of all possible response types

## Security Patterns
- Environment variables for sensitive configuration
- API keys not hardcoded (fallback to env vars)
- API key validation and service-appropriate authentication

## Error Handling
- Consistent error format via custom exception handlers
- Retry mechanisms with exponential backoff
- Structured error responses with `ExecutionError`

## Testing
- Mock implementations in `tests/mocks/`
- Provider execution tests in `test_provider_execution.py`
- Provider definition tests in `test_providers.py`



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
