# SigmaOS-apt-transport-https

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

HTTPS APT transport method: https:// URI parser (host/port/path/userinfo, IPv6) + method descriptor.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-transport-https

## API surface

- enum `ComponentError`
- struct `HttpsUri`
- struct `HttpsMethod`
- fn `supports()`
- fn `parse()`
- fn `parse_full()`
- enum `Method`
- fn `for_scheme()`
- fn `scheme_of()`
- fn `for_uri()`
- fn `requires_tls()`
- fn `default_port()`
- struct `ProxyConfig`
- fn `from_env()`
- fn `bypasses()`
- fn `for_host()`
- struct `AcquireOptions`
- fn `parse_entries()`
- fn `peer_verification()`
- fn `host_verification()`
- struct `SourceSpec`
- fn `parse_deb_line()`
- fn `index_paths()`
- fn `index_urls()`
