# SigmaOS SIGBUILD

This document describes SIGBUILD, SigmaOS's package build system, inspired by Arch Linux's PKGBUILD.

## 🎯 SIGBUILD Philosophy

SIGBUILD is SigmaOS's package build system, inspired by Arch Linux's PKGBUILD:
- **Simple**: Simple build file format
- **Transparent**: Build process is transparent
- **Flexible**: Flexible build configuration
- **Reproducible**: Reproducible builds
- **Community-driven**: Community contributes packages

## 📐 SIGBUILD Format

### SIGBUILD File Structure
```bash
# SIGBUILD file for example-package
pkgname=example-package
pkgver=1.0.0
pkgrel=1
pkgdesc="Example package description"
arch=(x86_64)
url="https://example.com"
license=('MIT')
depends=('dependency1' 'dependency2')
makedepends=('make' 'rust')
source=("https://example.com/example-package-1.0.0.tar.gz")
sha256sums=('abc123...')

build() {
  cd "$pkgname-$pkgver"
  cargo build --release
}

package() {
  cd "$pkgname-$pkgver"
  cargo install --path .
}
```

### SIGBUILD Variables
- **pkgname**: Package name
- **pkgver**: Package version
- **pkgrel**: Package release
- **pkgdesc**: Package description
- **arch**: Supported architectures
- **url**: Package URL
- **license**: Package license
- **depends**: Package dependencies
- **makedepends**: Build dependencies
- **source**: Source files
- **sha256sums**: SHA256 checksums

## 🔧 Build Functions

### build() Function
```bash
build() {
  cd "$pkgname-$pkgver"
  # Build commands
  ./configure
  make
}
```

### package() Function
```bash
package() {
  cd "$pkgname-$pkgver"
  # Package commands
  make DESTDIR="$pkgdir" install
}
```

### check() Function
```bash
check() {
  cd "$pkgname-$pkgver"
  # Test commands
  make test
}
```

## 🎨 SIGBUILD Operations

### Building Packages
```bash
# Build package from SIGBUILD
sigbuild build

# Build package with specific SIGBUILD
sigbuild build -f SIGBUILD

# Build package with custom options
sigbuild build --nocheck
```

### Installing Packages
```bash
# Install built package
sigbuild install

# Install package with custom options
sigbuild install --asdeps
```

### Generating Packages
```bash
# Generate package file
sigbuild pkg

# Generate package with custom compression
sigbuild pkg --compression xz
```

## 📊 SIGBUILD Best Practices

### SIGBUILD Guidelines
- Keep SIGBUILD simple
- Use upstream build system
- Follow package naming conventions
- Document build steps
- Test package thoroughly

### Source Guidelines
- Use official sources
- Verify source integrity
- Use HTTPS for sources
- Provide source URLs
- Document source changes

### Dependency Guidelines
- List all dependencies
- List build dependencies separately
- Use minimal dependencies
- Document optional dependencies
- Handle dependency conflicts

## 🔧 SIGBUILD Tools

### sigbuild Command
```bash
# sigbuild help
sigbuild --help

# Build package
sigbuild build

# Install package
sigbuild install

# Generate package
sigbuild pkg

# Clean build directory
sigbuild clean
```

### SIGBUILD Validation
```bash
# Validate SIGBUILD
sigbuild validate

# Check SIGBUILD syntax
sigbuild check

# Verify SIGBUILD completeness
sigbuild verify
```

## 🔄 SIGBUILD in SigmaUR

### SigmaUR Integration
- SIGBUILD used in SigmaUR
- Community submits SIGBUILD files
- SIGBUILD files reviewed
- Packages built from SIGBUILD
- Packages distributed to users

### SIGBUILD Submission
```bash
# Submit SIGBUILD to SigmaUR
sigur submit SIGBUILD

# Update SIGBUILD in SigmaUR
sigur update package-name SIGBUILD

# Search SIGBUILD in SigmaUR
sigur search package-name
```

## 🎯 Advanced SIGBUILD

### Split Packages
```bash
pkgbase=example-base
pkgname=(example-cli example-gui)
pkgver=1.0.0
pkgrel=1

package_example-cli() {
  pkgdesc="Example CLI"
  # CLI package commands
}

package_example-gui() {
  pkgdesc="Example GUI"
  # GUI package commands
}
```

### Patches
```bash
source=("https://example.com/example.tar.gz"
        "fix.patch")

prepare() {
  cd "$pkgname-$pkgver"
  patch -p1 < ../fix.patch
}
```

### Custom Build Options
```bash
build() {
  cd "$pkgname-$pkgver"
  ./configure --prefix=/usr \
              --enable-feature
  make
}
```

## 🎓 Learning from Arch Linux

### Arch Linux PKGBUILD
- **Simple format**: Simple PKGBUILD format
- **Bash-based**: Bash-based build scripts
- **Flexible**: Flexible build configuration
- **Well-documented**: Well-documented format
- **Community-driven**: Community contributes PKGBUILDs

### SigmaOS Adaptation
- Adapt PKGBUILD format
- Rename to SIGBUILD
- Maintain simplicity
- Keep flexible
- Encourage community contributions

## ⚠️ SIGBUILD Security

### Security Measures
- Verify source checksums
- Use HTTPS for sources
- Review SIGBUILD files
- Test built packages
- Sign packages

### Security Best Practices
- Always verify checksums
- Use official sources
- Review SIGBUILD before building
- Test packages after building
- Sign packages before distribution

## 🔗 Resources

- [Package Management](Package-Management.md) - Package management guide
- [SigmaUR](SigmaUR.md) - SigmaOS User Repository guide
- [Binary Package Repositories](Binary-Package-Repositories.md) - Binary package repositories guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
