# SigmaOS-tools-signed

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS Tools signed - Cryptographic PDF signing utility (omacom/signed parity) (upstream: omacom/signed)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-tools-signed

## API surface

- struct `PageSize`
- struct `PdfPage`
- fn `new()`
- fn `add_field()`
- fn `field_at()`
- struct `PdfDocument`
- fn `page()`
- fn `page_mut()`
- fn `all_fields()`
- fn `field_count()`
- fn `validate()`
- fn `rect_from_points()`
- enum `SignedError`
- struct `IncrementalUpdate`
- struct `UpdatePlan`
- fn `plan_update()`
- fn `serialize_update()`
- struct `Rect`
- fn `right()`
- fn `top()`
- fn `center()`
- fn `contains()`
- enum `FieldKind`
- enum `FieldValue`
- struct `PlacedField`
- fn `text()`
- fn `signature()`
- fn `date()`
- fn `render_text()`
- fn `format_date()`
- struct `TextStyle`
- struct `AppearanceStream`
- fn `for_field()`
- fn `render()`
- fn `pdf_escape()`
