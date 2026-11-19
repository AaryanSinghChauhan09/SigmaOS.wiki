# Developer Stacks & Toolchain

SigmaOS comes pre-configured with a modern, productive developer environment engineered to compete directly with specialized developer distributions like Omarchy Linux.

---

## Overview

The developer stack toolchain is orchestrated through `sigmaos-dev-stack` (or `omarchy stacks` / `./run.sh --dev-stacks`), backed by `scripts/setup_dev_stacks.sh`.

It provisions and configures:
- **Version & Runtime Management**: [Mise-en-place (`mise`)](https://mise.jdx.dev/) for polyglot runtime management (Node, Ruby, Python, Go, Rust, PHP, etc.)
- **Containerization**: Docker engine, Docker Compose, and user group management
- **Terminal Multiplexer**: Tmux with pre-bundled sensible defaults
- **Git Productivity**: Lazygit terminal UI and Git integration
- **Web Application Stacks**: Ready-to-go stacks for Node.js, Ruby on Rails, and Laravel

---

## Quickstart

```bash
# Provision all developer stacks in one command:
sigmaos-dev-stack all

# Or run non-destructive dry-run:
sigmaos-dev-stack all --dry-run

# Provision specific stack:
sigmaos-dev-stack core     # Mise, Docker, Tmux, Lazygit
sigmaos-dev-stack node     # Node.js LTS, pnpm, yarn
sigmaos-dev-stack rails    # Ruby, Rails, SQLite/Postgres dev tools
sigmaos-dev-stack laravel  # PHP, Composer, SQLite/MySQL tools
```

Universal `omarchy` compatibility:
```bash
omarchy stacks all
omarchy stacks node
```

---

## Stack Details

### 1. Core Toolchain (`sigmaos-dev-stack core`)
- **Mise**: Replaces `asdf`, `nvm`, `rbenv`, and `pyenv` with a single unified binary written in Rust.
- **Docker**: Automatically enables `docker.service` and adds the current user to the `docker` group for rootless CLI execution.
- **Tmux**: Modern terminal multiplexer configuration.
- **Lazygit**: Keyboard-driven interactive Git TUI.

### 2. Node.js Stack (`sigmaos-dev-stack node`)
- Installs Node.js LTS via `mise` or system package manager.
- Bundles core package managers: `npm`, `yarn`, and `pnpm`.
- Configures global package directory without requiring `sudo`.

### 3. Ruby on Rails Stack (`sigmaos-dev-stack rails`)
- Installs Ruby 3.x with development headers.
- Installs Rails gem, bundler, and build dependencies.
- Configures SQLite3 and PostgreSQL client libraries.

### 4. PHP / Laravel Stack (`sigmaos-dev-stack laravel`)
- Installs PHP 8.x with common extensions (`curl`, `mbstring`, `xml`, `zip`, `sqlite3`).
- Installs Composer dependency manager.
- Sets up global Laravel installer CLI.

---

## Editor & Terminal Integration

SigmaOS defaults to **Neovim** and **Foot**, but supports seamless system-wide default switching:

```bash
# Switch default editor
sigmaos-default-editor nvim     # Neovim (default)
sigmaos-default-editor code     # Visual Studio Code
sigmaos-default-editor cursor   # Cursor AI Editor
sigmaos-default-editor zed      # Zed Editor
sigmaos-default-editor helix    # Helix modal editor

# Switch default terminal
sigmaos-default-terminal foot       # Foot Wayland terminal (default)
sigmaos-default-terminal alacritty  # Alacritty GPU terminal
sigmaos-default-terminal ghostty    # Ghostty terminal
sigmaos-default-terminal kitty      # Kitty terminal
```
