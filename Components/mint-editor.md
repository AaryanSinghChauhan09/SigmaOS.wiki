# SigmaOS-mint-editor

**Engine:** `text_editor`  
**Category:** Utilities  
**Language:** c

Text editor model — settings store, syntax schemes, language detection

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-mint-editor

## API surface

- struct `EditorSettings`
- fn `parse_settings()`
- fn `render_settings()`
- struct `Scheme`
- struct `Style`
- fn `tango_dark()`
- fn `parse_scheme_xml()`
- fn `language_for()`
- fn `find_backend()`
- fn `run_backend()`
