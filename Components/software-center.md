# SigmaOS-software-center

**Engine:** `software_manager`  
**Category:** Package Management  
**Language:** rust

Package catalog model — .desktop/AppStream parsing, search

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-software-center

## API surface

- struct `DesktopEntry`
- fn `parse()`
- fn `name()`
- fn `comment()`
- fn `exec()`
- fn `icon()`
- fn `categories()`
- fn `hidden()`
- fn `is_application()`
- struct `Component`
- fn `parse_component()`
- struct `CatalogEntry`
- struct `Catalog`
- fn `load()`
- fn `search()`
- fn `by_category()`
- fn `installed()`
- fn `count_by_category()`
- fn `find_backend()`
- fn `run_backend()`
