# Offline Web Office Suites

**SigmaOS** provides a 100% offline-capable, zero-CDN web office and business productivity suite across three interconnected component repositories:

| Component | Role | Language |
| :--- | :--- | :--- |
| `SigmaOS-office-web` | Self-contained Rust HTTP/1.1 server, PWA bundler, checksummed snapshot recovery, and 8-app offline web suite | Rust + Vanilla ES6 PWA |
| `SigmaOS-office` | Multi-engine document, spreadsheet, presentation, vector draw, database, and web-export core | Rust + Python + Web |
| `SigmaOS-office-suites-complete` | Unified suite launcher (`sigmaos-office web` / `list` / `check` / `install`) | Bash |

## 12 Integrated Offline Applications (`SigmaOS-office-web`)

Inspired by **Google Workspace**, **Microsoft 365**, **Odoo**, **Adobe Creative/Acrobat**, **Salesforce**, **LibreOffice / OpenOffice**, **OnlyOffice**, and **Craft**:

1. **Drive** — Local file dashboard, search, type/starred filters, duplicate/delete, quick-create templates.
2. **Docs** — Ribbon formatting, Craft-style callout cards, heading outline, live word/char/read-time stats, find & replace, `.md` / `.html` / print-to-PDF export.
3. **Sheets** — Formula bar, cell references (`A1:B4`), `SUM`, `AVG`, `MIN`, `MAX`, `COUNT`, `IF`, arithmetic evaluation, CSV import/export.
4. **Slides** — Slide thumbnails, layout selector, speaker notes, full-screen presenter (`←`/`→`), `.html` deck export.
5. **Tasks (Kanban)** — Backlog / In Progress / Review / Done workflow with priority badges and due dates.
6. **CRM Pipeline** — Lead → Qualified → Proposal → Negotiation → Closed Won stages with live pipeline value totals.
7. **Invoices** — Line-item builder, configurable tax %, live subtotal/tax/total, print-to-PDF.
8. **Notes** — Fast local scratchpads.
9. **Design Studio** — Offline SVG vector & freehand design studio with fill/stroke pickers, layers panel, undo/clear, and `.svg` export.
10. **PDF & E-Sign Studio** — Interactive canvas & typed signature pad, role/date stamping, approval checkboxes, initials blocks, and signed `.html`/PDF export.
11. **Math Studio** — Symbol palette (`∑`, `∫`, `√`, `π`, `α`, `β`, `≤`, `≥`, `≠`, `→`, `∞`), live equation preview, and `.svg` export.
12. **Base & Forms Studio** — Custom field schema builder, generated record-entry form, live data table, and `.csv`/`.json` export.

## Offline-First Guarantees
- Zero external CDN requests, fonts, or telemetry.
- Cache-first Service Worker (`sw.js`) + `manifest.webmanifest`.
- Debounced `localStorage` autosave + FNV-1a checksummed crash recovery snapshots + JSON workspace backup/restore.
- Global Command Palette (`Ctrl+K`) and Light/Dark theme.
