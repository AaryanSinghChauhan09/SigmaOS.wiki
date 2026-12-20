# SigmaOS-apt-show-versions

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

Debian [epoch:]upstream[-revision] version parser + policy-exact verrevcmp ordering + apt-show-versions report parser. + .deb overlay packaging

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-show-versions

## API surface

- enum `ComponentError`
- struct `Version`
- fn `parse()`
- fn `compare()`
- struct `PkgVersion`
- fn `upgradable()`
- fn `change()`
- enum `Change`
- fn `parse_report()`
- fn `by_change()`
- fn `parse_line()`
