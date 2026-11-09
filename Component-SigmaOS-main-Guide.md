# SigmaOS-main implementation guide

## Workspace

The repository is the top-level Rust workspace and feature-status register for SigmaOS. Its `Cargo.toml` currently lists ten workspace crates:

- `sigma-adjustments`
- `sigma-bootloader`
- `sigma-display`
- `sigma-drivers`
- `sigma-kernel`
- `sigma-persona`
- `sigma-power`
- `sigma-system`
- `sigma-terminal`
- `sigma-file-manager`

The repository's `COMPONENT.toml` identifies the project as an alpha-stage system component and declares GPL-3.0-or-later.

## Recorded status

The feature-register snapshot dated 2026-11-05 contains 57 entries: 32 Integrated, 14 Prototype, 10 Proposed, and 1 Supported. These are project-maintained status labels, not independent evidence that the workspace builds or that a feature works on hardware.

That same register reports no verified QEMU x86_64 boot, installer code that still needs validation, update safety that has not been proven, and no real-hardware validation. Check the current source and CI before relying on any status.

## Documentation corrections

The repository README previously described eight modular crates and different feature-status counts. The current workspace manifest lists ten crates, and the feature register records the counts above. The README also made broader build and design-principle claims without linking validation evidence; this page keeps status claims tied to the feature register.

## Sources

- [SigmaOS-main repository](https://github.com/AaryanSinghChauhan09/SigmaOS-main)
- `Cargo.toml` — workspace members
- `COMPONENT.toml` — component identity, maturity, and license
- `feature-register.json` — feature status and validation gaps
