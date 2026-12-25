# SigmaOS Architecture

## Component model

The SigmaOS umbrella repository is the coordination point for component metadata. Each record in `COMPONENTS.toml` identifies a component and its repository. The generated [component index](Components.md) and individual component pages are derived from that registry; the linked repository remains the authority for source code and implementation behavior. See [5-Layer OS Architecture & Repo Mapping](OS-Layer-Architecture-Mapping.md) for the mapping from `/boot`, `/kernel`, `/lib`, `/user`, and `/build` layers to SigmaOS repositories.

The registry groups components by category and records optional `depends_on` relationships. Those declarations describe intended integration boundaries. They do not by themselves prove that a dependency is implemented, that two repositories interoperate, or that an API is stable.

## System areas

The registry includes components for core system services, kernel and filesystem work, networking, security, desktop/UI, package management, applications, and development tools. Core entries such as `SigmaOS-kernel`, `SigmaOS-filesystem`, `SigmaOS-network`, `SigmaOS-security`, `SigmaOS-system`, `SigmaOS-desktop`, and `SigmaOS-packages` provide useful architectural starting points. Their actual capabilities and maturity must be checked in their repositories.

## Integration rules

- Keep each repository's ownership and public interface explicit.
- Declare cross-component dependencies in `COMPONENTS.toml`; avoid hidden coupling.
- Keep policy in the component that owns the decision, and keep lower-level mechanisms reusable where practical.
- Use narrow, versioned interfaces for cross-process or cross-repository integration.
- Treat device access, privileged operations, and kernel interfaces as security boundaries.
- Preserve upstream provenance and license information when integrating external projects.
- Record implementation status from code, CI, release, and integration evidence; registry metadata alone is not proof of completion.

## Documentation flow

`COMPONENTS.toml` is the source for generated component wiki pages and `Components.md`. Update source metadata first, then regenerate and review the affected pages. Keep implementation guides and API contracts with the owning repository when they are specific to that component.

## Security implementation status

- [LUKS2 filesystem encryption status](LUKS2-Status.md): the current implementation rejects device opening and cryptographic operations while header validation and real cryptographic primitives are unavailable.
