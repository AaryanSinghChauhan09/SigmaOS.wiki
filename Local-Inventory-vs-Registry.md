# Local Inventory vs Component Registry

Audit date: 2026-11-16

## Coverage

| Source | Count |
|---|---|
| Local `SigmaOS-*` directories | 12,639 |
| `COMPONENTS.toml` registry entries | 2,787 |
| Local repos missing from registry | 11,129 |

## Missing-from-registry breakdown (top families)

- `SigmaOS-development-*` — 858
- `SigmaOS-arch-*` — 696 (kernel/experiment variants)
- `SigmaOS-batch-*` — 577
- `SigmaOS-desktop-*` — 565
- `SigmaOS-quantum-*` — 565
- `SigmaOS-emacs-*` — 502
- `SigmaOS-security-*` — 423
- `SigmaOS-storage-*` — 407
- `SigmaOS-ethereum-*` — 292
- `SigmaOS-graphql-*` — 263
- `SigmaOS-data-*` — 243 (partially classified via `data-` prefix rule)
- `SigmaOS-network-*` — 226
- `SigmaOS-google-*` — 190
- `SigmaOS-archlinux-*` — 175 (Arch package builds)
- `SigmaOS-kernel-*` — 158

## Policy

These directories are local-only generated inventory (bulk component
families, kernel experiments, Arch package builds). They are **not**
registered in `COMPONENTS.toml` and have no GitHub remote because:

1. Many are experimental/research variants intentionally separated from
   the stable distribution registry.
2. Registration requires per-family review for meaningful consolidation
   before creating remote repositories.

(GitHub repo-creation quota has since recovered — publication is no
longer the blocker; consolidation review is.)

Registration is queued behind: consolidation audit → classification →
`COMPONENTS.toml` update → repo creation.
