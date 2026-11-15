# SigmaOS-libreoffice-calc

This page documents the `SigmaOS-libreoffice-calc` component in the SigmaOS ecosystem.

## Repository

- [https://github.com/AaryanSinghChauhan09/SigmaOS-libreoffice-calc](https://github.com/AaryanSinghChauhan09/SigmaOS-libreoffice-calc)

## Description

LibreOffice Calc spreadsheet engine & A1 cell coordinate solver for SigmaOS. Provides in-memory 2D tabular cell indexing, formula evaluation (SUM, AVG, MIN, MAX), and CSV formatting bridges.

## Architecture & Verification

- **Language:** Rust (`#![forbid(unsafe_code)]`, zero external dependencies).
- **Tests:** 7 unit tests in AAA pattern with zero warnings.
- **CI Status:** GitHub Actions passing `success` with `-D warnings`.
- **Branch:** `main` (single branch, 0 open PRs).
