# SigmaOS-branding

**Engine:** `brand_logo`  
**Category:** Desktop/UI  
**Language:** rust

A Rust library for holding and editing branding metadata: distribution name, version, tagline, copyright, support URL, and text logo lines. Branding can return these values and assemble a human-readable about summary.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-branding

## API surface

- struct `AssetRegistry`
- struct `Component`
- enum `AssetError`
- fn `is_empty()`
- fn `len()`
- fn `new()`
- fn `register()`
- fn `resolve()`
