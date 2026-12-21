# SigmaOS-udisks

Storage management daemon

## Overview

Part of the SigmaOS component ecosystem (component `SigmaOS-udisks` — repository pending publication).
Implemented in Rust following Arch Linux packaging/service conventions.

## Key features

- block devices
- mounts
- fstab
- SMART
- LUKS

## Design principles

- KISS: simple text-based configuration where applicable
- SOLID: trait-based abstractions, dependency inversion
- Defensive: input validation, fail-fast errors
- Observable: status/statistics APIs for monitoring
- Tested: Arrange-Act-Assert unit tests (cargo test)

## Repository

`repository pending publication`
