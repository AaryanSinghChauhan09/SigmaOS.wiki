# SigmaOS-apt-transport-tor

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

Tor/onion APT transport: .onion host detection, v3 onion validation, tor://+https:// URI parse, proxy-required descriptor.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-transport-tor

## API surface

- enum `ComponentError`
- struct `TorSource`
- struct `TorMethod`
- fn `is_onion_host()`
- fn `valid_v3_onion()`
- fn `parse()`
- fn `parse_method()`
- fn `proxy_url()`
- fn `stream_tag()`
- struct `TorConfig`
- fn `from_apt_config()`
- fn `from_torrc()`
- fn `resolve()`
