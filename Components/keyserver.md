# SigmaOS-keyserver

**Engine:** `security`  
**Category:** Security  
**Language:** shell

GPG keyserver component for SigmaOS inspired by Arch Linux keyring

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-keyserver

## API surface

- struct `KeyserverItem`
- struct `Event`
- struct `Keyserver`
- enum `KeyserverError`
- fn `add_event()`
- fn `add_keyserver_item()`
- fn `event_count()`
- fn `get_event()`
- fn `get_keyserver_item()`
- fn `keyserver_item_count()`
- fn `new()`
