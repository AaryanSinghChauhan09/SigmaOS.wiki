# Interactive Shell Features

## Readline Bindings
- `Ctrl+A` / `Ctrl+E`: Start/end of line.
- `Ctrl+R`: Reverse incremental search.
- `Tab`: Path and command completion (via `zsh-autosuggestions` / `fish`-style).
- `Alt+.`: Insert last argument of previous command.

## Prompt
Default: `\u@sigma:\w\$ `
Powerline prompt available via `sigmaline` plugin.

## History
- 50,000 lines, stored in `~/.local/share/sigmash/history`.
- Shared across sessions via HISTFILE locking.
- Duplicates suppressed with `HISTCONTROL=ignoredups:erasedups`.
