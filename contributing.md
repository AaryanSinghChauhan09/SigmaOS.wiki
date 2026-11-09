# Contributing Guidelines

## Overview

This document provides guidelines for contributing to SigmaOS. We welcome contributions from the community and appreciate your help in improving the project.

## Getting Started

### Prerequisites

Before contributing, ensure you have:

- **Rust**: Latest stable version (1.70+)
- **Git**: For version control
- **Cargo**: Rust package manager
- **Text Editor**: With Rust syntax highlighting
- **Terminal**: Command-line interface

### Setting Up Development Environment

1. **Clone the repository:**
   ```bash
   git clone https://github.com/sigmaos/sigmaos.git
   cd sigmaos
   ```

2. **Install dependencies:**
   ```bash
   cargo build
   ```

3. **Run tests:**
   ```bash
   cargo test
   ```

4. **Generate documentation:**
   ```bash
   cargo doc
   ```

## Contribution Types

### Bug Fixes

- Fix existing bugs
- Improve error handling
- Fix documentation issues
- Resolve security vulnerabilities

### New Features

- Add new functionality
- Implement new APIs
- Add new components
- Enhance existing features

### Documentation

- Improve documentation
- Add examples
- Fix documentation errors
- Update guides

### Performance

- Optimize performance
- Reduce memory usage
- Improve algorithms
- Enhance efficiency

### Testing

- Add unit tests
- Add integration tests
- Improve test coverage
- Fix flaky tests

## Development Workflow

### 1. Fork and Clone

```bash
# Fork the repository on GitHub
git clone https://github.com/your-username/sigmaos.git
cd sigmaos
```

### 2. Create a Branch

```bash
# Create a feature branch
git checkout -b feature/your-feature-name

# Or for bug fixes
git checkout -b bugfix/issue-number
```

### 3. Make Changes

- Make your changes following the coding standards
- Add tests for new functionality
- Update documentation
- Follow the commit guidelines

### 4. Test Your Changes

```bash
# Run all tests
cargo test

# Run specific tests
cargo test test_name

# Run with coverage
cargo test -- --nocapture

# Check code quality
cargo clippy
cargo fmt --check
```

### 5. Commit Your Changes

```bash
# Stage changes
git add .

# Commit with descriptive message
git commit -m "feat: add new feature

- Add new functionality
- Add tests
- Update documentation

Fixes #123"
```

### 6. Push and Create Pull Request

```bash
# Push to your fork
git push origin feature/your-feature-name

# Create pull request on GitHub
```

## Coding Standards

### Rust Style Guide

