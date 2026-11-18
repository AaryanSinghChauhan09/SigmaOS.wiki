# SigmaOS — Gentoo v2: Advanced Portage Resolver

> **Status:** 🔄 Development | **Module:** `src/distro/gentoo_v2_portage_advanced.rs`  
> **Inspiration:** Gentoo Linux — Portage package manager  

---

## Overview

This page documents the **Gentoo v2 Advanced Portage Resolver** module planned for SigmaOS. It extends the initial `gentoo_inspirations.rs` and `gentoo.rs` modules with:

- **Circular dependency detection** using Tarjan's SCC algorithm
- **Slot conflict resolution** (`:=` operator)
- **REQUIRED_USE constraint solver**
- **Virtual package routing**
- **Package masking/unmasking** (package.mask, package.unmask)
- **`dispatch-conf` config update manager**
- **`eclean` cache pruner** (src/distfiles/packages)
- **Stage3 bootstrapping simulation**

---

## Architecture

```
gentoo_v2_portage_advanced.rs
├── DependencyGraph       # Directed graph of package atoms
├── TarjanSCC             # Tarjan's strongly connected components (cycle detection)
├── SlotResolver          # Slot conflict detection and resolution
├── RequiredUseChecker    # REQUIRED_USE constraint validation
├── VirtualPackage        # Virtual provider resolution
├── PackageMask           # package.mask / package.unmask handling
├── Eclean               # Distfiles and binary package cache pruner
└── DispatchConf          # Protected config file update manager
```

---

## Dependency Solver Algorithm

### Phase 1: Dependency Collection
1. For each requested atom, resolve the best matching ebuild
2. Apply USE flag dependencies (`IUSE`, `DEPEND`, `RDEPEND`, `PDEPEND`)
3. Resolve virtual packages to their providers

### Phase 2: Cycle Detection (Tarjan's SCC)
```
For each node v in graph:
  if v not visited:
    strongconnect(v)

strongconnect(v):
  v.index = index++
  v.lowlink = v.index
  stack.push(v)
  v.on_stack = true
  
  for each (v, w) in edges:
    if w not visited:
      strongconnect(w)
      v.lowlink = min(v.lowlink, w.lowlink)
    elif w.on_stack:
      v.lowlink = min(v.lowlink, w.index)
  
  if v.lowlink == v.index:  # root of SCC
    SCC = pop stack until v
    if |SCC| > 1: CIRCULAR DEPENDENCY DETECTED
```

### Phase 3: Topological Sort
- Apply Kahn's algorithm on the DAG (after cycle breaking)
- Respect PDEPEND (post-merge dependencies) ordering

### Phase 4: Slot Conflict Resolution
- Detect packages of same CATEGORY/PN that require different SLOT
- Apply `:=` (slot operator) to pin or update consumers

---

## Package Masking

```toml
# /etc/portage/package.mask
=x11-wm/hyprland-9999   # unstable live ebuild
<sys-kernel/linux-6.6   # EOL kernels

# /etc/portage/package.unmask  
=media-video/ffmpeg-7.0  # unmasked from ~amd64
```

---

## Eclean Cache Management

| Command | Action |
|---------|--------|
| `eclean distfiles` | Remove distfiles not referenced by installed ebuilds |
| `eclean packages` | Remove binary packages not in world set |
| `eclean-kernel` | Remove old kernel sources and modules |

---

## Stage3 Bootstrap Variants

| Variant | musl | Hardened | Use Case |
|---------|------|----------|----------|
| `minimal` | No | No | Base system only |
| `desktop` | No | No | Desktop environment |
| `hardened` | No | Yes | Security-focused servers |
| `hardened-musl` | Yes | Yes | Minimal + maximum security |
| `nomultilib` | No | No | Pure 64-bit only |
| `openrc` | No | No | OpenRC init system |
| `systemd` | No | No | systemd init system |

---

## Implementation Status

| Component | Status |
|-----------|--------|
| USE flag system | ✅ Done (`gentoo_inspirations.rs`) |
| ebuild metadata model | ✅ Done (`gentoo.rs`) |
| emerge world-update | ✅ Done (`gentoo.rs`) |
| Circular dependency (Tarjan) | 🔄 Planned v2 |
| Slot conflict resolver | 🔄 Planned v2 |
| REQUIRED_USE checker | 🔄 Planned v2 |
| Virtual package routing | 🔄 Planned v2 |
| Package masking | 🔄 Planned v2 |
| Eclean | 🔄 Planned v2 |
| dispatch-conf | 🔄 Planned v2 |
| Stage3 bootstrap | 🔄 Planned v2 |
| Distcc cluster support | 🔄 Planned v3 |

---

## See Also

- [Component-SigmaOS-linux-gentoo](Component-SigmaOS-linux-gentoo.md)
- [linux-gentoo-plan](linux-gentoo-plan.md)
- [Open-Source-OS-Inspirations-Matrix](Open-Source-OS-Inspirations-Matrix.md)
