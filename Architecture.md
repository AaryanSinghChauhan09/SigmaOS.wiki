# SigmaOS — Architecture

## Role

`SigmaOS` provides the `SigmaOS` capability within SigmaOS. It is implemented as a modular component with a stable API boundary, designed for composition over inheritance and minimal coupling to other components.

## Design rules applied

- **Single responsibility:** one component, one concern.
- **Minimal kernel philosophy / component isolation:** the component does not depend on desktop environment specifics.
- **Fail-fast:** invalid input and contract violations are rejected early.
- **AAA testing:** Arrange-Act-Assert unit and contract tests.
- **Spec-driven development:** behavior is defined by contracts in the component manifest.

## Interfaces

The component exposes a stable API consumed by the SigmaOS desktop, package manager, and inter-component bus. See the source repository for the canonical interface definitions.
