# SigmaOS-office-web

**Engine:** `office`  
**Category:** Office  
**Language:** rust

Offline-first web office suite (Docs, Sheets, Slides, Kanban, CRM, Invoices, Notes) with embedded Rust HTTP server, PWA bundler, and snapshot recovery.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-office-web

## API surface

- struct `EmbeddedAsset`
- fn `embedded_assets()`
- fn `resolve_asset()`
- struct `AssetBundle`
- fn `new()`
- fn `add()`
- fn `add_unique()`
- fn `count()`
- fn `contains()`
- fn `clear()`
- fn `is_empty()`
- fn `default_suite()`
- struct `ServiceWorkerManifest`
- fn `from_bundle()`
- fn `to_json()`
- fn `export_pwa_bundle()`
- enum `DocumentKind`
- fn `as_str()`
- fn `fnv1a_hex()`
- struct `WorkspaceDocument`
- fn `update_payload()`
- struct `RecoverySnapshot`
- fn `verify_integrity()`
- struct `AutosaveStore`
- fn `upsert()`
- fn `get()`
- fn `remove()`
- fn `document_count()`
- fn `capture_snapshot()`
- fn `snapshots()`
- fn `restore_snapshot()`
- struct `HttpResponse`
- fn `to_bytes()`
- fn `route_request()`
- fn `serve_blocking()`
- fn `suite_modules()`
