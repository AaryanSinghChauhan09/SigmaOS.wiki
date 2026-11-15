# LUKS2 filesystem encryption status

The `src/filesystem/luks2.rs` implementation in the SigmaOS umbrella repository is **not ready for encrypted-device use**.

## Current safeguards

- Header opening returns `HeaderValidationUnavailable` because the LUKS2 checksum is not verified.
- PBKDF2, Argon2id, AES-XTS, and digest verification return `CryptoUnavailable`; placeholder outputs are not treated as cryptographic results.
- A failed unlock attempt clears any previously stored active key state.

These failures are deliberate fail-closed behavior. They prevent a stub from reporting a successful unlock or exposing plaintext as though it had been decrypted.

## Work required before enabling LUKS2

Implement and validate the LUKS2 header checksum, metadata parser, supported KDFs, AES-XTS, anti-forensic merge, and digest verification against published test vectors and real cryptsetup-generated fixtures. Keep unlock and sector reads unavailable until the full verification path succeeds.

This status describes the umbrella repository's current code. It is not a claim that LUKS2 is supported by a released SigmaOS image.
