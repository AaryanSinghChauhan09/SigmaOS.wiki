# Physical Memory Manager Plan

## Algorithm
Buddy allocator with 11 orders (4KiB to 8MiB pages).

## Components
| Component | Role |
|-----------|------|
| `mm/page_alloc.c` | Core buddy allocator |
| `mm/vmalloc.c` | Virtual memory mapping |
| `mm/slab.c` | SLAB/SLUB object cache |
| `mm/compaction.c` | Memory compaction |
| `mm/oom_kill.c` | OOM killer |

## Memory Zones
- ZONE_DMA (0-16MiB): legacy DMA devices
- ZONE_DMA32 (0-4GiB): 32-bit DMA capable
- ZONE_NORMAL (above 4GiB): general allocation
- ZONE_HIGHMEM: not used (x86_64 only)

## Huge Pages
THP (Transparent Huge Pages) enabled with `always` policy for desktop workloads.
