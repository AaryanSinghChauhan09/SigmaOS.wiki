# SigmaOS-rebuilderd-website

**Engine:** `build_ci`  
**Category:** DevOps  
**Language:** rust

SigmaOS rebuilderd-website component (Arch Linux inspired) (upstream: archlinux/rebuilderd-website)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-rebuilderd-website

## API surface

- enum `WebsiteError`
- enum `BuilderStatus`
- enum `BuildStatus`
- struct `Builder`
- fn `status()`
- struct `PackageBuild`
- struct `RebuilderdData`
- struct `FleetStats`
- fn `healthy()`
- fn `fleet_stats()`
- struct `PackageStat`
- fn `package_stats()`
- struct `RebuilderdClient`
- fn `new()`
- fn `builders()`
- fn `packages()`
- fn `fetch_all()`
