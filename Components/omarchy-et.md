# SigmaOS-omarchy-et

**Engine:** `encryption_tool`  
**Category:** Developer Tools  
**Language:** `rust`

Encryption tool for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-encryption-tool

## API surface

- struct `CryptoKey`
- struct `RealRunner`
- struct `FakeRunner`
- struct `OmarchyEncrypt`
- enum `KeyKind`
- enum `Backend`
- enum `EtError`
- trait `CryptoRunner`
- fn `label()`
- fn `parse()`
- fn `new()`
- fn `add_key()`
- fn `generate_key()`
- fn `key()`
- fn `keys()`
- fn `remove_key()`
- fn `encrypt_args()`
- fn `decrypt_args()`
- fn `encrypt_file()`
- fn `decrypt_file()`
- fn `sign_args()`
- fn `key_file_pub()`
- fn `save_meta()`
- fn `load_meta()`
- fn `save_keyring()`
- fn `load_keyring()`
- fn `status_line()`
