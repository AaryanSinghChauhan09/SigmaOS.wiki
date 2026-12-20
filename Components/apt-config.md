# SigmaOS-apt-config

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

apt.conf-style scoped config parser (Dir::Etc:: keys, lists, comments) with get/set/dump. + .deb overlay packaging

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-config

## API surface

- enum `ComponentError`
- enum `Value`
- struct `Config`
- fn `new()`
- fn `parse()`
- fn `merge()`
- fn `load_tree()`
- fn `get()`
- fn `get_str()`
- fn `set()`
- fn `set_list()`
- fn `remove()`
- fn `len()`
- fn `is_empty()`
- fn `keys()`
- fn `dump()`
