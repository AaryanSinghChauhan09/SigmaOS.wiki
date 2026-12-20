# SigmaOS-betteroffice

**Engine:** `Rust`  
**Category:** Office  
**Language:** 

BetterOffice office suite compatibility layer for SigmaOS with document, spreadsheet, and presentation management

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-betteroffice

## API surface

- enum `OfficeError`
- enum `DocKind`
- struct `TextDoc`
- struct `SheetDoc`
- fn `column_sum()`
- fn `row_count()`
- fn `col_count()`
- struct `Slide`
- struct `SlidesDoc`
- struct `Document`
- enum `DocBody`
- fn `new()`
- fn `validate()`
- fn `touch()`
- fn `save()`
- fn `load()`
- fn `render_text()`
- fn `default_docs_dir()`
