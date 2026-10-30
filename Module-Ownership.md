# SigmaOS Source Module Ownership

The main repository remains the integration branch. Source modules are mapped
to owning component repositories in `components/MODULE_OWNERSHIP.toml`.

The validator checks that every mapped path exists and every owner is a
published repository. Code is extracted only after the owner has a stable API,
tests, CI, licensing, and release procedure.

Current ownership groups:

- `SigmaOS-core`: architecture, boot, kernel, init, process, syscall, loader,
  and memory.
- `SigmaOS-services`: networking, wireless, storage, audio, Bluetooth, and
  power.
- `SigmaOS-shell`: compositor, shell, and Quickshell integration.
- `SigmaOS-desktop`: desktop UX, accessibility, and notifications.
- `SigmaOS-config`: customization and theming.
- `SigmaOS-tools`: packages, installer, updates, and recovery.
- `SigmaOS-apps`: software center and browser integration.
- `SigmaOS-brand`: brand assets.
