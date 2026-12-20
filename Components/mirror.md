# SigmaOS-mirror

**Engine:** `mirror`  
**Category:** Network  
**Language:** shell

Mirror speed tester & automatic selector

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-mirror

## API surface

- fn `home_country()`
- fn `territory_from_locale()`
- struct `ProbeConfig`
- struct `ProbeResult`
- fn `probe_all()`
- enum `ApplyError`
- fn `apply_mirrorlist()`
- enum `MirrorError`
- struct `Mirror`
- fn `is_secure()`
- fn `is_reachable()`
- struct `MirrorConfig`
- fn `new()`
- fn `add_mirror()`
- fn `list_mirrors()`
- fn `set_latency()`
- fn `set_probe_result()`
- fn `clear_probe_result()`
- fn `upsert_fetched()`
- fn `composite_score()`
- fn `ranked_with_geo()`
- fn `ranked()`
- fn `best()`
- fn `to_json()`
- fn `from_json()`
- fn `iso8601_utc_now()`
- fn `iso8601_from_unix()`
- struct `FetchedMirror`
- enum `FetchError`
- fn `fetch_mirrorlist()`
- fn `parse_mirrorlist()`
- fn `state_path()`
- fn `load()`
- fn `load_at()`
- fn `save()`
- fn `save_at()`
