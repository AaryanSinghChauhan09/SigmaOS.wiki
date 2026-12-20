# SigmaOS-menus

**Engine:** `menus`  
**Category:** Desktop/UI  
**Language:** shell

Application menu & menu database

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-menus

## API surface

- enum `MenuError`
- enum `Category`
- fn `parse()`
- fn `label()`
- struct `DesktopEntry`
- fn `new()`
- fn `with_categories()`
- fn `with_keywords()`
- fn `matches()`
- fn `primary_category()`
- struct `MenuDatabase`
- fn `insert()`
- fn `entries()`
- fn `len()`
- fn `is_empty()`
- fn `get()`
- fn `search()`
- fn `by_category()`
- fn `all_visible()`
- fn `remove()`
- fn `parse_desktop()`
