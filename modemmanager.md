# SigmaOS-modemmanager

Cellular modem daemon

## Overview

Part of the SigmaOS component ecosystem (repo: `SigmaOS-modemmanager`).
Implemented in Rust following Arch Linux packaging/service conventions.

## Key features

- LTE
- 5G
- signal
- SIM
- RF kill

## Design principles

- KISS: simple text-based configuration where applicable
- SOLID: trait-based abstractions, dependency inversion
- Defensive: input validation, fail-fast errors
- Observable: status/statistics APIs for monitoring
- Tested: Arrange-Act-Assert unit tests (cargo test)

## Repository

`github.com/AaryanSinghChauhan09/SigmaOS-modemmanager`
