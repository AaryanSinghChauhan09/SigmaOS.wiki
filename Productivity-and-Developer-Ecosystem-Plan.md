# SigmaOS Productivity & Developer-Ecosystem Architecture

> **Guiding Principle**: SigmaOS integrates mature, battle-tested upstream projects rather than attempting full reimplementations. LibreOffice, OnlyOffice, PostgreSQL, DuckDB, Blender, Docker, VLC, LangChain, and similar projects remain foundational upstream dependencies. SigmaOS repositories contain native adapters, packaging, configuration, security policies, desktop integration, and reproducible build definitions. A separate repository is justified only when a component possesses an independent API, maintainer ownership, tests, release cycle, and distinct user value.

---

## 1. Office Ecosystem

```mermaid
flowchart TD
    Core["SigmaOS-office-core<br/>(Document Model & Mime Associations)"] --> Doc["SigmaOS-office-documents<br/>(Word Processing)"]
    Core --> Sheet["SigmaOS-office-spreadsheets<br/>(Data & Formulas)"]
    Core --> Slide["SigmaOS-office-slides<br/>(Presentations)"]
    Core --> Diag["SigmaOS-office-diagrams<br/>(Flowcharts & Graphs)"]
    Core --> PDF["SigmaOS-office-pdf<br/>(Viewing, Signing, Conversion)"]
    Core --> MD["SigmaOS-office-markdown<br/>(Editing & Publishing)"]
    Core --> HTML["SigmaOS-office-html<br/>(Authoring & Sanitization)"]
    Core --> Adapt["SigmaOS-office-adapters<br/>(LibreOffice / OnlyOffice Shims)"]
```

### Core Subsystems

| Repository | Responsibility | Upstream Alignment |
|:---|:---|:---|
| **`SigmaOS-office-core`** | Common document model, file associations, export/import APIs. | Universal document IPC protocol. |
| **`SigmaOS-office-documents`** | Word-processing workflows, pagination, typography, revision history. | LibreOffice Writer / AbiWord backend. |
| **`SigmaOS-office-spreadsheets`** | Spreadsheet workflows, formulas, calculation engine, data import. | LibreOffice Calc / Gnumeric backend. |
| **`SigmaOS-office-slides`** | Presentation workflows, slide rendering, projector dual-screen output. | LibreOffice Impress backend. |
| **`SigmaOS-office-diagrams`** | Diagram, flowchart, technical drawing, and graph-document integration. | LibreOffice Draw / Diagrams.net backend. |
| **`SigmaOS-office-pdf`** | PDF viewing, annotation, cryptographic signing, form filling, OCR. | Poppler / PDFium / MuPDF integration. |
| **`SigmaOS-office-markdown`** | Markdown authoring, live split preview, LaTeX math, static publishing. | CommonMark / pulldown-cmark engine. |
| **`SigmaOS-office-html`** | HTML authoring, preview, DOM sanitization, CSS styling export. | Chromium headless / Servo rendering. |
| **`SigmaOS-office-adapters`** | Unified adapter layer for LibreOffice, OpenOffice, and OnlyOffice backends. | UNO bridge / OnlyOffice Document Server API. |

---

## 2. Craft Creative Ecosystem

SigmaOS provides a unified creative workstation environment by wrapping industry-standard creative tools (Blender, Krita, Inkscape, GIMP, Kdenlive, OBS, Ardour, Audacity, FontForge) with standard asset management, project formats, and design token exchange.

