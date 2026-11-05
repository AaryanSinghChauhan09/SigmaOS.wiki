# GenOffice Strategy & Integration Plan

## What GenOffice Means for SigmaOS

GenOffice is SigmaOS's office suite layer covering: **Documents, Spreadsheets, Slides, PDF, Markdown, and HTML**. The strategy follows the evidence-based gap analysis — the shortest credible path is making mature office software install, update, save, print, and open common files reliably on SigmaOS before attempting to build a new suite from scratch.

> [!IMPORTANT]
> SigmaOS's GenOffice apps are proposed and currently structured as component scaffolds, not yet an integrated production product. All status claims use the strict evidence vocabulary:
> `Planned → Scaffold → Unit-Tested → QEMU-Tested → Hardware-Tested → Production`.

---

## Gap Analysis: SigmaOS vs Mature Office Suites

| Area | SigmaOS today | Mature office suites (LibreOffice, ONLYOFFICE) |
|---|---|---|
| **Suite completeness** | GenOffice apps are scaffolds; not an integrated product | Complete, maintained workflows across all components |
| **Documents** | In-memory paragraph model; no layout engine or format conversion | Rich text, styles, tables, pagination, comments, and print layouts |
| **Spreadsheets** | Basic cell-address map; no validated formula engine | Formulas, recalculation, charts, sorting, large sheets, import/export |
| **Slides** | Slide structure scaffold; no presenter or layout renderer | Themes, master layouts, transitions, presenter tools, export |
| **PDF** | Document metadata descriptor; no full reader/editor pipeline | Viewing, annotation, forms, signing, and print/export |
| **Markdown/HTML** | Basic AST rendering; no shared sanitizer or publishing pipeline | Mature editors, live preview, accessibility checks, web export |
| **Interoperability** | No tested round-trip format support | Native support for standard (ODF) and proprietary (DOCX/XLSX/PPTX) |
| **Offline use** | Proposed browser model is unvalidated offline | Mature native apps work completely offline without network |
| **Accessibility** | Screen-reader and keyboard workflows are untested | Established, standardized accessibility support (AT-SPI, Orca) |
| **Security** | Sandboxing and untrusted-document handling needed | Mature update and vulnerability-handling processes |
| **Distribution** | Initial package manifests; no plugin or update stream | Existing package, extension, and update ecosystems |

---

## 10 Key Gaps to Close

1. **Choose an implementation path**: Package established upstream applications (LibreOffice, ONLYOFFICE) first before attempting native rewrite. Avoid claiming all three simultaneously.
2. **Create shared document foundations**: Editing model, undo/redo, autosave, fonts, localization, spell-checking, printing, export, and crash recovery.
3. **Use interoperable formats**: Prioritize ODF (ODT, ODS, ODP) and common DOCX/XLSX/PPTX workflows, plus PDF, Markdown, HTML, CSV, and SVG where relevant.
4. **Build a real spreadsheet engine**: Formulas, dependency recalculation graph, date/locale behavior, charts, and large-workbook performance.
5. **Handle documents and slides faithfully**: Pagination, styles, tables, themes, notes, comments, and export need compatibility tests.
6. **Make browser-based apps work offline**: Bundle assets locally; test editing, saving, fonts, export, and recovery with networking disabled.
7. **Protect users from hostile files**: Sandbox parsers and plugins; disable active content (macros) by default; verify downloads and updates.
8. **Validate accessibility and localization**: Keyboard-only use, screen readers (Orca), zoom, high contrast, right-to-left text, and translated interfaces.
9. **Create a public regression corpus**: Use sample files in `SigmaOS-genoffice-tests` to test content preservation and rendering across app versions.
10. **Set maintenance and licensing rules**: Track upstream releases, preserve attribution, publish security updates, and describe any compatibility limits.

---

## Repository Layout

The office ecosystem is partitioned into focused, single-responsibility repositories:

