# SigmaOS-systemd-boot

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

systemd boot component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-systemd-boot

## API surface

- struct `LoaderEntry`
- enum `EntryError`
- fn `parse_entry()`
- fn `render_entry()`
- struct `LoaderConfig`
- fn `parse_loader_conf()`
- fn `render_loader_conf()`
- fn `load_entries()`
- fn `loader_dir()`
- fn `entries_dir()`
- fn `loader_conf_path()`
- fn `list_entries()`
- fn `read_config()`
- fn `write_config()`
- fn `set_default()`
- fn `set_timeout()`
- fn `write_entry()`
- fn `remove_entry()`
- fn `find_entry()`
- fn `safe_join()`
