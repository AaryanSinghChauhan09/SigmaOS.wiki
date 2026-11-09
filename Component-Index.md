# Component documentation

The [component index](Components.md) is generated from `COMPONENTS.toml` in the [SigmaOS umbrella repository](https://github.com/AaryanSinghChauhan09/SigmaOS). It links one page per distinct registered component name. Each page records registry metadata and links to the repository responsible for that component.

Use the generated index and pages as the canonical wiki directory. Update the registry and regenerate pages with `scripts/generate_component_wiki.py` when component names, repository ownership, categories, dependencies, or inspirations change. Do not infer repository availability, implementation maturity, or test coverage from a registry entry.

## Implementation notes

- [SigmaOS-main](Component-SigmaOS-main-Guide.md) — workspace members and feature-register status.
- [SigmaOS-alsa-utils](Component-SigmaOS-alsa-utils-Guide.md) — current scaffold scope and license metadata issue.
