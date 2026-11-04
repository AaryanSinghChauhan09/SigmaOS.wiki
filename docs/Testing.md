# SigmaOS Testing Guide

This guide covers testing strategies and practices for SigmaOS.

## 🧪 Testing Philosophy

SigmaOS follows these testing principles:
- **Test early, test often**: Write tests as you develop
- **Test behavior, not implementation**: Focus on what the code does
- **Deterministic testing**: Tests should be repeatable
- **Fast feedback**: Tests should run quickly
- **Comprehensive coverage**: Test critical paths thoroughly

## 📋 Testing Levels

### Unit Tests
Test individual functions and modules in isolation.

#### Writing Unit Tests
```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_function() {
        let result = function_to_test();
        assert_eq!(result, expected_value);
    }

    #[test]
    fn test_error_case() {
        let result = function_that_might_fail();
        assert!(result.is_err());
    }
}
```

#### Running Unit Tests
```bash
# Run all tests
cargo test

# Run specific test
cargo test test_name

# Run tests in package
cargo test --package sigmaos-package

# Run tests with output
cargo test -- --nocapture
```

### Integration Tests
Test interaction between components.

#### Writing Integration Tests
```rust
// tests/integration_test.rs
use sigmaos_component::Component;

#[test]
fn test_component_integration() {
    let component = Component::new();
    let result = component.do_something();
    assert!(result.is_ok());
}
```

#### Running Integration Tests
```bash
# Run integration tests
cargo test --test integration

# Run specific integration test
cargo test --test integration::test_name
```

### System Tests
Test the entire system end-to-end.

#### Writing System Tests
```bash
# tests/system_tests.sh
#!/bin/bash

# Start system
./target/debug/sigmaos-kernel &
KERNEL_PID=$!

# Run test
curl http://localhost:8080/test

# Cleanup
kill $KERNEL_PID
```

#### Running System Tests
```bash
# Run system tests
./tests/system_tests.sh

# Run with verbose output
./tests/system_tests.sh -v
```

## 🔍 Testing Tools

### Cargo Test
```bash
# Standard test command
cargo test

# Test in release mode
cargo test --release

# Test with custom features
cargo test --features "feature1,feature2"

# Show test output
cargo test -- --show-output
```

### Tarpaulin
Code coverage tool:
```bash
# Install tarpaulin
cargo install cargo-tarpaulin

# Run coverage
cargo tarpaulin

# Generate HTML report
cargo tarpaulin --out Html
```

### Criterion
Benchmarking framework:
```bash
# Add criterion to Cargo.toml
[dev-dependencies]
criterion = "0.5"

# Run benchmarks
cargo bench
```

## 📊 Test Coverage

### Coverage Goals
- **Critical components**: 90%+ coverage
- **Core services**: 80%+ coverage
- **User applications**: 70%+ coverage
- **Utilities**: 60%+ coverage

### Measuring Coverage
```bash
# Use tarpaulin
cargo tarpaulin --out Html

# View report
open target/tarpaulin/index.html
```

### Improving Coverage
1. Identify uncovered code
2. Write tests for uncovered paths
3. Test edge cases
4. Test error conditions
5. Verify coverage increases

## 🎯 Testing Strategies

### Test-Driven Development (TDD)
1. Write failing test
2. Write minimal code to pass test
3. Refactor
4. Repeat

### Behavior-Driven Development (BDD)
Focus on behavior from user perspective:
```rust
#[test]
fn given_valid_input_when_processing_then_expect_success() {
    // Given
    let input = valid_input();
    
    // When
    let result = process(input);
    
    // Then
    assert!(result.is_ok());
}
```

### Property-Based Testing
Test with random inputs:
```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn test_property(input in any::<u32>()) {
        // Test property
        assert!(property_holds(input));
    }
}
```

## 🔧 Testing Best Practices

### Unit Test Best Practices
- Test one thing per test
- Use descriptive test names
- Arrange-Act-Assert pattern
- Mock external dependencies
- Keep tests independent

### Integration Test Best Practices
- Test realistic scenarios
- Use test fixtures
- Clean up after tests
- Test error paths
- Use appropriate assertions

### System Test Best Practices
- Test user workflows
- Test across components
- Use realistic data
- Test performance
- Test security

## 🐛 Debugging Tests

### Debugging Failed Tests
```bash
# Run single test with output
cargo test test_name -- --nocapture

# Run with backtrace
RUST_BACKTRACE=1 cargo test

# Run with gdb
gdb --args cargo test test_name
```

### Common Test Issues
- **Race conditions**: Use synchronization
- **Flaky tests**: Make tests deterministic
- **Slow tests**: Mock slow operations
- **Environment issues**: Use fixtures
- **Dependencies**: Use test-specific config

## 📈 Continuous Integration

### CI Configuration
```yaml
# .github/workflows/test.yml
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions-rs/toolchain@v1
      - run: cargo test --all-features
      - run: cargo clippy --all-targets -- -D warnings
      - run: cargo fmt --check
```

### CI Best Practices
- Run tests on every push
- Run tests on every pull request
- Use caching for dependencies
- Run tests in parallel
- Fail fast on errors

## 🧪 Specialized Testing

### Kernel Testing
```rust
#[test]
fn test_syscall_dispatch() {
    let syscall = Syscall::new(1, &[0, 0, 0]);
    let result = dispatch_syscall(syscall);
    assert!(result.is_ok());
}
```

### Security Testing
```rust
#[test]
fn test_buffer_overflow_protection() {
    let input = oversized_input();
    let result = process_input(input);
    assert!(result.is_err()); // Should reject oversized input
}
```

### Performance Testing
```rust
#[bench]
fn bench_function(b: &mut Bencher) {
    b.iter(|| function_to_bench());
}
```

## 📝 Test Documentation

### Documenting Tests
```rust
/// Tests that the function handles valid input correctly.
/// 
/// # Arguments
/// * `input` - Valid input data
/// 
/// # Expected
/// Returns Ok with processed data
#[test]
fn test_valid_input() {
    // Test implementation
}
```

### Test Documentation Requirements
- Document test purpose
- Document expected behavior
- Document edge cases
- Document test data

## 🔗 Resources

- [Development](Development.md) - Development guide
- [Contributing](Contributing.md) - Contribution guidelines
- [Architecture](Architecture.md) - Architecture documentation

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
