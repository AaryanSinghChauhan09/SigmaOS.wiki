# SigmaOS-desktop-portal

**Engine:** `desktop_portal`  
**Category:** System Services  
**Language:** shell

XDG desktop portal backend (screenshot, files)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-desktop-portal

## API surface

- enum `PortalError`
- enum `FileChooserMode`
- struct `FileChooserRequest`
- fn `new()`
- fn `with_filter()`
- enum `ScreenshotMode`
- struct `ScreenshotRequest`
- struct `PortalResponse`
- struct `PortalBackend`
- fn `create_session()`
- fn `handle_file_chooser()`
- fn `handle_screenshot()`
- fn `close_session()`
- struct `PortalPreference`
- struct `PortalBackendFile`
- struct `PortalAudit`
- fn `is_complete()`
- fn `providers()`
- fn `is_covered()`
- fn `resolve()`
- fn `backend_for()`
- fn `parse_portals_conf()`
- fn `parse_portal_file()`
- fn `audit_dirs()`
