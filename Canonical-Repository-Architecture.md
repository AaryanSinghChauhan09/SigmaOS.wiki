# Canonical SigmaOS Repository Architecture

SigmaOS uses one integration repository and a small set of intentional
component repositories. The machine-readable contract is
`REPOSITORY_ARCHITECTURE.toml` in the main repository.

| Repository | Responsibility |
| --- | --- |
| SigmaOS | Integration, releases, evidence, issue triage |
| SigmaOS-core | Boot, kernel boundary, init, ABI, base system |
| SigmaOS-shell | Wayland session, compositor, window management, bar |
| SigmaOS-services | Network, audio, Bluetooth, power, auth, storage, backup |
| SigmaOS-desktop | Settings, notifications, accessibility, applets |
| SigmaOS-config | Schemas, profiles, defaults, themes, migrations |
| SigmaOS-apps | Curated applications and integrations |
| SigmaOS-tools | Installer, ISO, updater, rollback, packaging, CI |
| SigmaOS-docs | Manual, installation, troubleshooting, architecture |
| SigmaOS-brand | Identity, themes, screenshots, marketing assets |

Repositories are created or extracted only when they have an owner, stable
interface, tests, licensing, CI, and a release path. The architecture is
intentionally smaller than the historical component list to reduce coupling
and avoid unmanaged repository islands.

All repositories use `main` as their canonical integration branch. Pull
requests remain review- and CI-gated.

The canonical component repositories have been published with initial
contracts. They are intentionally small starting points, not claims of full
component implementation.
