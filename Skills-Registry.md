# SigmaOS Skills Registry & Execution Engine

`SigmaOS-skills` is the universal skill registry, capability matcher, and lifecycle event engine for AI and developer agents operating within the SigmaOS ecosystem.

## Architectural Model

```
┌─────────────────────────────────────────────────────────────┐
│                   SigmaOS Skills Registry                   │
├──────────────────────────────┬──────────────────────────────┤
│      Catalog & Discovery     │      Capability Matching     │
│  (Indexed by ID, Author,     │  (CodeReview, DataAnalysis,  │
│   Category & Slash Triggers) │   Architecture, Systems)     │
├──────────────────────────────┴──────────────────────────────┤
│                   Event Lifecycle Auditor                   │
│      (Execution Traces, Outcome Validation, Timestamps)     │
└─────────────────────────────────────────────────────────────┘
```

## Standard Cataloged Skills

The registry indexes and supports community and standard agent skills including:

- **Code Review & Auditing**:
  - `alibaba/open-code-review`: Automated pull request and vulnerability auditing.
  - `akkie76/code-review-skills`: Systematic PR hygiene and review standards.
  - `nledford/engineering-review-board`: Architectural consensus and design reviews.

- **Data Science & ML Engineering**:
  - `aiopshwang/data-analysis-ml-agent-skills`: Exploratory data analysis and model metrics.
  - `zjunlp/SkillNet`: Knowledge graph representation and skill reasoning.

- **Low-Level & Kernel Systems**:
  - `mohitmishra786/low-level-dev-skills`: Kernel internals, assembly analysis, and memory safety.

- **Architecture & Design**:
  - `cathrynlavery/diagram-design`: Mermaid architecture visualizer and sequence flowcharts.
  - `docmd-io/docmd`: Technical documentation engine and specification linter.

- **DevOps & Workflows**:
  - `EtienneLescot/n8n-as-code`: Distributed workflow pipelines and webhook triggers.

## Implementation Details

- **Language**: Rust 2021 Edition
- **Safety**: `#![forbid(unsafe_code)]` with 0 unsafe blocks
- **Tests**: 9 deterministic AAA-pattern unit and integration tests passing offline
- **Component Status**: `Implemented`
- **Repository**: `https://github.com/AaryanSinghChauhan09/SigmaOS-skills`

## SigmaOS Fleet & Debian Parity Skills

Cross-cutting skills in `SigmaOS/skills/` and `~/.gemini/skills/`:
- `sigmaos-debian-derivative-development` — Debian & derivative-inspired component rules, SigmaOS identity, security, and verification gates.
- `sigmaos-debian-parity-and-packaging` — Debian `trixie` parity, `dpkg`/`apt`/`debconf`/`debootstrap`/`reprepro` tooling, deb822 `signed-by=` formats, and `.deb` overlay integration.
- `sigmaos-component-skill-scaffold` — Standard template for per-repo `.agents/skills/*/SKILL.md` files across all `SigmaOS-*` repositories.
- `sigmaos-missing-component-development` — End-to-end workflow for discovering, scaffolding, implementing, testing, and documenting both missing and existing SigmaOS components across 11 distro benchmarks.
- `sigmaos-swappable-components` — Swappable stack architecture (`SWAP.toml`) for kernel, init, display, desktop, WM, package manager, bootloader, config, and software stacks.
- `sigmaos-engineering-principles`, `sigmaos-fleet-and-wiki-sync`, `sigmaos-security-and-hygiene`, `sigmaos-distro-parity-and-swapping`, `sigmaos-web-suite-standards`.

Domain-specific skills in `~/.agents/skills/`:
- `sigmaos-universal-component-maintenance`, `sigmaos-engineering-principles-extended`, `sigmaos-package-management-maintenance`, `sigmaos-kernel-and-system-maintenance`, `sigmaos-cli-coreutils-maintenance`, `sigmaos-desktop-gui-maintenance`, `sigmaos-network-protocol-maintenance`, `sigmaos-security-auth-maintenance`, `sigmaos-storage-filesystem-maintenance`, `sigmaos-changelog-maintenance`.
