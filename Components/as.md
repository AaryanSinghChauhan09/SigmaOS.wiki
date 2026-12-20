# SigmaOS-as

**Engine:** `compiler_toolchain`  
**Category:** Compilers  
**Language:** rust

Models the AppStream component database: software components (desktop apps, runtimes, addons, fonts) with ids, names, summaries, categories, icons, launch commands, versions, licenses. Supports search, category browsing, and cache export — the metadata layer a software center / launcher queries. JSON persistence.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-as

## API surface

- enum `ComponentKind`
- fn `label()`
- fn `parse()`
- struct `Component`
- enum `AsError`
- struct `SigmaOSAppStream`
- fn `new()`
- fn `component()`
- fn `components()`
- fn `len()`
- fn `is_empty()`
- fn `of_kind()`
- fn `installed()`
- fn `available()`
- fn `categories()`
- fn `in_category()`
- fn `search()`
- fn `launchable()`
- fn `add()`
- fn `mark_installed()`
- fn `render_xml()`
- fn `render_desktop_entries()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
