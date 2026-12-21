# SigmaOS-tuned

Performance tuning daemon

## Overview

Part of the SigmaOS component ecosystem (repo: `SigmaOS-tuned`).
Implemented in Rust following Arch Linux packaging/service conventions.

## Key features

- CPU governors
- EPP
- THP
- sysctl profiles

## Design principles

- KISS: simple text-based configuration where applicable
- SOLID: trait-based abstractions, dependency inversion
- Defensive: input validation, fail-fast errors
- Observable: status/statistics APIs for monitoring
- Tested: Arrange-Act-Assert unit tests (cargo test)

## Repository

`[Component-SigmaOS-tuned.md](Component-SigmaOS-tuned.md)`
