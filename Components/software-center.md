# SigmaOS-software-center

**Engine:** `software_manager`  
**Category:** Package Management  
**Language:** rust

Application catalog with validated listings, exact ID lookup, title search, and Flatpak filtering; does not install applications

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-software-center

## API surface

- struct `AppListing`
- struct `SoftwareCenterCatalog`
- enum `CatalogError`
- fn `add_listing()`
- fn `count()`
- fn `flatpak_listings()`
- fn `get()`
- fn `new()`
- fn `remove()`
- fn `search_title()`
