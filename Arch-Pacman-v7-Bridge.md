# SigmaOS — Arch Linux pacman 7.0 Bridge

> **Status:** 🔄 Development | **Module:** `src/distro/arch_pacman_v7_bridge.rs`  
> **Inspiration:** Arch Linux — pacman 7.0 release

---

## Overview

pacman 7.0 (released with Arch Linux 2024+) introduces significant improvements that SigmaOS integrates:

- **`--json` structured output** for all query operations
- **`-Syu --noconfirm --noprogressbar` CI-friendly flags**
- **Improved parallel download resume**
- **`pacman-key` keyring improvements**
- **`PKGBUILD` v2 extended fields**
- **Package `provides`/`conflicts` JSON resolution**
- **`checkdepends` test dependency isolation**

---

## JSON Output API (pacman 7.0)

### `pacman -Qi --json <package>`
```json
{
  "name": "hyprland",
  "version": "0.45.0-1",
  "description": "A dynamic tiling Wayland compositor",
  "url": "https://hyprland.org",
  "architecture": "x86_64",
  "licenses": ["BSD"],
  "depends": ["wayland", "libxkbcommon", "pango"],
  "optdepends": ["xorg-xwayland: XWayland support"],
  "provides": ["wayland-compositor"],
  "conflicts": [],
  "installed_size": 15728640,
  "install_date": "2026-11-18T07:00:00Z",
  "install_reason": "explicitly installed",
  "validation": "pgp"
}
```

### `pacman -Ss --json <query>`
```json
[
  {
    "repository": "extra",
    "name": "hyprland",
    "version": "0.45.0-1",
    "description": "A dynamic tiling Wayland compositor",
    "installed": true
  }
]
```

### `pacman -Qu --json`
```json
[
  {
    "name": "linux",
    "current_version": "6.11.0.arch1-1",
    "new_version": "6.12.0.arch1-1",
    "repository": "core"
  }
]
```

---

## SigmaOS sigpkg JSON Bridge

The `sigpkg` command wraps pacman 7.0 JSON output:

```bash
# Query installed package (JSON)
sigpkg info --json hyprland

# Search packages (JSON)
sigpkg search --json wayland

# List pending updates (JSON)
sigpkg updates --json

# Full system upgrade (JSON output mode)
sigpkg upgrade --json --dry-run
```

---

## PKGBUILD v2 Extended Fields

```bash
# Maintainer: SigmaOS Team <sigmaos@example.com>
pkgname=hyprland
pkgver=0.45.0
pkgrel=1
pkgdesc='A dynamic tiling Wayland compositor'
arch=('x86_64' 'aarch64')
url='https://hyprland.org'
license=('BSD')
depends=('wayland' 'libxkbcommon' 'pango' 'cairo')
makedepends=('cmake' 'ninja' 'meson')
checkdepends=('xorg-server-xvfb')   # v2: test-only deps
optdepends=(
    'xorg-xwayland: XWayland support'
    'hyprlock: screen locker'
    'hypridle: idle manager'
)
provides=('wayland-compositor')
# v2: spdx license expression
license_spdx='BSD-3-Clause'
# v2: upstream changelog
changelog='CHANGELOG.md'
source=("$pkgname-$pkgver.tar.gz::https://github.com/hyprwm/Hyprland/archive/v$pkgver.tar.gz")
sha256sums=('...')

build() {
    cmake -S "$pkgname-$pkgver" -B build -G Ninja \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr
    ninja -C build
}

check() {
    ninja -C build test
}

package() {
    DESTDIR="$pkgdir" ninja -C build install
}
```

---

## Implementation Status

| Feature | Status |
|---------|--------|
| pacman ALPM wrapper | ✅ Done |
| `-Syu/-Ss/-Si/-Rns/-Q` syntax | ✅ Done |
| AUR RPC v5 bridge | ✅ Done |
| `checkupdates` | ✅ Done |
| `paccache`/`pactree`/`rankmirrors` | ✅ Done |
| pacman 7.0 `--json` output | 🔄 v35 |
| PKGBUILD v2 `checkdepends` | 🔄 v35 |
| `pacman-key` keyring JSON | 🔄 v35 |

---

## See Also

- [Arch-Update-Manager](Arch-Update-Manager.md)
- [Arch-Rolling-Upgrade-Planning](Arch-Rolling-Upgrade-Planning.md)
- [Open-Source-OS-Inspirations-Matrix](Open-Source-OS-Inspirations-Matrix.md)
