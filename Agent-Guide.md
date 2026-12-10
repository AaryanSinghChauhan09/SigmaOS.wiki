# Automation and Coding Agent Guide

This guide applies to automation operating in the SigmaOS connector and component repositories.

## Repository boundaries

- The connector owns `COMPONENTS.toml`, fleet tooling, and cross-repository metadata.
- Each component owns its implementation, APIs, tests, release evidence, and `COMPONENT.toml` contract.
- Long-form documentation belongs in the component's GitHub Wiki. Keep `.md` and `.txt` files off source `main` branches.
- Use the connector hub for fleet operations and prefer its dry-run options before changes that touch multiple repositories.

## Change discipline

- Read the owning repository's contribution and component contract before editing.
- Make focused, reviewable changes. Preserve unrelated user changes.
- Do not claim behavior, tests, hardware support, or release state without evidence.
- Keep secrets out of source, logs, and command output. Use authenticated GitHub CLI flows instead of reading credential files.
- Prefer reversible actions. Before archival or branch deletion, verify repository identity, ancestry, open pull requests, and ownership.
- Use `main` as the only persistent branch. Temporary feature branches are for focused work and are merged after required checks pass.
- Do not perform broad mass edits from registry metadata alone; inspect each target's actual repository state.

## Engineering

Follow the [engineering principles](Principles.md), [contribution guide](Contribution-Guide.md), and the owning component's declared contract. Prefer memory safety, least privilege, deterministic behavior, explicit interfaces, and the simplest design that meets the specification.

Focused workflow references: [component bootstrap](Agent-Component-Bootstrap.md), [fleet hygiene](Agent-Fleet-Hygiene.md), [package building](Agent-Package-Building.md), [QA gates](Agent-QA-Gates.md), [release engineering](Agent-Release-Engineering.md), [service daemons](Agent-Service-Daemon.md), and [upstream review](Agent-Upstream-Watch.md).

## Completion report

State the repositories changed, commits pushed, checks run, and any remaining limitation. Distinguish a registry declaration from implemented and verified behavior.
