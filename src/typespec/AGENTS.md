# AGENTS.md - typespec

This directory contains TypeSpec definitions for APIs and code generation.

Key Uses
- Bash commands:
  - cd typespec
  - poe codegen
- Core directories:
  - `agents/`, `tasks/`, `tools/`, `sessions/`, etc. define domain models.
- Code style guidelines:
  - Use discriminated unions with `kind_` property.
  - Apply mixins (HasId, HasTimestamps, HasMetadata) consistently.
- Testing instructions:
  - Validate specs: `tsp compile`
  - Regenerate OpenAPI models: `bash scripts/generate_openapi_code.sh`
- Repository etiquette:
  - Do NOT edit generated code in `autogen/`.
- Developer environment:
  - Ensure `@typespec/openapi3` plugin is installed.
- Unexpected behaviors:
  - Alias conflicts (e.g., `if_`) require manual resolution.

# TypeSpec Architecture Documentation

## Overview
TypeSpec is a structured language for defining API contracts that serves as the source of truth for the Julep API. It generates OpenAPI specifications which are used to create client SDKs, validate implementations, and generate server-side models.

## Core Structure
- TypeSpec definitions organized by domain resources
- Each domain has `models.tsp`, `endpoints.tsp`, and `main.tsp`
- Common components for reuse across domains
- Generates OpenAPI 3.0 YAML specifications

## Domain Resources
- **projects**: Organizational units for grouping related resources
- **agents**: AI agent definitions with instructions and configuration
- **tasks**: Workflow definitions with steps, conditionals, and tool integration
- **tools**: Capabilities that agents can use (functions, integrations, system resources)
- **sessions**: Conversation containers with context management
- **entries**: Message structure and history tracking
- **executions**: Task execution state tracking with transitions
- **docs**: Document storage and retrieval with vector search
- **files**: File storage and management
- **users**: User management and authentication
- **chat**: Interaction flow and model parameters

## Step Types
- **Tool-based**: ToolCallStep, PromptStep, EvaluateStep
- **Flow control**: IfElseStep, SwitchStep, ParallelStep, ForeachStep, MapReduceStep
- **Data manipulation**: GetStep, SetStep, LogStep
- **Terminal**: ReturnStep, ErrorStep, WaitForInputStep

## Scalar Types
- **Identifiers**: uuid, canonicalName, displayName, validPythonIdentifier
- **Expressions**: PyExpression (SimpleEval-compatible), JinjaTemplate
- **Pagination**: limit, offset, sortBy, sortDirection
- **Content**: mimeType, yaml, json, eventStream

## Tool Integrations
- **Search/Knowledge**: Wikipedia, Brave, arXiv, Algolia
- **Web Browsing**: BrowserBase, Spider, RemoteBrowser
- **Media Processing**: FFmpeg, Cloudinary, Unstructured, LlamaParse
- **Communication**: Email, Weather
- **System Tools**: Anthropic specialized tools (computer, text_editor, bash)

## API Patterns
- RESTful resource endpoints with consistent CRUD operations
- Parent-child resource relationships
- Discriminated union types with `kind_` property
- Rich expression support with Python evaluation
- Streaming responses for real-time interactions
- Authentication via API keys

## Integration Points
- Sessions contain Entries (conversation history)
- Chat uses Session context
- Executions run Tasks
- Tasks use Tools for capabilities
- Agents define available Tasks and Tools

## Code Generation Pipeline
1. TypeSpec definitions (.tsp files)
2. TypeSpec compiler (`tsp compile`)
3. OpenAPI specification (YAML)
4. Pydantic models via datamodel-codegen
5. Post-processing fixes
6. Schema extraction for specific models

## Key Concepts
- Discriminated unions for type safety
- Expression language for dynamic behavior
- Parent-child resource hierarchies
- Common mixins (HasId, HasTimestamps, HasMetadata)
- Tool composability for flexible agent capabilities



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