| Repository | Purpose | Status | Upstream Reference |
|---|---|---|---|
| [SigmaOS-genoffice](https://github.com/AaryanSinghChauhan09/SigmaOS-genoffice) | Suite integration layer, format registry, offline coordination | Scaffold | Linux Mint LibreOffice |
| [SigmaOS-genoffice-docs](https://github.com/AaryanSinghChauhan09/SigmaOS-genoffice-docs) | Document editor — rich text, styles, tables, pagination | Scaffold | LibreOffice Writer |
| [SigmaOS-genoffice-sheet](https://github.com/AaryanSinghChauhan09/SigmaOS-genoffice-sheet) | Spreadsheet engine — formula engine, recalculation, charts | Scaffold | LibreOffice Calc |
| [SigmaOS-genoffice-slides](https://github.com/AaryanSinghChauhan09/SigmaOS-genoffice-slides) | Presentation editor — slide master, layouts, transitions | Scaffold | LibreOffice Impress |
| [SigmaOS-genoffice-pdf](https://github.com/AaryanSinghChauhan09/SigmaOS-genoffice-pdf) | PDF viewer/editor — annotations, forms, signing, export | Scaffold | Xreader, PDF.js |
| [SigmaOS-genoffice-markdown](https://github.com/AaryanSinghChauhan09/SigmaOS-genoffice-markdown) | Markdown editor — CommonMark rendering, preview, sanitization | Scaffold | Typora, Ghostwriter |
| [SigmaOS-genoffice-html](https://github.com/AaryanSinghChauhan09/SigmaOS-genoffice-html) | HTML authoring — WYSIWYG, accessibility, sanitizer, export | Scaffold | BlueGriffon |
| [SigmaOS-genoffice-tests](https://github.com/AaryanSinghChauhan09/SigmaOS-genoffice-tests) | Test corpus — format round-trips, offline, accessibility, export | Scaffold | — |
| [SigmaOS-office-integration](https://github.com/AaryanSinghChauhan09/SigmaOS-office-integration) | File associations, fonts, XDG portals, desktop launchers | Scaffold | Linux Mint XApp |
| [SigmaOS-office-packaging](https://github.com/AaryanSinghChauhan09/SigmaOS-office-packaging) | Upstream manifests, signatures, update metadata, licenses | Scaffold | Flathub / APT |
| [SigmaOS-office-web](https://github.com/AaryanSinghChauhan09/SigmaOS-office-web) | Offline browser-based editor — service worker, autosave | Scaffold | ONLYOFFICE Web |
| [SigmaOS-office-tests](https://github.com/AaryanSinghChauhan09/SigmaOS-office-tests) | Compatibility corpus, accessibility, print/PDF regression | Scaffold | Document Liberation Project |
| [SigmaOS-office](https://github.com/AaryanSinghChauhan09/SigmaOS-office) | Upstream office suite packaging (LibreOffice/ONLYOFFICE) | Scaffold | LibreOffice |
| [SigmaOS-spreadsheet](https://github.com/AaryanSinghChauhan09/SigmaOS-spreadsheet) | Standalone spreadsheet component | Scaffold | Gnumeric |
| [SigmaOS-slide-presenter](https://github.com/AaryanSinghChauhan09/SigmaOS-slide-presenter) | Standalone slide presenter tool | Scaffold | Omarchy Hype |

---

## Architectural Principles Enforced

- **KISS (Keep It Simple, Stupid)**: Start by packaging LibreOffice and ONLYOFFICE reliably before writing a ground-up office engine.
- **YAGNI (You Aren't Gonna Need It)**: Do not create bespoke file formats; use standard ODF and OOXML.
- **Separation of Mechanism and Policy**: Office integration (`SigmaOS-office-integration`) handles desktop MIME types and portals (policy); the engines handle rendering and formatting (mechanism).
- **Secure Defaults**: Macro execution and external script calls are strictly disabled by default. Documents opened from untrusted sources must run in isolated namespaces.
- **Deterministic Testing**: Every format claim requires a round-trip test file in `SigmaOS-genoffice-tests` that parses and verifies lossless content retention.
