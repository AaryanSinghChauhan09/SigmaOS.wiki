# SigmaOS Substrate Sandbox & Isolation Container

## Overview
To provide a dedicated environment that runs exactly like an independent Arch / Omarchy userspace while safely running directly on top of your Linux Mint host, SigmaOS includes an **Isolated Sandbox Container** (`scripts/sigmaos_sandbox_container.sh`, also accessible directly via `sigmaos-sandbox` or `./run.sh --sandbox`).

## Key Capabilities & Hardware Passthrough
- **Bubblewrap (`bwrap`) Unprivileged Namespaces**: Creates a sandboxed user, mount, and UTS namespace without requiring root (`sudo`). Host OS remains completely untouched and safe.
- **Full Graphical UI Passthrough**:
  - Mounts `/tmp/.X11-unix` and `${XDG_RUNTIME_DIR}` sockets for both X11 (`DISPLAY`) and Wayland (`WAYLAND_DISPLAY`).
  - Passes `${XAUTHORITY}` credentials seamlessly.
  - WebKit2 sandbox flags configured (`WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1`, `WEBKIT_DISABLE_COMPOSITING_MODE=1`) to prevent nested sandbox rendering freezes.
- **GPU Hardware Acceleration (DRM/DRI)**:
  - Mounts `/dev/dri` and `/sys` to allow Mesa, OpenGL, and Vulkan to query device capabilities and render at full native GPU speeds.
- **Audio Device Passthrough**:
  - Mounts `/dev/snd` for ALSA, PipeWire, and PulseAudio sound playback and speech synthesis.
- **Filesystem Virtualization**:
  - Mounts `/sigmaos` directly from your local repository.
  - Mounts `$HOME` with preservation of dotfiles and user configurations.
  - Keeps host `/usr`, `/lib`, `/bin`, `/sbin`, and `/etc` read-only for complete immutability.
  - Priority `PATH` includes `$HOME/.cargo/bin`, `/sigmaos/bin`, and `$HOME/.local/bin`.

## Running the Sandbox

### 1. Interactive Shell Session
```bash
# Launch interactive sandbox session
sigmaos-sandbox
# Or via run.sh:
./run.sh --sandbox
```
Inside the container:
```
==> Launching SigmaOS Isolated Sandbox Substrate...
[✓] Utilizing Bubblewrap (bwrap) unprivileged user namespace sandbox with GUI passthrough...
[✓] Inside SigmaOS Isolated Substrate with GUI Passthrough.
    Commands: sigmaos --gui, sigmaos --native, sigmaos --doctor, run.sh
sigmaos-box:~$
```

### 2. Direct Command Execution
You can execute any command directly inside the container without entering an interactive shell:
```bash
# Run graphical desktop inside sandbox
sigmaos-sandbox sigmaos-gui

# Run native GTK3 desktop inside sandbox
sigmaos-sandbox sigmaos-native

# Run 39-point Omarchy diagnostics doctor
sigmaos-sandbox sigmaos-doctor

# Check version
sigmaos-sandbox sigmaos-version
```

## Troubleshooting
- **Display connection error (`Cannot open display`)**: Ensure `DISPLAY` is exported on the host (e.g. `export DISPLAY=:0`) before launching `sigmaos-sandbox`.
- **GPU device warnings**: Ensure current user is in `video` and `render` groups on the host OS.
