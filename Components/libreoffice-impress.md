# SigmaOS-libreoffice-impress

**Engine:** `component`  
**Category:** Components  
**Language:** rust

Presentation slide engine with layouts, notes, transitions, and HTML export

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-libreoffice-impress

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
