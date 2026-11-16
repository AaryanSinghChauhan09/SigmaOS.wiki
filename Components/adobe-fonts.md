# SigmaOS-adobe-fonts

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

This crate is currently an empty no_std library scaffold. The source contains no font files, font installation logic, or Adobe Fonts integration; the test module only checks basic arithmetic.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-adobe-fonts

## API surface

- struct `FontMetadata`
- struct `FontFile`
- struct `FontCollection`
- struct `FontManager`
- struct `FontStatistics`
- struct `FontExport`
- enum `FontFormat`
- enum `FontStyle`
- fn `add_collection()`
- fn `add_font_file()`
- fn `export_data()`
- fn `get_all_collections()`
- fn `get_all_font_files()`
- fn `get_collection()`
- fn `get_font_file()`
- fn `get_fonts_by_family()`
- fn `get_fonts_by_format()`
- fn `get_fonts_by_style()`
- fn `get_statistics()`
- fn `import_data()`
- fn `initialize()`
- fn `new()`
- fn `remove_collection()`
- fn `remove_font_file()`
- fn `search_fonts()`
