# SigmaOS Engineering Doctrine

Uniform principles applied across every SigmaOS repository and this wiki.

## Code

- **Single responsibility / component isolation** — one repo, one concern, stable API.
- **Abstraction & information hiding** — mechanism separated from policy.
- **Composition over inheritance; interface segregation; Liskov substitution; dependency inversion** (SOLID).
- **Fail-fast, defensive programming, secure defaults, least privilege.**
- **AAA (Arrange-Act-Assert) deterministic tests** — isolated, repeatable, self-validating, timely.
- **KISS, rule of three, optimise for deletion, boy scout rule.**
- **Zero-copy / cache-conscious design / locality of reference** where performance matters.
- **DRY, clear abstraction, uniform access, normalisation.**
- **Loose coupling, minimal coupling, demeter law, command-query separation.**
- **Race-free / safe concurrency; deadlock avoidance; process isolation; memory discipline.**
- **Low-level control where required; virtual memory abstraction above it; cross-compilation for ports.**
- **Bootloader integration, direct device control, plug-in driver model** for OS components.
- **Stable APIs; spec-driven development; version control practices.**

## Process

- **Free and open source software; practical licensing awareness; open standards and interoperability.**
- **Community-oriented development; governance by do-cracy; meritocracy and inclusivity; respect and ethical participation.**
- **Continuous improvement and long-term sustainability; pristine sources; theirs/x-theirs merge discipline.**
- **A wiki for every component; uniform information in repo and wiki.**
- **FIRE (fast-isolated-repeatable-self-validating-timely) verification for every change.**
- **Worse is better; you aren't gonna need it; if it ain't broke don't fix it; talk is cheap, show me the code; zen of python.**
