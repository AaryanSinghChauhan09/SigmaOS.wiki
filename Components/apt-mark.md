# SigmaOS-apt-mark

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

Package mark-state database (auto/manual/hold) with file persistence, SigmaOS-native component + .deb overlay packaging

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-mark

## API surface

- enum `ComponentError`
- enum `Mark`
- struct `PackageState`
- struct `Marks`
- fn `new()`
- fn `open()`
- fn `set()`
- fn `mark_manual()`
- fn `mark_auto()`
- fn `mark_hold()`
- fn `unhold()`
- fn `clear()`
- fn `get()`
- fn `state()`
- fn `is_held()`
- fn `list()`
- fn `list_held()`
- fn `all()`
- struct `Component`
- fn `init()`
- fn `init_at()`
- fn `is_ready()`
- fn `marks()`
- fn `marks_mut()`