| Repository | Responsibility | Upstream Integration Target |
|:---|:---|:---|
| **`SigmaOS-craft-core`** | Shared project format, asset metadata, import/export, plugin API. | Core IPC and asset serialization bus. |
| **`SigmaOS-craft-3d`** | 3D modeling, asset pipeline, scene exchange, rendering queues. | Blender integration & USD/glTF pipelines. |
| **`SigmaOS-craft-animation`** | Animation timelines, keyframing, motion graphics, render queues. | Blender Grease Pencil / OpenToonz / Synfig. |
| **`SigmaOS-craft-art`** | Raster-art workflows, digital painting, pressure-sensitive brushes. | Krita / GIMP integration. |
| **`SigmaOS-craft-cad`** | Parametric CAD, technical drawing, BIM, STEP/IGES exchange. | FreeCAD / OpenSCAD integration. |
| **`SigmaOS-craft-deck`** | Presentation and pitch-deck design assets, vector templates. | Native SVG/Canvas presentation generator. |
| **`SigmaOS-craft-design`** | UI/UX design assets, design tokens, component spec exchange. | Penpot / Figma token interoperability. |
| **`SigmaOS-craft-effect`** | Visual effects, node-based compositing, color grading. | Natron / Blender Compositor. |
| **`SigmaOS-craft-fig`** | Figma-compatible schema parser, component tree import/export. | Open-format vector and layout bridge. |
| **`SigmaOS-craft-film`** | Video-project metadata, multi-track timeline editing, proxy workflows. | Kdenlive / Shotcut / FFmpeg engine. |
| **`SigmaOS-craft-font`** | Font discovery, preview, licensing audit, OpenType feature manager. | FontForge / HarfBuzz / FreeType. |
| **`SigmaOS-craft-grid`** | Page layout, publication grids, typography styles, prepress guides. | Scribus publication engine. |
| **`SigmaOS-craft-light`** | Lighting setups, HDRI maps, physically based rendering (PBR) profiles. | LuxCoreRender / Cycles standalone profiles. |
| **`SigmaOS-craft-pdf`** | High-fidelity PDF production, PDF/X prepress compliance, trapping. | Cairo / Ghostscript vector pipeline. |
| **`SigmaOS-craft-photo`** | RAW photo development, non-destructive editing, EXIF/IPTC catalog. | Darktable / RawTherapee / LibRaw. |
| **`SigmaOS-craft-print`** | Printing profiles, CMYK separation, spot colors, prepress verification. | CUPS / Gutenprint / LittleCMS. |
| **`SigmaOS-craft-sound`** | Multi-track audio DAW, DSP effects, VST/LV2 plugin hosts. | Ardour / PipeWire pro-audio routing. |
| **`SigmaOS-craft-vector`** | Scalable vector graphics (SVG) authoring, boolean operations, paths. | Inkscape integration. |
| **`SigmaOS-craft-voice`** | Voice recording, local Whisper transcription, podcast mastering. | Audacity / Whisper.cpp integration. |
| **`SigmaOS-craft-word`** | Distraction-free writing, long-form publishing, EPUB/Kindle export. | Pandoc / typst document compilation. |
| **`SigmaOS-craft-libs`** | Shared C/Rust libraries, color-management helpers, format decoders. | OpenEXR, LittleCMS, libvips, libpng, libjpeg. |

---

## 3. Database & Analytics Ecosystem

SigmaOS treats database engines as secured system services with strict desktop integration, credential protection, and automated containerized lifecycle management:

| Repository | Responsibility | Security & Integration Pattern |
|:---|:---|:---|
| **`SigmaOS-data-core`** | Connection profiles, credential integration, migration pipelines, and data-source API. | Master secret retrieval via `SigmaOS-keyring` (no plain-text passwords). |
| **`SigmaOS-postgresql`** | PostgreSQL client, administration, automated WAL backups, and local development instances. | Sandboxed UNIX domain socket access with rootless execution. |
| **`SigmaOS-duckdb`** | Embedded columnar analytics, Parquet/CSV processing, and local data workflows. | In-process zero-copy memory mapping via safe Rust FFI. |
| **`SigmaOS-dbearer`** | Universal database abstraction, connection pool, and connector framework. | Standardized SQL/NoSQL driver trait hierarchy. |
| **`SigmaOS-apache-data`** | Apache Arrow, Parquet, and DataFusion integration. | Hardware-accelerated SIMD columnar processing. |
| **`SigmaOS-superset`** | BI dashboard and visualization integration with desktop browser view. | Ephemeral containerized service profile with port sandboxing. |
| **`SigmaOS-metabase`** | Self-hosted reporting, query builder, and scheduled analytics delivery. | Rootless OCI container profile with automated data volume backup. |
| **`SigmaOS-data-cli`** | Command-line query runner, schema migration, backup, restore, and diagnostics tools. | Direct pipe-friendly CLI with JSON/CSV/Parquet outputs. |

