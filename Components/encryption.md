# SigmaOS-encryption

**Engine:** `security`  
**Category:** Security  
**Language:** rust

AEAD encryption primitives (ChaCha20-Poly1305, AES-256-GCM, PBKDF2) and volume/key management

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-encryption

## API surface

- struct `EncryptionManager`
- struct `EncryptedVolume`
- struct `EncryptionKey`
- enum `CipherAlgorithm`
- enum `KeyType`
- enum `VolumeState`
- fn `id()`
- fn `state()`
- fn `key_id()`
- fn `name()`
- fn `device_path()`
- fn `cipher()`
- fn `key_type()`
- fn `algorithm()`
- fn `key_size_bits()`
- fn `new()`
- fn `create_key()`
- fn `remove_key()`
- fn `create_volume()`
- fn `unlock_volume()`
- fn `lock_volume()`
- fn `activate_volume()`
- fn `deactivate_volume()`
- fn `remove_volume()`
- fn `get_volumes()`
- fn `get_unlocked_volumes()`
- fn `get_volume()`
- fn `get_keys()`
- fn `get_key()`
- fn `save()`
- fn `load()`
- enum `CryptoError`
- fn `derive_key()`
- fn `random_salt()`
- fn `encrypt()`
- fn `decrypt()`
- enum `ComponentError`
- struct `Component`
- fn `init()`
- fn `is_ready()`
