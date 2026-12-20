# SigmaOS-aur

**Engine:** `aur_helper`  
**Category:** Utilities  
**Language:** shell

AUR (Arch User Repository) integration component for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-aur

## API surface

- struct `AurRequest`
- enum `AurStep`
- struct `AurPlan`
- fn `plan_install()`
- fn `pkgbuild_from_text()`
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
- struct `Component`
