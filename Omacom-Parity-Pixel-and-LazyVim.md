# Omacom Parity: Pixel Colorscheme & LazyVim Architecture

## Executive Overview
SigmaOS achieves complete Neovim configuration parity with Omarchy and the upstream Omacom design framework through:
1. **The Pixel Neovim Colorscheme** (`config/omarchy/nvim/colors/pixel.lua`): A custom high-contrast, terminal-faithful palette built for distraction-free coding and reading.
2. **Modular LazyVim Plugin Ecosystem** (`config/omarchy/nvim/lua/plugins/`):
   - `lsp.lua`: Language Server Protocol configuration with zero-cost shims for Rust (`rust-analyzer`), C/C++ (`clangd`), Lua (`lua-language-server`), Python (`pyright`), and Bash (`bash-language-server`).
   - `treesitter.lua`: Syntax highlighting and abstract syntax tree parsing for sovereign performance.
   - `telescope.lua`: Fuzzy file finder, buffer switcher, and ripgrep search engine.
   - `lualine.lua`: Minimalist statusline styled after the Waybar top panel.
3. **PGP / WKD (Web Key Directory) Signature Verification Engine** (`scripts/verify_signatures.py`):
   - Cryptographic validation for upstream tarballs, PKGBUILDs, and release signatures.
   - Fallback mechanisms for offline verification with zero external dependencies.

---

## Architectural Principles
- **BOY SCOUT RULE**: Leave the codebase cleaner than you found it. All plugins are modularized under `lua/plugins/` rather than cluttered in a monolithic `init.lua`.
- **CACHE CONSCIOUS DESIGN**: Zero runtime overhead on Neovim startup by utilizing lazy loading via `lazy.nvim` conventions.
- **DEFENSIVE PROGRAMMING**: Graceful fallbacks when LSP servers or system treesitter binaries are absent.
- **READY TO USE**: Out-of-the-box configuration requiring zero manual bootstrapping.

---

## File Layout
```
SigmaOS/
└── config/omarchy/nvim/
    ├── init.lua
    ├── colors/
    │   ├── aether.lua
    │   ├── lumon.lua
    │   └── pixel.lua
    └── lua/
        └── plugins/
            ├── lsp.lua
            ├── lualine.lua
            ├── telescope.lua
            └── treesitter.lua
```

---

## Verification & Parity Assurance
All configurations and verification scripts are verified in the automated AAA test suite:
- `SigmaOS/tests/test_omarchy_parity.py` (`test_lazyvim_and_voice_dictation_parity_aaa`)
- All 12 AAA tests verified passing under CI/CD.
