# SigmaOS

SigmaOS is a modular operating-system project coordinated through a connector repository and separate component repositories. Component implementation status must be established from each repository's source, CI, and release evidence.

## Start here

- [Architecture](Architecture.md) — repository boundaries and integration guidance.
- [Component index](Components.md) — generated from `COMPONENTS.toml` in the connector.
- [Fleet status](Fleet-Status.md) — dated local audit results and their limits.
- [Principles](Principles.md) — engineering and collaboration guidance.
- [Branch and pull-request hygiene](Branch-And-PR-Hygiene.md) — branch review and consolidation policy.
- [Component fleet implementation notes](Component-Fleet-Implementation-Status.md) — scope and evidence policy.

## Source of truth

The [SigmaOS connector repository](https://github.com/AaryanSinghChauhan09/SigmaOS) owns the component registry and fleet tooling. Individual component repositories own their code, APIs, tests, and release status. Generated component pages describe registered metadata and must not be treated as proof that a feature is implemented.
