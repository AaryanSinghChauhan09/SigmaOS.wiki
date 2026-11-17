# SigmaOS-omarchy-keyring-manager

**Engine:** `keyring_manager`  
**Category:** Utilities  
**Language:** `rust`

Keyring Manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-keyring-manager

## API surface

- struct `Keyring`
- struct `SecretItem`
- struct `OmarchyKeyring`
- enum `KeyringKind`
- enum `KeyringError`
- fn `label()`
- fn `get_attr()`
- fn `new()`
- fn `create_keyring()`
- fn `keyring()`
- fn `keyrings()`
- fn `unlock()`
- fn `lock()`
- fn `is_locked()`
- fn `store()`
- fn `get()`
- fn `search()`
- fn `lookup()`
- fn `delete()`
- fn `items()`
- fn `list()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
