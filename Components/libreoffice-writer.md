# SigmaOS-libreoffice-writer

**Engine:** `component`  
**Category:** Components  
**Language:** rust

LibreOffice Writer ODF document processor & markdown export engine for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-libreoffice-writer

## API surface

- enum `ComponentError`
- enum `EntryStatus`
- struct `ComponentEntry`
- fn `new()`
- fn `start()`
- fn `stop()`
- fn `add_tag()`
- struct `ComponentRegistry`
- fn `register()`
- fn `get()`
- fn `running_count()`
- fn `detected_binary()`
- fn `detected_pkgconfig()`
- fn `detected_desktop()`
- fn `detect_version()`
- fn `status_report()`
