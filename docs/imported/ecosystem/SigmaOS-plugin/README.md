# SigmaOS-plugin

Rust plugin framework and marketplace primitives for SigmaOS.

## Security status

The marketplace does not currently have a cryptographic signature verifier or
a configured trusted publisher key. Listings are therefore marked unverified,
`verify_signature` always returns `false`, and marketplace installation is
disabled. The legacy `signature_hash` field is not cryptographic evidence and
is ignored. The lower level `SimplePluginManager` remains an in-process
component API; callers must not treat loading a plugin there as publisher or
artifact verification.

## Development

```sh
cargo check
```
