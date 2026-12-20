# SigmaOS-alpm-python

**Engine:** `language_runtime`  
**Category:** Languages  
**Language:** rust

SigmaOS PKGBUILD model: validated metadata, source+checksum pairs, deterministic render.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-alpm-python

## API surface

- enum `PkgbuildError`
- struct `Pkgbuild`
- fn `new()`
- fn `name()`
- fn `pkgver()`
- fn `pkgrel()`
- fn `arch()`
- fn `depends()`
- fn `makedepends()`
- fn `source()`
- fn `env()`
- fn `validate()`
- fn `render()`
- fn `parse_fields()`
- fn `parse()`
- struct `Component`
