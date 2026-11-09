# SigmaOS Boot Kernel — Architecture

The bootable kernel lives in `boot/sigma_kernel_core.c` (i386, freestanding C,
Multiboot1 via GRUB). It is a single translation unit by design for the bring-up
phase; subsystems are separated by comment-banner sections and will be split
into modules as the kernel stabilises.

## FAT dirent cluster layout (bugfix)

Cluster field is spec-correct now: FAT12/16 u16 @ bytes 26-27 (20-21
reserved); FAT32 high u16 @ 20-21 + low u16 @ 26-27. Helpers
`fat_dirent_cluster()`/`fat_dirent_set_cluster()` used by all write paths
(mkdir/write/append/rm/rmdir/mv/cp + SYS_UNLINK/MKDIR/CREAT/WRITE_FILE).
Previously kernel wrote swapped offsets — kernel-created files were
unreadable to spec-compliant FAT implementations.

## Shell UX (Omarchy-inspired)

- Aliases: `ll`/`la`→`ls`, `cls`→`clear`, `quit`→`halt`, `q`, `sys`→`status`, `rm-rf`→`rm`, `neofetch`/`fetch`→`fastfetch`
- History: `!!` last cmd, `!N` Nth most recent; `history` lists 16 entries
- Line editing: `Ctrl+U` clear, `Ctrl+W` delete word, `Ctrl+C` cancel, Backspace
- Prompt: `sigmaos:/cwd#` shows working directory
- Tab: completes command names and cwd filenames (LFN-aware, common-prefix + match list)

## Boot sequence

```
GRUB multiboot -> kernel_main
  serial_init / vga_init
  parse Multiboot info (mem map, modules, cmdline)
  paging_init()   — 4 MiB PSE pages, identity map of all RAM (up to 4 GiB)
  gdt_init()      — kernel/user code+data, TSS (esp0 = kernel stack)
  idt_init()      — 256 gates: exceptions 0-31, IRQs 32-47, int 0x80 @ DPL3
  pit_init()      — PIT ch0 -> 100 Hz
  pic_init()      — 8259A remap (master 0x20, slave 0x28)
  sti
  shell loop
```

## Subsystems

| Subsystem | Status | Notes |
|---|---|---|
| Console | VGA text + COM1 serial | `kputc`/`kputs`/`kprint_*` |
| Memory map | Multiboot mmap parse | `mem` command |
| Paging | 4 MiB identity map, CR0.PG | `paging` command |
| GDT/TSS | ring 0/3 segments | `gdt` command |
| IDT | exceptions + IRQs + syscall gate | fault frames printed |
| PIC/PIT | 8259A remap, 100 Hz tick | `timer` command |
| PMM | 4 KiB bitmap allocator, 4 GiB coverage | `memalloc` command |
| ATA PIO | LBA28 read, primary+secondary | `disk`, `read` |
| MBR/FAT | partition parse, FAT12/16/32 read, cwd, free-space | `part`, `fs`, `ls`, `cat`, `cd`, `pwd`, `df`, `mkdir`, `write`, `append`, `rm`, `rmdir`, `mv`, `cp`, `hex`, `stat`, `grep`, `wc`, `uptime`, `ver`, `fastfetch`, `whoami`, `uname`, `free` (PMM total/used/free), `sleep`, `which`, `head`, `tail`, `seq`, `alias`, `id`, `arch`, `hostname`; `uname` supports -a/-s/-n/-r/-m/-v; `ls -a`; `true`/`false`/`:`; `cal`; `cowsay`; `reset`; `export`/`env`/`unset`/`printenv`; `tty`; `printf`; `echo`; `sort`; `uniq`; `tr`; `cut`; `nl`; `rev`; `tac`; `fold`; `factor`; `expr`; `expand`/`unexpand`; `tree` (recursive dir listing); `du` (recursive disk usage); `ls -R`; `find [path] [pat]`; `which`/`type`; `exit`/`logout`/`logoff` aliases | `ls -l`/`-a` flags, Tab completion |
| Ring 3 | `user` test + `exec` loader | see below |
| Scheduler | preemptive tick context switch | `fg` resumes |
| Syscalls | int 0x80, 9 calls | see ABI below |

