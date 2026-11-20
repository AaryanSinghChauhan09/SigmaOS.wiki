# SigmaOS Connector Repository

The `SigmaOS` repo is the **connector / control plane** for the `SigmaOS-*`
component fleet. It contains no OS implementation — only the registry, the
canonical component scaffold, and the shell hub used to orchestrate the
component repositories.

## What lives here

| Path | Purpose |
|---|---|
| `COMPONENTS.toml` | Full fleet registry (~3,300 component declarations) |
| `COMPONENTS-ACTIVE.toml` | Active subset used by the hub |
| `COMPONENT.toml` | This repo's own component metadata |
| `CONSOLIDATION.toml` / `consolidation-map.yaml` | Suite consolidation mappings |
| `templates/component/` | Canonical component scaffold (`ComponentLifecycle` trait + `ComponentRegistry`, SOLID) |
| `scripts/sigma_hub.sh` | Fleet hub: list/status/audit/connect/create/upgrade/sync/push/search/info/depends/families/consolidate/dupes/health/graph/verify/batch/test |
| `scripts/lib/component.sh` | Shared hub library |
| `scripts/audit_*.py`, `classify_components.py`, `validate_component_registry.py` | Fleet audit/validation tooling |
| `scripts/sigmaos_doctor.sh` | Connector health check (`make doctor`) |
| `scripts/sync_wiki*.sh`, `sync_*github*.sh` | Wiki/GitHub synchronization |
| `Makefile` | `make verify` / `make hub-*` entry points |
| `archive/legacy/` | Pre-modularization payloads kept for reversible recovery |

## What moved out (2026-11-20 modularization)

- **ISO pipeline** → `SigmaOS-ISO` repo (`iso/archiso/`, `build_archiso.sh`,
  `qemu_iso_boot.sh`, `build-iso.yml`, `boot-smoke.yml`). ISO releases now
  publish under SigmaOS-ISO.
- **`bin/` tools** (~55 `sigmaos-*` shell tools) → `SigmaOS-system-tools`.
- **`src/` + `tests/`** (Rust monolith) → `SigmaOS-kernel`.
- **OS packaging/config fragments** (`aports`, `debian`, `iso_root`,
  `pkgbuild`, `portage`, `installer`, `pkgs_archive`, desktop/launch/QEMU
  scripts, Rust-based CI workflows) → `archive/legacy/` pending migration
  to their owning component repos.

## Daily use

```bash
make verify          # registry audits + shell lint + doctor (read-only)
make doctor          # connector health check
make hub-list        # inventory of component repos
make hub-health      # fleet health summary
make hub-connect NAME=SigmaOS-foo   # clone a component repo
make hub-sync ARGS=--push           # pull/push component checkouts
make hub-test ARGS=--local          # cargo test across local fleet
```

## Rules

- One component per `SigmaOS-<name>` repo; one `main` branch per repo.
- Prefer `--dry-run` before mutating hub operations.
- Consolidation is archive-first, never blind deletion.
- No secrets in the repo; docs live in this Wiki, not root-level `.md`.
