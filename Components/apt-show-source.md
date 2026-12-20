# SigmaOS-apt-show-source

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

Debian Sources-index parser: source stanzas, Files checksums, Binaries list, source_of_binary lookup. + .deb overlay packaging

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-show-source

## API surface

- enum `ComponentError`
- struct `SourceFile`
- struct `SourcePkg`
- fn `file_urls()`
- fn `dsc_url()`
- struct `SourcesIndex`
- fn `new()`
- fn `parse()`
- fn `get()`
- fn `source_of_binary()`
- fn `names()`
- fn `len()`
- fn `is_empty()`
