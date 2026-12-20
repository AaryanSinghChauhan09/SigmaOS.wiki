# SigmaOS-libreoffice-math

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS LibreOffice Math - Formula editor and symbolic equation evaluator

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-libreoffice-math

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
