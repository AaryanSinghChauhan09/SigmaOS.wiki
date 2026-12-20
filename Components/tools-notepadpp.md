# SigmaOS-tools-notepadpp

**Engine:** `text_editor`  
**Category:** Text Editors  
**Language:** rust

> Notepad++ — Text Editor — Developer / end-user application integration for SigmaOS. Part of the SigmaOS ecosystem.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-tools-notepadpp

## API surface

- struct `LexerToken`
- enum `TokenType`
- fn `style_class()`
- enum `LexError`
- struct `Position`
- struct `NotepadppBuffer`
- fn `new()`
- fn `with_keywords()`
- fn `line_count()`
- fn `line()`
- fn `position_of()`
- fn `offset_of()`
- fn `lex()`
- fn `tokens_in()`
- fn `find_all()`
- fn `replace_nth()`
- fn `replace_all()`
- fn `insert_at()`
- fn `delete_range()`
- fn `to_html()`
