# Office and Productivity Suites in SigmaOS

SigmaOS delivers native, `#![no_std]`-compatible, sovereign implementations of all major productivity suites, providing complete interoperability with open standards (ODF, OOXML, PDF, Markdown, HTML, SVG).

---

## 1. BetterOffice (`src/productivity/sovereign_office_suites_engine.rs`)

A clean, minimalist productivity suite optimized for performance and zero-copy document processing.

- **Documents**: Rich document processor supporting ODF Text (`.odt`) and OOXML (`.docx`).
- **Spreadsheets**: High-performance calculation engine supporting ODF Spreadsheet (`.ods`) and OOXML (`.xlsx`).
- **Slides**: Hardware-accelerated presentation deck engine supporting ODF Presentation (`.odp`) and OOXML (`.pptx`).
- **Diagrams**: Vector diagramming and schema tool outputting SVG, DIA, and native Craft vectors.

---

## 2. CraftOffice

An integrated creative production suite combining document layout with direct canvas manipulation.

- **Multi-layer Canvas**: Non-destructive layer management with visibility and opacity controls.
- **Vector Assets Pipeline**: Direct embedding of SVG vector assets and typography.
- **Embedded Flowcharts**: First-class rendering of Mermaid and procedural diagrams.

---

## 3. GenOffice

A generative multi-format document engine that synthesizes documents across targets:

| Target | Output Format | Description |
| :--- | :--- | :--- |
| **Docs** | ODF / Text | Structured narrative documents |
| **Sheet** | CSV / Tabular | Tabular ledger and computation sheets |
| **Slides** | Presentation Deck | Slide-by-slide presentation decks |
| **PDF** | Portable Document Format | Vectorized PDF specification engine |
| **Markdown** | CommonMark / GFM | Technical documentation and specs |
| **HTML** | HTML5 Semantic | Responsive web and reader layouts |

---

## 4. OnlyOffice Parity Engine

Collaborative document editing server and session manager:
- **Real-Time Collaboration**: Multi-user session token routing with active collaborator locks.
- **DocumentServer Protocol**: Interoperable with modern web-based document editing frontends.
- **OOXML Native Engine**: Word processing, spreadsheet, and presentation document models.

---

## 5. LibreOffice & OpenOffice 6-Module Parity

Complete module-level compatibility covering all 6 classical desktop suite modules:

| Module | Native Format | MIME Type | Purpose |
| :--- | :--- | :--- | :--- |
| **Writer** | `.odt` | `application/vnd.oasis.opendocument.text` | Word processor |
| **Calc** | `.ods` | `application/vnd.oasis.opendocument.spreadsheet` | Spreadsheet |
| **Impress** | `.odp` | `application/vnd.oasis.opendocument.presentation` | Presentations |
| **Draw** | `.odg` | `application/vnd.oasis.opendocument.graphics` | Vector drawing |
| **Math** | `.odf` | `application/vnd.oasis.opendocument.formula` | Mathematical formula editor |
| **Base** | `.odb` | `application/vnd.oasis.opendocument.database` | Relational database frontend |

---

## Architectural Principles Applied

- **Arrange-Act-Assert (AAA)**: Every office module contains deterministic unit tests with strict state assertions.
- **Command-Query Separation (CQS)**: Document mutation operations are decoupled from query/rendering paths.
- **Open Standard and Interoperability**: Strict compliance with OASIS OpenDocument (ODF) and ISO/IEC 29500 (OOXML).
- **Gall's Law**: Small, working, tested abstractions that expand modularly.
