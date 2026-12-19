# SigmaOS Init System v1 — PID-1 Boot Orchestrator

## Overview
`SigmaOS-init v1` is the PID-1 service manager and boot orchestrator for SigmaOS. It draws inspiration from **systemd** (Arch Linux / Debian) and **OpenRC** (Gentoo), combining the safety of a pure-Rust implementation with structured dependency ordering, supervised service respawn, and declarative unit files.

## Architecture

```mermaid
flowchart TD
    A["Emergency / Rescue Target"] --> B["SysInit Target\n(udev, mount, cryptsetup)"]
    B --> C["Multi-User Target\n(NetworkManager, SSH, cron)"]
    C --> D["Graphical Target\n(PipeWire, Hyprland, Waybar)"]
```

## Key Components

### 1. Boot Targets
| Target | Description |
|--------|-------------|
| `sysinit.target` | Hardware init: udev, mounts, crypto |
| `multi-user.target` | Network, SSH, background services |
| `graphical.target` | Wayland session: Hyprland + Waybar |
| `rescue.target` | Minimal single-user shell |
| `emergency.target` | Read-only root emergency shell |

### 2. Service Unit Lifecycle
```
Dead → Starting → Running → Stopping → Dead
                 ↘ Failed → Restarting → Starting
```
- **Restart Policies**: `Never`, `OnFailure`, `Always`
- **Exponential Back-off**: respawn delay doubles per failure (100ms → 200ms → 400ms …) capped at 30s.

### 3. Dependency Resolution (Topological Sort)
Units declare `After=` and `Requires=` relationships. The init manager resolves startup order via Kahn's BFS topological sort, detecting and rejecting cyclic dependencies at boot time.

### 4. Default SigmaOS Service Units
| Unit | Description | Target |
|------|-------------|--------|
| `sigma-udev` | udev device manager | sysinit |
| `sigma-network` | NetworkManager / IWD | multi-user |
| `sigma-pipewire` | PipeWire audio server | graphical |
| `sigma-hyprland` | Hyprland Wayland compositor | graphical |
| `sigma-waybar` | Waybar status panel | graphical |

### 5. Unit File Generation
Produces systemd-compatible `.service` unit files:
```ini
[Unit]
Description=SigmaOS Hyprland Wayland Compositor
After=sigma-pipewire sigma-network
Requires=sigma-network

[Service]
ExecStart=/usr/bin/Hyprland
Restart=on-failure
RestartSec=100ms

[Install]
WantedBy=graphical.target
```

## Verification
- **Unit Tests**: 8 passing AAA-style unit tests
- **Safety**: `#![forbid(unsafe_code)]`
- **Inspirations**: systemd (Arch/Debian), OpenRC (Gentoo), runit (Void Linux)

## See Also

- [SigmaOS Home](Home)
