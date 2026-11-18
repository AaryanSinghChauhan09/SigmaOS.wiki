# Arch Linux Persona & Rolling Release Subsystem

## Overview
SigmaOS incorporates an Arch Linux-inspired rolling release and package management engine (`SigmaOS-arch`). This provides bleeding-edge package access, native Pacman / ALPM integration, automated mirrorlist generation, and direct Arch User Repository (AUR) v5 RPC endpoint resolution.

## Features & Implementation

### 1. Pacman & ALPM Command Generation
The subsystem models Pacman transaction requests safely in Rust:
- **Operations Supported**:
  - `-S` (Package Synchronization & Installation)
  - `-Syu` (Full Rolling System Upgrade)
  - `-Ss` (Remote Repository Search)
  - `-Si` (Detailed Package Metadata)
  - `-Rns` (Clean Dependency Uninstallation)
  - `-Q` (Local Package Database Query)
- **Security & Integrity**:
  - Fail-fast parameter validation to prevent command injection and malformed package inputs.

### 2. Pacman Mirrorlist Synchronization
Generates standard pacman mirror entries:
```ini
Server = https://geo.mirror.pkgbuild.com/$repo/os/$arch
```
- Validates secure protocol schemes (`https://`, `http://`).

### 3. Arch User Repository (AUR) Integration
- Direct querying and routing to the official AUR v5 RPC endpoint.

## Verification & Testing
- Fully verified via Cargo unit testing with **10 passing AAA tests**.
- Safe code only: `#![forbid(unsafe_code)]`.
