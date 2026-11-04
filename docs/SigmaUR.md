# SigmaUR - SigmaOS User Repository

This document describes SigmaUR (SigmaOS User Repository), inspired by Arch Linux's AUR.

## 🌟 SigmaUR Overview

SigmaUR is a community-driven repository for SigmaOS packages, inspired by Arch Linux's AUR:
- **Community-driven**: Packages maintained by community
- **Build from source**: Packages built from source on user's system
- **Vote system**: Community votes for popular packages
- **Trusted users**: Trusted users maintain package quality
- **Web interface**: Web interface for browsing and searching

## 🎯 Philosophy

SigmaUR follows these principles:
- **Community first**: Community maintains packages
- **Open contribution**: Anyone can contribute
- **Quality through review**: Community review ensures quality
- **Transparency**: All package builds are transparent
- **User control**: User controls what gets installed

## 📦 Package Submission

### SIGBUILD Format
```bash
# SIGBUILD - SigmaUR package build file
pkgname="example-package"
pkgver="1.0.0"
pkgrel="1"
pkgdesc="Example package description"
arch=("x86_64")
url="https://github.com/example/package"
license=("MIT" "GPL")
depends=("dependency1" "dependency2")
makedepends=("rust" "cargo")
optdepends=("optional1: for optional feature")
provides=("alias")
conflicts=("conflicting-package")
source=("https://github.com/example/package/archive/v${pkgver}.tar.gz")
sha256sums=("SKIP")

build() {
    cd "$pkgname-$pkgver"
    cargo build --release
}

package() {
    cd "$pkgname-$pkgver"
    install -Dm755 target/release/example "$pkgdir/usr/bin/example"
    install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
```

### Submission Process
1. Fork SigmaUR repository
2. Create package directory
3. Add SIGBUILD file
4. Test package build
5. Submit pull request
6. Community review
7. Package accepted

## 🔧 Package Management

### Installing from SigmaUR
```bash
# Search for package
sigpkg search --aur package-name

# Clone package
sigpkg clone package-name

# Build package
cd package-name
sigpkg build SIGBUILD

# Install package
sigpkg install ./package.sig
```

### Helper Tools
```bash
# Install helper tool (similar to yay)
sigpkg install sigaur-helper

# Install package using helper
sigaur-helper install package-name
```

## 📊 Package Statistics

### Package Categories
- **Desktop**: Desktop applications
- **System**: System utilities
- **Development**: Development tools
- **Multimedia**: Multimedia applications
- **Network**: Network tools
- **Games**: Games
- **Themes**: Themes and icons
- **Fonts**: Fonts

### Package Metrics
- Total packages
- Popular packages
- Most recently updated
- Most downloaded
- User votes

## 🔍 Package Quality

### Quality Guidelines
- **Working SIGBUILD**: SIGBUILD must build successfully
- **Proper dependencies**: All dependencies listed
- **Clear description**: Package description is clear
- **License information**: License must be specified
- **Source verification**: Source must be verifiable

### Review Process
1. Automated checks
2. Peer review
3. Trusted user review
4. Package acceptance

## 🛡️ Security

### Security Measures
- **Source verification**: Sources verified before build
- **Checksum verification**: Checksums verified
- **Code review**: Code reviewed by community
- **Sandboxed builds**: Builds in sandboxed environment
- **User discretion**: User decides what to install

### Reporting Issues
```bash
# Report security issue
sigpkg report --security package-name issue-description
```

## 🤝 Community

### Contribution Guidelines
- **Respect**: Respect other contributors
- **Quality**: Maintain high quality
- **Testing**: Test before submission
- **Documentation**: Document your packages
- **Updates**: Keep packages updated

### Trusted Users
- **Application**: Apply to become trusted user
- **Responsibilities**: Review packages, maintain quality
- **Benefits**: Package approval authority
- **Requirements**: Active contributor, good track record

## 📚 Documentation

### Package Documentation
```bash
# SIGBUILD comments
# Comments in SIGBUILD explain build process

# Install documentation
# Include README and man pages in package
```

### User Documentation
- Installation guides
- Configuration examples
- Troubleshooting tips
- Best practices

## 🔧 Advanced Usage

### Custom Repository
```bash
# Create custom SigmaUR repository
mkdir -p ~/sigmaur-repo
cd ~/sigmaur-repo
git init

# Add packages
git remote add origin https://github.com/user/sigmaur-repo
```

### Batch Installation
```bash
# Install multiple packages
sigaur-helper install package1 package2 package3

# Install from file
sigaur-helper install --from-file packages.txt
```

## 🔄 Updates

### Package Updates
```bash
# Update all SigmaUR packages
sigaur-helper update

# Update specific package
sigaur-helper update package-name
```

### Update Notifications
- Email notifications
- Desktop notifications
- Web interface alerts

## 📈 Growth

### Metrics
- Package count over time
- User count over time
- Download statistics
- Community engagement

### Goals
- Increase package variety
- Improve package quality
- Grow community
- Enhance user experience

## 🔗 Resources

- [Package Management](Package-Management.md) - Package management guide
- [Contributing](Contributing.md) - Contribution guidelines
- [Community](Community.md) - Community guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
