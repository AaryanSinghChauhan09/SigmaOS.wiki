# SigmaOS-desktop-app-platform

**Engine:** `app_framework`  
**Category:** Applications  
**Language:** unknown

Desktop app platform: .desktop entries, MIME, launcher, tray, clipboard integration

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-desktop-app-platform

## API surface

- struct `State`
- fn `start()`
- fn `stop()`
- struct `TrayItem`
- enum `TrayStatus`
- struct `ClipboardOffer`
- enum `PlatformError`
- struct `DesktopPlatform`
- fn `new()`
- fn `register_tray_item()`
- fn `unregister_tray_item()`
- fn `tray_items()`
- fn `set_tray_status()`
- fn `set_clipboard()`
- fn `clear_clipboard()`
- fn `clipboard_mimes()`
- fn `clipboard_token_for()`
- fn `register_launch_handler()`
- fn `launch()`
