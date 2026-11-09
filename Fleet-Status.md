# SigmaOS fleet status

Audit snapshot: **2026-11-09 10:32 UTC**. Repository creation continued during the audit, so the branch check combines a scan of the first 1,170 repositories with a follow-up of the ten newer repositories. These counts describe the account at that time; they are not a claim that every declared component is implemented.

## Branches and pull requests

- The umbrella `SigmaOS` repository has one branch, `main`.
- The account has **1,180** SigmaOS-prefixed repositories. **1,175** have a single `main` branch; **5** are empty and have no branch. No additional remote branches were found.
- The account-wide open-pull-request search returned no open pull requests.
- The five empty repositories are `SigmaOS-GTK-`, `SigmaOS-probe-delete-me`, `SigmaOS-sigma-system`, `SigmaOS-wpa-supplicant`, and `SigmaOS-arch-llvm`. `SigmaOS-wpa-supplicant` has a local checkout with an uncommitted source change; its remote remains empty.

## Root documentation

The live `main` branch root scan found only two `.md` files, both `README.md`, and no `.txt` files. Those entrypoints are now rendered `README.rst` files in `SigmaOS-main` and `SigmaOS-alsa-utils`; their current overviews are linked from the component guides. The scan covers root files, matching the repository cleanup workflow; nested source documentation remains with its owning component.

## Registry and publication coverage

- `COMPONENTS.toml` contains **1,645 declarations**, **1,594 distinct names**, **45 repeated names**, and **1,569 distinct repository URLs**.
- Of **1,565 SigmaOS-prefixed URLs** declared for the account, **330** currently resolve to account repositories; **1,235** are absent.
- **850** live SigmaOS-prefixed account repositories are not represented in the registry.
- The workspace has **12,204** local SigmaOS-prefixed Git repositories, while **1,198** registry component names lack a matching canonical local checkout.

These gaps need reconciliation before bulk repository creation or synchronization. Do not infer component maturity, API stability, build status, or hardware support from a registry record or repository name.

## Component-specific findings

- [SigmaOS-main](Component-SigmaOS-main-Guide.md): the workspace has ten crates. Its 2026-11-05 feature register records 57 status entries and explicitly reports no verified QEMU x86_64 boot.
- [SigmaOS-alsa-utils](Component-SigmaOS-alsa-utils-Guide.md): the current library is a CLI scaffold with no ALSA device or command integration. Its Cargo metadata and source SPDX header declare different licenses.
