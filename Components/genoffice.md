# SigmaOS-genoffice

**Engine:** `office`  
**Category:** Office  
**Language:** rust

SigmaOS office-document suite meta-component — docs, HTML, Markdown, PDF, sheets, slides

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-genoffice

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- enum `DocumentFormat`
- fn `from_extension()`
- fn `from_path()`
- struct `GenOfficeDocument`
- fn `new()`
- fn `mark_offline_ready()`
- fn `mime_type()`
- struct `GenOfficeSuite`
- fn `register_app()`
- fn `has_app()`
- fn `apps()`
