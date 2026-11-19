# Quickshell Sovereign Desktop Shell

> [!NOTE]
> SigmaOS incorporates **Quickshell**, a high-performance QML-based status panel, launcher, and widget framework for Wayland compositors.

---

## 1. Architecture Overview

Quickshell replaces static CSS/JSON bars with reactive QML components:
- **Reactive UI**: Smooth 60/120 FPS Wayland layer-shell protocol integration.
- **Unified Bar & Dock**: Workspace indicators, system clock, AI subscription balance, audio sinks, and power management.
- **Fail-Safe Orchestration**: `sigmaos-quickshell` automatically launches Quickshell if available, falling back to Waybar seamlessly.

```bash
# Start or toggle the desktop shell
sigmaos-quickshell start
sigmaos-quickshell reload
sigmaos-quickshell status
```

---

## 2. Configuration & Customization

The Quickshell definition lives in:
```
~/.config/quickshell/shell.qml
```
Derived from:
```
config/omarchy/quickshell/shell.qml
```

It binds directly with native SigmaOS shell utilities:
- ⚡ **Launcher (`launcher.qml`)**: Full-screen QML application grid overlay with live search filtering.
- 🔔 **Notifications (`notifications.qml`)**: High-performance toast notification popups on Wayland top-right layer.
- 📊 **Desktop Widgets (`widgets.qml`)**: Ambient desktop canvas widgets on Wayland bottom layer displaying live system telemetry (CPU, RAM, Swap), active AI coding agent status, and quick-action launchers.
- 🤖 **AI Metrics**: Displays output from `sigmaos-agent-usage --json`.
- ⏻ **Session**: Dispatches to `wlogout`.

---

## 3. Developer Stacks Integration

SigmaOS includes automated provisioners for modern runtime stacks:
```bash
# Provision Mise, Docker, Tmux, Lazygit
./run.sh --dev-stacks core

# Provision Node.js LTS stack
./run.sh --dev-stacks node

# Provision Ruby on Rails stack
./run.sh --dev-stacks rails

# Provision PHP & Laravel stack
./run.sh --dev-stacks laravel
```

## See Also
- [Hyprland Desktop Environment](Hyprland-Desktop-Environment)
- [Omarchy 4+ Parity & AI Agentic Architecture](Omarchy-4-Parity-and-Agentic-Features)
