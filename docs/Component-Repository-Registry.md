# SigmaOS Component Repository Registry

The main SigmaOS repository is the integration point. Component repositories
are created only when a component has a stable interface, an owner, tests, a
license, and a release path. The machine-readable source is
`components/SIGMAOS_COMPONENT_REGISTRY.toml` in the main repository.

The nine canonical repositories are now published: `SigmaOS-core`,
`SigmaOS-shell`, `SigmaOS-services`, `SigmaOS-desktop`, `SigmaOS-config`,
`SigmaOS-apps`, `SigmaOS-tools`, `SigmaOS-docs`, and `SigmaOS-brand`. The
repositories currently contain initial responsibility contracts; implementation
extraction and release integration remain evidence-gated.

Additional component repositories now published: `SigmaOS-nvme`,
`SigmaOS-wifi`, and `SigmaOS-desktop-session`. `SigmaOS-network-manager` and
`SigmaOS-guide` are pending GitHub repository-creation rate limiting and are
not counted as published until verified.

Missing capabilities are assigned to canonical owners before repository
extraction: bootloader, kernel, init, and ACPI belong to `SigmaOS-core`; NVMe,
Wi-Fi, storage, and network management belong to `SigmaOS-services`; graphics
and the session belong to `SigmaOS-shell`; accessibility belongs to
`SigmaOS-desktop`; installer, packages, updates, and rollback belong to
`SigmaOS-tools`; applications belong to `SigmaOS-apps`.

## Critical first

| Component | Proposed repository | Current status | Capability |
| --- | --- | --- | --- |
| Bootloader | SigmaOS-bootloader | Planned | UEFI boot |
| Installer | SigmaOS-installer | Partial | Safe disk installation |
| Kernel | SigmaOS-kernel | Partial | Boot and user mode |
| Init | SigmaOS-init | Modeled | Process/service lifecycle |
| Storage | SigmaOS-storage | Partial | Block, cache, filesystem |
| NVMe | SigmaOS-nvme | Partial | NVMe MMIO |
| Wi-Fi | SigmaOS-wifi | Partial | Wireless networking |
| ACPI | SigmaOS-acpi | Partial | Firmware/device discovery |
| Graphics | SigmaOS-graphics | Partial | DRM/KMS |

## High priority

The registry also tracks desktop session, accessibility, network management,
package management, update/rollback, backup/recovery, software-center, and
documentation components. “Planned” is not an implementation claim; it is a
coordination entry for future implementation or independently justified
repository extraction.

## Repository rules

- `main` is the only integration branch.
- New component repositories must use the same license, security policy, CI,
  issue templates, and release evidence.
- A component is not split out merely to create a repository; extraction must
  reduce coupling and preserve a tested public interface.
- Pull requests remain review-gated and branch protection is never bypassed.
