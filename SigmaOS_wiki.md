# SigmaOS Central Wiki

## Overview
This is the central wiki for the SigmaOS operating system, consolidating summaries for all 3306 SigmaOS components. Each component has its own dedicated GitHub Wiki repository following the Omarchy Linux model of multiple sub-repositories for modularity.

## Component Registry
Total Components: 3306
Components with Wikis: {{WIKI_COUNT}}
Components Missing Wikis: {{MISSING_COUNT}}

## Component Categories

### Tier 0: System Core
- Sigma - Core system library

### Tier 1: System Components
*List of system-level components*

### Tier 2: Application and Utility Components
*List of application and utility components*

## How to Navigate
- Each component has its own GitHub Wiki at: `https://github.com/AaryanSinghChauhan09/SigmaOS-<component-name>/wiki`
- Component repositories follow the structure: `SigmaOS-<component-name>`
- All wikis follow the AAA test pattern and component manifest standards
- .gitignore policy: `*.md` files (except `README.md`) are kept in Wikis, not main branch

## Principles Summary
All 70+ principles from the Component Implementation Plan are applied across components, including:
1. Single Responsibility Principle
2. Fail-Fast System
3. Component Isolation
4. Arrange-Act-ASSERT (AAA) Testing
5. Demeter's Law / Law of Demeter
6. Clear Abstraction
7. Open/Closed Principle
8. Composition over Inheritance
9. Separation of Concerns
10. Defensive Programming
... and additional principles for specific domains

## Wiki Contribution Guidelines
- Each component maintains its own wiki at `SigmaOS-<component-name>/wiki`
- New wikis follow the standardized format with Overview, Principles, Architecture, API, Test Structure, Development, and TODO sections
- All tests follow the AAA (Arrange-Act-ASSERT) pattern
- Defensive programming at all input boundaries
- Fail-fast system on all input boundaries
- Demeter's Law / encapsulation enforced via encapsulation

## Repository Structure
Following the Omarchy Linux model, each SigmaOS component has its own GitHub repository:
- `SigmaOS-<component-name>/` - Main component repository
- `SigmaOS-<component-name>/wiki/` - Wiki documentation directory
- `SigmaOS-<component-name>/wiki/<ComponentName>_Wiki.md` - Wiki content
- `.github/workflows/` - CI/CD pipelines

## CI/CD Status
All 3306 repositories have CI/CD workflows configured for:
- Continuous integration testing
- Build verification
- Test execution (AAA pattern)
- Code quality checks

## Getting Started
1. Browse component wikis at the GitHub repositories
2. Review individual component summaries for detailed documentation
3. Contribute to component development via respective repositories
4. Report issues and feature requests per component

---
*Last updated: $(date)*
