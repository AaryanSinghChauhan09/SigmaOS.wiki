# SigmaOS-branding

**Engine:** `brand_logo`  
**Category:** Desktop/UI  
**Language:** rust

Part of SigmaOS multi-repository architecture

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-branding

## API surface

- enum `AssetError`
- struct `AssetRegistry`
- fn `new()`
- fn `register()`
- fn `resolve()`
- fn `len()`
- fn `is_empty()`
- fn `items()`
- fn `save_to()`
- fn `load_from()`
- struct `Component`
- struct `Branding`
- fn `distro_name()`
- fn `version()`
- fn `tagline()`
- fn `copyright()`
- fn `support_url()`
- fn `show_logo()`
- fn `is_customized()`
- fn `about()`
- fn `set_distro_name()`
- fn `set_version()`
- fn `set_tagline()`
- fn `set_copyright()`
- fn `set_support_url()`
- fn `set_logo()`
- fn `push_logo_line()`
- fn `reset()`
- fn `logo_line_count()`
