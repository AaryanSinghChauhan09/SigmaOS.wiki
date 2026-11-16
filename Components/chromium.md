# SigmaOS-chromium

**Engine:** `browser_runtime`  
**Category:** Utilities  
**Language:** c++

Optimized Chromium browser profile with hardware acceleration and privacy sandboxing

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-chromium

## API surface

- struct `BookmarkInfo`
- struct `Bookmark`
- struct `BookmarkFolder`
- struct `DownloadInfo`
- struct `Download`
- struct `ExtensionInfo`
- struct `Extension`
- struct `HistoryInfo`
- struct `HistoryEntry`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `ChromiumManager`
- struct `ManagerExport`
- struct `Options`
- struct `TabInfo`
- struct `Tab`
- struct `Model`
- struct `WindowInfo`
- struct `BrowserWindow`
- enum `BookmarkState`
- enum `DownloadState`
- enum `DownloadKind`
- enum `ExtensionState`
- enum `ExtensionKind`
- enum `HistoryKind`
- enum `HistoryState`
- enum `Mode`
- enum `TabState`
- enum `TabKind`
- enum `WindowState`
- enum `WindowKind`
- fn `add_bookmark()`
- fn `add_bookmark_folder()`
- fn `add_history()`
- fn `add_permission()`
- fn `add_subfolder()`
- fn `add_tab()`
- fn `add_tag()`
- fn `cancel()`
- fn `close()`
- fn `close_tab()`
- fn `complete()`
- fn `complete_download()`
- fn `crash()`
- fn `delete()`
- fn `disable()`
- fn `disable_extension()`
- fn `download_file()`
- fn `enable()`
- fn `enable_extension()`
- fn `export_data()`
- fn `fail()`
- fn `fail_download()`
- fn `fail_tab()`
- fn `finish_loading()`
- fn `fullscreen()`
