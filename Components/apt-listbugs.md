# SigmaOS-apt-listbugs

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

debian-bugs/apt-listbugs parser: severity-tagged bug entries, tags, at_least/has_serious filters.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-listbugs

## API surface

- enum `ComponentError`
- enum `Severity`
- fn `parse()`
- struct `Bug`
- struct `BugList`
- fn `new()`
- fn `bugs()`
- fn `at_least()`
- fn `has_serious()`
- fn `len()`
- fn `is_empty()`
- fn `by_package()`
- fn `by_tag()`
- fn `histogram()`
- struct `DisplayPolicy`
- fn `filter()`
- fn `render_display()`
