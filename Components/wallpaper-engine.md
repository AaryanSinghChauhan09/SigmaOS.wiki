# SigmaOS-wallpaper-engine

**Engine:** `wallpaper`  
**Category:** Desktop/UI  
**Language:** shell

Wallpaper set / slideshow / randomiser

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-wallpaper-engine

## API surface

- enum `WallpaperSource`
- enum `WallpaperTransition`
- struct `MonitorBackground`
- fn `new()`
- struct `WallpaperManager`
- fn `set_background()`
- fn `set_background_configured()`
- fn `get_image()`
- fn `get_background()`
- fn `remove_background()`
- fn `list_outputs()`
- fn `enable_slideshow()`
- fn `disable_slideshow()`
- fn `is_slideshow_active()`
- fn `slideshow_interval()`
- fn `set_blur()`
- fn `set_dim()`
- fn `snapshot()`
- fn `restore()`
