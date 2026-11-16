# SigmaOS-app-store

**Engine:** `app_store`  
**Category:** Applications  
**Language:** rust

App store: software manager GUI, search, ratings, one-click install, update notifications

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-app-store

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
