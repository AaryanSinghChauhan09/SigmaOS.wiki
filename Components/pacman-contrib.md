# SigmaOS-pacman-contrib

**Engine:** `package_tools`  
**Category:** Package Management  
**Language:** c

Pacman contrib tools with ALPM version checks, cache pruning, and SHA-256 PKGBUILD checksums

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-pacman-contrib

## API surface

- struct `Contrib`
- struct `Event`
- struct `PacmanContrib`
- enum `PacmanContribError`
- fn `add_contrib()`
- fn `add_event()`
- fn `contrib_count()`
- fn `event_count()`
- fn `get_contrib()`
- fn `get_event()`
- fn `new()`
