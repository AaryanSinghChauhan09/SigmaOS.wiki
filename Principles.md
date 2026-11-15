# Engineering Principles

These principles guide design and review. They are not a claim that every component currently satisfies every item. Apply them where they fit the component's responsibility, language, threat model, and platform; record trade-offs when goals conflict.

## Boundaries and change

- Give each component a clear responsibility and owner. Keep cohesive behavior together and minimize coupling across repository boundaries.
- Prefer explicit interfaces, information hiding, encapsulation, and separation of mechanism from policy.
- Favor composition and small interfaces. Use inheritance or polymorphism only when substitutability is clear and useful.
- Follow open/closed and dependency inversion at stable boundaries; avoid abstractions that add indirection without a demonstrated need (KISS, YAGNI, Gall's law).
- Avoid fragmentation: split a component when independent ownership, release, privilege, or lifecycle boundaries justify it; otherwise keep closely related behavior together.
- Keep APIs discoverable, predictable, interoperable, and stable only when compatibility is an intentional contract.

## Safety and security

- Default to least privilege, secure configuration, defensive input handling, and fail-fast errors with useful diagnostics.
- Design concurrency around explicit ownership and synchronization; prevent races, deadlocks, and interrupt-context violations.
- Use memory-safe techniques by default. Use manual memory management or zero-copy paths only when justified by measured needs and protected by clear invariants.
- Isolate processes and device access where the platform and threat model require it. Keep privileged and low-level control narrow.
- Preserve upstream source provenance and meet the license terms of every dependency.

## Performance and portability

- Measure before optimizing. Consider locality, cache behavior, scheduling, allocation, and instrumentation when they affect real workloads.
- Keep cross-compilation and portability constraints explicit. Depend on open standards when they improve interoperability.
- Separate platform-specific code behind clear boundaries; retain direct hardware control only in components that own that responsibility.

## Implementation and verification

- Let specifications and observable behavior drive implementation. Keep repository documentation, interfaces, and registry metadata consistent.
- Make tests fast, isolated, repeatable, self-validating, and timely; use Arrange-Act-Assert where it clarifies a test.
- Refactor in small steps, leave touched code clearer, and optimize for removing obsolete code as readily as adding features.
- Prefer deterministic builds and tests. Report actual validation evidence rather than implying that documentation or a checklist proves implementation.
- Apply the rule of three before introducing shared abstractions; use zero-one-infinity and the Deutsch limit as prompts to question arbitrary cardinality and complexity, not as rigid laws.

## Collaboration and governance

- Use version control and review to make changes traceable. Keep contributions transparent and welcome respectful participation.
- Share responsibility for maintenance while keeping decision ownership clear. Favor community discussion and demonstrated contribution over status.
- Keep users in control of updates, configuration, and removal where the product design allows.

## Resolving conflicts

Some principles pull in different directions: one repository per component versus avoiding fragmentation; inheritance versus composition; manual memory control versus memory safety; direct device access versus least privilege; broad abstraction versus simplicity; and performance versus portability. Choose the smallest design that meets the component's documented requirements, security constraints, and measured needs. Record consequential trade-offs in the owning repository.
