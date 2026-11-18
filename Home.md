# SigmaOS

SigmaOS is a free and open-source operating-system project organized around independently described components. Arch Linux, Linux Mint, and Omarchy are project inspirations; their designs and policies are not automatically SigmaOS guarantees.

## Start here

- [Running SigmaOS Like Arch and Omarchy](Running-SigmaOS-Like-Arch-and-Omarchy.md) — runtime guide, personas, and GUI modes.
- [GUI Quick Start & Troubleshooting](GUI-Quick-Start-and-Troubleshooting.md) — GUI launch methods, troubleshooting, and font management.
- [Omarchy Desktop Parity](Omarchy-Desktop-Parity.md) — desktop parity, Wallust dynamic themes, and system doctor.
- [Architecture](Architecture.md) — component boundaries and how integrations are described.
- [Engineering principles](Principles.md) — decision guidance for design and implementation.
- [90-Day Launch Roadmap](SigmaOS-90-Day-Launch-Roadmap.md) — 6-phase plan from consolidation to 1.0 General Availability.
- [Periodic Development Tasks](Periodic-Development-Tasks.md) — daily, weekly, and monthly maintenance checklists and verification gates.
- [Component index](Components.md) — generated index of registered components.
- [Component index overview](Component-Index.md) — how the registry and component pages fit together.
- [Fleet status](Fleet-Status.md) — current repository, branch, pull-request, and registry audit.

## Source of truth

The [SigmaOS repository](https://github.com/AaryanSinghChauhan09/SigmaOS) owns the component registry in `COMPONENTS.toml`. The registry records component names, repository URLs, categories, languages, visibility, declared dependencies, and inspirations. The generated component pages expose that metadata; they do not certify that a repository exists, is public, builds, or implements its description.

Each registered component has a dedicated wiki page. Its linked repository owns the implementation, releases, and implementation-specific documentation. Update registry metadata and its generated wiki pages together when ownership, repository URL, or integration metadata changes.

## Repository and branch status

As checked on 2026-11-09, the SigmaOS umbrella repository uses `main` as its default and only branch, has no open pull requests, and has no root-level `.md` or `.txt` files. This is a point-in-time check of the umbrella repository; it does not establish the branch or pull-request status of every component repository.

The GitHub Wiki is maintained on its `master` branch, following GitHub Wiki's repository convention. Its branch history was consolidated with the former `main` history on 2026-11-09. Component repositories use their own GitHub default branch and contribution workflow.

## Registry snapshot

The current registry contains **2,495 declarations** for **2,444 distinct component names**. Repeated names and conflicting metadata remain visible for reconciliation rather than being silently treated as separate implementations. The generated [component index](Components.md) is the authoritative listing; counts can change when `COMPONENTS.toml` changes.
