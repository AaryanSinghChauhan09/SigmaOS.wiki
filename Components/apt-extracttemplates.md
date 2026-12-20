# SigmaOS-apt-extracttemplates

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

debconf Templates index parser: Template/Description/md5/Type/Section fields, by_package + by_name lookup. + .deb overlay packaging

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-extracttemplates

## API surface

- enum `ComponentError`
- struct `Template`
- fn `description()`
- fn `inferred_type()`
- struct `Templates`
- fn `new()`
- fn `parse()`
- fn `get()`
- fn `by_package()`
- fn `names()`
- fn `len()`
- fn `is_empty()`
- struct `Md5Entry`
- fn `parse_md5sums()`
- fn `md5_hex()`
- fn `verify_entry()`
- fn `verify_all()`
