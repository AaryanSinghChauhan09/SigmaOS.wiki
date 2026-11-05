# Implementation Status Matrix

> **Last updated**: 2026-11-05  
> Status legend: ✅ Implemented & tested | ⚠️ Partial / stub remaining | ❌ Not yet started

This page tracks the implementation status of core SigmaOS subsystems, distinguishing between
*implemented* (working code with tests), *partial* (some logic present, gaps remain), and *pending*
(placeholder or not yet written). A feature is **not** considered implemented until it has both
working logic and at least one automated test proving correct behaviour **and** at least one
test proving the failure/rejection path.

---

## 1. Storage — Btrfs CoW Engine

| Feature | Status | Notes |
|---|---|---|
| `BtrfsFilesystem::mount(device_id > 0)` | ✅ | Initialises `BtrfsBlockDevice`; real in-memory block map |
| `mount(0)` returns `Unsupported` | ✅ | Sentinel for unconfigured device — intentional, tested |
| `read_extent()` | ✅ | Reads from block device with CRC32c verification |
| `write_extent()` via CoW | ✅ | Allocates new block, writes with CRC32c checksum |
| `create_snapshot()` | ✅ | Clones extent map (copy-on-write ref semantics) |
| `begin_transaction()` / `commit_transaction()` | ✅ | Transaction ID increment, commit log |
| `scrub()` | ✅ | Re-reads every block, validates checksums |
| `balance()` | ✅ | Compacts block device, re-assigns data |
| CRC32c checksum function | ✅ | Bit-exact software implementation (no_std) |
| Persistent on-disk format | ❌ | Current backend is in-memory; real disk layout pending |
| Crash recovery / journal replay | ❌ | Requires persistent disk format first |
| Filesystem check (`btrfsck`) | ❌ | Planned after persistent format |

**Tests (src/filesystem/btrfs.rs):** 5/5 pass, 0 warnings  
`test_btrfs_create`, `test_btrfs_snapshot`, `test_btrfs_transaction`,  
`test_unwired_device_operations_fail_closed_without_mutation`,  
`test_end_to_end_mounted_btrfs_cow_storage_and_scrubbing`

---

## 2. Security — Pledge / Unveil Enforcement

| Feature | Status | Notes |
|---|---|---|
| `sys_pledge()` stores promise tokens | ✅ | Persists to `SyscallProcess::pledge_promises` |
| `check_pledge()` enforces promise-token allowlist | ✅ | Rejects syscall if its required promise is not in the set |
| `sys_unveil()` stores path + permissions | ✅ | `UnveilMapping { path, permissions }` stored per-process |
| `check_unveil_access()` path-prefix matching | ✅ | Exact prefix match; `ENOENT` for un-unveiled paths |
| `check_unveil_access()` per-permission chars | ✅ | `EACCES` if requested perm char absent from mapping |
| Negative: blocked syscall returns `EPERM` | ✅ | Test: `test_pledge_enforcement_negative_restrictions` |
| Negative: blocked path returns `ENOENT` | ✅ | Test: `test_unveil_enforcement_negative_path_checks` |
| Negative: wrong permission returns `EACCES` | ✅ | Covered in unveil path test |
| Kernel-level enforcement via seccomp/Landlock | ❌ | Current enforcement is user-space process model; kernel BPF integration pending |
| Capability revocation at runtime | ❌ | Planned after kernel integration |

**Tests (src/syscall/posix_linux_bsd_api.rs):** 5/5 pass, 0 warnings  
`test_pidfd_open_and_pdfork`, `test_syscall_dispatching`, `test_pledge_and_unveil`,  
`test_pledge_enforcement_negative_restrictions`, `test_unveil_enforcement_negative_path_checks`

---

## 3. Network — IPv4 / IPv6 / ICMPv6 / NDP

