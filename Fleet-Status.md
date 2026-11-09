# SigmaOS fleet status

Audit snapshot: **2026-11-09 10:43 UTC**. Repository creation continued during the audit, so the branch check combines the initial fleet scan with follow-up checks of newly created repositories and size-zero repositories. These counts describe the account at that time; they are not a claim that every declared component is implemented.

## Branches and pull requests

- The umbrella `SigmaOS` repository has one branch, `main`.
- The account has **1,180** SigmaOS-prefixed repositories. **1,176** have a single `main` branch; **4** are empty and have no branch. No additional remote branches were found.
- The account-wide open-pull-request search returned no open pull requests.
- The four empty repositories are `SigmaOS-GTK-`, `SigmaOS-probe-delete-me`, `SigmaOS-sigma-system`, and `SigmaOS-wpa-supplicant`. `SigmaOS-wpa-supplicant` has a local checkout with an uncommitted source change; its remote remains empty.

## Root documentation

The live `main` branch root scan found two `.md` files, both `README.md`, and no `.txt` files. Those entrypoints are now rendered `README.rst` files in `SigmaOS-main` and `SigmaOS-alsa-utils`; a follow-up of the full 1,180-repository snapshot found **zero root `.md` or `.txt` files**. Their current overviews are linked from the component guides. The scan covers root files, matching the repository cleanup workflow; nested source documentation remains with its owning component.

## Registry and publication coverage

- `COMPONENTS.toml` contains **2,495 declarations**, **2,444 distinct names**, **45 repeated names**, and **2,417 distinct repository destinations** after normalizing SSH/HTTPS URL forms.
- All **1,180** live SigmaOS-prefixed account repositories are now represented in the registry. **1,235** declared SigmaOS-prefixed URLs are absent from the account.
- **850** new records were imported from GitHub descriptions and language metadata. They are marked **Unclassified** with unknown engines until their scope is reviewed.
- The workspace has **12,204** local SigmaOS-prefixed Git repositories; **1,222** registry component names lack a matching canonical local checkout.

These gaps need reconciliation before bulk repository creation or synchronization. Do not infer component maturity, API stability, build status, or hardware support from a registry record or repository name.

## Component-specific findings

- [SigmaOS-main](Component-SigmaOS-main-Guide.md): the workspace has ten crates. Its 2026-11-05 feature register records 57 status entries and explicitly reports no verified QEMU x86_64 boot.
- [SigmaOS-alsa-utils](Component-SigmaOS-alsa-utils-Guide.md): the current library is a CLI scaffold with no ALSA device or command integration. Its Cargo metadata and source SPDX header declare different licenses.
