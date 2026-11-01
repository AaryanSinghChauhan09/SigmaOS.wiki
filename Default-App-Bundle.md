# Default App Bundle

SigmaOS v1.0 ships with a curated, preconfigured default application bundle of 24 apps.
This is the "works out of the box" set — not a giant catalog, but a polished, tested stack.

## V1 Default Applications

| # | App | Package | Desktop Entry | Essential | MIME Types |
|---|---|---|---|---|---|
| 1 | Web Browser | sigma-browser | sigma-browser.desktop | ✅ | text/html, http, https |
| 2 | File Manager | sigma-files | sigma-files.desktop | ✅ | inode/directory |
| 3 | Terminal | sigma-term | sigma-term.desktop | ✅ | application/x-terminal-emulator |
| 4 | Text Editor | sigma-text | sigma-text.desktop | ✅ | text/plain, text/x-c, text/x-python |
| 5 | Office Suite | libreoffice-sigma | libreoffice-writer.desktop | | .docx, .xlsx, .pptx, .odt |
| 6 | PDF Viewer | sigma-pdfview | sigma-pdfview.desktop | | application/pdf |
| 7 | Image Viewer | sigma-pix | sigma-pix.desktop | | image/jpeg, image/png, image/webp |
| 8 | Music Player | sigma-music | sigma-music.desktop | | audio/mpeg, audio/flac, audio/ogg |
| 9 | Video Player | sigma-player | sigma-player.desktop | | video/mp4, video/x-matroska |
| 10 | Screenshot | sigma-screenshot | sigma-screenshot.desktop | | — |
| 11 | Screen Recorder | sigma-recorder | sigma-recorder.desktop | | — |
| 12 | Notifications | sigma-notify | sigma-notify.desktop | ✅ | — |
| 13 | Package Manager | sigma-packages | sigma-packages.desktop | ✅ | .deb |
| 14 | Update Manager | sigma-update | sigma-update.desktop | ✅ | — |
| 15 | Backup Tool | sigma-backup | sigma-backup.desktop | | — |
| 16 | Bluetooth | sigma-bluetooth | sigma-bluetooth.desktop | | — |
| 17 | Wi-Fi Manager | sigma-wifi | sigma-wifi.desktop | ✅ | — |
| 18 | Audio Controls | sigma-audio | sigma-audio.desktop | ✅ | — |
| 19 | Printer Support | sigma-print | sigma-print.desktop | | — |
| 20 | Power Manager | sigma-power | sigma-power.desktop | | — |
| 21 | Theme Manager | sigma-themes | sigma-themes.desktop | | — |
| 22 | Security Center | sigma-security | sigma-security.desktop | ✅ | — |
| 23 | System Settings | sigma-settings | sigma-settings.desktop | ✅ | — |
| 24 | Calculator | sigma-calc | sigma-calc.desktop | | — |

## What We Do NOT Ship by Default

- Experimental or half-finished apps
- Duplicate tools (only one browser, one file manager, one terminal)
- Developer tools (available for optional install but not preinstalled)
- Unstable media or office packages
- Every repo as a default install

## Design Philosophy

- **Curated, not bloated**: 24 apps is enough for a complete day-one experience
- **Stable**: every default app must pass the smoke test suite
- **Preconfigured**: file associations, themes, and defaults are set at install time
- **Mint-like**: inspired by Linux Mint's "it just works" philosophy
- **YAGNI**: we don't ship apps users don't need on day one

## File Associations

Default MIME type → application mappings (see `src/system_apps/default_bundle.rs`):

| MIME Type | Handler |
|---|---|
| text/html | sigma-browser.desktop |
| x-scheme-handler/http | sigma-browser.desktop |
| x-scheme-handler/https | sigma-browser.desktop |
| application/pdf | sigma-pdfview.desktop |
| inode/directory | sigma-files.desktop |
| text/plain | sigma-text.desktop |
| image/jpeg | sigma-pix.desktop |
| image/png | sigma-pix.desktop |
| audio/mpeg | sigma-music.desktop |
| audio/flac | sigma-music.desktop |
| video/mp4 | sigma-player.desktop |
| video/x-matroska | sigma-player.desktop |
| .docx | libreoffice-writer.desktop |
| .deb | sigma-packages.desktop |

## Office Suite Architecture

SigmaOS-office is an offline Chromium web-browser-based office suite aggregator:

| Suite | Modules | Default? | Offline | Chromium-based |
|---|---|---|---|---|
| LibreOffice | Writer, Calc, Impress, Draw, Math, Base | ✅ Yes | ✅ | ❌ |
| OpenOffice | Writer, Calc, Impress, Draw, Math, Base | No | ✅ | ❌ |
| OnlyOffice | Documents, Spreadsheets, Presentations, PDF | No | ✅ | ✅ |
| BetterOffice | Documents, Spreadsheets, Diagrams | No | ✅ | ✅ |
| CraftOffice | Documents, Spreadsheets, Slides, Diagrams | No | ✅ | ✅ |
| GenOffice | Documents, Spreadsheets, Slides, PDF, MD, HTML | No | ✅ | ✅ |

## Source Code

- App definitions: `src/system_apps/default_bundle.rs`
- User profile + XDG dirs: `src/installer/user_profile_generator.rs`
- First-boot wizard: `src/installer/first_boot_wizard.rs`
- MIME associations: `src/installer/user_profile_generator.rs` → `generate_mimeapps_list()`