Follow the [Rust Style Guide](https://doc.rust-lang.org/nightly/style-guide/) and use:

- `rustfmt` for code formatting
- `clippy` for linting
- `cargo fmt` for automatic formatting

### Naming Conventions

- **Types**: PascalCase (e.g., `PackageManager`)
- **Functions**: snake_case (e.g., `install_package`)
- **Variables**: snake_case (e.g., `package_name`)
- **Constants**: SCREAMING_SNAKE_CASE (e.g., `MAX_RETRIES`)
- **Modules**: snake_case (e.g., `package_manager`)

### Documentation

All public APIs must have documentation:

```rust
/// Package manager for SigmaOS
/// 
/// This module provides comprehensive package management capabilities
/// including installation, removal, updating, and dependency resolution.
/// 
/// # Examples
/// 
/// ```
/// use sigmaos_package::PackageManager;
/// 
/// let mut pm = PackageManager::new().unwrap();
/// pm.install("firefox", InstallOptions::default()).unwrap();
/// ```
pub struct PackageManager {
    // Implementation
}
```

### Error Handling

Use proper error handling:

```rust
pub fn install_package(package: &str) -> Result<InstallResult, PackageError> {
    // Validate input
    if package.is_empty() {
        return Err(PackageError::InvalidPackageName);
    }
    
    // Perform operation with error context
    let package_info = self.get_package_info(package)
        .map_err(|e| PackageError::PackageNotFound(package.to_string(), e))?;
    
    let install_result = self.installer.install(&package_info)
        .map_err(|e| PackageError::InstallationFailed(package.to_string(), e))?;
    
    Ok(install_result)
}
```

## Testing Requirements

### Unit Tests

All new functionality must include unit tests:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_package_info_creation() {
        let package = PackageInfo::new("firefox".to_string(), "120.0".to_string());
        assert_eq!(package.name, "firefox");
        assert_eq!(package.version, "120.0");
    }

    #[test]
    fn test_package_info_builder() {
        let package = PackageInfo::new("firefox".to_string(), "120.0".to_string())
            .with_description("Web browser".to_string())
            .with_size(100_000_000);
        
        assert_eq!(package.description, "Web browser");
        assert_eq!(package.size, 100_000_000);
    }
}
```

### Integration Tests

Add integration tests for complex functionality:

```rust
#[test]
fn test_package_installation_flow() {
    // Setup
    let mut pm = PackageManager::new().unwrap();
    pm.sync_databases().unwrap();
    
    // Test installation
    let result = pm.install("test-package", InstallOptions::default());
    assert!(result.is_ok());
    
    // Verify installation
    let package_info = pm.get_package_info("test-package").unwrap();
    assert_eq!(package_info.name, "test-package");
    
    // Cleanup
    pm.remove("test-package", RemoveOptions::default()).unwrap();
}
```

### Test Coverage

Aim for high test coverage:

- **Unit tests**: Test individual functions and methods
- **Integration tests**: Test component interactions
- **End-to-end tests**: Test complete workflows
- **Performance tests**: Test performance characteristics

## Pull Request Process

### Pull Request Checklist

Before submitting a pull request, ensure:

- [ ] Code follows coding standards
- [ ] All tests pass
- [ ] Code is documented
- [ ] Examples are provided
- [ ] No security vulnerabilities
- [ ] Performance is acceptable
- [ ] Changes are minimal and focused
- [ ] Commit messages are descriptive

### Pull Request Description

Include in your pull request:

```markdown
## Summary
Brief description of changes

## Changes Made
- Change 1
- Change 2
- Change 3

## Testing
- Test 1
- Test 2
- Test 3

## Documentation
- Updated documentation
- Added examples
- Fixed documentation errors

## Breaking Changes
- Breaking change 1 (if any)

## Related Issues
- Fixes #123
- Relates to #456
```

### Review Process

1. **Automated Checks**: CI/CD pipeline runs tests
2. **Code Review**: Maintainers review the code
3. **Feedback**: Address review comments
4. **Approval**: Code is approved
5. **Merge**: Code is merged to main branch

## Issue Reporting

### Bug Reports

When reporting bugs, include:

- **Description**: Clear description of the bug
- **Steps to Reproduce**: How to reproduce the bug
- **Expected Behavior**: What should happen
- **Actual Behavior**: What actually happens
- **Environment**: OS, Rust version, etc.
- **Logs**: Relevant log output

### Feature Requests

When requesting features, include:

- **Description**: Clear description of the feature
- **Use Case**: Why this feature is needed
- **Proposed Solution**: How the feature should work
- **Alternatives**: Other approaches considered
- **Priority**: How important this feature is

## Code of Conduct

### Our Pledge

We pledge to make participation in our project a harassment-free experience for everyone.

### Our Standards

- **Be Respectful**: Treat others with respect
- **Be Inclusive**: Welcome contributors from all backgrounds
- **Be Constructive**: Provide helpful feedback
- **Be Patient**: Help others learn and grow
- **Be Professional**: Maintain professional conduct

### Enforcement

Instances of unacceptable behavior may be reported to project maintainers. All complaints will be reviewed and investigated promptly and fairly.

## Recognition

### Contributors

We recognize and appreciate all contributors:

- **Code Contributors**: Those who contribute code
- **Documentation Contributors**: Those who improve documentation
- **Bug Reporters**: Those who report bugs
- **Feature Requesters**: Those who suggest features
- **Community Helpers**: Those who help others

### Contributor Recognition

- **Contributors List**: Listed in README.md
- **Release Notes**: Acknowledged in release notes
- **Special Recognition**: For significant contributions

## Resources

### Documentation

- [Architecture Guidelines](architecture-guidelines.md)
- [Development Guidelines](development-guidelines.md)
- [API Documentation](https://docs.rs/sigmaos)
- [Wiki](https://github.com/sigmaos/sigmaos/wiki)

### Tools

- [Rust Toolchain](https://rustup.rs/)
- [Cargo](https://doc.rust-lang.org/cargo/)
- [rustfmt](https://github.com/rust-lang/rustfmt)
- [clippy](https://github.com/rust-lang/rust-clippy)

### Community

- **GitHub Discussions**: For questions and discussions
- **GitHub Issues**: For bug reports and feature requests
- **Discord**: For real-time communication
- **Mailing List**: For announcements and updates

## Getting Help

### Where to Get Help

- **Documentation**: Check the documentation first
- **Issues**: Search existing issues
- **Discussions**: Ask in GitHub Discussions
- **Discord**: Join our Discord server
- **Mailing List**: Subscribe to mailing list

### Contact

- **Email**: sigmaos@example.com
- **Discord**: discord.gg/sigmaos
- **GitHub**: github.com/sigmaos/sigmaos

## Conclusion

Thank you for contributing to SigmaOS! Your contributions help make the project better for everyone. We appreciate your time and effort in improving the project.

---

*Last updated: $(date)*
*Version: 1.0.0*
