# Contribution Guide

## Start with the owning repository

Use the connector's `COMPONENTS.toml` and component pages to find the repository responsible for the behavior. Before creating a new component, search the registry and related repositories for existing ownership. Prefer a focused change to an existing component unless a distinct lifecycle, privilege, or ownership boundary justifies a new repository.

Each component repository should declare its actual purpose and interfaces in `COMPONENT.toml`. Keep descriptions and maturity claims tied to code, CI, and release evidence.

## Make and review changes

1. Work from the repository's current `main` branch.
2. Create a focused feature branch when the change needs review or verification.
3. Make the smallest change that satisfies the component contract. Avoid placeholders, invented behavior, secrets, and unrelated refactors.
4. Add or update deterministic tests for changed behavior. Use Arrange-Act-Assert when it makes the test clearer.
5. Run the checks documented by the owning repository and report their actual results.
6. Open a pull request targeting `main`, describe behavior and evidence, and address review feedback.
7. Merge only after required checks and reviews pass. Remove a feature branch after merge when it has no other purpose.

## Engineering expectations

- Use fail-fast errors, secure defaults, least privilege, and memory-safe APIs.
- Keep components cohesive, interfaces narrow, and coupling explicit through documented contracts.
- Prefer composition and simple designs; introduce abstractions when repeated use or an actual boundary justifies them.
- Preserve upstream provenance and follow the license terms of included code.
- Keep code in the repository and long-form documentation in its GitHub Wiki. The source `main` branch must not contain `.md` or `.txt` files.
- Keep the connector registry, component manifest, CI, Wiki, and implementation evidence consistent.

## Community

Participate respectfully, explain trade-offs, and make decisions visible in review. Contributors share responsibility for maintenance; ownership follows the component boundary and demonstrated work.