## int 0x80 syscall ABI

`eax` = syscall number, `ebx`/`ecx`/`edx` = args, return value in `eax`.

| nr | name | args | returns |
|---|---|---|---|
| 0 | SYS_exit | — | terminates process, returns to shell |
| 1 | SYS_write | ebx = ptr to NUL-terminated string (max 512) | 0 |
| 2 | SYS_GETCHAR | — | char in eax |
| 3 | SYS_TICKS | — | PIT tick count |
| 4 | SYS_OPEN | ebx = path | fd (0-7) or -1 |
| 5 | SYS_READ | ebx=fd, ecx=buf, edx=len (≤64KiB) | bytes read, 0=EOF |
| 6 | SYS_CLOSE | ebx = fd | 0/-1 |
| 7 | SYS_SEEK | ebx=fd, ecx=offset | 0/-1 (absolute) |
| 8 | SYS_WRITE_LEN | ebx=ptr, ecx=len (≤64KiB) | binary-safe write |
| 9 | SYS_UNLINK | ebx = ptr to name in cwd | delete file (regular files only) |
| 10 | SYS_MKDIR | ebx = ptr to name in cwd | create dir (single component, ≤12 chars) |
| 11 | SYS_CREAT | ebx = ptr to name in cwd | create empty file (attr 0x20, size 0) |
| 12 | SYS_WRITE_FILE | ebx=name, ecx=buf, edx=len | create/overwrite multi-cluster file (≤1MB) |
| 13 | SYS_RENAME | ebx=old, ecx=new | rename file in cwd |
| 14 | SYS_APPEND | ebx=name, ecx=buf, edx=len | append data to file in cwd |
| 15 | SYS_FSTAT | ebx=fd | file size in eax, -1 bad fd |
| 16 | SYS_STAT | ebx=name | file size in eax, -1 err |
| 17 | SYS_GETCWD | ebx=buf, ecx=len | cwd string, eax=len or -1 |
| 18 | SYS_CHDIR | ebx=name | chdir, eax=0/-1 |
| 20 | SYS_READDIRX | ebx=buf, ecx=len | "d|f name size\n" records |
| 21 | SYS_STATFS | ebx=buf | 3xu32 {free,total,clus_bytes} |
| 22 | SYS_UNAME | ebx=buf, ecx=len | uname string |
| 23 | SYS_STATX | ebx=name | eax=(is_dir<<31)\|size, -1 |
| 24 | SYS_LINK | ebx=old, ecx=new | hardlink, eax=0/-1 |
| 25 | SYS_RMDIR | ebx=name | remove empty dir, eax=0/-1 |
| 26 | SYS_TRUNC | ebx=name, ecx=size | shrink file, eax=0/-1 |
| 27 | SYS_CHMOD | ebx=name, ecx=mode | FAT RO attr, eax=0/-1 |
| 19 | SYS_READDIR | ebx=buf, ecx=len | "name\n" list in cwd, eax=bytes |

Arg registers map to the pushal frame as ebx→regs[4], ecx→regs[6],
edx→regs[5]. User pointers are bounds-checked against the 4 MiB user
region. File I/O uses a cached FAT mount (`fat_ensure_mounted`) and an
8-entry fd table tracking cluster-chain position.

Gate is DPL=3 so ring-3 code can invoke it; kernel handler runs on the TSS
kernel stack. User pages are supervisor-readable (U/S PDE) — there is no
SMAP/SMEP yet, and no per-process address spaces.

## exec <file> — process loader

Loads a **flat position-independent binary** from the FAT volume:

- Path resolved via `fat_lookup` (8.3 names, `/` separators, subdirs OK)
- Size cap 2 MiB; copied to user region at `base + 0x1000`
- User stack at `base + 0x300000`, `_start` ABI on esp:
  `[argc][argv0][argv1|NULL][NULL][envp=NULL]`. argv[0]=program path,
  argv[1]=rest of the exec command line. Strings copied into the region.
