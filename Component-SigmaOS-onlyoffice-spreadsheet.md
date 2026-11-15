# Component: SigmaOS-onlyoffice-spreadsheet

> **ONLYOFFICE Spreadsheet Subsystem** — Tabular data processing, formula recalculation engine, charts, and XLSX interoperability for SigmaOS.

## Overview

`SigmaOS-onlyoffice-spreadsheet` provides the spreadsheet domain models, sheet collection management, and workbook integration for the ONLYOFFICE productivity suite within SigmaOS.

## Architecture

- **Domain Models**:
  - `OoSpreadsheet`: Workbook metadata, sheet count, format (XLSX, ODS), and enablement status.
  - `OoSheet`: Sheet identifier, title, and cell count.
- **Manager**:
  - `OnlyofficeSpreadsheetManager`: Thread-safe, deterministic registry managing workbooks and sheets with duplicate rejection and error handling.
- **Error Model**:
  - `OnlyofficeSpreadsheetError`: Enumerated domain errors (`EmptyName`, `Duplicate`, `NotFound`).

## Build & Test

```bash
cargo build --release
cargo test
cargo clippy --all-targets -- -D warnings
```

## Status

- **Status**: Implemented & Verified
- **Tests**: 7 AAA unit tests passing
- **CI**: Automated GitHub Actions workflow
