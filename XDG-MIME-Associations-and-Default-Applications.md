# XDG MIME Associations & Default Applications Subsystem

## Overview
SigmaOS incorporates a Freedesktop.org compliant MIME database and default application router (`arch_omarchy_xdg_mime_v35.rs`). Inspired by Arch Linux's `xdg-utils` specification and Omarchy's modern application defaults, this subsystem routes files and URIs to preferred applications.

## Default Application Mappings

| MIME Category | MIME Type | Default Desktop Application |
|---|---|---|
| **Web Browsing** | `text/html`, `x-scheme-handler/http(s)` | `firefox.desktop` |
| **Code & Text** | `text/plain`, `text/x-rust`, `application/json` | `nvim.desktop` (Neovim) |
| **Images** | `image/png`, `image/jpeg` | `imv.desktop` (Fast Wayland image viewer) |
| **Video & Audio** | `video/mp4`, `video/x-matroska`, `audio/flac` | `mpv.desktop` (Hardware-accelerated player) |
| **File Management** | `inode/directory`, `application/zip` | `yazi.desktop` (Blazing fast terminal FM) |

## Serialization
Exports cleanly to standard user configuration:
`~/.config/mimeapps.list`

## Verification
- **Unit Testing**: 2 AAA unit tests passing under Rust 2021.
- **Safety**: Safe code without external C runtime dependencies.
