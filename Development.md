# SigmaOS Development Guide

This guide provides detailed information for developers working on SigmaOS.

## 🏗️ Development Environment

### Setting Up Development Environment

#### Install Rust
```bash
# Install Rust using rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Configure Rust
rustup default stable
rustup update
```

#### Install Build Dependencies
```bash
# Debian/Ubuntu
sudo apt install build-essential git clang libssl-dev pkg-config

# Fedora
sudo dnf install gcc git clang openssl-devel pkg-config

# Arch
sudo pacman -S base-devel git clang openssl pkg-config
```

#### Install Additional Tools
```bash
# Install development tools
sudo apt install gdb valgrind strace ltrace

# Install Rust tools
cargo install cargo-watch
cargo install cargo-edit
cargo install cargo-audit
```

## 📦 Building SigmaOS

### Building the Kernel
```bash
# Clone kernel repository
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-kernel.git
cd SigmaOS-kernel

# Build kernel
cargo build --release

# Run tests
cargo test

# Check code
cargo check
```

### Building Components
```bash
# Clone component repository
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-package.git
cd SigmaOS-package

# Build component
cargo build --release

# Run tests
cargo test
```

### Building the Desktop Environment
```bash
# Clone desktop environment
git clone https://github.com/AaryanSinghChauhan09/SigmaOS-desktop-environment.git
cd SigmaOS-desktop-environment

# Build
cargo build --release
```

## 🧪 Testing

### Unit Tests
```bash
# Run all tests
cargo test

# Run specific test
cargo test test_name

# Run tests with output
cargo test -- --nocapture

# Run tests in release mode
cargo test --release
```

### Integration Tests
```bash
# Run integration tests
cargo test --test integration

# Run specific integration test
cargo test --test integration::test_name
```

### Benchmarks
```bash
# Run benchmarks
cargo bench

# Run specific benchmark
cargo bench bench_name
```

## 🔍 Code Quality

### Formatting
```bash
# Format code
cargo fmt

# Check formatting
cargo fmt --check
```

### Linting
```bash
# Run clippy
cargo clippy

# Run clippy with all targets
cargo clippy --all-targets -- -D warnings

# Fix clippy warnings
cargo clippy --fix
```

### Documentation
```bash
# Generate documentation
cargo doc

# Generate and open documentation
cargo doc --open

# Include private items
cargo doc --document-private-items
```

## 🐛 Debugging

### Using GDB
```bash
# Build with debug symbols
cargo build

# Run with GDB
gdb target/debug/sigmaos-kernel

# Common GDB commands
break main
run
next
step
print variable
continue
quit
```

### Using Valgrind
```bash
# Install valgrind
sudo apt install valgrind

# Run with valgrind
valgrind --leak-check=full ./target/debug/sigmaos-kernel
```

### Using strace
```bash
# Trace system calls
strace ./target/debug/sigmaos-kernel

# Trace specific system calls
strace -e trace=open,read,write ./target/debug/sigmaos-kernel
```

## 📝 Code Style

### Rust Style Guidelines
- Follow Rust standard style (rustfmt)
- Use meaningful names
- Keep lines under 100 characters
- Avoid deep nesting
- Use idiomatic Rust

### Naming Conventions
```rust
// Structs and Enums: PascalCase
struct MyStruct {}
enum MyEnum {}

// Functions and Variables: snake_case
fn my_function() {}
let my_variable = 1;

// Constants: SCREAMING_SNAKE_CASE
const MY_CONSTANT: u32 = 100;

// Type Parameters: PascalCase, single letter if common
struct MyStruct<T> {}
```

### Comments
```rust
// Line comment: Explain why, not what
/* Block comment: For longer explanations */

/// Documentation comment: For public APIs
/// 
/// # Examples
/// ```
/// let result = function();
/// ```
pub fn public_function() {}
```

## 🔧 Common Development Tasks

### Adding a New Module
```rust
// In src/lib.rs
pub mod my_module;

// In src/my_module.rs
pub fn my_function() {
    // Implementation
}
```

### Adding a Dependency
```bash
# Add dependency
cargo add dependency_name

# Add development dependency
cargo add --dev dependency_name

# Update dependencies
cargo update
```

### Creating a New Repository
```bash
# Create repository directory
mkdir SigmaOS-new-component
cd SigmaOS-new-component

# Initialize Git
git init

# Create Cargo.toml
cat > Cargo.toml << EOF
[package]
name = "sigmaos-new-component"
version = "0.1.0"
edition = "2021"

[dependencies]
EOF

# Create source directory
mkdir src

# Create lib.rs
cat > src/lib.rs << EOF
pub mod new_module;

pub fn init() {
    println!("SigmaOS New Component initialized");
}
EOF

# Create module
cat > src/new_module.rs << EOF
pub fn function() {
    // Implementation
}
EOF

# Initialize Git
git add .
git commit -m "Initial commit"
```

## 🎯 Development Workflow

### Feature Development
1. Create feature branch
2. Make changes
3. Run tests
4. Run linting
5. Format code
6. Commit changes
7. Push to remote
8. Create pull request

### Bug Fixing
1. Reproduce bug
2. Add test for bug
3. Fix bug
4. Verify test passes
5. Run full test suite
6. Commit fix
7. Push to remote
8. Create pull request

### Release Process
1. Update version in Cargo.toml
2. Update CHANGELOG.md
3. Tag release
4. Push tag
5. Create GitHub release

## 📚 Architecture Guidelines

### Component Design
- Single responsibility per component
- Clear interfaces between components
- Minimal coupling
- High cohesion
- Dependency inversion

### Module Organization
```
src/
├── lib.rs           # Library entry point
├── mod.rs           # Module declarations
├── types.rs         # Type definitions
├── error.rs         # Error types
├── config.rs        # Configuration
└── impl.rs          # Implementations
```

### Error Handling
```rust
// Use Result for errors
pub fn function() -> Result<(), Error> {
    // Implementation
    Ok(())
}

// Define custom error type
#[derive(Debug)]
pub enum Error {
    Io(std::io::Error),
    Parse(String),
}
```

## 🔗 Resources

- [Contributing](Contributing.md) - Contribution guidelines
- [Architecture](Architecture.md) - Architecture documentation
- [Principles](Principles.md) - Design principles
- [Troubleshooting](Troubleshooting.md) - Troubleshooting guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
