# Contributing to SigmaOS

## Branch Policy
- Single branch: `main`. Direct push only. No PRs from forks.
- Wiki branch: `master` (SigmaOS.wiki.git).

## Code Standards
- Rust: `cargo fmt --all`, `cargo clippy -- -D warnings` must pass.
- Python: `black` + `mypy --strict`.
- JS: ESLint with airbnb config.
- Tests: AAA pattern, `_aaa` suffix on all test functions.

## Commit Format
`type(scope): description`
Types: feat, fix, docs, refactor, test, ci, chore.

## Doc Policy
All `.md` files go to the Wiki only. Main branch contains only source code.