| Feature | Status | Notes |
|---|---|---|
| Ethernet II framing (parse + serialize) | ✅ | `EthernetFrame` |
| ARP request/reply + cache | ✅ | `ArpPacket`, `ArpCache` with hit/miss counters |
| IPv4 header parse + checksum | ✅ | `Ipv4Packet::parse()`, RFC 1071 checksum |
| ICMPv4 Echo Request → Reply | ✅ | `IcmpEchoMessage::build_reply()` |
| **IPv6 EUI-64 link-local derivation** | ✅ | From MAC per RFC 4291 §2.5.6 |
| **`ETHERTYPE_IPV6` frame dispatch** | ✅ | `rx_frame()` now routes IPv6 to `handle_ipv6()` |
| **IPv6 header parse (40-byte fixed)** | ✅ | `handle_ipv6()` inline parser |
| **ICMPv6 Echo Request (128) → Reply (129)** | ✅ | With pseudo-header checksum (RFC 4443) |
| **Neighbor Solicitation (135) → Advertisement (136)** | ✅ | With S+O flags + Target Link-Layer Address option |
| **Router Solicitation (133) silently ignored** | ✅ | Host behaviour per RFC 4861 §6.3.7 |
| **Unknown ICMPv6 type gracefully dropped** | ✅ | No `Err`/panic; drop counter incremented in TCP/IP engine |
| **ICMPv6 unknown type roundtrip parsing** | ✅ | `Icmpv6Type::Unknown(u8)` forward-compatible roundtrip in `src/net/ipv6.rs` |
| `Ipv6Header` / `Icmpv6Packet` structs | ✅ | `src/net/ipv6.rs` |
| ICMPv6 pseudo-header checksum | ✅ | `icmpv6_pseudo_checksum()` free function |
| DHCPv6 client state machine | ✅ | Solicit → Advertise → Request → Bound |
| NDP option TLVs (SLLA, TLLA, Prefix) | ✅ | Serialization tested |
| IPv6 multicast routing | ✅ | `Ipv6MulticastRouter` |
| IPv6 routing table + prefix matching | ✅ | `Ipv6Stack::find_route()` |
| TCP over IPv6 | ❌ | `handle_ipv6()` has `_ => None` for non-ICMPv6 next-headers |
| UDP over IPv6 | ❌ | Same — next header dispatch not yet wired |
| IPv6 fragmentation | ❌ | Extension header parsing not implemented |
| Stateless Address Autoconfiguration (SLAAC) | ❌ | RA processing is currently a no-op |
| NDP neighbor cache (NDP table) | ❌ | RA/NA received but not stored |
| DHCPv6 on-wire framing | ⚠️ | Struct/serialize present; actual UDP socket binding pending |

**Tests (src/net/sovereign_tcpip_stack.rs):** 10/10 pass, 0 warnings  
`test_ipv4_checksum`, `test_arp_cache_hit_miss`, `test_tcp_state_machine_established`,  
`test_icmp_echo_reply`, `test_ipv6_eui64_link_local_derivation`,  
`test_ipv6_icmpv6_echo_request_reply`, `test_ipv6_icmpv6_echo_wrong_dst_dropped`,  
`test_ipv6_neighbor_solicitation_generates_advertisement`,  
`test_ipv6_neighbor_solicitation_wrong_target_dropped`,  
`test_ipv6_unknown_icmpv6_type_dropped_gracefully`

---

## 4. Package Management — ALPM / Rolling Release

| Feature | Status | Notes |
|---|---|---|
| PKGBUILD parsing | ✅ | `PkgBuild::parse()` — pkgname, pkgver, pkgrel, epoch, arch, deps |
| MakePkg build phases | ✅ | Prepare → Compile → Package pipeline |
| SUR (SigmaOS User Repository) index + search | ✅ | Vote-ranked search |
| Rolling release `simulate_upgrade()` | ✅ | Compares installed vs available |
| **Naive vercmp replaced with ALPM algorithm** | ✅ | `alpm_vercmp()`: epoch → segment-aware pkgver → pkgrel |
| **Epoch comparison** | ✅ | `1:1.0 > 2.0` — epoch wins regardless of pkgver |
| **pkgrel tiebreaker** | ✅ | `1.0.0-2 > 1.0.0-1` |
| **Numeric segment comparison** | ✅ | `2.10 > 2.9` (integer, not string ordering) |
| **No-downgrade guard** | ✅ | `simulate_upgrade()` only returns strictly-newer versions |
| Signed package databases | ⚠️ | Struct present; actual GPG/minisign verification pending |
| Dependency resolution (topological sort) | ⚠️ | DAG construction present; full resolver not wired |
| AUR web-RPC JSON parsing | ✅ | Streaming JSON field parser for `Name`, `Version`, `NumVotes`, `Popularity` |
| Atomic transaction rollback | ✅ | `PackageTransaction::commit()` / `rollback()` with staged file verification |
| Security advisory CVE audit | ✅ | Version-aware comparison using full ALPM vercmp engine (RFC 4443 / pacman) |
| Reproducible builds | ❌ | PKGBUILD-level; SOURCE_DATE_EPOCH not propagated |

**Tests (src/distro/arch_inspirations.rs):** 11/11 pass, 0 warnings  
`test_pkgbuild_parse`, `test_rolling_upgrade`, `test_makepkg_build`, `test_sur_search`,  
`test_alpm_vercmp_epoch_wins`, `test_alpm_vercmp_pkgrel_tiebreaker`,  
`test_alpm_vercmp_numeric_segment`, `test_rolling_upgrade_uses_alpm_vercmp`,  
`test_rolling_upgrade_no_downgrade`, `test_makepkg_package_filename_generation`,  
`test_package_transaction_commit_and_rollback`

