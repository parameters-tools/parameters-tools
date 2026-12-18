<div align="center">

# Parameters Tools

**Building practical developer tools, AI agents, systems software, and Linux utilities.**

[![GitHub](https://img.shields.io/badge/GitHub-parameters--tools-181717?style=flat-square&logo=github)](https://github.com/parameters-tools)
[![Rust](https://img.shields.io/badge/Primary-Rust-orange?style=flat-square&logo=rust)](https://www.rust-lang.org/)
[![Docker](https://img.shields.io/badge/Infra-Docker%20%26%20KVM-2496ED?style=flat-square&logo=docker)](https://www.docker.com/)
[![AI](https://img.shields.io/badge/AI-Agents%20%26%20RAG-DA7756?style=flat-square)](https://github.com/parameters-tools)

</div>

Parameters Tools is an independent engineering initiative focused on fast CLI utilities, terminal AI agents, hybrid RAG engines, and container/VM infrastructure built with **Rust**, **Docker**, **Linux**, and **Python**.

---

## Project Index

| Project | Stack | Area | Summary |
| :--- | :--- | :--- | :--- |
| **[BOX](https://github.com/parameters-tools/box)** | Rust · Ratatui · Docker | AI Agent | Container deployment agent with 22 tools, parallel subagents, live `/ps` dashboard & `/watch` |
| **[CODEBOX](https://github.com/parameters-tools/CODEBOX)** | Rust · Ratatui | AI Agent | Terminal coding & refactoring agent with parallel subagents & self-evolution |
| **[NODEBOX](https://github.com/parameters-tools/nodebox)** | Node.js · MCP | Studio | Zero-dependency box-node architecture studio with live MCP & flow simulation |
| **[GapForge](https://github.com/parameters-tools/gapforge)** | Python · Rich | AI Agent | 3-stage GitHub pain-point research agent & companion tool synthesizer |
| **[Strata](https://github.com/parameters-tools/strata)** | Rust · Python · Qdrant · PG | RAG | High-concurrency hybrid RAG engine with Docling parsing & React notebook UI |
| **[Sift](https://github.com/parameters-tools/sift)** | Rust · SQLite · Ratatui | RAG | Local-first hybrid RAG engine with RRF search & inline `[n]` citations |
| **[anyvision](https://github.com/parameters-tools/anyvision)** | Rust · Python · PyTorch | ML / Vision | Hybrid CLI + persistent worker for local Hugging Face image classification |
| **[Solar Tracker Transformer](https://github.com/parameters-tools/solar-tracker-transformer)** | PyTorch · HTML | ML | 758K-param causal Transformer for dual-axis solar tracking + 3D digital twin |
| **[vmpod](https://github.com/parameters-tools/vmpod)** | Rust · Bollard · QEMU/KVM | Infra / MCP | KVM-accelerated Linux VMs in Docker with snapshots, rollbacks & MCP server |
| **[DockerDash](https://github.com/parameters-tools/dockerdash)** | Rust · Ratatui · Docker | Infra | Real-time Docker container telemetry TUI with live CPU sparkline |
| **[GOLEM](https://github.com/parameters-tools/golem)** | Rust · Docker | Infra | CLI to launch, monitor, stream logs & back up Dockerized Minecraft servers |
| **[DISKBENCH](https://github.com/parameters-tools/diskbench)** | Rust · Linux `O_DIRECT` | Systems | Disk benchmark CLI with sparklines, queue-depth concurrency & thermals |
| **[TDA](https://github.com/parameters-tools/tda)** | Rust · Rayon | Systems | Parallel CSV analyzer for missing values, duplicates, types, outliers & stats |
| **[DISKBAR](https://github.com/parameters-tools/diskbar)** | Rust · Linux `statvfs` | Systems | ~1 ms disk usage visualizer via direct kernel syscalls |
| **[BATBAR](https://github.com/parameters-tools/batbar)** | Rust · Linux `sysfs` | Systems | Zero-dependency Linux battery status visualizer (~1.2 ms) |

---

## 🤖 AI Agents & Developer Studios

### [BOX](https://github.com/parameters-tools/box)
> **Claude Code-style Docker container deployment agent written in Rust.**

[![Rust](https://img.shields.io/badge/Rust-orange.svg?style=flat-square&logo=rust)](https://github.com/parameters-tools/box)
[![Docker](https://img.shields.io/badge/Docker-Enabled-blue.svg?style=flat-square&logo=docker)](https://github.com/parameters-tools/box)
[![Ratatui](https://img.shields.io/badge/Ratatui-TUI-179299.svg?style=flat-square)](https://github.com/parameters-tools/box)

- **Rich Agentic TUI**: Real-time token streaming (Sarvam AI / OpenAI-compatible SSE & Ollama NDJSON), tree-structured `Steps (N)` view, syntax-highlighted Dockerfile/YAML/JSON/shell/log blocks, Unicode tables, toast notifications, bracketed paste, and `/copy` (`Ctrl+Y`).
- **Parallel Two-Phase Subagents**: Runs up to 3 isolated subagents concurrently with role pills and `PLAN` / `EXEC` / `WATCH` phase badges, plus a dedicated `subagent[watcher]` for crash/unhealthy alerts.
- **Live Ops Controls**: `/ps` (`Ctrl+P`) live container dashboard (`w` watch, `l` logs, `i` inspect, `s` stop), continuous `/watch` bar with pulsing heartbeat & CPU sparkline, `/context` 40-block usage grid, `/compact`, and `Shift+Tab` permission modes (`Auto`, `Ask`, `Plan`).
- **Hardened & Self-Updating**: Symlink/path-traversal guards, `.git` write blocking, strict Docker CLI ref validation, `0600` config/session permissions, expanded secret redaction, and SHA-256 verified `/update`.

```bash
curl -fsSL https://raw.githubusercontent.com/parameters-tools/box/main/install.sh | bash
```

---

### [CODEBOX](https://github.com/parameters-tools/CODEBOX)
> **Claude Code-style terminal coding and refactoring agent written in Rust.**

- **Focused Coding Workflow**: `list_dir`, `read_file`, `grep`, `glob`, edits, builds, and tests in the terracotta-themed `ratatui` TUI with streaming output, step trees, diff previews, and syntax highlighting.
- **Parallel Subagents & Self-Evolution**: Runs up to 3 subagents in parallel (`spawn_subagent`), plus `improve_harness` to iterate on its own Rust source on an isolated `evolve-<ts>` branch gated by `cargo test`.
- **Workspace Context & Safety**: Auto-loads `CLAUDE.md` / `AGENT.md`, supports `Auto` / `Ask` / `Plan` modes (`Shift+Tab`), persistent sessions (`/new`, `/resume`), `/compact`, and `/context`.

```bash
git clone https://github.com/parameters-tools/CODEBOX.git && cd CODEBOX && cargo build --release
```

---

### [NODEBOX](https://github.com/parameters-tools/nodebox)
> **Zero-dependency Neo-Swiss box-node architecture studio with native MCP support.**

- **Interactive System Diagrams**: Multi-port I/O (`0–6`), Bézier & 90° orthogonal routing, group frames, live topological flow simulation (`▶ RUN FLOW`), and step-by-step walkthroughs.
- **AI-Editable Canvas**: Native MCP server (`node mcp-server.mjs`) with live SSE bridge so AI agents construct and update diagrams in real time, plus 20+ templates and SVG/JSON export.
- **Live Web Edition**: [nodebox-web.vercel.app](https://nodebox-web.vercel.app)

```bash
git clone https://github.com/parameters-tools/nodebox.git && cd nodebox && node mcp-server.mjs
```

---

### [GapForge](https://github.com/parameters-tools/gapforge)
> **3-stage GitHub pain-point research agent & companion tool synthesizer in Python.**

- Automated research loop with structured proposal schemas, Rich terminal summary tables, Markdown report export, and a web interface (`web.py`).

---

## 🧠 RAG, ML & Vision

### [Strata](https://github.com/parameters-tools/strata)
> **High-concurrency Retrieval-Augmented Generation (RAG) engine built with Rust, Python, PostgreSQL, and Qdrant.**

- **5-Block Hybrid Pipeline**: Zero-copy SHA-256 deduplicated ingestion (native Rust CSV/TXT + Python `pypdfium2`/`Docling`), `cl100k_base` structure-aware chunking, dense + sparse BM25 Qdrant indexing, RRF fusion + MMR reranking, and strict inline citation verification over SSE.
- **Multi-Client Stack**: Axum REST/SSE API (`rag-api`), BOX terminal UI client (`rag-cli`), and React + TypeScript + Tailwind research notebook UI.

---

### [Sift](https://github.com/parameters-tools/sift)
> **Local-first, API-connected hybrid RAG engine and interactive terminal shell in Rust.**

- Keeps chunks and embeddings locally in SQLite (`.rag/index.sqlite`) while connecting to OpenAI, Ollama, vLLM, or LM Studio endpoints.
- Combines cosine vector search with lexical matching via RRF, rolling 6-turn query rewriting, and `[n]` inline citations with `/chunks`, `/cite <n>`, `/sources`, and `/stats`.

---

### [anyvision](https://github.com/parameters-tools/anyvision)
> **Hybrid Rust CLI + persistent Python worker for local Hugging Face image classification.**

- Instant `reedline` REPL with `/pull`, `/load` (CUDA/RAM VRAM check + smoke test), batched `/hit` inference (with `--json` export), `/list`, `/delete`, and `/doctor`.

---

### [Solar Tracker Transformer](https://github.com/parameters-tools/solar-tracker-transformer)
> **Continuous-input causal Transformer trained for intelligent dual-axis solar tracking.**

- Implemented from scratch in PyTorch with RoPE, RMSNorm, SwiGLU, and GQA (**758,272 parameters**, ~1.5 ms on CPU).
- Achieves **3.02° daytime tilt MAE**, **1.99° azimuth MAE**, and **102.04% POA energy capture ratio** vs standard geometric tracking on overcast/diffuse skies, paired with an interactive browser 3D digital twin.

---

## 🐳 Docker, VMs & Infrastructure

### [vmpod (v1.5.0)](https://github.com/parameters-tools/vmpod)
> **Fast, local-first Rust CLI & native MCP server to spin up KVM-accelerated Linux VMs inside Docker.**

[![Rust](https://img.shields.io/badge/Rust-2021-orange.svg?style=flat-square&logo=rust)](https://github.com/parameters-tools/vmpod)
[![Docker](https://img.shields.io/badge/Docker-Bollard-blue.svg?style=flat-square&logo=docker)](https://github.com/parameters-tools/vmpod)
[![KVM](https://img.shields.io/badge/KVM-Accelerated-red.svg?style=flat-square&logo=linux)](https://github.com/parameters-tools/vmpod)
[![MCP](https://img.shields.io/badge/MCP-Server-purple.svg?style=flat-square)](https://github.com/parameters-tools/vmpod)

- Direct `/dev/kvm` + QEMU virtualization over Bollard async socket IPC with fail-fast pre-flight checks and direct host volume mapping.
- Instant disk snapshots & rollbacks (`vmpod snapshot`, `vmpod rollback`) plus native `stdio` MCP tools (`vmpod_spin`, `vmpod_run`, `vmpod_read_file`, `vmpod_write_file`, `vmpod_snapshot`, `vmpod_rollback`, `vmpod_status`, `vmpod_list`).

```bash
git clone https://github.com/parameters-tools/vmpod.git && cd vmpod && cargo install --path .
```

---

### [DockerDash](https://github.com/parameters-tools/dockerdash)
> **Real-time Docker container telemetry directly in your terminal.**

- Multiplexes Docker Engine `/stats?stream=1` with a 120-point CPU sparkline, interactive sorting, pause/freeze, inspection pane, and `--once` snapshots for CI/cron.

```bash
git clone https://github.com/parameters-tools/dockerdash.git && cd dockerdash && cargo install --path .
```

---

### [GOLEM](https://github.com/parameters-tools/golem)
> **Fast Rust CLI to spin up, monitor, stream logs, and back up Dockerized Minecraft servers.**

- One-command PaperMC, Fabric, Forge, or Vanilla launches with automatic local + LAN IP discovery, persistent named volumes, pre-flight collision checks, and live CPU/JVM heap stats.

```bash
git clone https://github.com/parameters-tools/golem.git && cd golem && cargo install --path .
```

---

## ⚡ Systems & CLI Utilities

### [DISKBENCH](https://github.com/parameters-tools/diskbench)
> **Disk performance benchmark CLI using direct Linux kernel I/O (`O_DIRECT`).**

- Real-time terminal sparklines, CrystalDiskMark-style sequential/random queue-depth profiles, baseline comparisons, NVMe/PCIe hardware telemetry, and thermal monitoring.

---

### [TDA — Tabular Data Analyzer](https://github.com/parameters-tools/tda)
> **Parallel Rust CLI engine (`rayon`) for inspecting CSV datasets.**

- Detects missing values, duplicate IDs, type mismatches, and IQR/Z-score outliers, computes per-column statistics with a Dataset Health Score, and exports structured Markdown reports (`--report true`).

```bash
git clone https://github.com/parameters-tools/tda.git && cd tda && cargo install --path .
```

---

### [DISKBAR](https://github.com/parameters-tools/diskbar)
> **~1 ms disk usage visualizer powered by direct Linux `statvfs` syscalls.**

- Clean progress bars, filesystem types, noise-free defaults (hides `tmpfs`/snaps/overlays), and `--all` for full mount visibility.

```bash
cargo install --git https://github.com/parameters-tools/diskbar
```

---

### [BATBAR](https://github.com/parameters-tools/batbar)
> **Zero-dependency battery status visualizer for Linux reading `/sys/class/power_supply` directly.**

- ~1.2 ms runtime, color-coded charge bar, ETA, health, cycle count, `--live`/`--watch`, `--json`, and `NO_COLOR` support.

```bash
cargo install --git https://github.com/parameters-tools/batbar
```

---

## 🛠️ Focus Areas

- **AI Agents & Tooling** — Terminal-native agents (BOX, CODEBOX), MCP servers, and interactive architecture studios with strong safety gates.
- **RAG & Applied ML** — Local-first and production hybrid retrieval engines, vision CLIs, and compact PyTorch models.
- **Linux, Containers & VMs** — Direct kernel I/O, Docker orchestration, QEMU/KVM sandboxes, and real-time telemetry.
- **Modern Rust** — Fast, memory-safe developer utilities with minimal runtime overhead.

---

## 💡 Philosophy

- **Solve Real Problems**: Build tools with immediate, tangible utility.
- **Zero Bloat**: Favor sub-second execution, direct OS/kernel APIs, and clean dependencies.
- **Engineering First**: Understand systems from the kernel and networking layer up to the agent loop.

---

<div align="center">
<sub>Independent projects • Practical engineering • Continuous improvement</sub>
</div>
