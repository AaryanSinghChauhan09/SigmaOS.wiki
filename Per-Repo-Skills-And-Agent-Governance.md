# Per-Repo Skills & AI Agent Governance

> **Last Updated:** 2026-12-17 | **Coverage:** 1,945 `SigmaOS-*` repositories + `SigmaOS` connector

Every SigmaOS repository now carries a dedicated, repository-scoped maintenance skill and an `AGENTS.md` directive requiring AI agents to read and uphold it.

## 1. Repository Skill Standard (`.agents/skills/<repo>-maintenance/SKILL.md`)

Each repository skill records:
1. **Current Component Status (Observed):** version, category, maturity, primary language, source file/LOC count, test file count, `#![forbid(unsafe_code)]` status, `provides`/`depends_on`, test evidence, and next milestone.
2. **Source of Truth:** `COMPONENT.toml`, `STATUS.md`, `wiki/`, `tools-sigmaos.sh`, and actual `src/` modules.
3. **Domain Rules & Open-Source OS Parity:** domain-specific rules (Kernel/Boot, Init/Services, Package Mgmt, Security/Auth, Networking/IPC, Storage/FS, Desktop/Wayland, Offline Web Suite, Containers/Virt, CLI/DevTools) benchmarked against mature Linux & BSD distributions.
4. **Known Gaps & Competitor Parity Checklist:** actionable items to close test, safety-guard, and parity gaps.
5. **Mandatory Verification Gate:** `cargo fmt --all -- --check`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo build`, `cargo test` (or `bash -n` / `make verify`).

## 2. Fleet Enforcement

- `AGENTS.md` in every repository directs automated agents to `.agents/skills/<repo>-maintenance/SKILL.md`.
- Generator & audit tool: `SigmaOS/scripts/generate_fleet_skills.py` (idempotent, preserves hand-crafted custom skills).
- Global cross-cutting skills live in `~/.gemini/skills/sigmaos-*` (`sigmaos-engineering-principles`, `sigmaos-fleet-and-wiki-sync`, `sigmaos-security-and-hygiene`, `sigmaos-debian-parity-and-packaging`, `sigmaos-distro-parity-and-swapping`, `sigmaos-web-suite-standards`).
