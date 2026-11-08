# SigmaOS Development

## Getting Started

### Prerequisites
- Rust 1.70 or later
- Git
- Linux system

### Building a Component

```bash
cd SigmaOS-component
cargo build --release
cargo test
cargo install --path .
```

### Running Tests

```bash
cd SigmaOS-component
cargo test
```

## Contribution Guidelines

### Code Style
- Rust 2021 edition
- Use async/await with Tokio
- Comprehensive error handling with anyhow
- Structured logging with env_logger
- CLI interfaces with clap

### Commit Messages
Follow conventional commits:
- `feat:` - New features
- `fix:` - Bug fixes
- `docs:` - Documentation
- `refactor:` - Code refactoring
- `test:` - Tests
- `chore:` - Maintenance

### Pull Requests
1. Fork the component repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## Testing

### Unit Tests
Each component includes unit tests in `src/lib.rs`:

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn test_component_creation() {
        // test code
    }
}
```

### Integration Tests
Integration tests are planned for future phases.

## Documentation

### Component Documentation
Each component should have:
- README.md with overview and usage
- Inline code documentation
- Examples in `examples/` directory

### API Documentation
Generate API docs with:
```bash
cargo doc --open
```

## CI/CD

CI/CD pipelines are planned for Phase 3.
