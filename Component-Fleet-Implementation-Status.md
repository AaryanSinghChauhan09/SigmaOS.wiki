# Component implementation status

The SigmaOS connector registry is an inventory and integration map. It does not establish that registered components are implemented, tested, interoperable, or released.

## Evidence to use

For a component, verify its own repository:

1. Inspect `COMPONENT.toml` for declared ownership, dependencies, and maturity.
2. Inspect source and build configuration to confirm the described behavior exists.
3. Check CI results and test scope. A passing unit test suite does not by itself prove hardware integration or system-level behavior.
4. Check release artifacts and compatibility notes before describing a feature as available to users.

The [Fleet Status](Fleet-Status.md) page records aggregate registry and local-workspace audit results. The generated [component index](Components.md) provides links to registered component metadata. Neither replaces component-level evidence.

## Reporting rules

- Label prototype, proposed, incomplete, and unavailable behavior explicitly.
- Include the date, command, and scope for test or inventory claims.
- Do not infer production readiness from the presence of a repository, a manifest, or generated wiki page.
- Update this page only when the evidence policy changes; put implementation details with the component that owns them.
