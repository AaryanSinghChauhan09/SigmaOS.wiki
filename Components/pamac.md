# SigmaOS-pamac

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

pamac component: real implementation with passing tests.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-pamac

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
