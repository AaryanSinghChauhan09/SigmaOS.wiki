# SigmaOS-tools-folio

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS Tools folio - Fast native file manager (omacom/folio parity) (upstream: omacom/folio)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-tools-folio

## API surface

- enum `FolioError`
- struct `History`
- fn `new()`
- fn `push()`
- fn `can_back()`
- fn `can_forward()`
- fn `back()`
- fn `forward()`
- fn `current()`
- struct `Place`
- struct `Places`
- fn `add()`
- fn `get()`
- fn `remove()`
- fn `default_places()`
- enum `EntryKind`
- struct `Entry`
- fn `is_parent()`
- fn `is_current()`
- fn `natural_key()`
- struct `TuiOpts`
- fn `render_browser()`
- fn `handle_key()`
- enum `SortMode`
- struct `Browser`
- fn `open()`
- fn `refresh()`
- fn `enter()`
- fn `parent()`
- fn `open_at()`
- fn `set_filter()`
- fn `select()`
- fn `move_selection()`
- fn `selected_path()`
- fn `path_at()`
