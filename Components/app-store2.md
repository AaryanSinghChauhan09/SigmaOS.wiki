# SigmaOS-app-store2

**Engine:** `Rust`  
**Category:** System  
**Language:** 

App Store app store compatibility layer for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-app-store2

## API surface

- struct `Review`
- struct `RatingSummary`
- struct `ReviewManager`
- fn `new()`
- fn `init()`
- fn `shutdown()`
- fn `submit()`
- fn `for_app()`
- fn `summary()`
- struct `AppEntry`
- struct `AppManager`
- fn `register()`
- fn `set_installed()`
- fn `get()`
- fn `all()`
- fn `by_category()`
- fn `installed()`
- fn `catalog_path()`
- struct `AppStore`
- struct `InstallManager`
- fn `install()`
- fn `uninstall()`
- struct `SearchHit`
- struct `SearchManager`
- fn `search()`
- struct `Category`
- struct `CategoryManager`
- fn `add()`
- struct `AppStoreConfig`
- fn `load_default()`
- fn `load_from_file()`
- fn `save_to_file()`
