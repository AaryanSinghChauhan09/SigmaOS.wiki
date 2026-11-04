# SigmaOS Contributing Guide

This guide helps you contribute to SigmaOS, a modular Linux distribution inspired by Linux Mint and Omarchy.

## 🤝 How to Contribute

We welcome contributions from everyone! Here's how you can help:

### Reporting Bugs

1. Check existing issues first
2. Create a new issue with:
   - Clear title and description
   - Steps to reproduce
   - Expected vs actual behavior
   - System information
   - Logs if applicable

### Suggesting Features

1. Check existing feature requests
2. Create a new issue with:
   - Clear feature description
   - Use case and motivation
   - Proposed implementation (if known)
   - Potential impact

### Submitting Code

1. Fork the repository you want to contribute to
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes following the [Principles](Principles.md)
4. Write tests for your changes
5. Run the verification commands
6. Commit with clear messages
7. Push to your fork
8. Submit a pull request

## 📋 Development Workflow

### Setting Up Development Environment

```bash
# Clone the repository
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-kernel.git
cd SigmaOS-kernel

# Install Rust (if not already installed)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Install build dependencies (Debian/Ubuntu)
sudo apt install build-essential git clang libssl-dev pkg-config

# Build the project
cargo build

# Run tests
cargo test

# Run clippy
cargo clippy --all-targets -- -D warnings

# Format code
cargo fmt
```

### Verification Commands

Before submitting any code changes, run:

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo check --lib
cargo test --lib
```

### Commit Message Format

Follow conventional commits:

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

Example:
```
feat(kernel): Add scheduler support

Implement basic round-robin scheduler for process
management. This enables multi-tasking capabilities.

Closes #123
```

## 🏗️ Architecture Guidelines

### Component Boundaries

- Each repository has one clear responsibility
- Respect subsystem boundaries
- Don't create circular dependencies
- Use well-defined interfaces

### Code Organization

- Follow Rust best practices
- Use modules to organize code
- Keep functions small and focused
- Write clear documentation

### Safety

- Every `unsafe` block must have a `// SAFETY:` comment
- Explain pointer validity, bounds checks, aliasing invariants
- Document panic safety
- Prefer safe alternatives when possible

## 🧪 Testing

### Writing Tests

- Write unit tests for all functions
- Write integration tests for components
- Test edge cases and error conditions
- Keep tests fast and independent

### Test Coverage

- Aim for high test coverage
- Test critical paths thoroughly
- Add tests for bug fixes
- Review test coverage regularly

## 📚 Documentation

### Code Documentation

- Document all public APIs
- Explain complex algorithms
- Provide usage examples
- Keep documentation up to date

### Wiki Documentation

- Update relevant wiki pages
- Add new pages for new features
- Keep information consistent
- Follow the UNIFORM INFORMATION principle

## 🎯 Principles to Follow

All contributions must follow the [Principles](Principles.md):

- **ABSTRACTION**: Clear module boundaries
- **MODULARITY**: Single responsibility per component
- **INTERFACE SEGREGATION**: Minimal, focused public APIs
- **DEPENDENCY INVERSION**: Depend on abstractions
- **SEPARATION OF CONCERNS**: Clear subsystem boundaries
- **MEMORY SAFETY**: Safe Rust with controlled unsafe
- **DEFENSIVE PROGRAMMING**: Handle all error cases
- **FAIL-FAST**: Early error detection
- **KISS**: Simple, focused implementations
- **DRY**: No code duplication
- **TALK IS CHEAP, SHOW ME THE CODE**: Code over claims
- **OPTIMISE FOR DELETION**: Remove unnecessary code
- **CONTINUOUS IMPROVEMENT**: Long-term sustainability

## 📝 Pull Request Process

### Before Submitting

1. Run all verification commands
2. Ensure tests pass
3. Update documentation
4. Check for merge conflicts
5. Review your own changes

### Submitting PR

1. Create descriptive title
2. Link related issues
3. Describe changes clearly
4. Add screenshots if applicable
5. Request review from maintainers

### After Submission

- Respond to review feedback
- Make requested changes
- Keep PR updated
- Be patient with review process

## 🎨 Coding Style

### Rust Style

- Follow Rust standard style (rustfmt)
- Use meaningful names
- Keep lines under 100 characters
- Avoid deep nesting
- Use idiomatic Rust

### Comments

- Comment why, not what
- Keep comments concise
- Update comments with code
- Remove obsolete comments

## 🔒 Security

### Security Best Practices

- Follow security guidelines
- Report vulnerabilities privately
- Don't commit secrets
- Review dependencies regularly
- Use secure coding practices

### Reporting Security Issues

- Email security contact
- Describe the vulnerability
- Provide reproduction steps
- Wait for disclosure coordination

## 🌐 Community Guidelines

### Code of Conduct

- Be respectful and inclusive
- Welcome new contributors
- Provide constructive feedback
- Focus on what is best for the community
- Show empathy towards other community members

### Communication

- Be clear and concise
- Use appropriate channels
- Respond to messages promptly
- Be patient with others
- Assume good intentions

## 📦 Release Process

### Versioning

- Follow semantic versioning
- Update version numbers
- Document breaking changes
- Update changelog

### Release Checklist

- All tests pass
- Documentation updated
- Changelog updated
- Version bumped
- Tagged release
- Announced to community

## 🎓 Learning Resources

### For New Contributors

- Read [Getting-Started](Getting-Started.md)
- Read [Architecture](Architecture.md)
- Read [Principles](Principles.md)
- Explore [Component-Catalog](Component-Catalog.md)
- Review existing code

### For Experienced Contributors

- Review [Roadmap](Roadmap.md)
- Check [Repository-Status](Repository-Status.md)
- Read [GOVERNANCE.md](GOVERNANCE.md)
- Join discussions
- Help new contributors

## 🏆 Recognition

Contributors are recognized for their contributions:
- Listed in contributors section
- Mentioned in release notes
- Acknowledged in community
- Invited to maintainer discussions

## 📞 Getting Help

### Channels

- GitHub Issues: For bugs and features
- GitHub Discussions: For questions and ideas
- Wiki: For documentation
- Email: For private matters

### Asking Questions

- Search existing issues first
- Provide context and details
- Show what you've tried
- Be patient with responses

## 🎉 Thank You

Thank you for contributing to SigmaOS! Your contributions help make SigmaOS better for everyone.

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
