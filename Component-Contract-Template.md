# Component Contract Template

Use this page when designing a new component. The repository's `COMPONENT.toml` is the machine-readable source of truth; implementation status must match code and CI evidence.

## Identity

- **Name:** `SigmaOS-<name>`
- **Responsibility:** one concise responsibility statement
- **Owner:** the maintainers responsible for the repository
- **License:** GPL-3.0-or-later, unless the registry records a compatible exception

## Contract

- **Provides:** explicit capabilities and stable interfaces actually exposed
- **Depends on:** component names required to deliver those capabilities
- **Inputs and outputs:** formats, protocols, and error behavior
- **Privilege boundary:** devices, files, processes, and network access required

## Maturity and evidence

Record the maturity level in `COMPONENT.toml`. Cite the actual build, test, CI, and release evidence. A registry entry or this template does not prove an implementation exists.

## Integration

Document how other SigmaOS components discover and call the interface, how failures are reported, and how compatible upgrades are delivered. Keep source `main` free of Markdown and text documentation; maintain the component's full guide in its GitHub Wiki.
