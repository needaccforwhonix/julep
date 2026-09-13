# AGENTS.md - agents-api

This directory hosts the `agents-api` FastAPI service and Temporal workflows for agent definitions and task execution.

Key Uses
- Bash commands:
  - cd agents-api
  - source .venv/bin/activate
  - poe format
  - poe lint
  - poe typecheck
  - ty check [PATH]…           # Extremely fast Python type checker (default: project root)
  - ty server                  # Start the ty language server for editor integration
  - ty version                 # Display ty's version
  - poe test
  - poe check
  - bash scripts/generate_openapi_code.sh
- Core files and utilities:
  - `agents_api/` contains routers, activities, workflows.
  - `agents_api/common/` for exceptions, protocol, and utils.
- Code style guidelines:
  - Follows root `AGENTS.md` Python standards (FastAPI, async/await, ruff formatting).
- Testing instructions:
  - Tests live under `agents-api/tests/` using `ward`.
  - Run specific tests: `poe test --search "pattern" --fail-limit 1`.
- Repository etiquette:
  - Tag AI-generated commits with `[AI]`.
- Developer environment:
  - Ensure `PYTHONPATH=$PWD` and correct CWD in `agents-api/`.
- Unexpected behaviors:
  - Remember to regenerate autogen code after TypeSpec changes.

# Julep Agents API

## Service Overview
- FastAPI-based service for orchestrating agent workflows 
- Handles tasks, executions, sessions, and tools
- Temporal-based workflow engine for task execution
- PostgreSQL for data storage
- S3 for remote object storage

## Architecture
- REST API (defined in routers/)
- Database queries (queries/)
- Workflow definitions (workflows/)
- Task activities (activities/)
- Background worker processing (worker/)
- Common utilities and protocol definitions (common/)
- Dependencies for authentication and middleware (dependencies/)
- Recursive summarization for message history (rec_sum/)
- Metrics collection and monitoring (metrics/)

## Key Concepts
- Projects: Organizational units for grouping related resources
- Tasks: Workflow specifications with steps and tools
- Executions: Running instances of tasks
- Sessions: User interaction contexts
- Agents: LLM-based interfaces for users
- Tools: Integrations and capabilities usable by agents

## Runtime Flow
- User defines tasks with step definitions
- Task execution creates workflow in Temporal
- Activities run individual steps (prompt, tool calls, etc.)
- Transitions track execution state
- Results stored in database, retrievable via API

## Expression Evaluation
- Task steps use Python expressions for logic/data flow
- Expressions prefixed with '$' executed in sandbox
- Backward compatibility: '{{variable}}' → '${variable}'
- Input context: '_' holds current input, 'inputs' and 'outputs' for history

## Validation
- Expression validation checks syntax, undefined names, unsafe operations
- Task validation checks all expressions in workflow steps
- Security: Sandbox with limited function/module access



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
