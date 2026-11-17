# SigmaOS-omarchy-dt

**Engine:** `date_time`  
**Category:** Utilities  
**Language:** `rust`

Date and time manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-dt

## API surface

- struct `DtSettings`
- struct `Timezone`
- struct `OmarchyDateTime`
- enum `HourFormat`
- enum `DtError`
- fn `label()`
- fn `known_timezones()`
- fn `system_timezone()`
- fn `now_unix()`
- fn `format_time()`
- fn `new()`
- fn `timezones()`
- fn `settings()`
- fn `settings_mut()`
- fn `set_timezone()`
- fn `set_ntp()`
- fn `set_format()`
- fn `offset()`
- fn `now()`
- fn `status()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `regions()`
