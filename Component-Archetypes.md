# SigmaOS Component Archetypes

Every generated `SigmaOS-*` repository implements one of twelve Rust
archetypes, selected by `generate_sigmaos_components.py::pick_archetype()`.
Each archetype is a small, fail-fast, deterministic library with unit tests.

## Archetype catalog

| Archetype | Marker | Inspired by | Used for |
|-----------|--------|-------------|----------|
| `tool` | `commands: status, version, help` | Unix philosophy | CLI-style subcommand dispatch |
| `registry` | `RegistryError` | — | Named-entry registries (managers, dashboards) |
| `service` | `ServiceState` | systemd | Lifecycle state machine (idle/running/stopped) |
| `plugin` | `pub trait Plugin` | plugin systems | Trait-object plugin registries |
| `parser` | `MissingSeparator` | INI/config parsers | `key = value` config parsing |
| `asset` | `AssetRegistry` | GTK/Omarchy theming | name → resource-path registries |
| `plan` | `StepFailed` | installers | Ordered executable step plans |
| `pkgbuild` | `BadPkgrel` | **Arch Linux** | PKGBUILD metadata + render |
| `unit` | `BadUnitName` | **Arch/systemd** | `.service`/`.timer`/`.mount` unit files |
| `desktop` | `BadMonitor` | **Omarchy/Hyprland** | monitors, keybinds, exec-once |
| `ini` | `IniConfig` | GTK/KDE dotfiles | `[section]` + `key = value` configs |
| `rule` | `RuleFile` | udev/sysctl/tmpfiles | `KEY OP VALUE` rule files |

## Arch Linux–inspired archetypes

### `pkgbuild`
Validated PKGBUILD model: pacman naming rules (`[a-z0-9@._+-]`),
`pkgrel >= 1`, target-arch whitelist (`x86_64`, `any`, `aarch64`,
`armv7h`, `i686`), `source`/`sha256sums` pairing, deterministic render.

### `unit`
Sectioned unit-file model (`[Unit]`, `[Service]`, `[Install]`, `[Socket]`,
`[Timer]`, `[Mount]`, …) with suffix validation and canonical section order.

### `rule`
udev/sysctl/sysusers/tmpfiles-style rules: match + action `KEY OP VALUE`
tokens, operator whitelist, explicit rule boundaries.

## Omarchy–inspired archetypes

### `desktop`
Hyprland/waybar-style shell config: monitor specs (`WxH@R`, `preferred`,
`highres`), `bind=MODS, key, dispatcher, arg` keybinds, `exec-once`
commands, deterministic render.

### `ini`
GTK/KDE/Omarchy dotfile configs: globals plus sorted `[sections]`,
duplicate-key rejection.

## Re-routing

`upgrade_archetype_mismatches.py` (dry-run by default, `--apply` to
execute) re-upgrades any repo whose generated `src/lib.rs` no longer
matches the router's choice. Marker strings above are how each
archetype is detected in existing files.
