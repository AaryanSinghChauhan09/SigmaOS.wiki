# Contributing to SigmaOS-filesystem

Thank you for contributing to SigmaOS-filesystem!

## Code of Conduct

By participating, you agree to uphold the [SigmaOS Code of Conduct](https://github.com/AaryanSinghChauhan09/SigmaOS-docs/blob/main/docs/governance/CODE_OF_CONDUCT.md).

## Development Workflow

### 1. Fork and Clone

```bash
git clone https://github.com/your-username/SigmaOS-filesystem.git
cd SigmaOS-filesystem
```

### 2. Create a Feature Branch

```bash
git checkout -b feature/my-feature
```

### 3. Make Your Changes

- Follow SOLID principles
- Write tests for new code
- Update documentation

### 4. Run Tests Locally

```bash
cargo test --lib
cargo fmt --check
cargo clippy -- -D warnings
```

### 5. Commit and Push

```bash
git add .
git commit -m "feat: description of changes"
git push origin feature/my-feature
```

### 6. Create a Pull Request

Open a PR with:
- Clear title and description
- Reference to related issues
- Test results

## Code Review

Reviews will focus on:
- Code quality and SOLID principles
- Test coverage
- Documentation accuracy
- Performance implications
- Security considerations

## Questions?

Refer to [SigmaOS Documentation](https://github.com/AaryanSinghChauhan09/SigmaOS-docs) or reach out to maintainers.
