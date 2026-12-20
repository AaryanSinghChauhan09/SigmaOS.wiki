# SigmaOS-vpn-pia

**Engine:** `vpn_manager`  
**Category:** Network  
**Language:** shell

VPN manager (PIA-style profiles)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-vpn-pia

## API surface

- enum `VpnError`
- enum `VpnKind`
- fn `parse()`
- fn `suffix()`
- struct `VpnProfile`
- fn `new()`
- struct `VpnManager`
- fn `add()`
- fn `get()`
- fn `get_mut()`
- fn `remove()`
- fn `names()`
- fn `by_kind()`
- fn `autoconnect()`
- fn `to_json()`
- fn `from_json()`
