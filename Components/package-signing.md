# SigmaOS-package-signing

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** unknown

Package signing infrastructure: Ed25519 signatures, GPG keys, repo metadata signing

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-package-signing

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- enum `SigningError`
- struct `Signature`
- struct `PackageSigner`
- fn `new()`
- fn `add_key()`
- fn `has_key()`
- fn `sign()`
- fn `verify()`
