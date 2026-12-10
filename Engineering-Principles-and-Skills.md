# Engineering Principles & AI Agent Skills

All SigmaOS repositories and AI agents uphold the following core standards, codified as reusable skills in `.agents/skills/` and `~/.gemini/skills/`:

1. **`sigmaos-engineering-principles`**: SOLID, GRASP, DRY, KISS, YAGNI, Gall's Law, Power of Ten, Zero-Copy, Cache-Conscious Design, Fail-Fast, Defensive Programming, AAA + FIRST testing, No-Demo/No-Stub, `#![forbid(unsafe_code)]`, SigmaOS-only identity.
2. **`sigmaos-security-and-hygiene`**: Zero hardcoded secrets (env vars / secret manager only), SHA-pinned GitHub Actions, single `main` branch (feature branches only for tests, merged after pass), rolling-release model, clean `main` tree.
3. **`sigmaos-distro-parity-and-swapping`**: Swappable OS stack contracts and Linux/BSD fallback parity.
4. **`sigmaos-web-suite-standards`**: Zero-CDN offline-first PWA architecture, Service Worker caching, autosave, and checksummed recovery.
5. **`sigmaos-fleet-and-wiki-sync`**: `COMPONENT.toml` / `COMPONENTS.toml` consistency, `sigma_hub.sh` interconnectivity, and consolidated GitHub Wiki synchronization.
6. **`sigmaos-debian-parity-and-packaging`**: Debian stable parity standards (`dpkg`/`apt`/debconf/rootfs), deb822 & archive formatting, override-file injection, `-a`/`-A`/`--arch` filtering, RAII rollback guards, cross-arch QEMU emulator staging, `#![forbid(unsafe_code)]`, and FIRST+AAA CLI verification.
6. **`sigmaos-debian-parity-and-packaging`**: Debian stable parity standards (`dpkg`/`apt`/debconf/rootfs), deb822 & archive formatting, override-file injection, `-a`/`-A`/`--arch` filtering, RAII rollback guards, cross-arch QEMU emulator staging, `#![forbid(unsafe_code)]`, and FIRST+AAA CLI verification.
