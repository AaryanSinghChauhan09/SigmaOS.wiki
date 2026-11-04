# Omarchy parity: what SigmaOS should learn

This page records **inspirations and acceptance criteria**, not claims that SigmaOS
already implements Omarchy features. Omarchy is an opinionated Arch-based desktop
project whose public materials emphasize fast installation, keyboard-first
navigation, coherent theming, simple updates, and agent-friendly customization.

## Useful patterns to borrow

| Omarchy pattern | SigmaOS adaptation | Evidence required |
|---|---|---|
| Opinionated defaults | Publish a small, tested SigmaOS default profile | Bootable or QEMU demonstration and a reproducible configuration |
| One theme changes the whole desktop | Define a versioned theme contract shared by shell, notifications, terminal, and lock screen | Screenshot plus automated configuration validation |
| Discoverable keyboard navigation | Maintain a single shortcut registry and expose it from the desktop | Registry test and an interactive smoke test |
| Fast installation and recovery | Make install, update, and rollback one documented workflow | QEMU install/update/rollback transcript |
| Agent-assisted troubleshooting | Expose read-only diagnostics with least-privilege boundaries | Security review and failure-mode tests |
| Small, composable extensions | Treat components and plugins as signed, versioned interfaces | Metadata validation, provenance, and upgrade tests |
| Separate runtime from pre-install settings | Keep installed runtime, image defaults, and target-system configuration in explicit SigmaOS component boundaries | Dependency graph and clean-install artifact inspection |
| Separate system setup from per-user finalization | Give privileged setup and user-session setup distinct entry points, logs, and failure reports | Repeatable install trace plus user-session integration evidence |
| Idempotent hardware setup | Make hardware provisioning safe to rerun and usable when first boot has limited connectivity | Repeated-run state comparison and offline image test |
| One authoritative manual | Keep the user manual in the docs source of truth and link component-specific instructions from it | Link check and documentation review |

## Upstream implementation references

These patterns come from Omarchy's documented structure and setup guidance,
not assumptions based on its appearance:

- The [Omarchy README](https://github.com/omacom/omarchy) identifies `manual/`
  as the authoritative manual source.
- Its [file layout guide](https://github.com/omacom/omarchy/blob/quattro/docs/file-layout.md)
  separates the runtime package from pre-install settings and describes the
  system-side install orchestration.
- Its [install-script guide](https://github.com/omacom/omarchy/blob/quattro/agents/skills/install-scripts.md)
  distinguishes system setup from per-user finalization and requires hardware
  setup leaves to be idempotent because they can run on first boot, potentially
  offline.

For SigmaOS, these are design cues. They become acceptance criteria only when
an implementation location, owner, and observable verification path are
recorded above.

## Current SigmaOS adaptation

[`scripts/sigma_omarchy_bootstrap.sh`](https://github.com/AaryanSinghChauhan09/SigmaOS/blob/80495d15d4/scripts/sigma_omarchy_bootstrap.sh)
is now a dry-run-first configuration stager. With `--apply`, it copies only
the bundled Hyprland, Waybar, and Ghostty files when their destinations are
absent, preserves existing conflicting files, and uses `XDG_CONFIG_HOME` when
set. It does not install packages or fonts. This establishes repeatable,
non-destructive staging behavior; desktop runtime integration has not yet been
verified.

## What we will not copy blindly

SigmaOS should not claim feature parity from a design document, import another
project's branding, or trade away security for convenience. Every parity item must
identify an implementation location, an owner, a test, and a user-visible result.

## Relationship to the broader program

The repository-wide sequencing, component tiers, and definition of done are in
[SigmaOS-Omarchy-Inspired-Improvement-Program](SigmaOS-Omarchy-Inspired-Improvement-Program).

## References

- [Omarchy project](https://github.com/omacom/omarchy)
- [Omarchy website](https://omarchy.org/)
- [SigmaOS capability matrix](https://github.com/AaryanSinghChauhan09/SigmaOS/blob/main/CAPABILITY_MATRIX.toml)

