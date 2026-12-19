# Contributing to SigmaOS

SigmaOS is a modular operating system maintained as a fleet of
`SigmaOS-*` component repositories coordinated by the
[SigmaOS connector](https://github.com/AaryanSinghChauhan09/SigmaOS).

## Branch policy

- Single branch: `main`. Direct push only; no pull requests from forks.
- Wiki branch: `master` (`SigmaOS.wiki.git`).
- Branch only for features needing tests; merge after tests pass.

## Code standards

- Rust: `cargo fmt --all`, `cargo clippy --all-targets -- -D warnings`,
  and `cargo test` must pass before committing.
- `#![forbid(unsafe_code)]` in all crates except low-level kernel and
  driver modules.
- Tests follow the AAA pattern with `_aaa`-suffixed test functions.
- No stubs or demo code — real, working implementations only.

## Commit format

`type(scope): description`

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `ci`, `chore`.

## Documentation policy

- All `.md`/`.txt` documentation lives in the GitHub Wiki, not on
  `main`. Component repos keep `docs/` minimal.
- The connector registry (`COMPONENTS.toml`) is the source of truth for
  component metadata; keep it truthful.
- Generated wiki pages (`Component-*.md`, `Components.md`) are produced
  by `scripts/generate_component_wiki.py` — do not hand-edit them.

## Where to go next

- [Contribution guide](Contribution-Guide.md) — full contribution
  workflow, review, and repository conventions.
- [Branch and PR hygiene](Branch-And-PR-Hygiene.md) — branch review and
  consolidation policy.
- [Agent guide](Agent-Guide.md) — working rules for automation and
  coding agents.
