# SigmaOS-app-store

**Engine:** `app_store`  
**Category:** Applications  
**Language:** rust

App store: software manager GUI, search, ratings, one-click install, update notifications

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-app-store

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