---

## 5. Boot, Installation & First-Boot User Experience

| Feature | Status | Notes |
|---|---|---|
| ISO Layer Architecture | ✅ | `SigmaIsoProfile` with BIOS, UEFI, and Hybrid targets (`src/iso/sovereign_iso_architecture.rs`) |
| GRUB2 / Limine Config Generation | ✅ | Dynamic bootloader config generation with kernel parameters |
| Squashfs OverlayFS Live Boot | ✅ | Verified compression options (zstd, xz, gzip) and tmpfs sizing |
| Storage Partition Strategies | ✅ | WholeDisk, BtrfsSubvolumes, LvmEncrypted, Manual (`src/installer/system_installer.rs`) |
| First-Boot Setup Wizard | ✅ | 9-step state machine: Welcome, Profile, Locale, Keyboard, Network, Privacy, Apps, Review, Complete (`src/installer/first_boot_wizard.rs`) |
| XDG User Profile & Environment | ✅ | Generates directory hierarchy, MIME bindings, 24-app V1 bundle defaults, shell RC (`src/installer/user_profile_generator.rs`) |
| Universal Package Format (`sigpkg`) | ✅ | SLSA provenance, Signify verification, atomic transactions, deterministic solver (`src/sigpkg/sovereign_sigpkg.rs`) |

---

## 6. Priority Gaps (Next Work)

The following are the highest-impact missing implementations in priority order:

### 6a. Persistent Storage (Boot-critical)
- Btrfs on-disk format: superblock, chunk tree, extent tree serialization
- Read/write through a real block device abstraction (`/dev/vda` or loopback)
- Journal/log-tree replay on mount after simulated crash

### 6b. Kernel-enforced Security Boundaries
- Wire `check_pledge()` / `check_unveil_access()` into the kernel syscall entry point (not just user-space process model)
- Implement seccomp-BPF or Landlock-style LSM hook equivalents
- Add negative integration tests at the syscall boundary (not just unit tests)

### 6c. Network Stack Completion
- TCP over IPv6 (`next_header = 6` dispatch in `handle_ipv6()`)
- UDP over IPv6 (`next_header = 17`)
- NDP neighbor cache (store NA/RA advertisements)
- SLAAC (process Router Advertisements, derive global address)
- IPv6 fragmentation (extension header chain)

### 6d. Package Transaction & Signing Hardening
- GPG/minisign signature verification for package archives
- Full topological dependency solver integration

### 6e. Service Manager
- Native service model: dependency ordering, supervision, restart policies
- readiness probes, structured log output
- Boot integration (init hand-off → service manager → target reached)

---

## 7. Test Coverage Summary

| Subsystem | Tests | Pass | Fail | Warnings |
|---|---|---|---|---|
| Btrfs storage (`src/filesystem/btrfs.rs`) | 5 | 5 | 0 | 0 |
| Pledge/Unveil enforcement (`src/syscall/posix_linux_bsd_api.rs`) | 5 | 5 | 0 | 0 |
| TCP/IP stack (`src/net/sovereign_tcpip_stack.rs`) | 10 | 10 | 0 | 0 |
| IPv6 core protocol (`src/net/ipv6.rs`) | 13 | 13 | 0 | 0 |
| Arch inspirations & Package Transactions (`src/distro/arch_inspirations.rs`) | 11 | 11 | 0 | 0 |
| Arch missing components (`src/distro/arch_missing_components.rs`) | 9 | 9 | 0 | 0 |
| Arch gap closure PR suite (`src/distro/arch_linux_gap_closure_pr_suite.rs`) | 6 | 6 | 0 | 0 |
| Arch gap closure v38 (`src/distro/arch_linux_gap_closure_v38_pr.rs`) | 3 | 3 | 0 | 0 |
| Expanded wiki innovations (`src/expanded_wiki_innovations.rs`) | 19 | 19 | 0 | 0 |
| ISO Architecture (`src/iso/sovereign_iso_architecture.rs`) | 10 | 10 | 0 | 0 |
| System Installer Engine (`src/installer/system_installer.rs`) | 3 | 3 | 0 | 0 |
| First-Boot Wizard (`src/installer/first_boot_wizard.rs`) | 7 | 7 | 0 | 0 |
| User Profile Generator (`src/installer/user_profile_generator.rs`) | 8 | 8 | 0 | 0 |
| Universal Package Engine (`src/sigpkg/sovereign_sigpkg.rs`) | 26 | 26 | 0 | 0 |
| **Total** | **135** | **135** | **0** | **0** |

> All tests verified with `rustc --test <file> --edition=2021` (no_std compatible, OOM-safe).
