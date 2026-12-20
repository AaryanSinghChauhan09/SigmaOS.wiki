# SigmaOS-plocate

**Engine:** `component`  
**Category:** Components  
**Language:** rust

plocate/mlocate filename DB wrapper — update/query/which.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-plocate

## API surface

- struct `IndexEntry`
- fn `new()`
- fn `from_path()`
- struct `SearchQuery`
- fn `case_sensitive()`
- fn `basename_only()`
- fn `limit()`
- struct `LocateDb`
- fn `default_path()`
- fn `add()`
- fn `add_all()`
- fn `search()`
- fn `search_entries()`
- fn `mark_built()`
- fn `is_built()`
- fn `count()`
- fn `clear()`
- fn `path()`
- fn `entries()`
- fn `save_to()`
- fn `load_from()`
- fn `size_bytes()`
- struct `DbBuilder`
- fn `from_updatedb_conf()`
- fn `is_excluded()`
- fn `name_pruned()`
- fn `is_included()`
- fn `scan()`
- fn `estimate_entries()`
- enum `LocateError`
