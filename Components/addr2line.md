# SigmaOS-addr2line

**Engine:** `debugging`  
**Category:** Debugging  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-addr2line

## API surface

- struct `LineEntry`
- struct `FunctionEntry`
- struct `VariableInfo`
- struct `InlineFrame`
- struct `DebugInfo`
- struct `Options`
- struct `LineInfo`
- struct `ResolverOptions`
- struct `Addr2lineResolver`
- struct `ResolverExport`
- struct `Symbol`
- struct `SymbolTable`
- struct `Addr2line`
- enum `Mode`
- enum `SymbolType`
- fn `add_function()`
- fn `add_inline_frame()`
- fn `add_line_entry()`
- fn `add_line_info()`
- fn `add_symbol()`
- fn `add_variable()`
- fn `clear()`
- fn `contains_address()`
- fn `export_data()`
- fn `find_function()`
- fn `find_symbol()`
- fn `get_all_symbols()`
- fn `get_display_name()`
- fn `get_end_address()`
- fn `get_function()`
- fn `get_function_count()`
- fn `get_functions()`
- fn `get_inline_frames()`
- fn `get_line_entries()`
- fn `get_line_entry_count()`
- fn `get_line_info()`
- fn `get_options()`
- fn `get_symbol()`
- fn `get_symbol_count()`
- fn `get_symbols()`
