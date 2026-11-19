# Omarchy CLI Universal Interface

> [!NOTE]
> SigmaOS ships a dedicated `omarchy` CLI binary located at `/usr/bin/omarchy` (and `bin/omarchy`) that provides 100% drop-in command parity for users, scripts, and workflows transitioning between Omarchy Linux and SigmaOS.

---

## Command Reference

| Command | Action | Sub-Tool Delegated |
|---|---|---|
| `omarchy desktop` | Launch Sovereign Desktop (Hyprland Wayland session) | `sigmaos-desktop` |
| `omarchy quickshell` | Start/reload Quickshell QML reactive status bar | `sigmaos-quickshell` |
| `omarchy display` | Multi-monitor & HiDPI fractional scaling tool | `sigmaos-display` |
| `omarchy keybinds` | Searchable keybindings cheatsheet popup (`Super + K`) | `sigmaos-keybinds` |
| `omarchy screenrecord`| Toggle screen/region recording with PipeWire audio | `sigmaos-screenrecord` |
| `omarchy screenshot`  | Take screenshot with hyprshot, swappy annotation, clipboard | `sigmaos-hyprshot` |
| `omarchy theme` | Switch or cycle themes (Catppuccin, Tokyo Night, Everforest, etc.) | `sigmaos-theme` |
| `omarchy theme-install`| Install & manage community themes (Wallust/Pywal) | `sigmaos-theme-install` |
| `omarchy wallpaper` | Set wallpaper and dynamically generate 16-color Wallust palette | `sigmaos-wallpaper-set` |
| `omarchy editor` | Switch default editor (nvim, code, cursor, zed, helix, vim) | `sigmaos-default-editor` |
| `omarchy terminal` | Switch default terminal (foot, alacritty, ghostty, kitty) | `sigmaos-default-terminal` |
| `omarchy stacks`   | Provision dev stacks (Mise, Docker, Rails, Laravel, Node.js) | `sigmaos-dev-stack` |
| `omarchy agent` | AI coding agent launcher & switcher (`Super + A`) | `sigmaos-agent` |
| `omarchy agent-usage` | Output AI coding subscription balance and token limits | `sigmaos-agent-usage` |
| `omarchy crash-diag` | Inspect `systemd-coredump` traces and route to agent | `sigmaos-crash-diagnostics` |
| `omarchy local-ai` | Turnkey local GPU LLM manager (Ollama / LM Studio) | `sigmaos-local-ai` |
| `omarchy update` | Full-system upgrade (packages, dotfiles, Wallust theme) | `sigmaos-update` |
| `omarchy doctor` | Run 73-point system diagnostics audit | `sigmaos-doctor` |
| `omarchy snapshot` | Btrfs snapshot creation, listing, and subvolume rollback | `sigmaos-snapshot` |
| `omarchy pkg` | Pacman and AUR package management frontend | `sigmaos-pkgmgr` |
| `omarchy net` | NetworkManager CLI wrapper (WiFi, VPN, DNS, speed test) | `sigmaos-network` |
| `omarchy audio` | PipeWire audio volume and sink switcher | `sigmaos-audio` |
| `omarchy bluetooth` | BlueZ device pairing and connection manager | `sigmaos-bluetooth` |
| `omarchy tpm`       | TPM2 security manager & LUKS auto-unlock (`systemd-cryptenroll`) | `sigmaos-tpm` |
| `omarchy install` | Defensive system installer with Btrfs/LUKS options | `sigmaos-install` |
| `omarchy info` | Fastfetch-style system hardware and environment summary | `sigmaos-info` |

---

## Universal Symlink & Equivalence

Running `omarchy <subcommand>` and `sigmaos-<subcommand>` are completely equivalent:

```bash
# Both execute the same high-performance shell pipeline:
omarchy update
sigmaos-update

omarchy theme next
sigmaos-theme next

omarchy agent run "Audit src/main.rs"
sigmaos-agent run "Audit src/main.rs"
```

## See Also
- [System CLI Tooling](System-CLI-Tooling)
- [Omarchy 4+ Parity & AI Agentic Architecture](Omarchy-4-Parity-and-Agentic-Features)
- [Quickshell Desktop Shell](Quickshell-Desktop-Shell)
