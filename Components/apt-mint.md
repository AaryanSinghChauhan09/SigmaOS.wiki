# SigmaOS-apt-mint

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** shell

APT integration for Linux Mint repos in SigmaOS + .deb overlay packaging

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-mint

## API surface

- struct `Upgrade`
- fn `is_security()`
- fn `parse_upgradable()`
- fn `upgradable()`
- fn `security_updates()`
- struct `Source`
- fn `parse_deb_line()`
- fn `parse_sources_file()`
- fn `sources_dir()`
- fn `list_sources()`
- struct `Policy`
- fn `parse_policy()`
- fn `policy()`
- fn `held()`
- fn `hold()`
- fn `unhold()`
