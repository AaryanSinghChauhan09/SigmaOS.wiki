# SigmaOS-conf-archlinux-org

**Engine:** `messaging`  
**Category:** Messaging  
**Language:** rust

SigmaOS conf-archlinux-org component (Arch Linux inspired) (upstream: archlinux/conf.archlinux.org)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-conf-archlinux-org

## API surface

- struct `Archetype`
- fn `load_archetype()`
- fn `get()`
- enum `ConfError`
- struct `State`
- fn `start()`
- fn `stop()`
- struct `FrontMatter`
- fn `parse_front_matter()`
- struct `Page`
- fn `title()`
- fn `is_draft()`
- struct `ContentIndex`
- fn `in_section()`
- fn `published()`
- fn `len()`
- fn `is_empty()`
- fn `scan_content()`
- fn `page_path()`
- struct `MenuItem`
- struct `SiteConfig`
- fn `parse_config()`
