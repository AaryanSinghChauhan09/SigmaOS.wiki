# SigmaOS

SigmaOS is a modular operating-system project coordinated through a connector repository and separate component repositories. Component implementation status must be established from each repository's source, CI, and release evidence.

The current shipping target is an Arch-derived x86_64 distribution. Its ISO pipeline and signed package overlay are maintained in separate repositories. Experimental package-management and custom-kernel work do not replace the stock Arch kernel or `pacman`/`libalpm` in the shipped system.

## Product contract

- **Base system:** official Arch Linux packages and repositories.
- **Host package authority:** `pacman`/`libalpm`; SigmaOS additions use the signed `repo.sigmaos` overlay without shadowing Arch package names.
- **Bootable image:** built and released by [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO).
- **Experimental tracks:** `sigpkg` and custom microkernel work are research components, not the host package authority or shipped kernel.

The current shipping target is x86_64 with BIOS and UEFI paths tested in QEMU. Physical Secure Boot enforcement, end-to-end installation, snapshot rollback, and NVIDIA support remain experimental until their CI or hardware evidence is published.

## Quick start

Build or validate the live ISO from its owning repository:

```sh
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-ISO.git
cd SigmaOS-ISO
scripts/build_archiso.sh --validate-only
```

Use the connector to inspect the component fleet:

```sh
git clone https://github.com/AaryanSinghChauhan09/SigmaOS.git
cd SigmaOS
./scripts/sigma_hub.sh list status
make verify
```

## Start here

- [User guide](User-Guide.md) — install, run, desktop, and distro-migration guides.
- [Architecture](Architecture.md) — repository boundaries and integration guidance.
- [Component index](Components.md) — generated from `COMPONENTS.toml` in the connector.
- [Component API notes](Components/Index.md) — per-component API surface pages (2,081-page API notes section).
- [Fleet status](Fleet-Status.md) — dated local audit results and their limits.
- [Principles](Principles.md) — engineering and collaboration guidance.
- [Contribution guide](Contribution-Guide.md) — contribution steps, review, and repository conventions.
- [Branch and pull-request hygiene](Branch-And-PR-Hygiene.md) — branch review and consolidation policy.
- [Agent guide](Agent-Guide.md) — working rules for automation and coding agents.
- [Component contract template](Component-Contract-Template.md) — scope and interface planning for new components.
- [Historical documentation note](Historical-Documentation.md) — identifies superseded connector build notes.
- [Documentation policy](Documentation-Policy.md) — source branch rules and Wiki update workflow.
- [Component fleet implementation notes](Component-Fleet-Implementation-Status.md) — scope and evidence policy.
- [Fleet Development Program](Fleet-Development-Program.md) — staged component, consolidation, parity, and Wiki work.
- [Remaining Work & Next Steps](REMAINING_WORK.md) — prioritized backlog: Debian-track release gates, dpkg/apt parity queue, fleet breadth.
- [Competitor Parity & Gap Matrix](Competitor-Parity-And-Gap-Matrix.md) — consolidated Linux/BSD/microkernel parity & quota-aware roadmap.
- [Debian-Inspired Edition & Packaging Guide](Debian-Edition-And-Packaging-Guide.md) — `trixie` live/installer profile, `trixie-sigmaos` `.deb` overlay, toolchain crates, and `make debian-audit`.
- [Coming from Debian](Coming-From-Debian.md) — migration/upgrade notes for Debian trixie users: install paths, point-release model, overlay differences, known gaps.
- [Debian edition parity checklist](Debian-Edition-Parity-Checklist.md) — live vs installed vs Arch flagship parity matrix and remaining gaps.
- [Per-Repo Skills & Agent Governance](Per-Repo-Skills-And-Agent-Governance.md) — fleet-wide `.agents/skills/` maintenance skills & verification gates.
- [Plans & design notes index](Plans-and-Design-Index.md) — standalone planning pages for future components, distro derivatives, and design notes.

## Key repositories

- [SigmaOS connector](https://github.com/AaryanSinghChauhan09/SigmaOS) owns the component registry and fleet tooling.
- [SigmaOS ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) owns the Archiso profile, live image, and boot validation.
- [SigmaOS package overlay](https://github.com/AaryanSinghChauhan09/SigmaOS-repo) owns signed `repo.sigmaos` packages and release signing.

## Source of truth

The [SigmaOS connector repository](https://github.com/AaryanSinghChauhan09/SigmaOS) owns the component registry and fleet tooling. Individual component repositories own their code, APIs, tests, and release status. Generated component pages describe registered metadata and must not be treated as proof that a feature is implemented.
