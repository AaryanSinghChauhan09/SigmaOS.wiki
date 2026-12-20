# SigmaOS-file-writer

**Engine:** `file_writer`  
**Category:** Creative  
**Language:** shell

Minimal distraction-free text writer

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-file-writer

## API surface

- enum `WriterError`
- enum `ThemeMode`
- struct `WriterConfig`
- fn `new()`
- fn `set_font_size()`
- fn `set_line_height()`
- struct `TextStats`
- struct `DocumentBuffer`
- fn `set_text()`
- fn `text()`
- fn `is_dirty()`
- fn `mark_saved()`
- fn `append()`
- fn `stats()`
- fn `move_cursor()`
