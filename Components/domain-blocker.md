# SigmaOS-domain-blocker

**Engine:** `domain_blocker`  
**Category:** Security  
**Language:** shell

Block domains system-wide via /etc/hosts

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-domain-blocker

## API surface

- enum `BlockerError`
- struct `Domain`
- fn `new()`
- fn `as_str()`
- enum `Category`
- fn `parse()`
- struct `BlockEntry`
- fn `hosts_line()`
- struct `BlocklistConfig`
- fn `redirect_ip()`
- fn `marker_start()`
- fn `marker_end()`
- fn `build()`
- struct `Blocklist`
- fn `whitelist_add()`
- fn `whitelist_remove()`
- fn `is_whitelisted()`
- fn `add()`
- fn `remove()`
- fn `enable()`
- fn `disable()`
- fn `toggle()`
- fn `entries()`
- fn `whitelist()`
- fn `save_to()`
- fn `load_from()`
- fn `by_category()`
- fn `len()`
- fn `is_empty()`
- fn `generate_hosts_block()`
- fn `apply_to_hosts()`
- fn `remove_from_hosts()`
- fn `parse_managed_domains()`
