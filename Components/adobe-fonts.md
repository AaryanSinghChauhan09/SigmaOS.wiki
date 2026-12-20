# SigmaOS-adobe-fonts

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

Provides font management for Adobe fonts, including font cataloging, metadata extraction, and font rendering support.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-adobe-fonts

## API surface

- enum `SfntKind`
- fn `detect_kind()`
- fn `font_file_from_path()`
- fn `looks_like_font()`
- enum `FontFormat`
- enum `FontStyle`
- struct `FontMetadata`
- struct `FontFile`
- struct `FontCollection`
- struct `FontManager`
- fn `new()`
- fn `initialize()`
- fn `add_collection()`
- fn `remove_collection()`
- fn `get_collection()`
- fn `get_all_collections()`
- fn `add_font_file()`
- fn `remove_font_file()`
- fn `get_font_file()`
- fn `get_all_font_files()`
- fn `get_fonts_by_family()`
- fn `get_fonts_by_style()`
- fn `get_fonts_by_format()`
- fn `search_fonts()`
- fn `get_statistics()`
- fn `export_data()`
- fn `import_data()`
- fn `scan_dir()`
- fn `scan_file()`
- fn `save_to()`
- fn `load_from()`
- struct `FontStatistics`
- struct `FontExport`
