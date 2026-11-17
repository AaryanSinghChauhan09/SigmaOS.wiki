# SigmaOS-omarchy-as

**Engine:** `appstream`  
**Category:** Utilities  
**Language:** `rust`

AppStream for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-appstream

## API surface

- struct `Component`
- struct `OmarchyAppStream`
- enum `ComponentKind`
- enum `AsError`
- fn `label()`
- fn `parse()`
- fn `new()`
- fn `component()`
- fn `components()`
- fn `len()`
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
