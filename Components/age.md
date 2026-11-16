# SigmaOS-age

**Engine:** `security`  
**Category:** Security  
**Language:** rust

GitHub description is a placeholder; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-age

## API surface

- struct `AgeRecipient`
- struct `AgeIdentity`
- struct `EncryptedFile`
- struct `EncryptionStatistics`
- struct `AgeEncryptionService`
- struct `EncryptionExport`
- enum `AgeKeyType`
- fn `add_identity()`
- fn `add_recipient()`
- fn `decrypt_file()`
- fn `delete_encrypted_file()`
- fn `encrypt_file()`
- fn `export_data()`
- fn `generate_x25519_keypair()`
- fn `get_all_encrypted_files()`
- fn `get_all_identities()`
- fn `get_all_recipients()`
- fn `get_encrypted_file()`
- fn `get_encrypted_files_by_recipient()`
- fn `get_identity()`
- fn `get_identity_mut()`
- fn `get_recipient()`
- fn `get_statistics()`
- fn `import_data()`
- fn `initialize()`
- fn `new()`
- fn `remove_identity()`
- fn `remove_recipient()`
- fn `search_encrypted_files()`
