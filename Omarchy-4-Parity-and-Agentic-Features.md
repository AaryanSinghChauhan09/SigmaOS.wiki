# Omarchy 4+ Parity & AI Agentic Architecture

> [!NOTE]
> SigmaOS achieves comprehensive parity and operational superiority with Omarchy 4+ through integrated, lazy-loaded coding agent launchers, top-bar AI quota tracking, automated crash-to-agent diagnostics, and turnkey local LLM acceleration.

---

## 1. Universal Coding Agent Suite (`sigmaos-agent`)

SigmaOS pre-wires first-class launcher shims for all modern coding agents:

| Agent | Platform / Engine | Description |
|---|---|---|
| `claude` | Anthropic Claude Code | Autonomous terminal coding agent |
| `codex` | OpenAI Codex CLI | Natural-language code generator |
| `opencode` | OpenCode | Free & open-source terminal developer assistant |
| `agy` | Antigravity CLI | DeepMind multi-agent orchestration runtime |
| `copilot` | GitHub Copilot CLI | AI shell completions and Git assistance |
| `crush` | Crush Agent | High-throughput multi-file refactoring engine |
| `grok` | xAI Grok Developer CLI | Code intelligence agent |
| `pi` | Inflection Pi | Personal AI partner |
| `omp` | Oh-My-Prompt | Interactive context builder |
| `ori` | Ori Agent | Autonomous CI/CD and deployment assistant |

```bash
# List supported agents and their installation status
sigmaos-agent list

# Set default coding agent
sigmaos-agent default claude

# Interactive Rofi agent switcher (bound to Super + A)
sigmaos-agent menu

# Dispatch directly to active agent
sigmaos-agent run "Refactor src/lib.rs for zero-copy memory safety"
```

---

## 2. Top-Bar AI Subscription & Usage Panel (`sigmaos-agent-usage`)

Integrated into both **Quickshell** and **Waybar**, the top-bar agent panel provides real-time visibility into developer subscription limits:

```bash
# Inspect current quota balance and daily token consumption
sigmaos-agent-usage

# Emit machine-readable Waybar / Quickshell JSON stream
sigmaos-agent-usage --json
```

---

## 3. Crash-to-Agent Diagnostics (`sigmaos-crash-diagnostics`)

SigmaOS monitors `systemd-coredump` journal logs and automatically formats application crash dumps, C/Rust backtraces, and memory faults for immediate analysis by your default coding agent:

```bash
# Audit recent system crashes
sigmaos-crash-diagnostics check

# Extract latest stack trace and send to active coding agent
sigmaos-crash-diagnostics send-to-agent
```

---

## 4. Turnkey Local LLM Inference (`sigmaos-local-ai`)

For private, offline, air-gapped coding, SigmaOS provides automated setup for GPU-accelerated local models:

```bash
# Install Ollama with native ROCm / CUDA hardware acceleration
sigmaos-local-ai install ollama

# Start the local model inference daemon
sigmaos-local-ai start

# Pull state-of-the-art coding models
sigmaos-local-ai pull qwen2.5-coder:7b
sigmaos-local-ai pull deepseek-r1:8b

# View active local models
sigmaos-local-ai list
```

---

## 5. Self-Tailoring Agent Skill (`skills/sigmaos/SKILL.md`)

SigmaOS ships a built-in skill specification for coding agents that instructs them how to inspect system metrics, execute safe package upgrades, trigger Btrfs snapshots, and diagnose application core dumps.

---

## 6. Default Editor & Terminal Switchers

```bash
# Switch system-wide default editor (nvim, code, cursor, zed, subl, helix, vim, emacs)
sigmaos-default-editor set cursor
sigmaos-default-editor list
sigmaos-default-editor menu

# Switch default terminal emulator (foot, alacritty, ghostty, kitty)
sigmaos-default-terminal set ghostty
sigmaos-default-terminal list
```
```

## See Also
- [Quickshell Desktop Shell](Quickshell-Desktop-Shell)
- [Hyprland Desktop Environment](Hyprland-Desktop-Environment)
- [System CLI Tooling](System-CLI-Tooling)
