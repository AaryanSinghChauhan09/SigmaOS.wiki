# Office and Productivity Suites Specification

> **Principles:** ABSTRACTION · CODE REUSABILITY · INTERFACE SEGREGATION · OPEN STANDARD AND INTEROPERABILITY · SEPARATION OF CONCERNS · UNIFORM ACCESS · USER FREEDOM AND CONTROL · ZERO-COPY · FIRST TESTING · LOCALITY OF REFERENCE · SECURE DEFAULTS

This specification documents the document processing, spreadsheet calculation, presentation authoring, vector drawing, mathematical typesetting, database frontend, AI-assisted document generation, real-time collaboration, ODF/OOXML packaging, UNO macro scripting, bibliography management, and cryptographic audit architectures implemented in **SigmaOS** and **[`SigmaOS-office`](https://github.com/AaryanSinghChauhan09/SigmaOS-office)**.

---

## 1. Office Module Matrix & Upstream Inspirations

SigmaOS delivers native productivity capabilities inspired by leading open-source and modern office suites:
- **LibreOffice & Apache OpenOffice:** Complete 6-module application parity (Writer, Calc, Impress, Draw, Math, Base), ODF/OOXML zip packaging, UNO service manager/scripting model, and icon/style themes (`libreoffice-mint`, `libreoffice-breeze`, `libreoffice-elementary`).
- **GenOffice:** Offline-first generative AI assistant for prompt-to-document synthesis, presentation generation, summarization, readability analysis, and template expansion.
- **OnlyOffice:** Operational Transformation (OT) co-authoring engine, document locking, threaded comments, user presence telemetry, JWT session token verification, and SHA-256 Merkle revision chains.
- **CraftOffice (Craft Creative Suite):** Native `.wcf` (WordCraft), `.gcf` (GridCraft), `.dcf` (DeckCraft), `.vcf` (VectorCraft), `.mcf` (MathCraft), and `.dbcf` (DataCraft) format processing.

| Productivity Domain | LibreOffice / OpenOffice | OnlyOffice Parity | SigmaOS Craft Engine | Supported File Formats |
| :--- | :--- | :--- | :--- | :--- |
| **Word Processing** | Writer | Document Server | `WordCraft` | `.odt`, `.docx`, `.wcf`, `.rtf`, `.txt`, `.md` |
| **Spreadsheets & Modeling** | Calc | Spreadsheet Server | `GridCraft` | `.ods`, `.xlsx`, `.gcf`, `.csv`, `.tsv`, `.arrow` |
| **Presentations & Decks** | Impress | Presentation Server | `DeckCraft` | `.odp`, `.pptx`, `.dcf`, `.pdf`, interactive HTML |
| **Vector Graphics & Flow** | Draw | Shape Engine | `VectorCraft` | `.odg`, `.svg`, `.vcf`, `.eps`, `.pdf` |
| **Formula Typesetting** | Math | Equation Editor | `MathCraft` | MathML, LaTeX, `.mcf`, OpenFormula |
| **Relational Database** | Base | Data Connector | `DataCraft` | SQLite, DuckDB, `.dbcf`, ODBC, CSV |
| **AI Document Assistant** | — | AI Plugins | `GenOffice AI` | AST synthesis, Markdown summaries |
| **Real-Time Collaboration** | — | Co-authoring Core | `OnlyOffice Collab` | Operational Transform, Threaded Comments |
| **Package Archival** | ODF / OOXML Filters | Document Builder | `PackageEngine` | Standard `.odt`, `.ods`, `.docx`, `.xlsx` ZIPs |
| **Automation & Macros** | UNO Service Manager | JS Macro Plugins | `UNOMacroEngine` | Sandboxed Python Scripting, Event Hooks |
| **Scholarly Publishing** | Bibliography Database | Zotero/Mendeley Plugin | `BibTOCEngine` | BibTeX, APA/IEEE Citations, Footnotes, TOC |
| **Security & Auditing** | Digital Signatures | JWT Document Tokens | `CollabSecurity` | Merkle Hash Chains, Visual Word Diff, HMAC Tokens |

---

## 2. System Architecture

```mermaid
graph TD
    UI["SigmaOS Zenith Desktop / CLI (sigma-office)"] --> BRIDGE["CraftBridge & Format Filters"]
    
    subgraph Core Processing Engines (SigmaOS-office)
        WRITER["DocumentEngine (Writer / WordCraft)"]
        CALC["SpreadsheetEngine (Calc / GridCraft)"]
        IMPRESS["PresentationEngine (Impress / DeckCraft)"]
        DRAW["VectorDrawEngine (Draw / VectorCraft)"]
        MATH["MathEngine (Math / MathCraft)"]
        BASE["DatabaseEngine (Base / DataCraft)"]
        GENAI["GenOffice AI Assistant"]
        COLLAB["OnlyOffice Collab & OT Engine"]
        PACKAGING["ODF & OOXML Zip Packagers"]
        UNO["UNO Macro & Scripting Runtime"]
        BIB["BibTeX, Footnotes & TOC Engine"]
        SEC["Merkle Audit & Session Tokens"]
        STYLE["Style & Icon Coverage Planner"]
    end
    
    BRIDGE --> WRITER
    BRIDGE --> CALC
    BRIDGE --> IMPRESS
    BRIDGE --> DRAW
    BRIDGE --> MATH
    BRIDGE --> BASE
    
    PACKAGING --> WRITER
    PACKAGING --> CALC
    
    UNO --> WRITER
    UNO --> CALC
    
    BIB --> WRITER
    SEC --> COLLAB
    GENAI --> WRITER
    GENAI --> IMPRESS
    COLLAB --> WRITER
    STYLE --> UI
```

---

## 3. Sub-Engine Implementation Details

### 3.1 Document Engine (`src/document_engine.py`)
- **AST Architecture:** Hierarchical representation of `CharacterStyle`, `TextRun`, `Paragraph` (with alignment, heading levels, and bullet lists), `Table` with `TableCell` spans, and `TrackedChange` logs.
- **Page Layout:** `PageStyle` handling margins, page orientation (`portrait`/`landscape`), headers, footers, and page counters.
- **Serialization Filters:** Multi-format conversion to Markdown, JSON, and plain text.
- **Metrics:** Real-time word count and character count calculation without external dependencies.

### 3.2 Spreadsheet Engine (`src/spreadsheet_engine.py`)
- **Cell Matrix:** Sparse 2D coordinate grid parsing alphanumeric coordinates (`A1`, `B5`, `AA10`) to 0-based indices and vice versa.
- **Formula DAG Evaluator:** Recursive formula evaluator supporting:
  - Range aggregations: `SUM`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `STDEV`.
  - OpenFormula Lookups: `VLOOKUP(val, range, col_idx)`, `INDEX(range, row, col)`.
  - String manipulation: `CONCATENATE`, `UPPER`, `LOWER`, `TRIM`, `LEN`.
  - Math & Conditionals: `IF(cond, true_val, false_val)`, `ROUND`, `ABS`.
- **Topological Cycle Detection:** Guard stack detecting circular cell dependencies and raising fail-fast errors instead of recursion limits.
- **CSV Engine:** Bidirectional streaming CSV export and import.

### 3.3 Presentation Engine (`src/presentation_engine.py`)
- **Slide Deck Structure:** Presentation AST managing `Slide` collections, themes (`catppuccin-mocha`), transitions (`fade`, `wipe`, `push`), and speaker notes.
- **Layouts:** `title`, `title_content`, `two_column`, `conclusion`.
- **Markdown Interop:** Bidirectional export and import supporting slide delimiters (`---`) and presenter note blocks (`<!-- Notes: ... -->`).

### 3.4 Vector Draw Engine (`src/vector_draw_engine.py`)
- **Primitive Shapes:** `Rectangle` (with rounded corners `rx`, `ry`), `Ellipse`, `Line`, `Connector` (with orthogonal routing and arrow markers), `TextShape`, `BezierCurve` (cubic Bezier with parameter sampling), and `Polygon`.
- **Styling & Geometry:** `StrokeStyle` (color, width, dash array), `FillStyle` (opacity, transparency), and 2D affine `Transform` (translate, rotate, scale).
- **SVG Generation:** Standards-compliant W3C SVG vector export.

### 3.5 Math & Formula Engine (`src/math_engine.py`)
- **Symbol Translation:** Pure lookup dictionary translating LaTeX tokens (`\alpha`, `\sum`, `\int`, `\pi`, `\infty`, `\approx`, `\leq`, `\times`, etc.) into Unicode glyphs.
- **Structural Conversion:** LaTeX fractions `\frac{a}{b}` and exponents/subscripts into typographic forms.
- **MathML XML:** Generating W3C `<math>` markup with `<mo>`, `<mn>`, `<mi>`, and `<mrow>` nodes.

### 3.6 Database Engine (`src/database_engine.py`)
- **Relational Model:** Strongly-typed column definitions (`TEXT`, `INTEGER`, `REAL`, `BOOLEAN`, `DATE`, `BLOB`) with primary key validation and nullability constraints.
- **Query Builder:** Fluent query API supporting `.where(col, op, val)` (operators `=`, `!=`, `>`, `<`, `>=`, `<=`, `LIKE`, `IN`), `.order_by(col, descending)`, `.limit(count, offset)`, and `.aggregate(func, col)`.
- **Forms & Reports:** `FormDesign` field specifications and `ReportGenerator` for structured tabular text reports.

### 3.7 GenOffice AI Engine (`src/genoffice_ai.py`)
- **Deterministic Generation:** Prompt-to-document and prompt-to-presentation synthesis generating complete ASTs with structured headings, narrative, tables, and agendas.
- **Summarization:** Executive summary extraction and reading-time estimation.
- **Readability & Style:** Detection of passive voice constructions, sentence length auditing, and Flesch-Kincaid grade level scoring.
- **Template Engine:** Template variable expansion supporting `{{variable}}`, loops `{{#each items}}...{{/each}}`, and conditionals `{{#if condition}}...{{/if}}`.

### 3.8 OnlyOffice Collaboration Engine (`src/onlyoffice_collab.py`)
- **Operational Transformation (OT):** Atomic operations (`insert`, `delete`, `retain`, `format`) with deterministic rebasing against concurrent mutations.
- **Lock Management:** Pessimistic section/block locks with TTL expiry and optimistic concurrency revision control.
- **Threaded Annotations:** `CommentThread` and `CommentReply` trees anchored to document elements.
- **Telemetry:** Real-time user cursor presence tracking.

### 3.9 ODF & OOXML Packaging Engine (`src/odf_ooxml_engine.py`)
- **OpenDocument Packages:** In-memory construction of valid `.odt` and `.ods` zip archives with uncompressed `mimetype` entries, `META-INF/manifest.xml`, `meta.xml`, `styles.xml`, and `content.xml`.
- **Office Open XML Packages:** In-memory construction of `.docx` and `.xlsx` zip archives with `[Content_Types].xml`, `_rels/.rels`, `word/document.xml`, `xl/workbook.xml`, and `xl/worksheets/sheet1.xml`.
- **Package Inspector:** Non-destructive zip inspection sniffing media types and file manifests.

### 3.10 UNO Scripting & Macro Engine (`src/uno_macro_engine.py`)
- **Service Registry:** `XComponentContext` and `XMultiComponentFactory` providing component life-cycle management and factory instantiation.
- **Macro Runner:** Execution of registered macro scripts and sandboxed Python snippets with injected `XSCRIPTCONTEXT` and `ThisComponent` globals.
- **Event Dispatch Bus:** Event binding for document life-cycle hooks (`OnLoad`, `OnSave`, `OnCalculate`).

### 3.11 Bibliography & Table of Contents Engine (`src/bibliography_toc_engine.py`)
- **Automatic TOC:** Scans document headings to generate numbered hierarchy (`1`, `1.1`, `1.1.1`) and Markdown/text navigation tables with anchors.
- **BibTeX Parsing:** Regex-based AST parser extracting `@article`, `@book`, and `@inproceedings` citation records.
- **Citation Formatters:** Standard APA and IEEE reference list generation.
- **Footnotes & Endnotes:** Anchor-linked monotonic footnote numbering and bottom-of-page rendering.

### 3.12 Collaboration Security Engine (`src/collab_security.py`)
- **Merkle Hash Chain:** Cryptographic SHA-256 block chaining over all collaborative changesets ensuring untampered edit histories.
- **JWT Session Tokens:** HMAC-SHA256 authenticated collaboration session tokens with document permissions (`edit`, `comment`, `download`) and TTL expiration.
- **Visual Diff Engine:** Word-level diffing highlighting deleted (`[DEL: ...]`) and inserted (`[INS: ...]`) text runs.
- **Watermark Specification:** Overlay configuration for text, opacity, rotation angle, and SVG export.

### 3.13 Craft Bridge (`src/craft_bridge.py`)
- **Native Packages:** WordCraft (`.wcf`), GridCraft (`.gcf`), DeckCraft (`.dcf`), VectorCraft (`.vcf`), and MathCraft (`.mcf`).
- **Format Sniffer:** Unified JSON inspection and signature detection.

---

## 4. CLI Usage Guide (`sigma-office`)

The `sigma-office` binary provides a unified command-line interface:

```bash
# Style & Icon Planner
sigma-office mapping
sigma-office icons mint
sigma-office apply-plan mint
sigma-office verify mint --available available.txt

# Document Writer
sigma-office writer --title "Release Notes" --text "SigmaOS 2.0 Released." --format markdown

# Spreadsheet Calc (OpenFormula)
sigma-office calc --set A1=100 --set A2=200 --set A3==SUM(A1:A2)

# Presentation Impress
sigma-office impress --title "Keynote 2026" --slides 3

# Vector Draw
sigma-office draw --demo > diagram.svg

# Math Formula
sigma-office math "\sum_{i=1}^n x_i = \alpha"

# Relational Base
sigma-office base --demo

# GenOffice AI Assistant
sigma-office gen --topic "Microkernel Security" --type doc
sigma-office gen --summarize "Long text to summarize..."
sigma-office gen --review "Text to audit for passive voice and grade level."

# Collaboration & OT
sigma-office collab --demo

# ODF & OOXML Packaging
sigma-office odf --type odt --title "Whitepaper"
sigma-office ooxml --type docx --title "Enterprise Report"

# UNO Macro Scripting
sigma-office macro --code "result = ThisComponent.title.upper()"

# Table of Contents
sigma-office toc --sample

# Bibliography & Citations
sigma-office bib --style APA

# Visual Diff
sigma-office diff "Original draft text" "Modified draft text"

# Offline Chromium PWA Web Suite
sigma-office web --verify
sigma-office web --serve --port 8080
sigma-office web --export ./dist/web/

# Collaboration Security Token
sigma-office token --generate --doc-id doc_42 --user-id alice

# Deterministic Self-Tests
sigma-office self-test
```

---

## 5. Chromium-Based Browser Offline Architecture

SigmaOS-office provides a self-contained Progressive Web App (PWA) runtime engineered to run 100% offline in all Chromium-based browsers (Chromium, Google Chrome, Brave, Microsoft Edge, Opera, Vivaldi).

```mermaid
graph TD
    BROWSER["Chromium Browser (Offline / Air-Gapped)"] --> SW["Service Worker (sw.js)"]
    SW --> CACHE["CacheStorage (Offline Assets Cache)"]
    
    subgraph Client-Side Offline Office Runtimes
        WRITER_WEB["Writer Web (WordCraft WYSIWYG DOM)"]
        CALC_WEB["Calc Web (Reactive Grid & Formula DAG)"]
        IMPRESS_WEB["Impress Web (Slide Stage & Fullscreen F5)"]
        DRAW_WEB["Draw Web (Interactive SVG Surface)"]
        MATH_WEB["Math Web (LaTeX to Unicode/MathML)"]
        BASE_WEB["Base Web (DataCraft Relational Grid)"]
    end
    
    BROWSER --> WRITER_WEB
    BROWSER --> CALC_WEB
    BROWSER --> IMPRESS_WEB
    BROWSER --> DRAW_WEB
    BROWSER --> MATH_WEB
    BROWSER --> BASE_WEB
    
    WRITER_WEB --> IDB["IndexedDB (SigmaOfficeDB)"]
    CALC_WEB --> IDB
    IMPRESS_WEB --> IDB
    DRAW_WEB --> IDB
    MATH_WEB --> IDB
    BASE_WEB --> IDB
    
    WRITER_WEB --> FSA["Chromium File System Access API"]
    CALC_WEB --> FSA
    IMPRESS_WEB --> FSA
    DRAW_WEB --> FSA
    BASE_WEB --> FSA
```

### 5.1 Service Worker & Cache-First Strategy (`web/sw.js`)
- Pre-caches all essential HTML, CSS, JavaScript, and SVG icons upon `install`.
- Intercepts all network fetch requests with a **Cache-First** strategy, ensuring instantaneous load times with 0 external network requests.
- Automatic navigation fallback to `index.html` for offline standalone execution.

### 5.2 Local Persistence via IndexedDB & File System Access API (`web/js/storage_engine.js`)
- **IndexedDB Stores:** Dedicated `documents`, `revisions`, and `settings` stores persisting documents directly on the user's device.
- **File System Access API:** Zero-copy local disk access in Chromium via `showOpenFilePicker()` and `showSaveFilePicker()`, allowing direct opening and saving of `.wcf`, `.gcf`, `.dcf`, `.dbcf`, `.sql`, `.csv`, `.md`, and `.svg` files on the host filesystem without cloud intermediaries.

### 5.3 Client-Side Pure JavaScript Engines (v2.4.0 Advancements)

The offline web runtime features six fully interactive productivity applications running natively in Chromium with 0 external dependencies:

#### 1. Writer Web (`web/js/writer_web.js`) — WordCraft
- **Upstream Inspirations:** LibreOffice Writer, OnlyOffice Document Server, OpenOffice Writer, Obsidian, Notion.
- **Split Markdown Live Editing:** Real-time bidirectional split view (`Split MD`) synchronizing raw Markdown source in a dedicated side editor pane with the WYSIWYG visual paper surface.
- **Table of Contents (TOC) Generator:** Automatically parses document section hierarchies (`H1`, `H2`, `H3`), creates document anchor references, and renders an interactive, styled Table of Contents navigation block.
- **Footnotes Architecture:** Seamless inline superscript citations (`[^n]`) linked to an automated footnotes section at the base of the document.
- **Inline Math Equations:** Direct insertion of rendered mathematical formula pills (`📐 \sum_{i=1}^n x_i`) created in MathCraft into the active document flow.
- **Page Setup & Margins:** Configurable page margins (Normal 40px, Narrow 20px, Wide 70px) and `@media print` layout formatting.
- **Typography & Font Controls:** Font family selection (Serif, Sans-Serif, Monospace, Georgia, Arial, Times New Roman, Courier New), point size (10–48pt), bold, italic, underline, strikethrough.
- **Color & Highlights:** Real-time font color and background highlighter color pickers via native HTML5 color inputs.
- **Paragraph Formatting & Alignment:** 4-way alignment (Left, Center, Right, Justify/Full), bullet lists, numbered lists, indent / outdent buttons.
- **Structural Blocks & Callouts:** Configurable $N \times M$ tables with header styling, horizontal rules (`<hr>`), hyperlinked anchors, inline image insertion via Chromium File API (DataURL), alert callout boxes (`[!NOTE]`, `[!TIP]`, `[!WARNING]`, `[!IMPORTANT]`), and formatted monospace code blocks.
- **Document Outline Navigator:** Built-in outline tree analyzer (`getOutline()`) identifying `H1`, `H2`, `H3` section hierarchies for instant document navigation.
- **Live Statistics & Reading Time:** Dynamic word count, character count, and estimated reading time calculation (`~X min read`).
- **Find & Replace:** Dedicated toggleable floating panel (Ctrl+H) supporting case-insensitive searching, single replacement, and replace-all with match counters.
- **Export & Print Formats:** Direct export to native WordCraft (`.wcf`), GitHub Flavored Markdown (`.md`), standalone formatted HTML (`.html`), plain text (`.txt`), and dedicated `@media print` styling for clean paper/PDF printing (Ctrl+P).

#### 2. Calc Web (`web/js/calc_web.js`) — GridCraft
- **Upstream Inspirations:** LibreOffice Calc, EtherCalc, OnlyOffice Sheets, Gnumeric, Excel.
- **Pivot Table Generator (`generatePivotTable`):** Interactive pivot table engine allowing users to select rectangular tabular ranges, choose row dimension offsets, value offsets, and aggregate functions (`SUM`, `COUNT`, `AVERAGE`, `MIN`, `MAX`), automatically generating a dedicated `Pivot_<Sheet>` matrix.
- **Conditional Formatting:** Rule-based cell highlighting (`>`, `<`, `=`, `CONTAINS`) applying custom background and text styling to highlight outliers and metrics.
- **Multi-Row Range Sorting:** In-place sorting of arbitrary cell ranges ascending or descending based on any chosen column with auto-recalculation.
- **Multi-Sheet Tabs:** Tabbed multi-sheet workbook structure (`Sheet1`, `Sheet2`, ...) with tab bar, interactive sheet creation (+), sheet switching, and deletion.
- **Comprehensive 50+ Function Library:**
  - *Statistical & Financial:* `SUM`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `COUNTA`, `STDEV`, `MEDIAN`, `MODE`, `PRODUCT`, `ABS`, `ROUND`, `FLOOR`, `CEILING`, `MOD`, `POWER`, `SQRT`, `PMT`, `FV`, `PV`, `NPV`.
  - *Lookup & Reference:* `VLOOKUP` (table vertical search), `INDEX` (array coordinate retrieval), `MATCH` (relative position search).
  - *Engineering & Bitwise:* `FACT`, `GCD`, `LCM`, `BIN2DEC`, `DEC2BIN`, `HEX2DEC`, `DEC2HEX`.
  - *Logical & Conditional:* `IF`, `AND`, `OR`, `NOT`, `COUNTIF`, `SUMIF`, `IFERROR`, `ISERROR`.
  - *Text & String:* `CONCAT`, `CONCATENATE`, `SUBSTITUTE`, `REPLACE`, `LEFT`, `RIGHT`, `MID`, `LEN`, `UPPER`, `LOWER`, `TRIM`.
  - *Date & Time:* `NOW`, `TODAY`, `YEAR`, `MONTH`, `DAY`.
- **Integrated SVG Chart Generator:** Built-in visual analytics tool (`generateSVGChart`) converting spreadsheet cell ranges into standalone, interactive SVG **Bar Charts**, **Line Charts**, and **Pie Charts** without external charting libraries.
- **Cell Styling & Formatting:** Bold, italic, underline, text color, and cell background color toggles.
- **Data Operations:** Fill-down range replication, multi-row sorting (ascending/descending by column index), and substring cell search (`findCell`).
- **Keyboard Navigation:** Standard spreadsheet keyboard handling (Tab right, Shift+Tab left, Enter down, Arrow keys).
- **Interchange Formats:** RFC 4180-compliant quoted CSV import/export, GridCraft `.gcf`, and SheetJS-compatible XLSX JSON representation.

#### 3. Impress Web (`web/js/impress_web.js`) — DeckCraft
- **Upstream Inspirations:** LibreOffice Impress, OnlyOffice Presentation, Reveal.js, Deckset.
- **Presenter Console & Dual-Screen Mode (`startPresenterMode`):** Full featured presenter overlay displaying elapsed presentation stopwatch (`⏱ MM:SS`), audience slide view, next-slide thumbnail preview, and large speaker notes.
- **Slide Themes & Gradients:** Solid background colors and dual-color 135° linear gradient fills with automatic text contrast adaptation.
- **Layout Presets:** One-click application of standard layouts (Title slide, Content slide, Two-column split, Comparison layout, Quote block, Big Stat/Metric).
- **Slide Deck Lifecycle:** Interactive thumbnail sidebar, slide insertion, slide duplication, slide deletion, and reordering (move up/down).
- **Layer Elements:** Programmatic text overlays and embedded raster images positioned with absolute coordinates.
- **Presenter Mode & Live Stopwatch:** Fullscreen slideshow (F5) with animated transitions (`fade`, `slide`, `zoom`), slide counter indicator, speaker notes display, and a **live presenter elapsed stopwatch** (`⏱ MM:SS`).
- **Standalone HTML Slideshow:** Direct export to self-contained HTML slideshows containing built-in keyboard navigation and zero external JavaScript requirements.

#### 4. Draw Web (`web/js/draw_web.js`) — VectorCraft
- **Upstream Inspirations:** Excalidraw, diagrams.net (draw.io), LibreOffice Draw, Inkscape.
- **Expanded Tool Palette:** Rectangle (with rounded corners), Ellipse, Line, Directional Arrow (SVG marker heads), **Decision Diamond** (flowchart node), **Sticky Notes** (`sticky`) with editable note text and drop-shadow, **Highlighter Marker** (`highlighter`) with translucent stroke, **Smart Connector** (`connector`), Editable Text blocks, and Freehand closed Polygon paths.
- **Canvas Zoom Controls:** Zoom in (`+`), Zoom out (`-`), and Reset zoom (`1:1`) with dynamic SVG `viewBox` transformation and percentage zoom badge.
- **Selection & Manipulation:** Dedicated Select & Move tool (↖) enabling drag-and-drop spatial relocation, resize outline indicators, and Escape to deselect.
- **Layer & Object Operations:** 50-step undo/redo history stack (Ctrl+Z / Ctrl+Y), duplicate shape (Ctrl+D), bring to front, send to back, and delete selected shape (Del/Backspace).
- **Canvas Features:** Interactive SVG grid pattern toggle for grid snap alignment, stroke color, fill color, and stroke width slider (1–20px).
- **Export & Clipboard:** Vector W3C SVG export (`.svg`), native VectorCraft JSON (`.vcf`), offline canvas-rendered PNG export (`.png`), and **direct image copy to system clipboard** (`navigator.clipboard.write`).

#### 5. Math Web (`web/js/math_web.js`) — MathCraft
- **Upstream Inspirations:** LibreOffice Math, KaTeX, MathJax, GeoGebra.
- **MathML Exporter:** Full W3C MathML XML generator (`<math display="block">`) with `<mrow>`, `<mfrac>`, `<msqrt>`, `<msup>`, `<msub>`, `<mo>`, `<mi>`, `<mn>`.
- **WordCraft Cross-App Insertion:** One-click formula injection (`➕ Insert in Writer`) injecting rendered equation pills directly into active Writer documents.
- **Categorised Palette:** Dedicated symbol bars for Greek (lowercase & uppercase), Operators, Relational symbols, Set theory, and Directional Arrows.
- **Template Gallery:** One-click insertion of complex formulas: Fractions (`\frac{a}{b}`), Definite Integrals (`\int_a^b`), Summations (`\sum`), Products (`\prod`), Limits (`\lim`), Derivatives (`\frac{d}{dx}`), $2 \times 2$ Matrices, Quadratic formula, and Euler's identity ($e^{i\pi} + 1 = 0$).
- **Dual Representation Engine:** Client-side translation to formatted Unicode strings and valid W3C MathML XML trees.
- **Workflow Tools:** One-click clipboard copying (Unicode & MathML) and local history buffer retaining the 10 most recent equations in localStorage.

#### 6. Base Web (`web/js/base_web.js`) — DataCraft
- **Upstream Inspirations:** LibreOffice Base, Microsoft Access, SQLite Viewer, Datasette, Airtable.
- **Record Form View:** Dedicated single-record form view card with record navigator stepper (`⏮ First`, `◀ Prev`, `Record X of Y`, `Next ▶`, `Last ⏭`, `+ New Record`, `🗑 Delete Record`) for structured data entry.
- **SQL Query Console:** Interactive SQL editor executing `SELECT` queries with `WHERE`, `ORDER BY`, and `LIMIT` clauses, displaying tabular query results with instant CSV export.
- **CSV Data Import Wizard:** Parses external CSV datasets, detects column types (`INTEGER`, `REAL`, `BOOLEAN`, `TEXT`), and automatically constructs relational tables.
- **Relational Schema Builder:** Interactive table creation, column definition with type constraints (`TEXT`, `INTEGER`, `REAL`, `BOOLEAN`, `DATE`), and Primary Key flags.
- **Data Grid & Record Manipulation:** Inline cell editing, row additions, row deletions, and auto-increment primary keys.
- **Dynamic Query & Filtering Engine:** Column-level filtering supporting operators (`=`, `!=`, `>`, `<`, `CONTAINS`, `STARTS_WITH`) with instant record counting.
- **Aggregates Calculator:** In-memory aggregate calculations (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) for numerical datasets.
- **Export Formats:** Standard SQL DDL/DML dump (`CREATE TABLE` and `INSERT INTO` statements), RFC 4180 CSV, and native DataCraft JSON (`.dbcf`).

#### 7. Storage Engine & Workspace Portability (`web/js/storage_engine.js`)
- **Document Revisions & Snapshots:** Named snapshot checkpoints (`createSnapshot`, `listSnapshots`, `deleteSnapshot`) stored in IndexedDB `revisions` store.
- **Full Workspace Backup & Restore:** Complete workspace export (`exportWorkspaceBundle`) and restore (`importWorkspaceBundle`) bundling all documents and revisions across all six suite modules into a unified JSON archive.
- **File System Access API:** Chromium native directory and file pickers (`showOpenFilePicker`, `showSaveFilePicker`) with fallback blob downloads.

#### 8. Application Shell & Desktop Portal (`web/js/app.js`)
- **Universal Command Palette (Ctrl+K):** Floating search overlay enabling instant switching between all six suite panels, triggering chart generation, pivot table dialogs, and workspace exports.
- **Keyboard Shortcut Help (?):** Contextual shortcut cheat-sheet documenting all keybindings across Writer, Calc, Impress, Draw, Math, and Base.
- **Theme Switcher:** Dark mode (Catppuccin Mocha) and Light mode (Catppuccin Latte) toggle button with live toast notification updates.
- **Toast Notifications:** Non-intrusive top-right status alerts for file operations, auto-saves, and clipboard events.
- **Auto-Detect Disk Loader:** Automatically opens `.wcf`, `.gcf`, `.dcf`, `.dbcf`, `.sql`, `.csv`, `.md`, `.txt`, `.html`, and `.svg` files into their corresponding editor upon selection.

---

## 6. Quality & Deterministic Verification

All 79 unit tests in `tests/` execute in < 0.25 seconds with 0 network calls and 0 filesystem mutations outside temporary directories, strictly adhering to the **Arrange-Act-Assert (AAA)** and **FIRST** principles:
- Document Engine, Spreadsheet & OpenFormula: 19 tests
- Presentation & Slide Deck: 4 tests
- Math & Equation Typesetting: 4 tests
- Vector Draw & Database Engine: 5 tests
- GenOffice AI & OnlyOffice Collab: 9 tests
- Craft Bridge Format Interop: 5 tests
- ODF & OOXML Packaging: 4 tests
- UNO Scripting & Macro Execution: 4 tests
- Bibliography, Footnotes & TOC: 3 tests
- Collaboration Security & Merkle Audit: 4 tests
- Web Exporter & Offline PWA Assets (Sub-engine Integrity): 5 tests
- Core CLI Integration & Self-Tests: 13 tests
