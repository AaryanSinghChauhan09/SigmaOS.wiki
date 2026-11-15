# Component: SigmaOS-onlyoffice-presentation

> **ONLYOFFICE Presentation Subsystem** — Slide decks, templates, presentation transitions, and collaborative editing for SigmaOS.

## Overview

`SigmaOS-onlyoffice-presentation` provides the presentation editor domain models and slide management integration for the ONLYOFFICE productivity suite within SigmaOS.

## Architecture

- **Domain Models**:
  - `OoPresentation`: Presentation metadata, slide count, format (PPTX, ODP), and enablement status.
  - `OoSlide`: Slide identifier, title, and layout definition.
- **Manager**:
  - `OnlyofficePresentationManager`: Thread-safe, deterministic registry managing presentations and slides with duplicate rejection and error handling.
- **Error Model**:
  - `OnlyofficePresentationError`: Enumerated domain errors (`EmptyName`, `Duplicate`, `NotFound`).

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
