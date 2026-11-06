# Modular Office & Productivity Architecture

> **Design Tenet**: Keep the OS core separate from office tools. Model office products as modular, independently testable components rather than a single monolithic suite. Support documents, spreadsheets, presentations, PDFs, forms, and collaboration through clean contract boundaries.

---

## 1. Architectural Strategy

SigmaOS rejects the monolithic office suite approach in favor of a layered, componentized document ecosystem inspired by **LibreOffice**, **ONLYOFFICE**, **Calligra**, **AbiWord**, **Gnumeric**, and modern web-native document engines:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SIGMAOS-OFFICE (COORDINATION LAYER)                      │
├─────────────────────┬─────────────────────┬─────────────────────────────────┤
│ DOCUMENT / TEXT     │ SPREADSHEETS / DATA │ PRESENTATION / SLIDES           │
│  - word-processor   │  - spreadsheet      │  - presentation                 │
│  - document-editor  │  - calc engine      │  - slides builder               │
│  - formatted-text   │  - formulas engine  │  - presenter-mode               │
├─────────────────────┴─────────────────────┴─────────────────────────────────┤
│ FORMAT ENGINE & INTEROPERABILITY LAYER (file-format-core)                    │
│  - ODF Engine (ODT, ODS, ODP)       - OOXML Engine (DOCX, XLSX, PPTX)       │
│  - PDF Viewer, Annotator & Exporter - Document Converter Pipeline           │
├─────────────────────────────────────────────────────────────────────────────┤
│ PRODUCTIVITY UTILITIES                                                      │
│  - notes & sticky-notes             - calendar & scheduling                 │
│  - tasks & kanban boards            - fillable forms & digital signatures   │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Subsystem Breakdown

### Core Office Platform
- **`SigmaOS-office`**: Umbrella coordination layer binding applications, shared toolbars, template pickers, and global settings.
- **`SigmaOS-office-core`**: Core document object model (DOM), text buffer representations, styling attributes, and canvas rendering traits.
- **`SigmaOS-office-runtime`**: Shared document hosting service managing background spell checking, font caching, and hardware acceleration.
- **`SigmaOS-office-templates`**: Curated starter document packs for letters, resumes, invoices, presentations, and balance sheets.

### Document Editing & Word Processing
- **`SigmaOS-word-processor`**: Native rich-text word processor prioritizing distraction-free writing, typographic precision, and pagination.
- **`SigmaOS-document-editor`**: Lightweight markdown, HTML, and plain-text editor for fast documentation and notes.
- **`SigmaOS-odt-engine`**: Full compliance with OASIS OpenDocument Text standard (`.odt`).
- **`SigmaOS-docx-engine`**: High-fidelity import and export engine for Microsoft Word format (`.docx`).
- **`SigmaOS-document-styles`**: Typography engine managing paragraph styles, headings, margins, headers, and footers.

### Spreadsheets & Data Analytics
- **`SigmaOS-spreadsheet`**: Fast, responsive grid-based spreadsheet application.
- **`SigmaOS-calc`**: High-performance vectorized calculation engine supporting hundreds of statistical, mathematical, and financial functions.
- **`SigmaOS-formulas`**: Formula parser supporting standard Excel/OpenFormula syntax (`SUM`, `VLOOKUP`, `INDEX/MATCH`, `XLOOKUP`).
- **`SigmaOS-xlsx-engine`**: OpenXML spreadsheet import and export (`.xlsx`).
- **`SigmaOS-charting`**: Visual charting component rendering bar charts, scatter plots, line graphs, and pie charts into vector formats.

### Presentation & Slide Tools
- **`SigmaOS-presentation`**: Slide deck authoring platform focusing on clean typography and structured narratives.
- **`SigmaOS-slides`**: Interactive slide canvas editor with layout templates and component alignment grids.
- **`SigmaOS-pptx-engine`**: Microsoft PowerPoint format compatibility (`.pptx`).
- **`SigmaOS-presenter-mode`**: Dual-monitor presentation mode displaying speaker notes, timers, and upcoming slide previews.

### PDF & Document Viewing
- **`SigmaOS-pdf-viewer`**: Fast GPU-accelerated PDF viewer with smooth zooming, text selection, and bookmark navigation.
- **`SigmaOS-pdf-annotation`**: Highlight, freehand pen markup, text notes, and form filling.
- **`SigmaOS-document-converter`**: Headless batch conversion CLI (`sigma-convert input.docx --to pdf`).

### Productivity Utilities
- **`SigmaOS-notes`**: Quick markdown note-taking app with instant full-text search.
- **`SigmaOS-sticky-notes`**: Desktop sticky notes applet integrated into `SigmaOS-panel`.
- **`SigmaOS-calendar`**: Event scheduling, CalDAV synchronization, and desktop alarm notifications.
- **`SigmaOS-tasks`**: Simple task manager and Kanban board for personal workflow management.
- **`SigmaOS-signatures`**: Cryptographic document signing and verification using X.509 and PGP keys.

---

## 3. Implementation Phasing for Office Stack

1. **Wave 1 (Phase 6 Milestone)**:
   - Deliver `SigmaOS-document-editor`, `SigmaOS-pdf-viewer`, `SigmaOS-notes`, and `SigmaOS-file-format-core`.
2. **Wave 2**:
   - Deliver `SigmaOS-word-processor` (ODT/DOCX), `SigmaOS-calc` (ODS/XLSX), and `SigmaOS-presentation` (ODP/PPTX).
3. **Wave 3**:
   - Collaborative document editing hooks, cloud sync integration, and plugin marketplace.
