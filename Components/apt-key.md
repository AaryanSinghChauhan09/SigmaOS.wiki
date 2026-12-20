# SigmaOS-apt-key

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

GPG keyring fingerprint manager: add/remove/list keys, trust levels (apt-key-inspired). + .deb overlay packaging

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-key

## API surface

- enum `ComponentError`
- enum `Trust`
- struct `Key`
- struct `Keyring`
- fn `new()`
- fn `normalize_fingerprint()`
- fn `resolve()`
- fn `key_id_of()`
- fn `add()`
- fn `remove()`
- fn `get()`
- fn `set_trust()`
- fn `list()`
- fn `trusted()`
- fn `len()`
- fn `is_empty()`
- fn `save_to()`
- fn `load_from()`
- enum `KeyFormat`
- struct `KeyringFile`
- fn `scan_keyring_dir()`
- fn `valid_keyring_name()`
- fn `install_keyring()`
- fn `remove_keyring()`
