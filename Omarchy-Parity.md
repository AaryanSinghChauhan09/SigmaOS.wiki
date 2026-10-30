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

