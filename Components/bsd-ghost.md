# SigmaOS-bsd-ghost

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS BSD Ghost - Privacy-preserving BSD with secure memory zeroization

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-bsd-ghost

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- struct `SecureMemory`
- fn `allocate()`
- fn `write()`
- fn `wipe()`
- fn `is_zeroed()`
- fn `secure_copy()`
- fn `as_slice()`
- enum `PiiKind`
- struct `RedactedField`
- struct `PrivacyFilter`
- fn `redact_pii()`
