# SigmaOS-office

**Engine:** `office_style`  
**Category:** Creative  
**Language:** python

Unified productivity suite & style integration (OpenOffice, LibreOffice, GenOffice, OnlyOffice, CraftOffice)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-office

## API surface

- enum `OfficeError`
- enum `DocumentKind`
- enum `OfficeBackend`
- struct `DocumentMetadata`
- fn `new()`
- fn `with_pages()`
- struct `OfficeSuiteManager`
- fn `set_preferred_backend()`
- fn `backend_for()`
- fn `open_document()`
- fn `recent_count()`
- fn `recent_documents()`
- fn `clear_recents()`
- fn `save_to()`
- fn `load_from()`
- fn `detect_file()`
