# Contributing to SigmaOS-kernel

Thank you for considering contributing to SigmaOS-kernel. This document provides guidelines for reporting bugs, suggesting features, and submitting pull requests.

## Code of Conduct

By participating, you agree to uphold the [SigmaOS Code of Conduct](https://github.com/AaryanSinghChauhan09/SigmaOS-docs/blob/main/docs/governance/CODE_OF_CONDUCT.md), which emphasizes:

- Respectful, inclusive communication
- Constructive feedback
- Zero tolerance for harassment or discrimination

## Governance Model

SigmaOS-kernel follows a **Benevolent Dictator For Life (BDFL)** governance model with transparent decision-making:

- **Lead Maintainer:** Aaryan Singh Chauhan (@AaryanSinghChauhan09)
- **Core Team:** (To be established)
- **Contributors:** All contributors with merged PRs

### Decision-Making

- **Trivial changes** (docs, tests, CI): Single approval (any core team member)
- **Feature additions:** Lead maintainer approval required
- **Breaking changes:** Discussion in GitHub issues before implementation
- **Reversions:** Lead maintainer + at least one core team member

## Before You Start

### Issues

1. **Search existing issues** to avoid duplicates
2. **Include reproduction steps** for bugs (minimal reproducible example)
3. **Label appropriately:** `bug`, `feature-request`, `documentation`, `refactor`
4. **Link related issues** using `#issue-number`

### Feature Requests

Propose new features in an issue first, including:
- Motivation and use case
- Design approach (if you have one)
- Potential breaking changes
- Estimated effort

Discussion must reach consensus before implementation.

## Development Workflow

### 1. Fork and Clone

```bash
git clone https://github.com/your-username/SigmaOS-kernel.git
cd SigmaOS-kernel
git remote add upstream https://github.com/AaryanSinghChauhan09/SigmaOS-kernel.git
```

### 2. Create a Feature Branch

```bash
git checkout -b feature/my-feature
# or
git checkout -b fix/my-bug-fix
```

**Branch naming convention:**
- Feature: `feature/short-description`
- Bug fix: `fix/short-description`
- Refactor: `refactor/short-description`
- Documentation: `docs/short-description`

### 3. Make Your Changes

- Follow [SOLID principles](https://github.com/AaryanSinghChauhan09/SigmaOS-docs/blob/main/docs/principles/SOLID_CHECKLIST.md)
- Write tests for new code
- Update documentation if needed
- Keep commits atomic and well-message

### 4. Run Tests Locally

```bash
# Unit tests
cargo test --lib

# Linting and formatting
cargo fmt --check
cargo clippy -- -D warnings

# Integration tests (optional)
cargo test --test '*'
```

### 5. Commit Message Format

Follow [conventional commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat:` — New feature
- `fix:` — Bug fix
- `refactor:` — Code refactoring (no behavioral change)
- `docs:` — Documentation
- `test:` — Test additions or modifications
- `chore:` — Build, CI, dependency updates
- `perf:` — Performance improvements

**Example:**
```
feat(scheduler): implement EEVDF scheduler

The EEVDF scheduler provides more equitable CPU time distribution compared
to the current naive round-robin approach. This implementation follows
the Linux v6.6 EEVDF design with O(1) scheduling complexity.

Fixes #42
Depends on #41
```

### 6. Push and Create a Pull Request

```bash
git push origin feature/my-feature
```

Then open a PR via GitHub with:
- **Title:** Following conventional commit format
- **Description:** What changed, why, and how to test
- **Related issues:** Link to issues this PR resolves or relates to
- **Testing:** Describe tests you ran

### PR Template

```markdown
## Description
Brief description of changes

## Motivation
Why is this change needed?

## Testing
How did you test this? (e.g., `cargo test`, manual verification)

## Checklist
- [ ] Tests pass locally (`cargo test`)
- [ ] Code formatted (`cargo fmt`)
- [ ] No clippy warnings (`cargo clippy`)
- [ ] Documentation updated
- [ ] Commit messages follow conventional format

## Related Issues
Fixes #
Relates to #
```

## Code Review Process

### Expectations

1. **Response time:** Reviews within 72 hours (best effort)
2. **Scope:** Reviews focus on code quality, not code style (handled by automated tools)
3. **Feedback:** Constructive and actionable
4. **Re-reviews:** Automatically re-requested when changes are pushed

### Review Criteria

- ✅ Code follows SOLID principles and existing patterns
- ✅ Tests adequately cover new functionality
- ✅ No performance regressions
- ✅ Documentation is accurate and complete
- ✅ Commit messages are clear and followable
- ✅ No breaking changes without discussion
- ✅ Security implications considered (especially in syscall/memory code)

### Approval Requirements

- **Trivial changes** (documentation, tests): 1 approval
- **Feature additions:** 1–2 approvals depending on complexity
- **Breaking changes:** Lead maintainer + 1 other core team member
- **Security changes:** Lead maintainer + 2 other core team members

### After Approval

- PRs are merged via "Squash and merge" to maintain clean history
- Merge commits follow the format: `<type>(<scope>): <subject>`

## Testing Guidelines

### Unit Tests

Place unit tests in the same file as the code they test:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_scheduler_fairness() {
        // Test EEVDF fairness
    }
}
```

### Integration Tests

Place integration tests in `tests/`:

```rust
// tests/integration/boot_chain.rs
#[test]
fn test_boot_chain() {
    // Test kernel boot sequence
}
```

### Fuzz Tests

Place fuzz targets in `fuzz/fuzz_targets/`:

```rust
// fuzz/fuzz_targets/path_parser.rs
#![no_main]
use libfuzzer_sys::fuzz_target;

fuzz_target!(|data: &[u8]| {
    // Fuzz VFS path parsing
});
```

## Documentation

### Code Comments

- Comment **why**, not **what**
- Avoid stating the obvious
- Use `///` for public items (generates rustdoc)

```rust
/// Schedules a process using EEVDF fairness.
///
/// This scheduler ensures CPU time is distributed equitably among processes.
/// See "A Scalable Process Scheduler for Unix" for theoretical background.
pub fn eevdf_schedule() {
    // Implementation
}
```

### README and Guides

- Keep README concise with links to detailed docs
- Update docs/ links when adding new features
- Use clear, active language

## Performance Considerations

- Kernel code must be efficient (especially hot paths)
- Provide benchmarks for performance-critical code
- Comment on complexity (e.g., "O(log n) tree lookup")

## Security Considerations

- Kernel code handles privilege transitions; review carefully
- Sanitize all syscall inputs
- Add tests for privilege escalation vectors
- Follow principle of least privilege

## Licensing

By contributing, you agree that your contributions will be licensed under the MIT License (same as SigmaOS-kernel). You also represent that your contributions are original or properly attributed.

## Questions?

- Check [SigmaOS documentation](https://github.com/AaryanSinghChauhan09/SigmaOS-docs)
- Ask in GitHub Discussions
- Reach out to the lead maintainer

---

Thank you for contributing to SigmaOS-kernel! 🎉
