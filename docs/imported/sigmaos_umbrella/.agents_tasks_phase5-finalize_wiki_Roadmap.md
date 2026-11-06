# Roadmap

SigmaOS is being built in phases. Each phase has a defined scope, exit gates, and a
completion report. This page tracks the overall trajectory toward a sovereign,
AI-native operating system.

---

## Current target: v0.9.0-alpha

The immediate milestone is the **v0.9.0-alpha** release. Its targets:

- A clean, minimal main branch holding only source and build config.
- A validated multi-repo architecture across four tiers.
- 7 core subsystem scaffolds, 8 desktop repos, and 146 component repos, all compiling
  independently.
- Complete project documentation: architecture, components, principles, governance,
  security, and this wiki.
- A do-ocratic governance model and contribution path ready for community participation.

v0.9.0-alpha is a developer-preview release: scaffolds compile and tests pass, but
cross-crate wiring and end-to-end boot are the next phase's work.

---

## Phase status

| Phase | Scope | Status |
|-------|-------|--------|
| Phase 1 | Consolidate, classify, scaffold core repos | ✅ Complete |
| Phase 2 | 7 core subsystem scaffolds + integration CI | ✅ Complete |
| Phase 3 | 8 desktop layer repos | ✅ Complete |
| Phase 4 | 146 component repos | ✅ Complete |
| Phase 5 | Finalize: docs, wiki, release prep | 🚧 In progress |

See the [Changelog](Changelog.md) for what each delivered phase produced.

---

## Phase 1 — Consolidate & Classify (Complete)

Scope: turn the monolithic codebase into a classified, dependency-graphed foundation ready
for multi-repo extraction.

- Clean main branch of non-code documentation (down to ~32 root items).
- Classify all 1,635 components with explicit `engine` and `category` fields (0 unknowns).
- Extract an explicit dependency graph (1,672 edges) and validate it as a DAG with zero
  cycles (DFS, Tarjan, Kahn).
- Scaffold 7 core repos + 1 docs repo with boilerplate.
- Design multi-repo CI/CD (5 new workflows, 28 audited, 0 breaking changes).

Exit: all 7 validation gates passed; main branch clean and ready for extraction.

---

## Phase 2 — Core Subsystem Scaffolds (Complete)

Scope: scaffold the 7 core subsystems as independently compilable crates and wire them
into cross-repo CI.

