# SigmaOS-abiword

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

This repository is currently a minimal no_std component identity scaffold. The library exposes a Component named SigmaOS-abiword.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-abiword

## API surface

- struct `TextRun`
- struct `Paragraph`
- struct `Document`
- struct `DocumentManagerOptions`
- struct `DocumentStatistics`
- struct `DocumentManager`
- struct `Options`
- struct `FontStyle`
- struct `ParagraphStyle`
- struct `Style`
- struct `Model`
- enum `DocumentFormat`
- enum `Mode`
- enum `ParagraphAlignment`
- enum `StyleType`
- fn `add_paragraph()`
- fn `add_run()`
- fn `add_style()`
- fn `add_text_run()`
- fn `cleanup_old_documents()`
- fn `create()`
- fn `create_document()`
- fn `delete_document()`
- fn `delete_paragraph()`
- fn `export_data()`
- fn `get_character_count()`
- fn `get_document()`
- fn `get_document_mut()`
- fn `get_documents_by_author()`
- fn `get_documents_by_format()`
- fn `get_metadata()`
- fn `get_paragraph()`
- fn `get_paragraph_count()`
- fn `get_paragraph_mut()`
- fn `get_plain_text()`
- fn `get_statistics()`
- fn `get_style()`
- fn `get_word_count()`
- fn `import_data()`
- fn `list()`
