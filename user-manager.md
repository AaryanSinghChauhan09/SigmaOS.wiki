# SigmaOS-user-manager

Account management

## Overview

Part of the SigmaOS component ecosystem (repo: `SigmaOS-user-manager`).
Implemented in Rust following Arch Linux packaging/service conventions.

## Key features

- users
- groups
- shadow fields
- password expiry

## Design principles

- KISS: simple text-based configuration where applicable
- SOLID: trait-based abstractions, dependency inversion
- Defensive: input validation, fail-fast errors
- Observable: status/statistics APIs for monitoring
- Tested: Arrange-Act-Assert unit tests (cargo test)

## Repository

`github.com/AaryanSinghChauhan09/SigmaOS-user-manager`