- Scaffold `kernel`, `filesystem`, `network`, `security`, `system`, `desktop`, `packages`.
- All 7 pass `cargo check --lib` with zero errors.
- 3,773 tests across the 7 subsystems.
- Normalize `.gitmodules` to consistent `src_modules/SigmaOS-<name>` naming.
- Add `submodule-cargo-check` matrix job to `cross-repo-integration.yml`.
- Document integration points (e.g. `system`'s stub `FsError` mirroring the filesystem
  crate's variants, marked for Phase 3 replacement).

Exit: boot chain compile check passed; CI wired; Phase 3 entry condition met.

---

## Phase 3 — Desktop Layer (Complete)

Scope: split the desktop stack into focused, independently compilable repos.

- 8 repos: compositor, window-manager, terminal, file-manager, text-editor,
  theme-engine, settings, app-framework.
- All 8 pass `cargo check --lib`; each carries 2 integration test files.
- Zero external dependencies in every scaffold (YAGNI).
- Each repo has a README, ADR-001, CI, and `COMPONENTS-entry.toml`.
- Design principles applied and documented: composition over inheritance, open-closed,
  interface segregation, accessibility-first, deterministic testing.

Exit: desktop layer ready to receive real backend wiring; Phase 4 prerequisites met.

---

## Phase 4 — Component Repos (Complete)

Scope: scaffold the broad userland ecosystem as 146 independent component repos.

- 146 component repos across 22 categories (system services, desktop/UI, themes,
  utilities, networking, security, package management, developer tools, documentation,
  media, and more).
- Each repo: `Cargo.toml`, `LICENSE` (MIT), `README.md`, `src/lib.rs`,
  `COMPONENTS-entry.toml`, CI.
- Manifest written to `PHASE4-MANIFEST.md`.
- Reusable CI template shared across repos.

Exit: 146 repos scaffolded; full component registry in place.

---

## Phase 5 — Finalize (In progress)

Scope: turn the scaffolded multi-repo system into a documented, releasable project.

- Architecture, components, principles, and governance documentation (this wiki).
- Getting-started, contributing, security, and changelog pages.
- Wiki push automation (`gh-wiki-push.sh`).
- Release prep for v0.9.0-alpha.

---

## Long-term vision

SigmaOS aims to be a **sovereign, AI-native operating system**: a system the user fully
controls, composed of replaceable open-source components, with an AI-native layer
available as a first-class subsystem.

The trajectory after v0.9.0-alpha:

1. **Cross-crate workspace unification.** Replace Phase 2/3 stubs with real imports from
   `sigmaos-kernel`, `sigmaos-filesystem`, and `sigmaos-security`. Unify the 7 core
   crates into a Cargo workspace.
2. **End-to-end boot.** A real kernel → filesystem → system init → desktop boot chain
   running on x86_64 and aarch64, validated by `boot-smoke` CI.
3. **Hardware integration.** Wire real drivers, the network stack, and the package
   manager to the lower tiers through stable interfaces.
4. **AI-native subsystem.** Bring the `ai` feature and runtime (`mozjs`,
   `nodejs-binary`, `JS-interpreter`) to first-class status for in-OS AI workloads.
5. **Sovereign packaging.** ISO builder, installer, and update paths producing a
   reproducible, user-controlled distribution.
6. **Community growth.** Do-ocratic governance, RFC process, and contribution model
   scaled to external contributors.

The layered, modular, minimal-kernel design is what makes this trajectory possible: each
step replaces or wires one layer without forcing a rewrite of the rest.

---

## Arch & Omarchy-Aligned Vision

### Rolling-Release Package Coordination (Arch-inspired)

Long-term, SigmaOS package management follows the Arch rolling-release model:
- `SigmaOS-packages-kit` models pacman's `Transaction` lifecycle (resolve → verify → install/remove/sync).
- `SigmaOS-packages-tools` adds signature verification (`verify-sig`) matching pacman's PGP model.
- `SigmaOS-plugin-marketplace` + `SigmaOS-plugin-registry` implement the AUR community-contribution model with `trust_score` + `votes` gating.
- `SigmaOS-ISO` implements archiso-style declarative profiles + makepkg PKGBUILD validation for reproducible builds.

Target: v1.0 ships a rolling-release pipeline where component updates propagate through the matrix CI nightly with no reinstall required.

### Curated Desktop Defaults (Omarchy-inspired)

Target: a SigmaOS desktop install delivers the curated defaults out of the box (Hyprland, foot, wofi, waybar, mako, pipewire, nautilus) and defers to user dotfiles for customisation:
- `SigmaOS-dots-configuration` (omadots model) manages declarative dotfile manifests with install/apply/backup/diff.
- `SigmaOS-mac-run` (omarchy-mac model) provides macOS app compatibility shims for users migrating from macOS.
- `SigmaOS-quickshell` (omarchy shell model) provides a keyboard-first fuzzy launcher over the curated .desktop catalogue.

### KISS Cleanup (Arch Way)

Tracked in `KissSimplificationChecklist`:
- [ ] Consolidate the 4 duplicated file-manager modules in `src/desktop/`.
- [ ] Enforce zero-dependency scaffolds as a CI gate (all new component repos must ship with empty `[dependencies]` until a concrete need exists).
- [ ] Quarterly YAGNI audit: remove components with zero downstream dependents and no active development.

---

## Architecture Overhaul Milestones

### Milestone 1 — SigmaOS Core Linux Desktop (Alpha) — 🟡 In Progress
ISO boots, installer works, package manager works, desktop loads, tuning profiles exist, GPU/audio works, update flow works. Smoke tests: boot → install → package install → update → login → desktop → audio → network → security.

### Milestone 2 — Linux + BSD Dual-Target Platform — Planned
Shared SigmaOS APIs with Linux and BSD backend adapters. Common desktop, config, package model. Backend adapters for systemd/rc.d, pacman/pkg, SELinux/pledge.

### Milestone 3 — SigmaOS Stable Release — Planned
Release channels (testing/stable), full QA suite, rollback validated, hardware support matrix, governance complete, docs parity verified, app ecosystem functional.

See [MILESTONES.md](https://github.com/AaryanSinghChauhan09/SigmaOS/blob/main/.agents/tasks/MILESTONES.md) for full success criteria.
