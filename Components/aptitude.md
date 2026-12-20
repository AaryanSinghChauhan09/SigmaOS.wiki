# SigmaOS-aptitude

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

aptitude-style package marking CLI with persistent mark database

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-aptitude

## API surface

- struct `PkgAttrs`
- struct `PatternError`
- struct `Pattern`
- fn `parse()`
- fn `matches()`
- fn `filter()`
- fn `glob_match()`
- enum `MarkError`
- enum `Mark`
- enum `Action`
- struct `MarkSet`
- fn `new()`
- fn `mark()`
- fn `get()`
- fn `resolve()`
- fn `len()`
- fn `is_empty()`
- fn `iter()`
- fn `load()`
- fn `save()`
