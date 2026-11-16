# SigmaOS-pacman-contrib

**Engine:** `package_tools`  
**Category:** Package Management  
**Language:** c

Pacman contrib tools with ALPM version checks, cache pruning, and SHA-256 PKGBUILD checksums

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-pacman-contrib

## API surface

- struct `Pkgbuild`
- struct `Component`
- enum `PkgbuildError`
- fn `arch()`
- fn `depends()`
- fn `env()`
- fn `makedepends()`
- fn `name()`
- fn `new()`
- fn `pkgrel()`
- fn `pkgver()`
- fn `render()`
- fn `source()`
- fn `validate()`