- `iret` to ring 3 (`cs=0x1B ss=0x23`)
- `SYS_exit` returns control to the kernel shell: `enter_user` saves the
  kernel resume context, and `syscall_entry` diverts the iret frame to it.

User programs must be PIC (see `user/hello.S`, `user/cat.S` — call/pop
EIP trick). Binaries are gitignored; `make -C user` produces `hello.bin`,
`cat.bin`. Example: `exec CAT.BIN HELLO.BIN` (file must be on the FAT
volume under an 8.3 name).

## Scheduling

Cooperative-looking but actually preemptive: every 10 PIT ticks (100 ms)
while ring-3 code is running, `irq_handler` saves the full user context
(8 pushal regs + eip/cs/eflags/esp/ss) and the IRQ entry diverts the
iret to the kernel resume context — the same mechanism `SYS_exit` uses.
The shell regains control with `[sched] user preempted`; `fg`/`resume`
rebuilds the context via `resume_user()` and irets back to the exact
interrupted instruction. One user process at a time; no per-process
address spaces yet.

## Known limitations

- No SMP, no APIC; user processes run on a dedicated page directory
  copied from the kernel PD — only the user region is U/S, all other
  RAM stays supervisor (single user slot, not yet per-process)
- FAT writes: `mkdir`, `write`, `rm`, `rmdir`, `mv` (same-dir),
  `cp`/`append` (multi-cluster chains via fat_alloc_chain/fat_set_entry, cluster-list append with sector read-modify-write);
  LFN creation not yet; persistent cwd (`cd`/`pwd`, `.`/`..` normalized) applies to `ls`/`cat`/`exec`/`SYS_OPEN`; LFN fully supported — `ls`/`cat`/`exec`/
  `SYS_OPEN` resolve and display long names (checksum-validated fragment
  assembly, ASCII-only; non-ASCII chars render as `?`)
- Single user process, preemptively scheduled but no per-process address
  spaces; `SYS_exit`/preempt return to the shell via saved kernel context
- No ELF loader yet; flat PIC binaries only
- IRQ handlers print via polled console paths; nesting is masked by `cli`
  in `irq_common_entry` but long handlers still stall the system
- Exceptions in user mode print a fault frame and halt (no kill+resume)

## User disk image & QEMU test

`scripts/make_userdisk.sh` builds `user/sigmaos-userdisk.img` — a 1.44 MB
FAT12 floppy containing `HELLO.BIN`, `CAT.BIN`, `README.TXT` (binaries are
gitignored; rebuild with `make -C user && scripts/make_userdisk.sh`).

Boot test (once QEMU is installed):

```
qemu-system-x86_64 -m 256M \
    -cdrom build/sigmaos-desktop-preview.iso \
    -drive format=raw,file=user/sigmaos-userdisk.img,if=ide,index=0 \
    -serial stdio
```

The ATA driver scans 0x1F0 (primary master), so the image appears as the
FAT volume for `fs`/`ls`/`cat`/`df`/`cd`/`exec`.

## virtio-blk legacy driver

- `virtio_probe()` runs at boot after PIC init: PCI-scans for vendor `0x1AF4` / device `0x1001` (legacy transitional virtio-blk).
- Legacy virtio-pci IO-BAR registers: host/guest features, queue PFN, queue select/notify, status, ISR, device config (capacity u64 at `VP_DEV_CFG`).
- Polling virtqueue in `.bss` (`g_vq`, 8 KiB, 4K-aligned, identity-mapped): 128 descs max/request; `virtio_xfer(type, sector, buf, nsec)` builds header+data+status descs, posts avail ring, polls used ring.
- `virtio_blk_read` / `virtio_blk_write` wrap type 0/1 requests.
- Shell command `vdisk` prints capacity and reads sector 0 for a hexdump sanity check.
- Block layer: `blk_read_lba`/`blk_write_lba` wrappers route all 74 former direct ATA call sites — virtio-blk preferred when present, ATA PIO master (0x1F0) as fallback; virtio requests chunked to 128 sectors.
- QEMU boot test pending.
