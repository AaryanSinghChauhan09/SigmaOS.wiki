# SigmaOS-omarchy-cm

**Engine:** `call_manager`  
**Category:** Utilities  
**Language:** `rust`

Call manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-call-manager

## API surface

- struct `Contact`
- struct `Call`
- struct `FakeCallBackend`
- struct `OmarchyCm`
- enum `CallDir`
- enum `CallState`
- enum `CmError`
- trait `CallBackend`
- fn `label()`
- fn `parse()`
- fn `is_live()`
- fn `transitions()`
- fn `can_to()`
- fn `live_duration()`
- fn `new()`
- fn `add_contact()`
- fn `remove_contact()`
- fn `set_favorite()`
- fn `find_by_number()`
- fn `contact()`
- fn `active_call()`
- fn `dial()`
- fn `incoming()`
- fn `answer()`
- fn `hold()`
- fn `hangup()`
- fn `miss()`
- fn `call()`
- fn `calls()`
- fn `call_log()`
- fn `stats()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
