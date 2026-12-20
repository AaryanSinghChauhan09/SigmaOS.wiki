# SigmaOS-apt-utils

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

apt preferences/pinning parser: Package/Pin/Pin-Priority stanzas, glob matching, best-rule selection. + .deb overlay packaging

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-utils

## API surface

- enum `ComponentError`
- enum `PinTarget`
- fn `parse()`
- fn `matches()`
- struct `Pin`
- fn `target()`
- fn `matches_candidate()`
- struct `Preferences`
- fn `new()`
- fn `rules()`
- fn `for_package()`
- fn `best_for()`
- fn `priority_for()`
- fn `len()`
- fn `is_empty()`
