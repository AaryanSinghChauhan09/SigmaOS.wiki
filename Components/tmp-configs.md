# SigmaOS-tmp-configs

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** unknown

systemd-tmpfiles.d model — rule types, age specs, expiry/removal

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-tmp-configs

## API surface

- fn `find_backend()`
- fn `run_backend()`
- fn `valid_type_token()`
- struct `TmpfilesRule`
- fn `parse_rule()`
- fn `parse_file()`
- enum `ParseError`
- fn `parse_age()`
- fn `is_expired()`
- fn `should_remove()`
- fn `mode_is_valid()`
- fn `owner_is_default()`
