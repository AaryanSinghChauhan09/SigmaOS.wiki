# SigmaOS-apt-ftparchive

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

Debian Packages/Release index generator: sorted deb822 stanzas + Release checksums (apt-ftparchive-inspired). + .deb overlay packaging

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-ftparchive

## API surface

- enum `ComponentError`
- struct `Deb`
- fn `validate()`
- fn `stanza()`
- fn `deb_version_cmp()`
- struct `PackagesIndex`
- fn `new()`
- fn `add()`
- fn `add_all()`
- fn `render()`
- fn `len()`
- fn `is_empty()`
- struct `Release`
