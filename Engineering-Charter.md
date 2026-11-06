# SigmaOS Engineering Charter & Project Doctrine

> **The Guiding Rule**: Build fewer, stronger components. Define strict contracts. Keep the core stable. Only split into multiple repos when there is real isolation, clear ownership, and independent validation. Ensure the GitHub repositories and the GitHub Wiki match the real system architecture.

---

## 1. The Engineering Charter

SigmaOS adopts a unified engineering charter that governs every technical design, code contribution, code review, and release decision:

1. **Correctness, Clarity, and Maintainability Over Novelty**  
   We optimize for code correctness, clear abstractions, and long-term maintainability over speculative feature breadth.
2. **Small, Well-Bounded Components**  
   We prefer small, well-bounded components with explicit boundaries over sprawling, unmanageable monoliths.
3. **Minimum Viable Real OS First**  
   We build a stable, bootable, installable, package-managed core operating system before expanding desktop app breadth or theme variations.
4. **Repositories as Contracts**  
   We treat repositories as explicit API and runtime contracts (`COMPONENT.toml`), not merely folders or code dumps.
5. **Deterministic Boundary Validation**  
   We validate every subsystem boundary with deterministic unit tests (Arrange-Act-Assert), automated CI, and integration smoke checks.
6. **Public, Stable Architecture**  
   We keep architecture stable, documented, and public so contributors, auditors, and users can reason accurately about the system.
7. **Composition and Interface Segregation**  
   We favor composition and narrow interfaces over uncontrolled inheritance, horizontal coupling, and redundant abstractions.

---

## 2. Core Repository Strategy: The Hybrid Model

SigmaOS reconciles the single-repository versus multi-repository dichotomy through a disciplined **Hybrid Architecture**:

- **One Architecture Authority**:  
  Centralized design authority, contract schema (`COMPONENT.toml`), dependency DAG validation, and system integration specs defined canonically in `SigmaOS` and documented authoritatively in this Wiki.
- **Multiple Implementation Repositories**:  
  Subsystem and component repositories exist **only** when they satisfy all five isolation criteria:
  1. **Independently Buildable**: Builds cleanly under `cargo check` / `cargo build` with zero cyclic dependencies.
  2. **Independently Testable**: Verified hermetically via unit and contract tests without requiring live target hardware.
  3. **Contract-Driven**: Exposes a declared public interface and `COMPONENT.toml` manifest.
  4. **Low Coupling & High Cohesion**: Changes inside the component do not cascade breakage across sibling repositories.
  5. **No Duplicate Abstractions**: Implements a unique responsibility without duplicating existing components.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       ONE ARCHITECTURE AUTHORITY                            │
│                 Canonical Architecture, Contracts & DAG                     │
├──────────────────────────────────────┬──────────────────────────────────────┤
│ Tiers 0-1: Core OS Runtime           │ Tiers 2-3: Subsystems & Package Flow │
│  - SigmaOS-kernel                    │  - SigmaOS-security                  │
│  - SigmaOS-core                      │  - SigmaOS-policy                    │
│  - SigmaOS-boot                      │  - SigmaOS-firewall                  │
│  - SigmaOS-init                      │  - SigmaOS-hardware                  │
│  - SigmaOS-service-manager           │  - SigmaOS-drivers                   │
│  - SigmaOS-system                    │  - SigmaOS-packages                  │
│  - Sigma (Foundation Adjustments)    │  - SigmaOS-package-manager           │
│                                      │  - SigmaOS-apt / SigmaOS-dpkg        │
│                                      │  - SigmaOS-update / SigmaOS-keyring  │
├──────────────────────────────────────┼──────────────────────────────────────┤
│ Tier 4: Distribution & Deployment    │ Tier 5: Desktop Shell & Ecosystem    │
│  - SigmaOS-installer                 │  - SigmaOS-display-manager           │
│  - SigmaOS-live-iso                  │  - SigmaOS-session-manager           │
│  - SigmaOS-first-boot                │  - SigmaOS-desktop / window-manager  │
│                                      │  - SigmaOS-panel / launcher          │
│                                      │  - SigmaOS-settings / theme          │
│                                      │  - SigmaOS-notification              │
│                                      │  - SigmaOS-app-center / apps         │
└──────────────────────────────────────┴──────────────────────────────────────┘
```

---

## 3. Strict Repository Taxonomy & Governance

Every repository in the SigmaOS ecosystem is explicitly categorized into one of six classes:

| Class | Purpose | Rules & Gates |
|:---|:---|:---|
| **Core** | Fundamental execution path (kernel, boot, init, package flow, session). | Strict review, 100% CI pass, ABI stability, zero unmanaged dependencies. |
| **Compatibility** | Interoperability layers (Debian/Ubuntu APT, Arch PKGBUILD, Linux Mint tools). | Strictly isolated adapters; cannot pollute core data structures. |
| **Interface** | IPC specifications, D-Bus interfaces, and Wayland protocol extensions. | Schema validation, backward compatibility enforcement. |
| **App** | Curated native desktop applications (Terminal, Editor, Files, Calculator). | Human Interface Guidelines (HIG) compliance, sandboxed permissions. |
| **Experimental** | Research, prototype features, exploratory modules. | Explicitly excluded from the production live ISO boot path. |
| **Archive** | Deprecated, superseded, or consolidated repositories. | Read-only state; preserved for history and provenance. |

### Anti-Fragmentation Gate: When Repositories May NOT Be Created
No repository may be created if:
- It duplicates an existing abstraction (e.g., duplicate GTK wrappers or multiple sound indicators).
- It lacks an explicit interface contract or `COMPONENT.toml`.
- It lacks a deterministic test plan.
- It is not required for the boot $\rightarrow$ install $\rightarrow$ package $\rightarrow$ desktop path.

---

## 4. Quality Readiness Gates

Before any component repository is marked **Active (Alpha, Beta, or Stable)**, it must pass the **Repo Readiness Gate**:

1. **Clean Main Branch**: Exactly one authoritative branch (`main`). No redundant development or feature branches left on remote.
2. **Codebase Cleanliness**: Source code and build manifests only. Zero `.md` or `.txt` files polluting repository root or source trees; all documentation is synchronized into `SigmaOS.wiki`.
3. **Compiler Verification**: Clean compilation (`cargo check --lib`) with zero warnings and zero errors.
4. **Deterministic Unit Testing**: Hermetic unit test suite adhering to Arrange-Act-Assert (AAA) conventions with 100% test pass rate.
5. **No Secret or Stale Dependencies**: All dependencies declared explicitly in `Cargo.toml` and verified in `COMPONENT.toml`.
6. **Error Handling**: Strong typing with `Result<T, E>`; no unhandled `unwrap()` calls on boundary paths.

---

## 5. The Principle-Driven Growth Rules

To maintain long-term product discipline, SigmaOS enforces five immutable growth rules:

1. **Layer Stability Gate**: We will not add a new subsystem repository until the layer directly beneath it is stable and proven.
2. **Core Before Breadth**: We will not expand app and theme scope before boot, install, and package systems are validated.
3. **Code Over Claims**: We will not claim a feature exists until there is code, deterministic unit tests, and smoke test evidence.
4. **Zero Duplicate Abstractions**: When two components perform overlapping functions, they must be merged or one archived.
5. **Anti-Drift**: The GitHub repositories and the GitHub Wiki must mirror one another; architectural drift is treated as a critical defect.