---

## 4. Developer & AI Tooling Ecosystem

Every agent and developer tool runs under strict supervision via `SigmaOS-agent-runtime` and `SigmaOS-agent-policy`. Unrestricted filesystem, network, process, or credential access is categorically prohibited.

```mermaid
flowchart TD
    subgraph Supervisor["Security Boundary"]
        Policy["SigmaOS-agent-policy<br/>(Capabilities, Sandboxing, Secrets, Audit)"]
        Runtime["SigmaOS-agent-runtime<br/>(Lifecycle, Process Supervision, IPC)"]
    end
    Runtime --- Policy
    Runtime --> CLI["SigmaOS-agent-cli"]
    Runtime --> Codex["SigmaOS-agent-codex"]
    Runtime --> Cline["SigmaOS-agent-cline"]
    Runtime --> Cmd["SigmaOS-agent-command"]
    Runtime --> Crew["SigmaOS-agent-crewai"]
    Runtime --> Deep["SigmaOS-agent-deepseek"]
    Runtime --> Hermes["SigmaOS-agent-hermes"]
    Runtime --> Lang["SigmaOS-agent-langchain"]
    Runtime --> Claw["SigmaOS-agent-openclaw"]
```

### Core Tooling Repositories

| Repository | Responsibility | Enforcement Mechanisms |
|:---|:---|:---|
| **`SigmaOS-devtools`** | Toolchain profiles, SDKs, debuggers (GDB/LLDB), profilers (perf), and language runtimes (Rust, Python, Node, Go, C). | Isolated SDK environments via declarative environment shims. |
| **`SigmaOS-agent-runtime`** | Unified agent lifecycle supervisor, permission negotiation, execution jail, and audit emission. | Landlock filesystem sandboxing + seccomp-bpf syscall filtering. |
| **`SigmaOS-agent-cli`** | Developer CLI interface for interactive agent pairing, task inspection, and session replays. | Structured JSON-RPC / Unix socket command interface. |
| **`SigmaOS-agent-policy`** | Fine-grained capability masks, secrets broker, rate limits, and append-only audit trail logging. | Cryptographic HMAC validation on every credential dispatch. |
| **`SigmaOS-container`** | Rootless container engine (Docker / Podman / crun / OCI) with declarative Compose profiles. | User namespaces (`userns`) with no root privileges required. |
| **`SigmaOS-editor`** | Unified editor profiles and configuration bridges for Neovim, Helix, VS Code, and lightweight text editors. | Unified LSP (Language Server Protocol) server registry. |
| **`SigmaOS-terminal`** | GPU-accelerated terminal profiles (Ghostty, Foot, Kitty, Alacritty, Warp) with shell integration. | Low-latency PTY allocation and UTF-8/Sixel graphics support. |
| **`SigmaOS-media-tools`** | VLC engine integration, hardware-accelerated video playback, and transcoder tooling. | VA-API / NVDEC hardware decoding through PipeWire video streams. |

---

## 5. Phased Rollout Roadmap

1. **Phase 1 — Shared Foundations**: Stabilize `SigmaOS-office-core`, `SigmaOS-craft-core`, `SigmaOS-data-core`, `SigmaOS-agent-runtime`, `SigmaOS-agent-policy`, and `SigmaOS-devtools`. Deliver interface contracts, schemas, permission models, and AAA tests.
2. **Phase 2 — Core Desktop Productivity**: Deploy documents, spreadsheets, PDF, craft 3D, craft photo, craft vector, PostgreSQL, DuckDB, container runtime, and terminal/editor profiles.
3. **Phase 3 — Collaboration & Media**: Deploy slides, diagrams, adapters, craft animation, craft sound, film, voice, and Superset/Metabase integrations.
4. **Phase 4 — Agent Ecosystem**: Enable agent CLI, Codex, Cline, DeepSeek, Hermes, and LangChain under strict runtime capability sandboxing.
