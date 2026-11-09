# SigmaOS-wpa-supplicant

Wi-Fi supplicant

## Overview

Part of the SigmaOS component ecosystem (repo: `SigmaOS-wpa-supplicant`).
Implemented in Rust following Arch Linux packaging/service conventions.

## Key features

- WPA2/3
- enterprise EAP
- network selection

## Design principles

- KISS: simple text-based configuration where applicable
- SOLID: trait-based abstractions, dependency inversion
- Defensive: input validation, fail-fast errors
- Observable: status/statistics APIs for monitoring
- Tested: Arrange-Act-Assert unit tests (cargo test)

## Repository

`github.com/AaryanSinghChauhan09/SigmaOS-wpa-supplicant`
