# SigmaOS-omarchy-fm

**Engine:** `flatpak_manager`  
**Category:** Utilities  
**Language:** `rust`

Flatpak manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-flatpak-manager

## API surface

- struct `DirEntry`
- struct `OmarchyFm`
- enum `SortBy`
- enum `EntryKind`
- enum `FmError`
- fn `parse()`
- fn `label()`
- fn `next()`
- fn `is_dir()`
- fn `is_hidden()`
- fn `human_size()`
- fn `disk_usage()`
- fn `new()`
- fn `root()`
- fn `cwd()`
- fn `show_hidden()`
- fn `sort()`
- fn `sort_label()`
- fn `history_len()`
- fn `bookmarks()`
- fn `toggle_hidden()`
- fn `set_hidden()`
- fn `cycle_sort()`
- fn `set_sort()`
- fn `cd()`
- fn `up()`
- fn `back()`
- fn `go_root()`
- fn `list()`
- fn `find()`
- fn `enter_name()`
- fn `mkdir()`
- fn `touch()`
- fn `remove()`
- fn `copy()`
- fn `move_entry()`
- fn `bookmark()`
- fn `goto_bookmark()`
- fn `pwd_line()`
- fn `du_line()`
- fn `render_list()`
- fn `save_to()`
- fn `load_into()`
- fn `state_path()`
- fn `status_line()`
