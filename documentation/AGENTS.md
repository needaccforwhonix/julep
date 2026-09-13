# AGENTS.md - documentation

This directory contains the project documentation, guides, cookbooks, and asset files.

Key Uses
- Bash commands:
  - (No build commands; docs are static markdown.)
- Core directories:
  - `concepts/`, `guides/`, `cookbooks/`, `tutorials/`, `assets/`.
- Style guidelines:
  - Markdown formatted for readability; wrap at 96 chars.
  - Use Google-style code blocks with language tags.
- Testing instructions:
  - Manually verify links and code samples.
- Repository etiquette:
  - Update `CHANGELOG.md` and navigation `SUMMARY.md` for doc changes.
- Developer environment:
  - Preview docs using any local static site generator if desired.
- Unexpected behaviors:
  - Ensure images in `assets/` render correctly in all output formats.

# Julep Documentation Structure

## Core Purpose
- Julep: Platform for building AI agents with memory, context retention, and complex task execution
- Main Components: Agents, Tasks, Sessions, Tools, Documents, Users
- Architecture: Client-side SDK + Server-side execution engine + Integrations system

## Key System Concepts

### Projects
- Definition: Organizational units for grouping related resources
- Components: Canonical name, display name, metadata
- Use: Organize agents, users, and files into logical groups
- Features: Default project for compatibility, future API key/billing segmentation

### Agents
- Definition: Configured LLM instances with specific personas and capabilities
- Components: Instructions, metadata, tools, docs
- Configuration: Name, model, system template, default settings, project
- Use: Power sessions and tasks as conversational or autonomous entities

### Tasks
- Definition: Multi-step workflows (similar to GitHub Actions)
- Step Types: Prompt, Evaluate, Tool Call, If-else, Foreach, Map-reduce, etc.
- Execution: Run by agents, maintain state, handle complex logic
- Input/Output: Schema-validated, supports Python expressions with $ syntax

### Sessions
- Definition: Stateful conversation contexts between users and agents
- Use: Real-time interaction, history tracking, continuous dialogue
- Features: Pausing, resuming, maintaining context across interactions

### Tools
- Types:
  - User-defined functions: Custom functions requiring client execution
  - System tools: Built-in operations for accessing Julep APIs
  - Integration tools: Pre-built connectors to external services
  - API Call tools: Direct HTTP requests to external endpoints
- Integration Categories: Communication, Search, Media processing, Web automation

### Technical Architecture
- API Layer: RESTful endpoints, authentication, rate limiting
- Task Engine: Distributed processing, state management, parallel execution
- Document Store: Vector database for semantic search, document indexing
- Security: API key auth, data encryption, access controls

## Documentation Navigation
- Introduction: Basic concepts, installation, quickstart
- Core Concepts: Detailed explanations of each main component
- Tutorials: Practical examples and walkthroughs
- Advanced: Architecture details, agentic patterns, complex workflows
- Integrations: Descriptions of supported external tools and services
- SDKs: Python and Node.js client libraries

## Developer Workflows
- CLI Usage: Project structure, commands, configuration
- Project Management: Initialization, synchronization, execution
- Templates: Available starter templates for common use cases
- Development Flow: Edit locally, sync to server, run and monitor

## Integration Categories
- Communication & Data: Email, Weather API
- Media & File Processing: LlamaParse, FFmpeg, Cloudinary, Unstructured
- Search: Arxiv, Algolia, Brave, Wikipedia
- Web & Browser: BrowserBase, Spider, Remote Browser

## Development Resources
- Discord Community: https://discord.gg/p4c7ehs4vD
- GitHub Repo: https://github.com/julep-ai/julep
- Documentation Site: https://docs.julep.ai/
- Support Email: developers@julep.ai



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
