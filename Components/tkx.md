# SigmaOS-tkx

**Engine:** `gui_toolkit`  
**Category:** Platform  
**Language:** rust

Tk widget tree, geometry managers, Tcl command/substitution parser

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-tkx

## API surface

- enum `Word`
- struct `Command`
- fn `name()`
- fn `arg()`
- fn `parse_tcl()`
- enum `WidgetKind`
- fn `parse()`
- enum `Geometry`
- struct `Widget`
- fn `opt()`
- fn `is_mapped()`
- struct `Tk`
- fn `new()`
- fn `resolve_path()`
- fn `create()`
- fn `configure()`
- fn `manage()`
- fn `children()`
- fn `descendants()`
- fn `bind()`
- fn `binding_for()`
- fn `set_var()`
- fn `get_var()`
- fn `effective_opt()`
- fn `mapped_widgets()`
- fn `exec_tk()`
- fn `find_backend()`
- fn `run_backend()`
