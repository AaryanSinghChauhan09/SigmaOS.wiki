# SigmaOS-libreoffice-draw

**Engine:** `component`  
**Category:** Components  
**Language:** rust

Vector drawing document engine with layers, styles, and SVG export

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-libreoffice-draw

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
