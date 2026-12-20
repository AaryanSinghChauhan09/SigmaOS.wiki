# SigmaOS-GTK

**Engine:** `gtk_lib`  
**Category:** Developer Tools  
**Language:** rust

GTK integration scaffold; planned build patches and theming glue

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-GTK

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
- struct `FileEntry`
- struct `Alias`
- struct `Section`
- fn `full_path()`
- struct `GResourceManifest`
- fn `lookup()`
- fn `all_paths()`
- fn `parse()`
