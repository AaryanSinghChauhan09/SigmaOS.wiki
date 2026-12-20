# SigmaOS-age

**Engine:** `security`  
**Category:** Security  
**Language:** rust

Provides age encryption functionality for file and data encryption, including key generation, encryption, decryption, and recipient management.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-age

## API surface

- fn `bech32_encode()`
- fn `bech32_decode()`
- struct `KeyPair`
- fn `generate_keypair()`
- fn `encode_secret()`
- fn `encode_public()`
- fn `decode_secret()`
- fn `decode_public()`
- struct `Stanza`
- struct `Sealed`
- fn `seal()`
- fn `open()`
- fn `sha256_hex()`
- fn `encode_sealed()`
- fn `decode_sealed()`
- enum `AgeKeyType`
- struct `AgeRecipient`
- struct `AgeIdentity`
- struct `EncryptedFile`
- struct `EncryptionStatistics`
- struct `AgeEncryptionService`
- fn `new()`
- fn `initialize()`
- fn `generate_x25519_keypair()`
- fn `add_recipient()`
- fn `remove_recipient()`
- fn `get_recipient()`
- fn `get_all_recipients()`
- fn `add_identity()`
- fn `remove_identity()`
- fn `get_identity()`
- fn `default_identity_secret()`
- fn `get_identity_mut()`
- fn `get_all_identities()`
- fn `encrypt_file()`
- fn `decrypt_file()`
- fn `get_encrypted_file()`
- fn `get_all_encrypted_files()`
- fn `get_encrypted_files_by_recipient()`
- fn `delete_encrypted_file()`
