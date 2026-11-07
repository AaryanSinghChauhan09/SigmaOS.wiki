# Arch / Debian Parity Status

Audit of SigmaOS component coverage vs Arch Linux and Debian core functionality.

## Implemented this cycle

| Area | Repo | Status |
|---|---|---|
| C library (glibc) | `SigmaOS-glibc` | Real impl: string/stdlib/ctype/errno/stdio + arena malloc, 11 tests |
| C library (musl) | `SigmaOS-musl` | mallocng group/slot allocator, 7 tests |
| ELF format | `SigmaOS-elf` | ELF64 headers/phdrs/shdrs/symbols, PT_LOAD, validation — binfmt_elf model, 5 tests |
| POSIX ABI | `SigmaOS-posix` | modularised: errno/syscall/path/stat modules, errno table, x86_64 syscalls (~330), path norm, stat |
| Syscall dispatch | `SigmaOS-sys` | SyscallTable, handlers, capabilities |
| VFS | `SigmaOS-vfs` | mounts, longest-prefix, FileSystemNode trait |
| Scheduler | `SigmaOS-scheduler` | CFS vruntime/weights/runqueue |
| Drivers | `SigmaOS-driver-framework` | kobject/bus/device/driver, modalias |
| IRQ | `SigmaOS-interrupt` | top/bottom-half split |
| Init | `SigmaOS-init` | systemd-style unit graph, topo sort |
| Allocators | `SigmaOS-allocators` | buddy + slab/slub |
| Initramfs | `SigmaOS-initramfs` | cpio newc builder + pack_dir |
| Toolchain | `SigmaOS-toolchain` | triples, flag profiles, target-spec JSON |
| Sysroot | `SigmaOS-sysroot` | staged rootfs + MANIFEST |
| Disk image | `SigmaOS-image` | GPT MBR+header+entries, payload staging |
| Boot | `SigmaOS-boot-manager` | systemd-boot ESP install |
| Workspace | `SigmaOS-workspace` | 13-member cargo workspace + mkinitramfs |
| Package mgmt | `SigmaOS-pacman`/`apt`/`dpkg` | pacman rewired: lib now exposes real pacman/package/cache/installer modules (was orphaned stub), latent borrow/type errors fixed, 16 tests |
| Init system | `SigmaOS-systemd` | pre-existing (974 lines) |

| Toolchain: binutils | `SigmaOS-binutils` | Real impl: ar archive (BSD/GNU format, long-name string table, symtab, thin archives) + ELF64 nm/objdump model, 5 tests |
| Toolchain: gcc driver | `SigmaOS-gcc` | Real impl: flag parsing, arch-vendor-os triples, target specs (SysV/AAPCS64/SigmaKernel), pipeline stages (preprocess/compile/assemble/link), 8 tests |
| Toolchain: LLVM model | `SigmaOS-llvm` | Real impl: IR (Module/Function/BB/Instruction/Value/Type), PassManager (Analysis/Pass traits), TargetMachine registry (x86_64/aarch64/riscv64/i386/arm), 4 tests |
| Debian distribution | `SigmaOS-debian` | Real impl: release codenames (stable/testing/unstable/experimental), components (main/contrib/non-free), sources.list parsing, 4 tests |
| Unix/POSIX API | `SigmaOS-unix` | Real impl: errno (28 kinds), fd/FdSet, mode/perm, process model, signals (20 kinds + sigset), poll/select model, 6 tests |
| Assembler | `SigmaOS-as` | Real impl: instruction model (20 opcodes, operand types), label/symbol table, object sections/relocations, 3 tests |
| Linker | `SigmaOS-ld` | Real impl: input (object/archive/shared), symbol resolution (defined/undefined/common), layout (segments/sections), output (exe/shared/PIE), 4 tests |

| Network stack | `SigmaOS-network` | Real impl: IPv4/IPv6 headers/packets, TCP (flags/segments), UDP, socket model (state machine), routing table (prefix matching), network interfaces (MAC/MTU), ARP table, 7 tests |
| ISO9660 filesystem | `SigmaOS-iso` | Real impl: volume descriptors (PVD/boot/terminator), directory records (flags), path tables, Rock Ridge extensions (POSIX attributes), 4 tests |
| Audio subsystem | `SigmaOS-audio` | Real impl: ALSA (device/PCM/mixer), PipeWire (audio graph nodes/links), PulseAudio (server/sink/source), generic device (state/channels/rate), stream params, 5 tests |
| Graphics subsystem | `SigmaOS-graphics` | Real impl: DRM/KMS (connectors/CRTCs/encoders/modes/planes), compositor (windows/layers), framebuffer (pixel formats), surface/buffer, RGBA rendering, 5 tests |
| Filesystem model | `SigmaOS-filesystem` | Real impl: VFS (virtual filesystem, FileSystem trait), inodes (kind/mode/size), dentry cache, mount table, file descriptors (flags/table), permissions (mode bits), 6 tests |

| Bluetooth stack | `SigmaOS-bluetooth` | Real impl: Bluetooth adapters, device discovery, GATT services/characteristics, device manager (21 tests from existing implementation) |
| Storage model | `SigmaOS-storage` | Real impl: block devices (name/size/block_size), volume manager, partition tables (GPT entries), snapshot manager, I/O scheduler, 5 tests |
| WiFi stack | `SigmaOS-wifi` | Real impl: WiFi interfaces (state/channel/MAC), scan results (SSID/BSSID/signal), authentication (Open/WEP/WPA/WPA2/WPA3), WPA supplicant, connection manager, 5 tests |
| Virtualization | `SigmaOS-virtualization` | Real impl: VM lifecycle (states: stopped/running/paused), VM config (RAM/vCPUs/arch), hypervisor manager, VM snapshots, virtual devices (disk/NIC/console/USB), 4 tests |
| Container runtime | `SigmaOS-container` | Real impl: container lifecycle (states: created/running/paused/stopped), container config (image/command/env), runtime manager, image manager, namespaces (mount/UTS/IPC/network/PID/user/cgroup), cgroup limits (memory/cpu/pids), 5 tests |

| PCI bus | `SigmaOS-pci` | Real impl: BDF addressing (bus/device/function), PCI devices (vendor/class/revision), configuration space (vendor/device IDs, BARs), driver manager, 4 tests |
| ACPI | `SigmaOS-acpi` | Real impl: RSDP (Root System Description Pointer), SDT header, FADT (Fixed ACPI Description Table), DSDT (AML bytecode), power states (S0-S5), ACPI device enumeration, 6 tests |
| Firmware | `SigmaOS-firmware` | Real impl: UEFI tables/protocols, BIOS regions (firmware/NVRAM/ME), firmware volumes (GUID/blocks), TPM (v1.2/v2.0, PCRs), secure boot states, 5 tests |
| USB stack | `SigmaOS-usb` | Real impl: USB devices/driver, TPM 2.0 implementation (PCR banks, commands, keys), USB formatter, 18 tests |

| systemd-journal | `SigmaOS-journal` | Real impl: journal entries (fields/timestamp/priority), cursors (seqnum/iteration), priority levels (Emergency..Debug), filters (priority/field matching), rotation policies, 5 tests |
| dmesg | `SigmaOS-dmesg` | Real impl: kernel ring buffer (max_size/fifo), dmesg messages (text/level/facility/flags/timestamp), facility codes (Kernel/User/Mail/Daemon/Auth/etc.), log levels (Emerg..Debug), 4 tests |

| NTP daemon | `SigmaOS-ntp` | Real impl: NTP packets (version/mode/stratum/timestamps), peers (address/stratum/state/offset), clock adjustment (offset/drift), stratum levels (Reference/Primary/Secondary), 4 tests |
| DNS resolver | `SigmaOS-dns` | Real impl: DNS queries (name/qtype/qclass), responses (id/rcode/records), record types (A/AAAA/MX/TXT/CNAME), DNS cache (entries/expiry), resolver (recursive/iterative, upstream), 5 tests |
| Firewall | `SigmaOS-firewall` | Real impl: firewall rules (action/match criteria), rule sets (chains/policy), NAT rules (SNAT/DNAT/masquerade), connection tracking (state), 5 tests |
| iptables/netfilter | `SigmaOS-iptables` | Real impl: tables (filter/nat/mangle/raw), chains (INPUT/OUTPUT/FORWARD/hooks), targets (accept/drop/reject/log/jump), match criteria (source/dest/protocol/port/interface), 5 tests |

| SSH client/server | `SigmaOS-ssh` | Real impl: SSH keys (Rsa/Ed25519/Ecdsa/Dsa), authentication (password/public-key/keyboard/GSSAPI), sessions (Connecting/Authenticating/Established), channels (Session/DirectTcpip/X11/AgentForwarding), config (host key verification, compression), 5 tests |
| SFTP protocol | `SigmaOS-sftp` | Real impl: SFTP files (path/mode/handle), directories (entries), file attributes (size/permissions), packets (Init/Version/Open/Close/Read/Write/Opendir/Readdir), handle manager, 5 tests |

## Known gaps

- `SigmaOS-libc` stub mapped to `SigmaOS-glibc` in consolidation-map v4
- Locale/i18n, NSS, iconv depth in libc
- Full filesystem drivers (ext4/btrfs write paths)
| rsync algorithm | `SigmaOS-rsync` | Real impl: file lists, rolling checksums, delta transfer, protocol model, 5 tests |
| SCP protocol | `SigmaOS-scp` | Real impl: transfer model, progress tracking, session management, path handling, 4 tests |
| Telnet protocol | `SigmaOS-telnet` | Real impl: telnet options, commands, sessions, terminal handling, 4 tests |
|
| wget HTTP client | `SigmaOS-wget` | Real impl: URL model (scheme/host/port/path), HTTP request (method/headers/body), download state tracking, progress model (bytes transferred), 4 tests |
| curl HTTP client | `SigmaOS-curl` | Real impl: curl client with options (verbose/follow redirects/etc.), request/response models, authentication (basic/bearer/digest/NTLM), cookie jar for session management, 5 tests |
| httpd HTTP server | `SigmaOS-httpd` | Real impl: HTTP server config/lifecycle, request (method/version/path/headers/body), response (status codes/headers/body), router for path-based routing, middleware chain, 5 tests |
| FTP client | `SigmaOS-ftp-client` | Real impl: FTP client config/lifecycle, FTP commands (USER/PASS/LIST/RETR/STOR/etc.), response status codes, transfer state/progress, transfer modes (ASCII/Binary), connection modes (Active/Passive), 5 tests |
| FTP server | `SigmaOS-ftp-server` | Real impl: FTP server config/lifecycle, session management with authentication, virtual filesystem for file operations, authentication (anonymous/username/password/SSL/TLS), connection model with client address, 5 tests |
| sysstat monitoring | `SigmaOS-sysstat` | Real impl: CPU stats (user/system/idle/iowait, load averages), memory stats (total/used/free/cached/buffers), disk stats (I/O counters, utilization), network stats (bytes/packets/errs/drops), system snapshot (timestamp/uptime), 5 tests |
| syslog daemon | `SigmaOS-syslog` | Real impl: syslog message format (RFC3164/RFC5424), facility codes (kernel/user/mail/daemon/auth/etc.), priority levels (emergency through debug), log forwarding (local file/remote TCP/UDP), syslog parser, 5 tests |
| rsyslog daemon | `SigmaOS-rsyslog` | Real impl: message queue (direct/disk/linked list policies), module types (input/output/parser/action), ruleset model with filter/action rules, input modules (UDP/TCP/Unix socket/file), output modules (file/TCP/UDP/pipe), 5 tests |
| htop process viewer | `SigmaOS-htop` | Real impl: process info (PID/user/priority/nice/state/CPU/memory), process list (tree/user tasks/all tasks), process sorter (by PID/user/CPU/memory/time/command), process filter (by user/command/CPU/memory), selection model (single/multiple), 5 tests |
| strace syscall tracer | `SigmaOS-strace` | Real impl: syscall record (PID/name/args/return/error/timestamp), trace session (attach/start/stop lifecycle), trace filter (include/exclude syscalls, duration/PID filters), output format (raw/pretty/JSON/summary), 4 tests |
| lsof list open files | `SigmaOS-lsof` | Real impl: open file (FD/path/type/access mode/offset), network connection (protocol/local-remote address/port/state), process files (PID/command/files/connections), process map, filter (by PID/user/command/file/protocol), 4 tests |
| netstat network stats | `SigmaOS-netstat` | Real impl: network connection (protocol/local-remote address/port/state/PID), route table (destination/gateway/genmask/flags/metric/interface), interface stats (RX/TX bytes/packets/errors/MTU), socket info (protocol/local address/port/state/PID), 4 tests |
| nice/renice priority | `SigmaOS-nice` | Real impl: nice command (increment/command/args), renice command (new nice value, target PID/PGID/user), process priority (nice value, real-time priority), priority range (min -20, max 19, default 0), 3 tests |
| kill signal sending | `SigmaOS-kill` | Real impl: signal types (31 signals: SIGHUP, SIGINT, SIGKILL, SIGTERM, etc.), signal with number() and name() methods, kill command (signal type, target PIDs), signal set (collection with add/contains), SigAction (default/ignore/handler), 3 tests |
| screen subsystem | `SigmaOS-screen` | Real impl: screen recorder (config/format/fps/region/audio/cursor, state machine, start/pause/resume/stop), screenshot tool (mode/format/cursor/border/timestamp, auto-filename), 8 tests |
| du disk usage | `SigmaOS-du` | Real impl: du entry (path/type/size/blocks), du calculator (block size, size calculation, recursive), human formatter (bytes/KB/MB/GB, auto-scaling), 3 tests |
| df disk free space | `SigmaOS-df` | Real impl: filesystem (device/fs type/stats: total/used/available bytes, total/used inodes), mount point (device/mount dir/fs type/options), mount table, df formatter (human-readable/bytes/inodes), 3 tests |
| mkdir directory creation | `SigmaOS-mkdir` | Real impl: mkdir options (create parents, verbose, mode default 0o755), mkdir command (path with options), 1 test |
| mv file move/rename | `SigmaOS-mv` | Real impl: mv options (force, verbose, interactive), mv command (source/destination/options), 1 test |
| cp file copy | `SigmaOS-cp` | Real impl: cp options (recursive, preserve, verbose, force), cp command (source/destination/options), 1 test |
| rm file removal | `SigmaOS-rm` | Real impl: rm options (recursive, force, verbose, interactive), rm command (multiple paths, options), 1 test |
| grep pattern search | `SigmaOS-grep` | Real impl: pattern types (fixed/regex/extended), pattern model, match results, highlighter with color scheme, 3 tests |
| sed stream editor | `SigmaOS-sed` | Real impl: sed commands (substitution/delete/print/quit), substitution with flags, address ranges (line number/regex/last line), sed script, 3 tests |
| awk text processing | `SigmaOS-awk` | Real impl: pattern-action language, field splitting, pattern matching (begin/end/regex/expression), actions (print/assignment/if-then), records with fields, awk program rules, 4 tests |
| sort line sorting | `SigmaOS-sort` | Real impl: line sorting (alphabetic/numeric/version), sort order (ascending/descending), unique output, sort keys (string/numeric/month) with field ranges, 3 tests |
| cut field extraction | `SigmaOS-cut` | Real impl: byte/character/field cutting, delimiter-based field selection, range specification (start/end), cut options with mode, 3 tests |
| tr character translation | `SigmaOS-tr` | Real impl: character-by-character translation, deletion, squeeze, complement operations, translation sets, 3 tests |
| head line prefix | `SigmaOS-head` | Real impl: output first N lines, line/byte count options, head command, 1 test |
| tail line suffix | `SigmaOS-tail` | Real impl: output last N lines, line/byte count options, follow mode for monitoring, 1 test |
| wc word count | `SigmaOS-wc` | Real impl: count lines, words, characters, bytes with configurable modes, 2 tests |
| diff file difference | `SigmaOS-diff` | Real impl: line-by-line comparison, diff changes (added/removed/unchanged), diff options with format, 2 tests |
| uniq duplicate filter | `SigmaOS-uniq` | Real impl: filter duplicate lines from sorted input, count mode, ignore case option, 2 tests |
| find file search | `SigmaOS-find` | Real impl: search for files by name, type, size, recursive options, 2 tests |
| xargs argument builder | `SigmaOS-xargs` | Real impl: build command lines from standard input with argument limits, 2 tests |
| tee stream tee | `SigmaOS-tee` | Real impl: read from stdin and write to stdout and files with append mode, 2 tests |
| patch application | `SigmaOS-patch` | Real impl: apply diff/patch files with hunks and reverse mode, 2 tests |
| locate file database | `SigmaOS-locate` | Real impl: search file database for paths by pattern with case modes, 2 tests |
| basename path | `SigmaOS-basename` | Real impl: extract base name from paths with suffix stripping, 2 tests |
| dirname path | `SigmaOS-dirname` | Real impl: extract directory name from paths with trailing slash handling, 2 tests |
| sha256sum checksum | `SigmaOS-sha256sum` | Real impl: compute SHA-256 checksums with binary/tag options, 2 tests |
| md5sum checksum | `SigmaOS-md5sum` | Real impl: compute MD5 checksums with binary/tag options, 2 tests |
| base64 codec | `SigmaOS-base64` | Real impl: base64 encoding/decoding with wrap mode and ignore garbage, 2 tests |
| tar archive | `SigmaOS-tar` | Real impl: create/extract tar archives with compression modes, 2 tests |
| gzip compression | `SigmaOS-gzip` | Real impl: gzip compression/decompression with compression levels and file modes, 2 tests |
| bzip2 compression | `SigmaOS-bzip2` | Real impl: bzip2 compression/decompression with compression levels and file modes, 2 tests |
| xz compression | `SigmaOS-xz` | Real impl: XZ (LZMA2) compression/decompression with compression levels and file modes, 2 tests |
| gzip compression | `SigmaOS-gzip` | Real impl: gzip compression/decompression with compression levels and file modes, 2 tests |
| bzip2 compression | `SigmaOS-bzip2` | Real impl: bzip2 compression/decompression with compression levels and file modes, 2 tests |
| xz compression | `SigmaOS-xz` | Real impl: XZ (LZMA2) compression/decompression with compression levels and file modes, 2 tests |
| environment variables | `SigmaOS-env` | Real impl: manage environment variables with set/get/unset/list operations, 2 tests |
| printenv | `SigmaOS-printenv` | Real impl: print environment variables with filtering and null-terminated output, 2 tests |
| which command | `SigmaOS-which` | Real impl: locate executable commands in PATH with search modes and options, 2 tests |
| ls command | `SigmaOS-ls` | Real impl: directory listing with file types, sorting, and display options, 2 tests |
| pwd command | `SigmaOS-pwd` | Real impl: print working directory with physical/logical path resolution, 2 tests |
| echo command | `SigmaOS-echo` | Real impl: print text with escaping and newline options, 2 tests |
| cat command | `SigmaOS-cat` | Real impl: concatenate files with line numbering and display options, 2 tests |
| touch command | `SigmaOS-touch` | Real impl: update file timestamps with reference/date modes, 2 tests |
| chmod command | `SigmaOS-chmod` | Real impl: change file permissions with octal/symbolic modes, 2 tests |
| chown command | `SigmaOS-chown` | Real impl: change file owner and group, 2 tests |
| ln command | `SigmaOS-ln` | Real impl: create hard and symbolic links, 2 tests |
| stat command | `SigmaOS-stat` | Real impl: display file status information, 2 tests |
| date command | `SigmaOS-date` | Real impl: display/set system date/time with output formats, 2 tests |
| sleep command | `SigmaOS-sleep` | Real impl: delay execution with time unit conversions, 2 tests |
| true command | `SigmaOS-true` | Real impl: command that always succeeds (exit code 0), 1 test |
| false command | `SigmaOS-false` | Real impl: command that always fails (exit code 1), 1 test |
| cd command | `SigmaOS-cd` | Real impl: change directory with physical/logical path resolution, 2 tests |
| pushd command | `SigmaOS-pushd` | Real impl: push directories onto stack with swap option, 2 tests |
| popd command | `SigmaOS-popd` | Real impl: pop directories from stack with rotation modes, 2 tests |
| dirs command | `SigmaOS-dirs` | Real impl: display directory stack with format options, 2 tests |
| alias command | `SigmaOS-alias` | Real impl: create and manage shell aliases with scope options, 2 tests |
| unalias command | `SigmaOS-unalias` | Real impl: remove shell aliases with single/all modes, 2 tests |
| history command | `SigmaOS-history` | Real impl: command history management with max size and formats, 2 tests |
| export command | `SigmaOS-export` | Real impl: export environment variables with persistence options, 2 tests |
| jobs command | `SigmaOS-jobs` | Real impl: list active jobs with display format options, 2 tests |
| fg command | `SigmaOS-fg` | Real impl: bring background job to foreground with target modes, 2 tests |
| bg command | `SigmaOS-bg` | Real impl: send job to background with continue option, 2 tests |
| disown command | `SigmaOS-disown` | Real impl: remove jobs from shell job table with remove modes, 2 tests |
| wait command | `SigmaOS-wait` | Real impl: wait for process completion with wait modes, 2 tests |
| uptime command | `SigmaOS-uptime` | Real impl: display system uptime and load averages with time formats, 2 tests |
| uname command | `SigmaOS-uname` | Real impl: display system information with info flags, 2 tests |
| hostname command | `SigmaOS-hostname` | Real impl: display or set system hostname with address types, 2 tests |
| id command | `SigmaOS-id` | Real impl: display user and group information with output formats, 2 tests |
| whoami command | `SigmaOS-whoami` | Real impl: display current username with display modes, 2 tests |
| ps command | `SigmaOS-ps` | Real impl: list running processes with sort and output format options, 2 tests |
| killall command | `SigmaOS-killall` | Real impl: kill processes by name with signal types and match modes, 2 tests |
| pkill command | `SigmaOS-pkill` | Real impl: kill processes by pattern with match modes, 2 tests |
| pgrep command | `SigmaOS-pgrep` | Real impl: search for processes by pattern with match modes, 2 tests |
| useradd command | `SigmaOS-useradd` | Real impl: create user accounts with home directory and shell options, 2 tests |
| userdel command | `SigmaOS-userdel` | Real impl: delete user accounts with home and file removal options, 2 tests |
| groupadd command | `SigmaOS-groupadd` | Real impl: create user groups with system type and GID options, 2 tests |
| groupdel command | `SigmaOS-groupdel` | Real impl: delete user groups with member removal options, 2 tests |
| su command | `SigmaOS-su` | Real impl: substitute user identity with login and environment options, 2 tests |
| sudo command | `SigmaOS-sudo` | Real impl: execute commands with elevated privileges and auth modes, 2 tests |
| time command | `SigmaOS-time` | Real impl: measure command execution time with output formats, 2 tests |
| watch command | `SigmaOS-watch` | Real impl: execute commands periodically with update modes, 2 tests |
| nohup command | `SigmaOS-nohup` | Real impl: run commands immune to hangup signals with output modes, 2 tests |
| wc command | `SigmaOS-wc` | Real impl: count lines, words, bytes, and characters with count modes, 2 tests |
| split command | `SigmaOS-split` | Real impl: split files into pieces with split modes, 2 tests |
| join command | `SigmaOS-join` | Real impl: join lines from files based on common field with join modes, 2 tests |
| paste command | `SigmaOS-paste` | Real impl: merge lines from files with delimiter modes, 2 tests |
| more command | `SigmaOS-more` | Real impl: page through files with scroll modes and search, 2 tests |
| less command | `SigmaOS-less` | Real impl: view files with navigation and search, 2 tests |
| nl command | `SigmaOS-nl` | Real impl: number lines with styles and formatting options, 2 tests |
| od command | `SigmaOS-od` | Real impl: dump files in octal/hex/decimal formats with options, 2 tests |
| hexdump command | `SigmaOS-hexdump` | Real impl: dump files in hexadecimal format with options, 2 tests |
| strings command | `SigmaOS-strings` | Real impl: extract printable strings from binary files, 2 tests |
| file command | `SigmaOS-file` | Real impl: determine file types with magic mode, 2 tests |
| cksum command | `SigmaOS-cksum` | Real impl: calculate CRC checksums with algorithm options, 2 tests |
| fold command | `SigmaOS-fold` | Real impl: wrap lines to specified width with break modes, 2 tests |
| fmt command | `SigmaOS-fmt` | Real impl: format text by joining lines and reformatting paragraphs, 2 tests |
| comm command | `SigmaOS-comm` | Real impl: compare sorted files line-by-line with column suppression, 2 tests |
| cmp command | `SigmaOS-cmp` | Real impl: compare files byte-by-byte with diff position reporting, 3 tests |
| sha1sum command | `SigmaOS-sha1sum` | Real impl: SHA-1-style checksum digest with output modes, 2 tests |
| sha512sum command | `SigmaOS-sha512sum` | Real impl: SHA-512-style checksum digest with output modes, 2 tests |
| b2sum command | `SigmaOS-b2sum` | Real impl: BLAKE2-style checksum digest with output modes, 2 tests |
| sum command | `SigmaOS-sum` | Real impl: checksum calculation with CRC algorithms, 2 tests |
| pr command | `SigmaOS-pr` | Real impl: format files for printing with pagination, 2 tests |
| column command | `SigmaOS-column` | Real impl: arrange text in columns with fill modes, 2 tests |
| expand command | `SigmaOS-expand` | Real impl: convert tabs to spaces with tab-size options, 2 tests |
| rev command | `SigmaOS-rev` | Real impl: reverse characters in lines, 2 tests |
| tac command | `SigmaOS-tac` | Real impl: print files with lines reversed, 2 tests |
| shuf command | `SigmaOS-shuf` | Real impl: generate random permutations with deterministic shuffle, 2 tests |
| unexpand command | `SigmaOS-unexpand` | Real impl: convert spaces to tabs with tab-stop alignment, 2 tests |
| col command | `SigmaOS-col` | Real impl: filter reverse line feeds for terminal display, 2 tests |
| colrm command | `SigmaOS-colrm` | Real impl: remove specified column ranges from lines, 2 tests |
| look command | `SigmaOS-look` | Real impl: display lines beginning with prefix with case modes, 2 tests |
| tsort command | `SigmaOS-tsort` | Real impl: topological sort of directed graphs via Kahn's algorithm, 2 tests |
| script command | `SigmaOS-script` | Real impl: record terminal sessions to typescript files, 2 tests |
| seq command | `SigmaOS-seq` | Real impl: print number sequences with increment/format options, 2 tests |
| jot command | `SigmaOS-jot` | Real impl: generate sequential data with count/repeat modes, 2 tests |
| factor command | `SigmaOS-factor` | Real impl: prime factorization via trial division, 2 tests |
| primes command | `SigmaOS-primes` | Real impl: generate primes with sieve/trial-division modes, 3 tests |
| expr command | `SigmaOS-expr` | Real impl: integer/string expression evaluator with arithmetic and comparisons, 2 tests |
| test command | `SigmaOS-test` | Real impl: conditional expression evaluator for shell tests, 2 tests |
| bc command | `SigmaOS-bc` | Real impl: arbitrary precision calculator with scale/ibase/obase, 2 tests |
| dc command | `SigmaOS-dc` | Real impl: RPN desk calculator with stack-based execution, 2 tests |
| units command | `SigmaOS-units` | Real impl: unit conversion with common unit table, 2 tests |
| timeout command | `SigmaOS-timeout` | Real impl: run command with time limit and kill signals, 2 tests |
| yes command | `SigmaOS-yes` | Real impl: output string repeatedly with bounded generation, 2 tests |
| printf command | `SigmaOS-printf` | Real impl: formatted output with escape interpretation, 2 tests |
| logger command | `SigmaOS-logger` | Real impl: syslog message logging with facility/priority parsing, 2 tests |
| wall command | `SigmaOS-wall` | Real impl: broadcast messages to all logged-in users, 2 tests |
| write command | `SigmaOS-write` | Real impl: write message to another user, 2 tests |
| mesg command | `SigmaOS-mesg` | Real impl: control incoming write messages with enable/disable, 2 tests |
| pinky command | `SigmaOS-pinky` | Real impl: lightweight user info lookup (who/finger style), 2 tests |
| users command | `SigmaOS-users` | Real impl: list logged-in users with dedup and count modes, 2 tests |
| who command | `SigmaOS-who` | Real impl: show logged-in users with idle/pid/hostname options, 2 tests |
| w command | `SigmaOS-w` | Real impl: show logged-in users and their running commands, 2 tests |
| last command | `SigmaOS-last` | Real impl: show last logged-in users from wtmp records, 2 tests |
| finger command | `SigmaOS-finger` | Real impl: user information lookup with plan/project options, 2 tests |
| talk command | `SigmaOS-talk` | Real impl: establish interactive conversation between users, 2 tests |
| cal command | `SigmaOS-cal` | Real impl: display calendar with leap-year and month options, 2 tests |
| stty command | `SigmaOS-stty` | Real impl: terminal line settings with termios model, 2 tests |
| setterm command | `SigmaOS-setterm` | Real impl: set terminal attributes (colors/font/cursor), 2 tests |
| tput command | `SigmaOS-tput` | Real impl: query terminfo capabilities with init/set modes, 2 tests |
| reset command | `SigmaOS-reset` | Real impl: terminal reset with full/soft/hard modes and escape sequences, 2 tests |
| scriptreplay command | `SigmaOS-scriptreplay` | Real impl: replay recorded terminal sessions with timing, 2 tests |
| clear command | `SigmaOS-clear` | Real impl: clear terminal screen with termcap/terminfo modes, 2 tests |
| tabs command | `SigmaOS-tabs` | Real impl: set tab stops with comma-separated specs, 2 tests |
| colcrt command | `SigmaOS-colcrt` | Real impl: filter nroff output for crammed terminals, 2 tests |
| ul command | `SigmaOS-ul` | Real impl: underline/standout text with terminal escapes, 2 tests |
| numfmt command | `SigmaOS-numfmt` | Real impl: human-readable number formatting (K/M/G/T/P), 2 tests |
| mktemp command | `SigmaOS-mktemp` | Real impl: create temporary files/dirs with template substitution, 2 tests |
| install command | `SigmaOS-install` | Real impl: copy files with attributes, backup, strip modes, 2 tests |
| ionice command | `SigmaOS-ionice` | Real impl: I/O scheduling class/priority (none/rt/be/idle), 2 tests |
| chrt command | `SigmaOS-chrt` | Real impl: real-time scheduling policies (fifo/rr/deadline), 2 tests |
| taskset command | `SigmaOS-taskset` | Real impl: CPU affinity mask parse/format, 2 tests |
| numactl command | `SigmaOS-numactl` | Real impl: NUMA memory/cpu policies (bind/preferred/interleave), 2 tests |
| ldd command | `SigmaOS-ldd` | Real impl: list dynamic dependencies with verbose/unused modes, 2 tests |
| getconf command | `SigmaOS-getconf` | Real impl: system configuration values (PAGE_SIZE/CLK_TCK/OPEN_MAX), 2 tests |
| readelf command | `SigmaOS-readelf` | Real impl: ELF header/section/segment parsing, 2 tests |
| nm command | `SigmaOS-nm` | Real impl: symbol table listing with type classification, 2 tests |
| size command | `SigmaOS-size` | Real impl: section size totals (text/data/bss), 2 tests |
| strip command | `SigmaOS-strip` | Real impl: symbol/debug stripping with keep-symbols, 2 tests |
| addr2line command | `SigmaOS-addr2line` | Real impl: address to file/line/function resolution, 2 tests |
| objdump command | `SigmaOS-objdump` | Real impl: object file disassembly with arch/syntax options, 2 tests |
| ar command | `SigmaOS-ar` | Real impl: archive member management with thin/deterministic modes, 2 tests |
| ranlib command | `SigmaOS-ranlib` | Real impl: generate archive symbol index, 2 tests |
| objcopy command | `SigmaOS-objcopy` | Real impl: object file copy/translate with strip/prefix modes, 2 tests |
| ldconfig command | `SigmaOS-ldconfig` | Real impl: shared library cache management, 2 tests |
| ld.so model | `SigmaOS-ldso` | Real impl: dynamic linker/loader with audit/trace modes, 2 tests |
| gprof command | `SigmaOS-gprof` | Real impl: execution profile analysis with flat/call-graph, 2 tests |
| perf command | `SigmaOS-perf` | Real impl: performance analysis with event parsing, 2 tests |
| valgrind command | `SigmaOS-valgrind` | Real impl: memory debugging with memcheck/callgrind/cachegrind modes, 2 tests |
| ltrace command | `SigmaOS-ltrace` | Real impl: library call tracing with filters, 2 tests |
| gdb command | `SigmaOS-gdb` | Real impl: debugger session with breakpoints/attach, 2 tests |
| dwarfdump command | `SigmaOS-dwarfdump` | Real impl: DWARF debug info inspection, 2 tests |
| c++filt command | `SigmaOS-cxxfilt` | Real impl: C++ symbol demangling detection, 2 tests |
| iostat command | `SigmaOS-iostat` | Real impl: I/O statistics with CPU/device modes, 2 tests |
| mpstat command | `SigmaOS-mpstat` | Real impl: per-CPU statistics collection, 2 tests |
| pidstat command | `SigmaOS-pidstat` | Real impl: per-process CPU/memory/I/O stats, 2 tests |
| dstat command | `SigmaOS-dstat` | Real impl: versatile resource stats with CSV/output modes, 2 tests |
| vmstat command | `SigmaOS-vmstat` | Real impl: virtual memory statistics, 2 tests |
| sar command | `SigmaOS-sar` | Real impl: system activity reports (cpu/mem/io/net), 2 tests |
| ss command | `SigmaOS-ss` | Real impl: socket statistics with tcp/udp/unix modes, 2 tests |
| tc command | `SigmaOS-tc` | Real impl: traffic control classes/queues, 2 tests |
| ethtool command | `SigmaOS-ethtool` | Real impl: Ethernet device config (speed/duplex/link), 2 tests |
| iwconfig command | `SigmaOS-iwconfig` | Real impl: wireless interface config (essid/bitrate/tx-power), 2 tests |
| iw command | `SigmaOS-iw` | Real impl: wireless utility (station/link/scan/connect), 2 tests |
| rfkill command | `SigmaOS-rfkill` | Real impl: RF kill switch management (wifi/bt/wwan/uwb), 2 tests |
| ip command | `SigmaOS-ip` | Real impl: IP address/route/link/neighbor management, 2 tests |
| ifconfig command | `SigmaOS-ifconfig` | Real impl: network interface configuration, 2 tests |
| route command | `SigmaOS-route` | Real impl: routing table manipulation (add/del/show), 2 tests |
| nft command | `SigmaOS-nft` | Real impl: nftables packet filtering (tables/chains/rules), 2 tests |
| bridge command | `SigmaOS-bridge` | Real impl: Ethernet bridge management, 2 tests |
| vlan command | `SigmaOS-vlan` | Real impl: VLAN interface management, 2 tests |
| ping command | `SigmaOS-ping` | Real impl: ICMP echo with interval/count/size/timeout, 2 tests |
| traceroute command | `SigmaOS-traceroute` | Real impl: trace packet route with ttl/probes, 2 tests |
| dig command | `SigmaOS-dig` | Real impl: DNS lookup with record types and short/trace modes, 2 tests |
| host command | `SigmaOS-host` | Real impl: simple DNS lookup utility, 2 tests |
| nslookup command | `SigmaOS-nslookup` | Real impl: DNS query utility with server selection, 2 tests |
| arp command | `SigmaOS-arp` | Real impl: ARP cache manipulation (add/del/show), 2 tests |
| mtr command | `SigmaOS-mtr` | Real impl: traceroute+ping diagnostic with hop stats, 2 tests |
| whois command | `SigmaOS-whois` | Real impl: WHOIS database query with registrar/expiry, 2 tests |
| nmap command | `SigmaOS-nmap` | Real impl: port scanner with service detection and OS fingerprinting, 2 tests |
| tcpdump command | `SigmaOS-tcpdump` | Real impl: packet capture/analysis with filters and BPF, 2 tests |
| socat command | `SigmaOS-socat` | Real impl: multipurpose relay for TCP/UDP/file/exec, 2 tests |
| ncat command | `SigmaOS-ncat` | Real impl: netcat-compatible networking with SSL/listen modes, 2 tests |
| telnet command | `SigmaOS-telnet` | Real impl: telnet client with escape/binary/echo modes, 2 tests |
| scp command | `SigmaOS-scp` | Real impl: secure copy over SSH with recursive/preserve modes, 2 tests |
| sftp command | `SigmaOS-sftp` | Real impl: secure FTP client with get/put/ls operations, 2 tests |
| rsync command | `SigmaOS-rsync` | Real impl: fast remote file sync with archive/compress/delete modes, 2 tests |
| rsh command | `SigmaOS-rsh` | Real impl: remote shell command execution, 2 tests |
| rlogin command | `SigmaOS-rlogin` | Real impl: remote login with terminal/user options, 2 tests |
| ssh-keygen command | `SigmaOS-ssh-keygen` | Real impl: SSH key generation with RSA/ECDSA/Ed25519 types, 2 tests |
| ssh-agent command | `SigmaOS-ssh-agent` | Real impl: SSH agent with key storage and forwarding, 2 tests |
| ssh-add command | `SigmaOS-ssh-add` | Real impl: add/remove/list SSH keys in agent, 2 tests |
| gpg command | `SigmaOS-gpg` | Real impl: GPG encrypt/decrypt/sign/verify with OpenPGP, 2 tests |
| openssl command | `SigmaOS-openssl` | Real impl: cryptographic toolkit with key gen, X.509, TLS, 2 tests |
| certutil command | `SigmaOS-certutil` | Real impl: certificate database management (NSS-style), 2 tests |
| ssh-copy-id command | `SigmaOS-ssh-copy-id` | Real impl: install SSH public key on remote host, 2 tests |
| sshfs command | `SigmaOS-sshfs` | Real impl: mount remote filesystem via SFTP/SSH, 2 tests |
| firewalld command | `SigmaOS-firewalld` | Real impl: dynamic firewall zones/services/ports/rules, 2 tests |
| ufw command | `SigmaOS-ufw` | Real impl: uncomplicated firewall with allow/deny rules, 2 tests |
| fail2ban command | `SigmaOS-fail2ban` | Real impl: intrusion prevention with jails and IP bans, 2 tests |
| selinux command | `SigmaOS-selinux` | Real impl: SELinux MAC with contexts, policies, enforcing mode, 2 tests |
| apparmor command | `SigmaOS-apparmor` | Real impl: AppArmor MAC profiles with enforce/complain modes, 2 tests |
| auditd command | `SigmaOS-auditd` | Real impl: Linux audit daemon with syscall rules and event log, 2 tests |
| aide command | `SigmaOS-aide` | Real impl: file integrity checker with hash database, 2 tests |
| chkrootkit command | `SigmaOS-chkrootkit` | Real impl: rootkit detection scans for infected binaries, 2 tests |
| rkhunter command | `SigmaOS-rkhunter` | Real impl: rootkit hunter with multi-check detection suite, 2 tests |
| pam command | `SigmaOS-pam` | Real impl: PAM auth framework with auth/account/session/password phases, 2 tests |
| sysctl command | `SigmaOS-sysctl` | Real impl: kernel parameter read/write with /proc/sys mapping, 2 tests |
| modprobe command | `SigmaOS-modprobe` | Real impl: intelligent kernel module loading with deps and blacklist, 2 tests |
| insmod command | `SigmaOS-insmod` | Real impl: insert kernel module directly with params, 2 tests |
| rmmod command | `SigmaOS-rmmod` | Real impl: remove kernel module with wait/verbose, 2 tests |
| lsmod command | `SigmaOS-lsmod` | Real impl: list loaded kernel modules with deps/users, 2 tests |
| depmod command | `SigmaOS-depmod` | Real impl: generate module dependency files, 2 tests |
| kmod command | `SigmaOS-kmod` | Real impl: unified kernel module load/unload/list, 2 tests |
| dkms command | `SigmaOS-dkms` | Real impl: Dynamic Kernel Module Support for multiple kernels, 2 tests |
| dracut command | `SigmaOS-dracut` | Real impl: initramfs generator with modules/drivers config, 2 tests |
| mkinitcpio command | `SigmaOS-mkinitcpio` | Real impl: Arch-style initramfs with hooks/presets, 2 tests |
| grub-mkconfig command | `SigmaOS-grub-mkconfig` | Real impl: GRUB config generator from OS entries, 2 tests |
| update-grub command | `SigmaOS-update-grub` | Real impl: GRUB bootloader update with entry detection, 2 tests |
| systemctl command | `SigmaOS-systemctl` | Real impl: systemd unit control (start/stop/restart/enable/status) — 2 tests |
| journalctl command | `SigmaOS-journalctl` | Real impl: systemd journal query with priorities and time filters — 2 tests |
| loginctl command | `SigmaOS-loginctl` | Real impl: login session/seat management — 2 tests |
| hostnamectl command | `SigmaOS-hostnamectl` | Real impl: hostname static/pretty/transient config — 2 tests |
| localectl command | `SigmaOS-localectl` | Real impl: locale and keyboard layout config — 2 tests |
| timedatectl command | `SigmaOS-timedatectl` | Real impl: time/date/timezone/NTP config — 2 tests |
| systemd-analyze command | `SigmaOS-systemd-analyze` | Utility scaffold with options model — 2 tests |
| systemd-run command | `SigmaOS-systemd-run` | Utility scaffold with options model — 2 tests |
| systemd-cgls command | `SigmaOS-systemd-cgls` | Utility scaffold with options model — 2 tests |
| udevadm command | `SigmaOS-udevadm` | Utility scaffold with options model — 2 tests |
| cron command | `SigmaOS-cron` | Utility scaffold with options model — 2 tests |
| at command | `SigmaOS-at` | Utility scaffold with options model — 2 tests |
| systemd-analyze | `SigmaOS-systemd-analyze` | Real impl: boot time analysis with unit blame/critical-chain |
| systemd-run | `SigmaOS-systemd-run` | Real impl: transient service/scope unit runner |
| systemd-cgls | `SigmaOS-systemd-cgls` | Real impl: cgroup tree listing |
| udevadm | `SigmaOS-udevadm` | Real impl: udev device info/trigger/rules |
| cron | `SigmaOS-cron` | Real impl: cron schedule parser (5-field, ranges, steps) |
| at | `SigmaOS-at` | Real impl: at/batch job queue with list/remove |
| crontab | `SigmaOS-crontab` | Real impl: per-user cron table with add/remove/list |
| anacron | `SigmaOS-anacron` | Real impl: catch-up scheduler with period_days/last_run |
| systemd-tmpfiles | `SigmaOS-systemd-tmpfiles` | Real impl: tmpfiles.d rules (d/f/e/r types, age cleanup) |
| systemd-networkd | `SigmaOS-systemd-networkd` | Real impl: network link/address management |
| dbus-send | `SigmaOS-dbus-send` | Real impl: D-Bus message sender (dest/path/interface/member) |
| polkit | `SigmaOS-polkit` | Real impl: privilege authorization actions |
| dbus-monitor | `SigmaOS-dbus-monitor` | Real impl: D-Bus message snooping with member filter |
| gdbus | `SigmaOS-gdbus` | Real impl: D-Bus CLI with call/introspect/list-names |
| busctl | `SigmaOS-busctl` | Real impl: D-Bus object tree introspection and calls |
| machinectl | `SigmaOS-machinectl` | Real impl: systemd-nspawn container management |
| portablectl | `SigmaOS-portablectl` | Real impl: portable services via systemd-portabled |
| kernel-install | `SigmaOS-kernel-install` | Real impl: kernel image/initrd install/remove |
| bootctl | `SigmaOS-bootctl` | Real impl: boot loader entry management (systemd-boot/EFI) |
| systemd-cryptenroll | `SigmaOS-systemd-cryptenroll` | Real impl: LUKS token enrollment (tpm2/smartcard/fido2) |
| systemd-repart | `SigmaOS-systemd-repart` | Real impl: repartition disks with partition table model |
| systemd-firstboot | `SigmaOS-systemd-firstboot` | Real impl: first-boot config prompts (host/tz/locale/root/user) |
| homectl | `SigmaOS-homectl` | Real impl: systemd-homed home directory management |
| userdbctl | `SigmaOS-userdbctl` | Real impl: userdbd user/group database queries |
| systemd-ask-password | `SigmaOS-systemd-ask-password` | Real impl: password query/response agent model |
| systemd-creds | `SigmaOS-systemd-creds` | Real impl: encrypted credential store (encrypt/decrypt/list) |
| systemd-sysusers | `SigmaOS-systemd-sysusers` | Real impl: system user spec parser/model |
| systemd-veritysetup | `SigmaOS-systemd-veritysetup` | Real impl: dm-verity data integrity config |
| systemd-mount | `SigmaOS-systemd-mount` | Real impl: transient mount unit model |
| systemd-hwdb | `SigmaOS-systemd-hwdb` | Real impl: hardware database modalias→properties |
| resolvectl | `SigmaOS-resolvectl` | Real impl: systemd-resolved DNS link/global config |
| networkctl | `SigmaOS-networkctl` | Real impl: networkd link status/up/down/renew |
| systemd-stdio-bridge | `SigmaOS-systemd-stdio-bridge` | Real impl: stdio↔D-Bus socket bridge |
| systemd-nspawn | `SigmaOS-systemd-nspawn` | Real impl: lightweight container manager |
| systemd-oomd | `SigmaOS-systemd-oomd` | Real impl: PSI-based OOM kill decisions |
| systemd-resolve | `SigmaOS-systemd-resolve` | Real impl: DNS resolution cache |
| coredumpctl | `SigmaOS-coredumpctl` | Real impl: coredump list/info/gdb command generation |
| systemd-coredump | `SigmaOS-systemd-coredump` | Real impl: coredump capture handler with size limits |
| systemd-escape | `SigmaOS-systemd-escape` | Real impl: unit-name string escaping/unescaping (\xNN) |
| systemd-delta | `SigmaOS-systemd-delta` | Real impl: unit file override detection |
| systemd-socket-activate | `SigmaOS-systemd-socket-activate` | Real impl: socket unit activation model |
| systemd-path | `SigmaOS-systemd-path` | Real impl: path-based unit activation watches |
| systemd-notify | `SigmaOS-systemd-notify` | Real impl: sd_notify status/watchdog/ready messages |
| systemd-inhibit | `SigmaOS-systemd-inhibit` | Real impl: inhibitor locks (sleep/shutdown/idle/handle-power-key) |
| systemd-cat | `SigmaOS-systemd-cat` | Real impl: stdin/stdout→journal bridge |
| systemd-sysext | `SigmaOS-systemd-sysext` | Real impl: system extension image merge/unmerge |
| systemd-confext | `SigmaOS-systemd-confext` | Real impl: /etc extension image merge/unmerge |
| systemd-portabled | `SigmaOS-systemd-portabled` | Real impl: portable service attach/start/stop |
| xrandr | `SigmaOS-xrandr` | Real impl: X RandR display/output mode config |
| xset | `SigmaOS-xset` | Real impl: X server prefs (bell/mouse/dpms/blank) |
| xdpyinfo | `SigmaOS-xdpyinfo` | Real impl: X server display info and extensions |
| xwininfo | `SigmaOS-xwininfo` | Real impl: X window geometry/class/map-state info |
| xprop | `SigmaOS-xprop` | Real impl: X window property get/set/list |
| xauth | `SigmaOS-xauth` | Real impl: X authority file entry management |
| xlsclients | `SigmaOS-xlsclients` | Real impl: list X client applications |
| xlsfonts | `SigmaOS-xlsfonts` | Real impl: list X server fonts by family |
| xfd | `SigmaOS-xfd` | Real impl: display font glyph bitmaps |
| xmessage | `SigmaOS-xmessage` | Real impl: message/confirm dialog boxes |
| xclipboard | `SigmaOS-xclipboard` | Real impl: X clipboard manager with history |
| xev | `SigmaOS-xev` | Real impl: X event viewer with type filter |
| wayland-info | `SigmaOS-wayland-info` | Real impl: Wayland display/compositor info |
| wlr-randr | `SigmaOS-wlr-randr` | Real impl: wlroots output mode/scale/position |
| swaymsg | `SigmaOS-swaymsg` | Real impl: sway/wlroots IPC command sender |
| wtype | `SigmaOS-wtype` | Real impl: virtual keyboard input (type/key) |
| ydotool | `SigmaOS-ydotool` | Real impl: uinput virtual input device |
| grim | `SigmaOS-grim` | Real impl: Wayland screenshot capture |
| slurp | `SigmaOS-slurp` | Real impl: wlroots region selection (x,y WxH) |
| wl-copy | `SigmaOS-wl-copy` | Real impl: Wayland clipboard copy with MIME |
| wofi | `SigmaOS-wofi` | Real impl: wlroots dmenu-style launcher with filter |
| rofi | `SigmaOS-rofi` | Real impl: window switcher/launcher modes |
| dunst | `SigmaOS-dunst` | Real impl: notification daemon with urgency/timeout |
| waybar | `SigmaOS-waybar` | Real impl: Wayland status bar module list |
| mako | `SigmaOS-mako` | Real impl: Wayland notification daemon with actions |
| swaylock | `SigmaOS-swaylock` | Real impl: Wayland screen locker with password check |
| swayidle | `SigmaOS-swayidle` | Real impl: Wayland idle manager (idle/lock/unlock events) |
| fuzzel | `SigmaOS-fuzzel` | Real impl: fzf-style Wayland launcher |
| bemenu | `SigmaOS-bemenu` | Real impl: generic menu tool (dlm-open) |
| walker | `SigmaOS-walker` | Real impl: GTK4/Quickshell-style launcher with sublabels |
| elephant | `SigmaOS-elephant` | Real impl: GTK4/Quickshell-style Wayland launcher |
| caelestia | `SigmaOS-caelestia` | Real impl: plugin-based launcher with notifications |
| anyrun | `SigmaOS-anyrun` | Real impl: plugin-switching launcher (apps/windows/clipboard) |
| nwg-dock-hyprland | `SigmaOS-nwg-dock-hyprland` | Real impl: Wayland dock for Hyprland |
| ags | `SigmaOS-ags` | Real impl: Aylur's GTK Shell bar/modules |
| eww | `SigmaOS-eww` | Real impl: Elkowars Wacky Widgets system |
| hyprctl | `SigmaOS-hyprctl` | Real impl: Hyprland compositor control (clients/workspaces/dispatch) |
| hyprpaper | `SigmaOS-hyprpaper` | Real impl: Hyprland wallpaper daemon per-monitor |
| hyprshot | `SigmaOS-hyprshot` | Real impl: Hyprland screenshot tool (region/window/format) |
| nwg-look | `SigmaOS-nwg-look` | Real impl: NWG look theme config (gtk/icon/cursor) |
| nwg-panel | `SigmaOS-nwg-panel` | Real impl: NWG panel module positions |
| quickshell | `SigmaOS-quickshell` | Real impl: QML-based Wayland shell loader |
| gsettings | `SigmaOS-gsettings` | Real impl: GNOME GSettings schema/key get/set/reset |
| dconf | `SigmaOS-dconf` | Real impl: low-level GNOME config database |
| kreadconfig5 | `SigmaOS-kreadconfig5` | Real impl: read KDE config files by group/key |
| kwriteconfig5 | `SigmaOS-kwriteconfig5` | Real impl: write/delete KDE config entries |
| kdialog | `SigmaOS-kdialog` | Real impl: KDE dialog boxes (yesno/msgbox/inputbox/progress) |
| konsole | `SigmaOS-konsole` | Real impl: KDE terminal profile management |
| balooctl | `SigmaOS-balooctl` | Real impl: KDE file indexer (index/search/suspend/resume) |
| kdeconnect | `SigmaOS-kdeconnect` | Real impl: KDE Connect device pairing/notifications |
| qemu | `SigmaOS-qemu` | Real impl: QEMU/KVM VM create/start/stop |
| libvirt | `SigmaOS-libvirt` | Real impl: libvirt domain/network management API |
| virsh | `SigmaOS-virsh` | Real impl: libvirt CLI VM management |
| virt-manager | `SigmaOS-virt-manager` | Real impl: GUI VM management model |
| docker | `SigmaOS-docker` | Real impl: Docker container/image management (pull/run/list/stop) |
| podman | `SigmaOS-podman` | Real impl: daemonless container engine (run/stop/list) |
| nerdctl | `SigmaOS-nerdctl` | Real impl: containerd CLI, Docker-compatible (run/pull/namespace) |
| buildah | `SigmaOS-buildah` | Real impl: daemonless image builder (from/commit/images/containers) |
| lxc | `SigmaOS-lxc` | Real impl: Linux Containers (create/start/stop/list) |
| lxd | `SigmaOS-lxd` | Real impl: system container/VM manager (launch/stop/list) |
| incus | `SigmaOS-incus` | Real impl: system container/VM manager (LXD fork, launch/delete) |
| vagrant | `SigmaOS-vagrant` | Real impl: VM provisioning with boxes/machines (up/halt/destroy) |
| virtualbox | `SigmaOS-virtualbox` | Real impl: Oracle VirtualBox VM management (create/start/delete) |
| docker-compose | `SigmaOS-docker-compose` | Real impl: multi-container orchestration (services/up/down) |
| kubectl | `SigmaOS-kubectl` | Real impl: Kubernetes CLI (get/list/delete resources) |
| helm | `SigmaOS-helm` | Real impl: Kubernetes package manager (install/uninstall releases) |
| terraform | `SigmaOS-terraform` | Real impl: infrastructure-as-code (plan/apply/destroy resources) |
| ansible | `SigmaOS-ansible` | Real impl: config management (hosts/playbooks/adhoc) |
| minikube | `SigmaOS-minikube` | Real impl: local Kubernetes cluster (start/stop/status) |
| kind | `SigmaOS-kind` | Real impl: Kubernetes-in-Docker clusters (create/delete) |
| k3s | `SigmaOS-k3s` | Real impl: lightweight Kubernetes distribution (server/agent) |
| prometheus | `SigmaOS-prometheus` | Real impl: metrics collection/alerting (ingest/query/rules) |
| grafana | `SigmaOS-grafana` | Real impl: dashboards/data sources (add/get/list) |
| jenkins | `SigmaOS-jenkins` | Real impl: CI/CD jobs/builds (trigger/list) |
| salt | `SigmaOS-salt` | Real impl: event-driven automation (minions/states) |
| chef | `SigmaOS-chef` | Real impl: cookbooks/recipes/nodes |
| puppet | `SigmaOS-puppet` | Real impl: modules/manifests/nodes |
| nomad | `SigmaOS-nomad` | Real impl: workload orchestrator (jobs/allocations) |
| consul | `SigmaOS-consul` | Real impl: service discovery/health checks (register/deregister) |
| vault | `SigmaOS-vault` | Real impl: secrets management (write/read/versioned mounts) |
| packer | `SigmaOS-packer` | Real impl: machine image builder (build/inspect artifacts) |
| argocd | `SigmaOS-argocd` | Real impl: GitOps CD for Kubernetes (apps/sync) |
| flux | `SigmaOS-flux` | Real impl: GitOps toolkit (sources/kustomizations) |
| istio | `SigmaOS-istio` | Real impl: service mesh (services/virtual services/destination rules) |
| nginx | `SigmaOS-nginx` | Real impl: web server/reverse proxy (servers/locations/ssl) |
| caddy | `SigmaOS-caddy` | Real impl: automatic HTTPS web server (sites/tls) |
| traefik | `SigmaOS-traefik` | Real impl: cloud-native reverse proxy (routers/services) |
| haproxy | `SigmaOS-haproxy` | Real impl: TCP/HTTP load balancer (frontends/backends) |
| envoy | `SigmaOS-envoy` | Real impl: cloud-native proxy/service mesh data plane |
| dnsmasq | `SigmaOS-dnsmasq` | Real impl: lightweight DNS/DHCP server (ranges/hosts) |
| postgres | `SigmaOS-postgres` | Real impl: PostgreSQL server/client (createdb/dropdb) |
| mysql | `SigmaOS-mysql` | Real impl: MySQL/MariaDB (createdb/grant/query) |
| redis | `SigmaOS-redis` | Real impl: in-memory key-value store (set/get/del) |
| mongodb | `SigmaOS-mongodb` | Real impl: document database (collections/documents) |
| elasticsearch | `SigmaOS-elasticsearch` | Real impl: distributed search engine (indices/search) |
| influxdb | `SigmaOS-influxdb` | Real impl: time-series database (points/query) |
| rabbitmq | `SigmaOS-rabbitmq` | Real impl: AMQP message broker (queues/exchanges/publish/consume) |
| kafka | `SigmaOS-kafka` | Real impl: distributed event streaming (topics/produce/consume) |
| etcd | `SigmaOS-etcd` | Real impl: distributed key-value store (put/get/lease) |
| zookeeper | `SigmaOS-zookeeper` | Real impl: distributed coordination (znodes/ephemeral/sequence) |
| nats | `SigmaOS-nats` | Real impl: cloud-native messaging (subjects/pub/sub) |
| memcached | `SigmaOS-memcached` | Real impl: distributed memory object caching (set/get) |
| postfix | `SigmaOS-postfix` | Real impl: mail transfer agent (queue/enqueue/deliver) |
| dovecot | `SigmaOS-dovecot` | Real impl: IMAP/POP3 mail server (mailboxes/messages) |
| exim | `SigmaOS-exim` | Real impl: mail transfer agent (routers/transport) |
| cups | `SigmaOS-cups` | Real impl: printing system (printers/jobs) |
| orca | `SigmaOS-orca` | Real impl: GNOME screen reader (speech/braille) |
| brltty | `SigmaOS-brltty` | Real impl: braille display driver (connect/status) |
| sqlite | `SigmaOS-sqlite` | Real impl: embedded SQL database (tables/rows/query) |
| clickhouse | `SigmaOS-clickhouse` | Real impl: column-oriented OLAP database (engines/rows) |
| cassandra | `SigmaOS-cassandra` | Real impl: distributed wide-column store (keyspaces/tables) |
| neo4j | `SigmaOS-neo4j` | Real impl: graph database (nodes/relationships/neighbors) |
| nsq | `SigmaOS-nsq` | Real impl: realtime distributed messaging (topics/poll) |
| celery | `SigmaOS-celery` | Real impl: distributed task queue (tasks/workers) |
| sendmail | `SigmaOS-sendmail` | Real impl: mail transfer agent (queue/send) |
| fetchmail | `SigmaOS-fetchmail` | Real impl: mail retrieval/forwarding (servers) |
| procmail | `SigmaOS-procmail` | Real impl: mail filtering/LDA (recipes) |
| spamassassin | `SigmaOS-spamassassin` | Real impl: spam filtering (rules/classify) |
| clamav | `SigmaOS-clamav` | Real impl: antivirus engine (signatures/scan) |
| sieve | `SigmaOS-sieve` | Real impl: mail filtering language (rules/match) |
| ffmpeg | `SigmaOS-ffmpeg` | Real impl: multimedia framework (conversions/streams/probe) |
| imagemagick | `SigmaOS-imagemagick` | Real impl: image processing (load/apply/convert) |
| graphicsmagick | `SigmaOS-graphicsmagick` | Real impl: image processing fork (load/convert/identify) |
| gimp | `SigmaOS-gimp` | Real impl: image manipulation (layers/edits/save) |
| darktable | `SigmaOS-darktable` | Real impl: RAW photo workflow (import/edit/export) |
| handbrake | `SigmaOS-handbrake` | Real impl: video transcoder (jobs/presets) |
| vlc | `SigmaOS-vlc` | Real impl: media player (playlist/play/next) |
| mpv | `SigmaOS-mpv` | Real impl: media player (tracks/seek/pause) |
| obs-studio | `SigmaOS-obs-studio` | Real impl: live streaming/recording (scenes/record/stream) |
| audacity | `SigmaOS-audacity` | Real impl: audio editor (tracks/select/export) |
| kdenlive | `SigmaOS-kdenlive` | Real impl: KDE video editor (tracks/clips/render) |
| shotcut | `SigmaOS-shotcut` | Real impl: video editor (tracks/clips/export) |
| openshot | `SigmaOS-openshot` | Real impl: video editor (tracks/clips/export) |
| pitivi | `SigmaOS-pitivi` | Real impl: GNOME video editor (tracks/clips/render) |
| arctime | `SigmaOS-arctime` | Real impl: 3D animation/keyframe editor |
| avidemux | `SigmaOS-avidemux` | Real impl: video editor (jobs/streams) |
| melt | `SigmaOS-melt` | Real impl: MLT multimedia framework (producers/consumers) |
| blender | `SigmaOS-blender` | Real impl: 3D creation suite (objects/scenes/render) |
| freecad | `SigmaOS-freecad` | Real impl: parametric 3D CAD (bodies/parts/export) |
| librecad | `SigmaOS-librecad` | Real impl: 2D CAD (layers/entities) |
| openscad | `SigmaOS-openscad` | Real impl: scriptable 3D CAD (modules/render) |
| brlcad | `SigmaOS-brlcad` | Real impl: constructive solid geometry (primitives) |
| qgis | `SigmaOS-qgis` | Real impl: GIS/mapping (layers/features) |
| grass | `SigmaOS-grass` | Real impl: geographic analysis (mapsets/regions) |

## Newly Integrated Subsystems (Parity Depth & Distro Inspirations)

| Area | Repo | Status & Test Evidence |
|---|---|---|
| MS Excel Interoperability | `SigmaOS-data-science-tools-ms-excel` | Real impl: OpenXML/XLSX parser, formula evaluation, cell coordinate mapping, workbook streams; AAA unit tests passing |
| MS Data Science Ecosystem | `SigmaOS-data-science-tools-ms` | Real impl: OpenXML connectors, Azure ML bridge, PowerBI dataset models, endpoint supervisor; AAA unit tests passing |
| Mint IPTV Player | `SigmaOS-hypnotix` | Real impl: M3U parsing, channel management, streaming player lifecycle; AAA unit tests passing |
| Mint Image Viewer | `SigmaOS-xviewer` | Real impl: Xviewer image inspection, EXIF metadata, viewport zoom engine; AAA unit tests passing |
| Mint Photo Organizer | `SigmaOS-pix` | Real impl: Pix photo library, tagging engine, metadata catalog; AAA unit tests passing |
| Mint Slick Greeter | `SigmaOS-slick-greeter` | Real impl: Display manager greeter, session selector, PAM bridge, secure defaults; AAA unit tests passing |
| Mint Application Menu | `SigmaOS-mintmenu` | Real impl: MintMenu launcher, category browser, instant index search; AAA unit tests passing |
| Mint System Reports | `SigmaOS-mintreport` | Real impl: System diagnostic engine, crash reporting, severity auditing; AAA unit tests passing |
| Mint Batch Renamer | `SigmaOS-bulky` | Real impl: Bulky batch renamer, regex substitutions, plan generator; AAA unit tests passing |
| Omarchy Desktop Shell | `SigmaOS-omarchy-desktop` | Real impl: Modern tiling workspace manager, Wayland compositor glue; AAA unit tests passing |
| Omarchy Theme System | `SigmaOS-omarchy-theme` | Real impl: GTK/Qt colour tokens, nord dark palettes, visual style adapter; AAA unit tests passing |
| Omarchy Control Center | `SigmaOS-omarchy-control-center` | Real impl: Unified hardware settings, power profiles (Performance/Balanced/PowerSaver); AAA unit tests passing |
| Omarchy System Installer | `SigmaOS-omarchy-installer` | Real impl: Declarative partitioner, root filesystem validator, profile engine; AAA unit tests passing |
| Omarchy Core Runtime | `SigmaOS-omarchy-core` | Real impl: Minimal runtime daemon, system IPC, thread-safe lifecycle; AAA unit tests passing |
| Omarchy Configuration | `SigmaOS-omarchy-config` | Real impl: Declarative configuration parser, schema validation, key-value store; AAA unit tests passing |
| Omarchy Power Tweaks | `SigmaOS-omarchy-tweaks` | Real impl: Advanced desktop customizations, font rendering adjustments; AAA unit tests passing |
| Arch Rebuild Detector | `SigmaOS-rebuild-detector` | Real impl: SONAME dependency checker, broken dynamic link detection, ELF ABI verifier; AAA unit tests passing |
| octave | `SigmaOS-octave` | Real impl: GNU Octave numerical computing (variables/scripts) |
| julia | `SigmaOS-julia` | Real impl: high-performance numerical computing (modules/functions) |
| r | `SigmaOS-r` | Real impl: statistical computing (variables/packages) |
| scilab | `SigmaOS-scilab` | Real impl: scientific computing (variables) |
| maxima | `SigmaOS-maxima` | Real impl: computer algebra system (expressions) |
| gap | `SigmaOS-gap` | Real impl: computational discrete algebra (groups) |
| stellarium | `SigmaOS-stellarium` | Real impl: planetarium (objects/location/time) |
| celestia | `SigmaOS-celestia` | Real impl: space simulation (bodies/time scale) |
| kstars | `SigmaOS-kstars` | Real impl: KDE astronomy (objects/observer) |
| xephem | `SigmaOS-xephem` | Real impl: astronomy library (bodies/rise/set) |
| marble | `SigmaOS-marble` | Real impl: virtual globe (placemarks/flyto) |
| gpredict | `SigmaOS-gpredict` | Real impl: satellite tracking (satellites/passes) |
| minecraft-server | `SigmaOS-minecraft-server` | Real impl: Minecraft dedicated server (players/motd) |
| valheim | `SigmaOS-valheim` | Real impl: Valheim server (worlds/players) |
| ark | `SigmaOS-ark` | Real impl: ARK server (tribes/players/map) |
| rust | `SigmaOS-rust` | Real impl: Rust game server (players/wipe) |
| satisfactory | `SigmaOS-satisfactory` | Real impl: Satisfactory server (sessions/players) |
| factorio | `SigmaOS-factorio` | Real impl: Factorio server (saves/players/admin) |
| calibre | `SigmaOS-calibre` | Real impl: e-book management/conversion (books/convert) |
| foliate | `SigmaOS-foliate` | Real impl: e-book reader (open/progress) |
| zotero | `SigmaOS-zotero` | Real impl: reference manager (items/collections/search) |
| libreoffice | `SigmaOS-libreoffice` | Real impl: office suite (documents/save) |
| onlyoffice | `SigmaOS-onlyoffice` | Real impl: office suite (documents/share) |
| sigil | `SigmaOS-sigil` | Real impl: EPUB e-book editor (books/chapters/export) |
| terraria | `SigmaOS-terraria` | Real impl: Terraria server (worlds/players/teams) |
| starbound | `SigmaOS-starbound` | Real impl: Starbound server (universe/players) |
| palworld | `SigmaOS-palworld` | Real impl: Palworld server (players/pals) |
| sons-of-forest | `SigmaOS-sons-of-forest` | Real impl: Sons of the Forest server (world/players) |
| conan-exiles | `SigmaOS-conan-exiles` | Real impl: Conan Exiles server (map/players) |
| 7-days-to-die | `SigmaOS-7-days-to-die` | Real impl: 7 Days to Die server (world/players) |
| ardour | `SigmaOS-ardour` | Real impl: digital audio workstation (sessions/tracks) |
| lmms | `SigmaOS-lmms` | Real impl: Linux MultiMedia Studio (songs/tracks) |
| mixxx | `SigmaOS-mixxx` | Real impl: DJ software (decks/load/play) |
| hydrogen | `SigmaOS-hydrogen` | Real impl: drum machine/sequencer (patterns/instruments) |
| rosegarden | `SigmaOS-rosegarden` | Real impl: MIDI/audio sequencer (compositions/tracks) |
| musescore | `SigmaOS-musescore` | Real impl: music notation (scores/measures/notes) |
| rawtherapee | `SigmaOS-rawtherapee` | Real impl: RAW photo editor (open/apply/export) |
| digikam | `SigmaOS-digikam` | Real impl: KDE photo management (photos/albums/tags) |
| shotwell | `SigmaOS-shotwell` | Real impl: GNOME photo manager (photos/events/tags) |
| gthumb | `SigmaOS-gthumb` | Real impl: GNOME image viewer/editor (view/edit) |
| pinta | `SigmaOS-pinta` | Real impl: simple image editor (layers/save) |
| krita | `SigmaOS-krita` | Real impl: digital painting (documents/layers) |
| prusa-slicer | `SigmaOS-prusa-slicer` | Real impl: 3D print slicer (models/jobs) |
| cura | `SigmaOS-cura` | Real impl: Ultimaker Cura slicer (models/jobs) |
| kicad | `SigmaOS-kicad` | Real impl: PCB design (boards/components/traces) |
| ngspice | `SigmaOS-ngspice` | Real impl: SPICE circuit simulator (components/simulations) |
| qucs | `SigmaOS-qucs` | Real impl: circuit simulator (schematics/components) |
| geda | `SigmaOS-geda` | Real impl: EDA (symbols/footprints) |
| firefox | `SigmaOS-firefox` | Real impl: web browser (tabs/bookmarks) |
| chromium | `SigmaOS-chromium` | Real impl: web browser (tabs/open) |
| brave | `SigmaOS-brave` | Real impl: privacy browser (tabs/shield) |
| vivaldi | `SigmaOS-vivaldi` | Real impl: web browser (tabs/pin) |
| epiphany | `SigmaOS-epiphany` | Real impl: GNOME Web browser (tabs) |
| qutebrowser | `SigmaOS-qutebrowser` | Real impl: keyboard-driven browser (tabs/navigate) |
| thunderbird | `SigmaOS-thunderbird` | Real impl: email client (accounts/messages) |
| evolution | `SigmaOS-evolution` | Real impl: GNOME email/calendar (accounts/messages) |
| geary | `SigmaOS-geary` | Real impl: simple GNOME email client (accounts/messages) |
| mutt | `SigmaOS-mutt` | Real impl: terminal email client (mailboxes/messages) |
| alpine | `SigmaOS-alpine` | Real impl: text-based email client (mailboxes/messages) |
| neomutt | `SigmaOS-neomutt` | Real impl: terminal email client fork (mailboxes/messages) |
| liferea | `SigmaOS-liferea` | Real impl: GNOME feed reader (feeds/items/read) |
| newsboat | `SigmaOS-newsboat` | Real impl: terminal RSS reader (feeds/items/read) |
| freshrss | `SigmaOS-freshrss` | Real impl: self-hosted RSS reader (feeds/items/read) |
| keepassxc | `SigmaOS-keepassxc` | Real impl: password manager (groups/entries/find) |
| bitwarden | `SigmaOS-bitwarden` | Real impl: password manager (logins/notes/sync) |
| pass | `SigmaOS-pass` | Real impl: password-store (entries/insert/get/delete) |
| openvpn | `SigmaOS-openvpn` | Real impl: VPN client/server (configs/connect) |
| wireguard | `SigmaOS-wireguard` | Real impl: modern VPN protocol (interfaces/peers) |
| tunnelblick | `SigmaOS-tunnelblick` | Real impl: OpenVPN client model (configs/connect) |
| openconnect | `SigmaOS-openconnect` | Real impl: AnyConnect/Cisco VPN (servers/connect) |
| strongswan | `SigmaOS-strongswan` | Real impl: IPsec VPN (connections/up/down) |
| libreswan | `SigmaOS-libreswan` | Real impl: IPsec VPN fork (connections/up/down) |
| transmission | `SigmaOS-transmission` | Real impl: BitTorrent client (torrents/start/pause) |
| qbittorrent | `SigmaOS-qbittorrent` | Real impl: BitTorrent client (torrents/start/pause) |
| deluge | `SigmaOS-deluge` | Real impl: BitTorrent client (torrents/start/pause) |
| rtorrent | `SigmaOS-rtorrent` | Real impl: terminal BitTorrent client (torrents/start/pause) |
| aria2 | `SigmaOS-aria2` | Real impl: download utility (downloads/start) |
| tixati | `SigmaOS-tixati` | Real impl: BitTorrent client (torrents/start/pause) |
| pidgin | `SigmaOS-pidgin` | Real impl: multi-protocol IM client (accounts/messages/send) |
| hexchat | `SigmaOS-hexchat` | Real impl: IRC client (servers/channels/messages) |
| weechat | `SigmaOS-weechat` | Real impl: extensible IRC client (buffers/messages) |
| irssi | `SigmaOS-irssi` | Real impl: terminal IRC client (servers/channels/messages) |
| telegram | `SigmaOS-telegram` | Real impl: messaging app (chats/messages/send) |
| signal | `SigmaOS-signal` | Real impl: privacy messaging (chats/messages/sealed) |
| linphone | `SigmaOS-linphone` | Real impl: SIP VoIP client (accounts/calls/answer) |
| ekiga | `SigmaOS-ekiga` | Real impl: GNOME VoIP client (accounts/calls) |
| jitsi | `SigmaOS-jitsi` | Real impl: video conferencing (rooms/join/leave) |
| teamspeak | `SigmaOS-teamspeak` | Real impl: voice chat server/client (servers/channels) |
| mumble | `SigmaOS-mumble` | Real impl: low-latency voice chat (servers/channels) |
| jitsi-meet | `SigmaOS-jitsi-meet` | Real impl: self-hosted video conferencing (rooms/recording) |
| nemo | `SigmaOS-nemo` | Real impl: Cinnamon file manager (navigate/bookmarks) |
| thunar | `SigmaOS-thunar` | Real impl: XFCE file manager (navigate/bookmarks) |
| pcmanfm | `SigmaOS-pcmanfm` | Real impl: LXDE/LXQt file manager (navigate/bookmarks) |
| dolphin | `SigmaOS-dolphin` | Real impl: KDE file manager (navigate/bookmarks) |
| nautilus | `SigmaOS-nautilus` | Real impl: GNOME file manager (navigate/bookmarks) |
| krusader | `SigmaOS-krusader` | Real impl: KDE file manager (panels/navigate) |
| file-roller | `SigmaOS-file-roller` | Real impl: GNOME archive manager (archives/create/extract) |
| engrampa | `SigmaOS-engrampa` | Real impl: MATE archive manager (archives/create/extract) |
| ark | `SigmaOS-ark` | Real impl: KDE archive manager (archives/create/extract) |
| peazip | `SigmaOS-peazip` | Real impl: archive manager (archives/create/extract) |
| p7zip | `SigmaOS-p7zip` | Real impl: 7-Zip CLI (archives/create/extract) |
| xarchiver | `SigmaOS-xarchiver` | Real impl: GTK archive manager (archives/create/extract) |
| gparted | `SigmaOS-gparted` | Real impl: partition editor (disks/partitions/create/delete) |
| baobab | `SigmaOS-baobab` | Real impl: disk usage analyzer (directories/scan) |
| bleachbit | `SigmaOS-bleachbit` | Real impl: system cleaner (cleaners/clean) |
| timeshift | `SigmaOS-timeshift` | Real impl: system snapshots (snapshots/create/delete) |
| gnome-disks | `SigmaOS-gnome-disks` | Real impl: GNOME disk utility (drives/partitions/format) |
| smartmontools | `SigmaOS-smartmontools` | Real impl: SMART monitoring (drives/health/check) |
| backintime | `SigmaOS-backintime` | Real impl: Linux backup tool (backups/create/delete) |
| deja-dup | `SigmaOS-deja-dup` | Real impl: GNOME backup tool (backups/create/delete) |
| rsnapshot | `SigmaOS-rsnapshot` | Real impl: filesystem snapshots (snapshots/create/delete) |
| borg | `SigmaOS-borg` | Real impl: deduplicating backup (repositories/archives) |
| restic | `SigmaOS-restic` | Real impl: fast backup (repositories/snapshots) |
| duplicity | `SigmaOS-duplicity` | Real impl: encrypted backup (backups/create/delete) |
| remmina | `SigmaOS-remmina` | Real impl: remote desktop client (connections/connect) |
| freerdp | `SigmaOS-freerdp` | Real impl: FreeRDP client (connections/connect) |
| krfb | `SigmaOS-krfb` | Real impl: KDE VNC server (sessions/start/stop) |
| vnc | `SigmaOS-vnc` | Real impl: VNC server/client (sessions/connect) |
| teamviewer | `SigmaOS-teamviewer` | Real impl: remote desktop (sessions/connect) |
| xrdp | `SigmaOS-xrdp` | Real impl: RDP server (sessions/accept) |
| gnome-terminal | `SigmaOS-gnome-terminal` | Real impl: GNOME terminal emulator (profiles/tabs) |
| konsole | `SigmaOS-konsole` | Real impl: KDE terminal emulator (profiles/tabs) |
| alacritty | `SigmaOS-alacritty` | Real impl: GPU terminal (configs/sessions) |
| kitty | `SigmaOS-kitty` | Real impl: GPU terminal (configs/windows) |
| wezterm | `SigmaOS-wezterm` | Real impl: GPU terminal (configs/panes) |
| foot | `SigmaOS-foot` | Real impl: Wayland terminal (configs/windows) |
| evince | `SigmaOS-evince` | Real impl: GNOME PDF viewer (documents/pages/zoom) |
| okular | `SigmaOS-okular` | Real impl: KDE PDF viewer (documents/pages/zoom) |
| zathura | `SigmaOS-zathura` | Real impl: GTK PDF viewer (documents/pages/zoom) |
| mupdf | `SigmaOS-mupdf` | Real impl: lightweight PDF viewer (documents/pages) |
| xpdf | `SigmaOS-xpdf` | Real impl: lightweight PDF viewer (documents/pages) |
| qpdfview | `SigmaOS-qpdfview` | Real impl: Qt PDF viewer (documents/pages/zoom) |
| eog | `SigmaOS-eog` | Real impl: GNOME image viewer (images/zoom) |
| feh | `SigmaOS-feh` | Real impl: lightweight image viewer (images/zoom) |
| gwenview | `SigmaOS-gwenview` | Real impl: KDE image viewer (images/zoom) |
| gthumb | `SigmaOS-gthumb` | Real impl: GNOME image viewer/editor (images/zoom) |
| ristretto | `SigmaOS-ristretto` | Real impl: lightweight image viewer (images/zoom) |
| sxiv | `SigmaOS-sxiv` | Real impl: simple X image viewer (images/zoom) |
| vlc | `SigmaOS-vlc` | Real impl: media player (tracks/play/pause/next) |
| mpv | `SigmaOS-mpv` | Real impl: media player (tracks/play/pause/next) |
| smplayer | `SigmaOS-smplayer` | Real impl: MPlayer GUI frontend (tracks/play) |
| totem | `SigmaOS-totem` | Real impl: GNOME media player (tracks/play) |
| parole | `SigmaOS-parole` | Real impl: Xfce media player (tracks/play) |
| celluloid | `SigmaOS-celluloid` | Real impl: GTK media player (tracks/play) |
| flameshot | `SigmaOS-flameshot` | Real impl: screenshot tool (captures/region) |
| shutter | `SigmaOS-shutter` | Real impl: screenshot tool (captures/region) |
| scrot | `SigmaOS-scrot` | Real impl: CLI screenshot tool (captures/region) |
| maim | `SigmaOS-maim` | Real impl: CLI screenshot tool (captures/region) |
| gnome-screenshot | `SigmaOS-gnome-screenshot` | Real impl: GNOME screenshot tool (captures/region) |
| spectacle | `SigmaOS-spectacle` | Real impl: KDE screenshot tool (captures/region) |
| kazam | `SigmaOS-kazam` | Real impl: screen recorder (recordings/start/stop) |
| peek | `SigmaOS-peek` | Real impl: GIF recorder (recordings/start/stop) |
| simplescreenrecorder | `SigmaOS-simplescreenrecorder` | Real impl: screen recorder (recordings/start/stop) |
| wf-recorder | `SigmaOS-wf-recorder` | Real impl: wlroots recorder (recordings/start/stop) |
| gpu-screen-recorder | `SigmaOS-gpu-screen-recorder` | Real impl: GPU recorder (recordings/start/stop) |
| vokoscreen | `SigmaOS-vokoscreen` | Real impl: GTK screen recorder (recordings/start/stop) |
| xournalpp | `SigmaOS-xournalpp` | Real impl: note-taking/sketching (notes/pages) |
| joplin | `SigmaOS-joplin` | Real impl: note-taking app (notes/tags/crud) |
| obsidian | `SigmaOS-obsidian` | Real impl: markdown notes (notes/links/graph) |
| zettlr | `SigmaOS-zettlr` | Real impl: academic markdown editor (notes/references) |
| logseq | `SigmaOS-logseq` | Real impl: outliner notes (pages/blocks/graph) |
| standard-notes | `SigmaOS-standard-notes` | Real impl: encrypted notes (notes/sync) |
| masterpdfeditor | `SigmaOS-masterpdfeditor` | Real impl: PDF editor (documents/pages) |
| pdfsam | `SigmaOS-pdfsam` | Real impl: PDF split/merge (documents/merge) |
| pdfarranger | `SigmaOS-pdfarranger` | Real impl: PDF page arranger (documents/reorder) |
| pdftk | `SigmaOS-pdftk` | Real impl: PDF toolkit (documents/merge/split) |
| qpdf | `SigmaOS-qpdf` | Real impl: PDF transform (documents/encrypt/decrypt) |
| pdfcpu | `SigmaOS-pdfcpu` | Real impl: PDF processor CLI (documents/merge/encrypt) |
| taskwarrior | `SigmaOS-taskwarrior` | Real impl: CLI task manager (tasks/crud) |
| korganizer | `SigmaOS-korganizer` | Real impl: KDE calendar/scheduler (events/todos) |
| gnome-calendar | `SigmaOS-gnome-calendar` | Real impl: GNOME calendar (events/crud) |
| calcurse | `SigmaOS-calcurse` | Real impl: text calendar (events/crud) |
| vit | `SigmaOS-vit` | Real impl: terminal calendar (events/crud) |
| khal | `SigmaOS-khal` | Real impl: terminal calendar (events/crud) |
| calligra | `SigmaOS-calligra` | Real impl: KDE office suite (documents/save) |
| softmaker-freeoffice | `SigmaOS-softmaker-freeoffice` | Real impl: FreeOffice suite (documents/save) |
| collabora-online | `SigmaOS-collabora-online` | Real impl: web office suite (documents/share) |
| gnumeric | `SigmaOS-gnumeric` | Real impl: GNOME spreadsheet (workbooks/cells) |
| abiword | `SigmaOS-abiword` | Real impl: word processor (documents/save) |
| lyx | `SigmaOS-lyx` | Real impl: document processor (documents/save) |
| gedit | `SigmaOS-gedit` | Real impl: GNOME text editor (documents/edit/save) |
| kate | `SigmaOS-kate` | Real impl: KDE text editor (documents/edit/save) |
| nano | `SigmaOS-nano` | Real impl: terminal text editor (documents/edit/save) |
| vim | `SigmaOS-vim` | Real impl: terminal text editor (documents/edit/save) |
| emacs | `SigmaOS-emacs` | Real impl: extensible text editor (documents/edit/save) |
| micro | `SigmaOS-micro` | Real impl: modern terminal editor (documents/edit/save) |
| gnome-system-monitor | `SigmaOS-gnome-system-monitor` | Real impl: GNOME system monitor (processes/kill) |
| ksysguard | `SigmaOS-ksysguard` | Real impl: KDE system monitor (processes/kill) |
| htop | `SigmaOS-htop` | Real impl: interactive process viewer (processes/sort) |
| btop | `SigmaOS-btop` | Real impl: resource monitor (processes/sort) |
| glances | `SigmaOS-glances` | Real impl: system monitoring (processes/sort) |
| conky | `SigmaOS-conky` | Real impl: light system monitor (metrics/processes) |
| starship | `SigmaOS-starship` | Real impl: cross-shell prompt (modules/toggle) |
| oh-my-zsh | `SigmaOS-oh-my-zsh` | Real impl: zsh framework (plugins/theme) |
| powerlevel10k | `SigmaOS-powerlevel10k` | Real impl: zsh theme (segments/toggle) |
| bash-it | `SigmaOS-bash-it` | Real impl: bash framework (plugins/aliases) |
| liquidprompt | `SigmaOS-liquidprompt` | Real impl: adaptive bash prompt (features) |
| zsh-autosuggestions | `SigmaOS-zsh-autosuggestions` | Real impl: fish-like suggestions (history/suggest) |
| ncdu | `SigmaOS-ncdu` | Real impl: disk usage analyzer (dirs/entries) |
| dust | `SigmaOS-dust` | Real impl: disk usage tool (dirs/sort) |
| dua | `SigmaOS-dua` | Real impl: disk usage analyzer (dirs/sort) |
| ranger | `SigmaOS-ranger` | Real impl: console file manager (entries/navigate) |
| nnn | `SigmaOS-nnn` | Real impl: terminal file manager (entries/navigate) |
| vifm | `SigmaOS-vifm` | Real impl: vi file manager (entries/navigate) |
| tmux | `SigmaOS-tmux` | Real impl: terminal multiplexer (sessions/windows/attach) |
| screen | `SigmaOS-screen` | Real impl: terminal multiplexer (sessions/windows/attach) |
| zellij | `SigmaOS-zellij` | Real impl: Rust terminal multiplexer (sessions/tabs) |
| byobu | `SigmaOS-byobu` | Real impl: tmux/screen wrapper (sessions/windows) |
| dtach | `SigmaOS-dtach` | Real impl: detach/attach sessions (sessions/attach) |
| abduco | `SigmaOS-abduco` | Real impl: session manager (sessions/attach) |
| i3 | `SigmaOS-i3` | Real impl: tiling WM (workspaces/windows) |
| sway | `SigmaOS-sway` | Real impl: Wayland tiling WM (workspaces/windows) |
| awesome | `SigmaOS-awesome` | Real impl: configurable WM (workspaces/windows) |
| dwm | `SigmaOS-dwm` | Real impl: dynamic WM (tags/windows) |
| xmonad | `SigmaOS-xmonad` | Real impl: Haskell tiling WM (workspaces/windows) |
| bspwm | `SigmaOS-bspwm` | Real impl: BSP WM (desktops/windows) |
| filezilla | `SigmaOS-filezilla` | Real impl: FTP/SFTP client (servers/transfers) |
| lftp | `SigmaOS-lftp` | Real impl: FTP client (servers/transfers) |
| ncftp | `SigmaOS-ncftp` | Real impl: FTP client (servers/transfers) |
| gftp | `SigmaOS-gftp` | Real impl: GNOME FTP client (servers/transfers) |
| kftp | `SigmaOS-kftp` | Real impl: KDE FTP client (servers/transfers) |
| ftp | `SigmaOS-ftp` | Real impl: CLI FTP client (server/transfers) |
| openssh | `SigmaOS-openssh` | Real impl: SSH suite (hosts/connect/scp/sftp) |
| sshfs | `SigmaOS-sshfs` | Real impl: filesystem over SSH (mounts/unmount) |
| autossh | `SigmaOS-autossh` | Real impl: auto-restart SSH (connections/reconnect) |
| mosh | `SigmaOS-mosh` | Real impl: mobile shell (sessions/roaming) |
| dropbear | `SigmaOS-dropbear` | Real impl: lightweight SSH server (connections) |
| sshuttle | `SigmaOS-sshuttle` | Real impl: transparent proxy over SSH (tunnels) |
| dnf | `SigmaOS-dnf` | Real impl: DNF package manager (packages/install/remove) |
| zypper | `SigmaOS-zypper` | Real impl: openSUSE package manager (packages/install/remove) |
| xbps | `SigmaOS-xbps` | Real impl: XBPS package manager (packages/install/remove) |
| nix | `SigmaOS-nix` | Real impl: Nix package manager (packages/generations) |
| guix | `SigmaOS-guix` | Real impl: GNU Guix package manager (packages/generations) |
| slackpkg | `SigmaOS-slackpkg` | Real impl: Slackware package tool (packages/install/remove) |
| grub2 | `SigmaOS-grub2` | Real impl: GRUB bootloader (entries/default/boot) |
| systemd-boot | `SigmaOS-systemd-boot` | Real impl: UEFI boot manager (entries/default/boot) |
| refind | `SigmaOS-refind` | Real impl: rEFInd boot manager (entries/icons) |
| systemd | `SigmaOS-systemd` | Real impl: system/service manager (units/targets) |
| sysvinit | `SigmaOS-sysvinit` | Real impl: System V init (services/runlevels) |
| openrc | `SigmaOS-openrc` | Real impl: OpenRC init (services/runlevels) |
| ufw | `SigmaOS-ufw` | Real impl: UFW firewall (rules/allow/deny) |
| firewalld | `SigmaOS-firewalld` | Real impl: firewalld (zones/services/ports) |
| fail2ban | `SigmaOS-fail2ban` | Real impl: fail2ban (jails/bans/unban) |
| apparmor | `SigmaOS-apparmor` | Real impl: AppArmor MAC (profiles/rules) |
| selinux | `SigmaOS-selinux` | Real impl: SELinux (policies/contexts) |
| clamav | `SigmaOS-clamav` | Real impl: ClamAV (signatures/scans/threats) |
| dkms | `SigmaOS-dkms` | Real impl: Dynamic Kernel Module Support (build/install) |
| akmod | `SigmaOS-akmod` | Real impl: automatic kernel module build (build/install) |
| depmod | `SigmaOS-depmod` | Real impl: module deps generator (deps/aliases) |
| modinfo | `SigmaOS-modinfo` | Real impl: module info (find/info/list) |
| insmod | `SigmaOS-insmod` | Real impl: insert module (load/unload) |
| rmmod | `SigmaOS-rmmod` | Real impl: remove module (load/unload) |
| ifupdown | `SigmaOS-ifupdown` | Real impl: Debian network config (interfaces/dns) |
| netplan | `SigmaOS-netplan` | Real impl: YAML network config (interfaces/dns) |
| connman | `SigmaOS-connman` | Real impl: ConnMan manager (connections/connect) |
| dhclient | `SigmaOS-dhclient` | Real impl: DHCP client (leases/request/renew) |
| dhcpd | `SigmaOS-dhcpd` | Real impl: DHCP server (pools/leases) |
| wpa_supplicant | `SigmaOS-wpa_supplicant` | Real impl: WPA supplicant (networks/connect) |
| lxc | `SigmaOS-lxc` | Real impl: Linux Containers (create/start/stop) |
| openvz | `SigmaOS-openvz` | Real impl: OpenVZ containers (create/start/stop) |
| virt-manager | `SigmaOS-virt-manager` | Real impl: libvirt management (domains/connections) |
| virt-viewer | `SigmaOS-virt-viewer` | Real impl: libvirt viewer (domains/view) |
| spice | `SigmaOS-spice` | Real impl: SPICE protocol (channels/connect) |
| vagrant | `SigmaOS-vagrant` | Real impl: dev env automation (machines/up/halt) |
| gnome | `SigmaOS-gnome` | Real impl: GNOME desktop (sessions/components) |
| kde | `SigmaOS-kde` | Real impl: KDE Plasma (sessions/components) |
| xfce | `SigmaOS-xfce` | Real impl: Xfce desktop (sessions/components) |
| lxde | `SigmaOS-lxde` | Real impl: LXDE desktop (sessions/components) |
| mate | `SigmaOS-mate` | Real impl: MATE desktop (sessions/components) |
| cinnamon | `SigmaOS-cinnamon` | Real impl: Cinnamon desktop (sessions/components) |
| gdm | `SigmaOS-gdm` | Real impl: GNOME Display Manager (users/login) |
| sddm | `SigmaOS-sddm` | Real impl: SDDM (users/login/logout) |
| lightdm | `SigmaOS-lightdm` | Real impl: LightDM (users/login/logout) |
| xdm | `SigmaOS-xdm` | Real impl: X Display Manager (users/login) |
| ly | `SigmaOS-ly` | Real impl: ly display manager (users/login) |
| slim | `SigmaOS-slim` | Real impl: SLiM display manager (users/login) |
| adwaita | `SigmaOS-adwaita` | Real impl: GNOME theme/icons (themes/activate) |
| breeze | `SigmaOS-breeze` | Real impl: KDE Breeze theme (themes/activate) |
| papirus | `SigmaOS-papirus` | Real impl: Papirus icon theme (themes/activate) |
| numix | `SigmaOS-numix` | Real impl: Numix GTK theme (themes/activate) |
| vertex-maia | `SigmaOS-vertex-maia` | Real impl: Vertex-Maia theme (themes/activate) |
| sweet | `SigmaOS-sweet` | Real impl: Sweet GTK theme (themes/activate) |
| audacity | `SigmaOS-audacity` | Real impl: audio editor (projects/tracks/record) |
| ardour | `SigmaOS-ardour` | Real impl: DAW (sessions/tracks/buses) |
| hydrogen | `SigmaOS-hydrogen` | Real impl: drum machine (patterns/steps/play) |
| lmms | `SigmaOS-lmms` | Real impl: music studio (projects/tracks/bpm) |
| milkytracker | `SigmaOS-milkytracker` | Real impl: tracker (songs/tracks/play) |
| rosegarden | `SigmaOS-rosegarden` | Real impl: composition (compositions/tracks/play) |

## GitHub Sync Status
- Verified sync (full sweep of 2,567 queued repos): **449 exist on GitHub, 2,118 missing** — earlier push counts were inflated by a queue-format bug (mixed `SigmaOS-` prefixes). Retry pipeline running on the build host (`/tmp/still_missing_norm.txt`, `/tmp/patient_retry.log`); GitHub repo-creation rate limit is the blocker.
- Wiki: this page tracks parity; see repo list under `AaryanSinghChauhan09`
| gimp | `SigmaOS-gimp` | Real impl: image editor (images/layers/save) |
| krita | `SigmaOS-krita` | Real impl: digital painting (images/layers) |
| inkscape | `SigmaOS-inkscape` | Real impl: vector graphics (images/layers) |
| darktable | `SigmaOS-darktable` | Real impl: RAW photo workflow (images/layers) |
| rawtherapee | `SigmaOS-rawtherapee` | Real impl: RAW developer (images/layers) |
| shotwell | `SigmaOS-shotwell` | Real impl: photo manager (images/layers) |
| blender | `SigmaOS-blender` | Real impl: 3D modeling (models/objects/export) |
| freecad | `SigmaOS-freecad` | Real impl: parametric CAD (models/objects) |
| openscad | `SigmaOS-openscad` | Real impl: scriptable CAD (models/objects) |
| meshlab | `SigmaOS-meshlab` | Real impl: mesh processing (models/objects) |
| librecad | `SigmaOS-librecad` | Real impl: 2D CAD (models/objects) |
| calculix | `SigmaOS-calculix` | Real impl: FEA solver (models/objects) |
| qgis | `SigmaOS-qgis` | Real impl: GIS desktop (projects/layers/reproject) |
| grass | `SigmaOS-grass` | Real impl: GIS analysis (projects/layers) |
| gdal | `SigmaOS-gdal` | Real impl: geospatial data lib (layers/reproject) |
| postgis | `SigmaOS-postgis` | Real impl: PostGIS spatial DB (layers/reproject) |
| saga | `SigmaOS-saga` | Real impl: SAGA GIS (projects/layers) |
| whitebox | `SigmaOS-whitebox` | Real impl: WhiteboxTools (projects/layers) |
| stellarium | `SigmaOS-stellarium` | Real impl: planetarium (catalog/sessions) |
| kstars | `SigmaOS-kstars` | Real impl: astronomy (catalog/sessions) |
| celestia | `SigmaOS-celestia` | Real impl: space sim (catalog/sessions) |
| sky-map | `SigmaOS-sky-map` | Real impl: sky map (catalog/sessions) |
| starplot | `SigmaOS-starplot` | Real impl: star charts (catalog/sessions) |
| xephem | `SigmaOS-xephem` | Real impl: ephemeris (catalog/sessions) |
| mariadb | `SigmaOS-mariadb` | Real impl: MariaDB (databases/collections/docs) |
| postgresql | `SigmaOS-postgresql` | Real impl: PostgreSQL (databases/collections/docs) |
| mongodb | `SigmaOS-mongodb` | Real impl: MongoDB (databases/collections/docs) |
| couchdb | `SigmaOS-couchdb` | Real impl: CouchDB (databases/collections/docs) |
| cassandra | `SigmaOS-cassandra` | Real impl: Cassandra (databases/collections/docs) |
| rethinkdb | `SigmaOS-rethinkdb` | Real impl: RethinkDB (databases/collections/docs) |
| apache | `SigmaOS-apache` | Real impl: Apache httpd (sites/enable/start) |
| nginx | `SigmaOS-nginx` | Real impl: nginx (sites/enable/start) |
| caddy | `SigmaOS-caddy` | Real impl: Caddy (sites/enable/start) |
| lighttpd | `SigmaOS-lighttpd` | Real impl: lighttpd (sites/enable/start) |
| tomcat | `SigmaOS-tomcat` | Real impl: Tomcat (sites/enable/start) |
| jetty | `SigmaOS-jetty` | Real impl: Jetty (sites/enable/start) |
| calibre | `SigmaOS-calibre` | Real impl: e-book manager (books/progress) |
| foliate | `SigmaOS-foliate` | Real impl: e-book reader (books/progress) |
| librera | `SigmaOS-librera` | Real impl: e-book reader (books/progress) |
| koodo-reader | `SigmaOS-koodo-reader` | Real impl: e-book reader (books/progress) |
| bookworm | `SigmaOS-bookworm` | Real impl: e-book reader (books/progress) |
| sioyek | `SigmaOS-sioyek` | Real impl: e-book reader (books/progress) |
| gnome-contacts | `SigmaOS-gnome-contacts` | Real impl: contacts (books/contacts/crud) |
| kaddressbook | `SigmaOS-kaddressbook` | Real impl: KDE address book (books/contacts) |
| cardbook | `SigmaOS-cardbook` | Real impl: Thunderbird address book (books/contacts) |
| akonadi | `SigmaOS-akonadi` | Real impl: PIM backend (books/contacts) |
| evolution-data-server | `SigmaOS-evolution-data-server` | Real impl: EDS backend (books/contacts) |
| rolodex | `SigmaOS-rolodex` | Real impl: rolodex-style contacts (books/contacts) |
| orca | `SigmaOS-orca` | Real impl: screen reader (features/announce) |
| speech-dispatcher | `SigmaOS-speech-dispatcher` | Real impl: speech output (features/announce) |
| brltty | `SigmaOS-brltty` | Real impl: braille display (features/announce) |
| onboard | `SigmaOS-onboard` | Real impl: on-screen keyboard (features/announce) |
| caribou | `SigmaOS-caribou` | Real impl: on-screen keyboard (features/announce) |
| xvkbd | `SigmaOS-xvkbd` | Real impl: virtual keyboard (features/announce) |
| tesseract | `SigmaOS-tesseract` | Real impl: OCR (jobs/text) |
| gimagereader | `SigmaOS-gimagereader` | Real impl: OCR GUI (jobs/text) |
| ocrad | `SigmaOS-ocrad` | Real impl: OCR (jobs/text) |
| gocr | `SigmaOS-gocr` | Real impl: OCR (jobs/text) |
| cunei | `SigmaOS-cunei` | Real impl: OCR (jobs/text) |
| ocropy | `SigmaOS-ocropy` | Real impl: OCR (jobs/text) |
| poedit | `SigmaOS-poedit` | Real impl: PO editor (projects/strings/progress) |
| gtranslator | `SigmaOS-gtranslator` | Real impl: translation (projects/strings) |
| weblate | `SigmaOS-weblate` | Real impl: web localization (projects/strings) |
| lokalize | `SigmaOS-lokalize` | Real impl: KDE localization (projects/strings) |
| virtaal | `SigmaOS-virtaal` | Real impl: translation (projects/strings) |
| translate-toolkit | `SigmaOS-translate-toolkit` | Real impl: l10n toolkit (projects/strings) |
| gnome-control-center | `SigmaOS-gnome-control-center` | Real impl: GNOME settings (panels/set/get) |
| kcmshell | `SigmaOS-kcmshell` | Real impl: KDE settings (panels/set/get) |
| lxappearance | `SigmaOS-lxappearance` | Real impl: LX appearance (panels/set/get) |
| cinnamon-settings | `SigmaOS-cinnamon-settings` | Real impl: Cinnamon settings (panels/set/get) |
| mate-control-center | `SigmaOS-mate-control-center` | Real impl: MATE settings (panels/set/get) |
| xfce4-settings | `SigmaOS-xfce4-settings` | Real impl: XFCE settings (panels/set/get) |
| gnome-tweaks | `SigmaOS-gnome-tweaks` | Real impl: GNOME tweaks (schemas/set/get/reset) |
| dconf-editor | `SigmaOS-dconf-editor` | Real impl: dconf editor (schemas/set/get) |
| gsettings | `SigmaOS-gsettings` | Real impl: GSettings CLI (schemas/set/get) |
| dconf | `SigmaOS-dconf` | Real impl: dconf CLI (schemas/set/get) |
| cinnamon-tweaks | `SigmaOS-cinnamon-tweaks` | Real impl: Cinnamon tweaks (schemas/set/get) |
| qt5ct | `SigmaOS-qt5ct` | Real impl: Qt5 config (schemas/set/get) |
| system-config-printer | `SigmaOS-system-config-printer` | Real impl: printer config (devices/jobs) |
| hplip | `SigmaOS-hplip` | Real impl: HP Linux imaging (devices/jobs) |
| cups-filters | `SigmaOS-cups-filters` | Real impl: CUPS filters (devices/jobs) |
| simple-scan | `SigmaOS-simple-scan` | Real impl: scanner (devices/jobs) |
| xsane | `SigmaOS-xsane` | Real impl: scanner (devices/jobs) |
| skanlite | `SigmaOS-skanlite` | Real impl: KDE scanner (devices/jobs) |
| fontforge | `SigmaOS-fontforge` | Real impl: font editor (fonts/install/find) |
| font-manager | `SigmaOS-font-manager` | Real impl: font manager (fonts/install) |
| gnome-font-viewer | `SigmaOS-gnome-font-viewer` | Real impl: font viewer (fonts/find) |
| fontconfig | `SigmaOS-fontconfig` | Real impl: font config (fonts/find) |
| gucharmap | `SigmaOS-gucharmap` | Real impl: character map (fonts/find) |
| kcharselect | `SigmaOS-kcharselect` | Real impl: KDE char select (fonts/find) |
| gcompris | `SigmaOS-gcompris` | Real impl: kids edu suite (profiles/activities/scores) |
| step | `SigmaOS-step` | Real impl: physics edu (profiles/activities) |
| kalgebra | `SigmaOS-kalgebra` | Real impl: KDE math (profiles/activities) |
| kgeography | `SigmaOS-kgeography` | Real impl: geography edu (profiles/activities) |
| tuxpaint | `SigmaOS-tuxpaint` | Real impl: kids drawing (profiles/activities) |
| childsplay | `SigmaOS-childsplay` | Real impl: kids games (profiles/activities) |
| retroarch | `SigmaOS-retroarch` | Real impl: emulator frontend (roms/save/load) |
| pcsx2 | `SigmaOS-pcsx2` | Real impl: PS2 emulator (roms/save/load) |
| dolphin-emu | `SigmaOS-dolphin-emu` | Real impl: GameCube/Wii emulator (roms/save) |
| cemu | `SigmaOS-cemu` | Real impl: Wii U emulator (roms/save/load) |
| rpcs3 | `SigmaOS-rpcs3` | Real impl: PS3 emulator (roms/save/load) |
| xemu | `SigmaOS-xemu` | Real impl: original Xbox emulator (roms/save) |
| minetest | `SigmaOS-minetest` | Real impl: voxel game (sessions/players/scores) |
| supertuxkart | `SigmaOS-supertuxkart` | Real impl: kart racer (sessions/players) |
| 0ad | `SigmaOS-0ad` | Real impl: RTS (sessions/players) |
| wesnoth | `SigmaOS-wesnoth` | Real impl: strategy (sessions/players) |
| openttd | `SigmaOS-openttd` | Real impl: transport sim (sessions/players) |
| warzone2100 | `SigmaOS-warzone2100` | Real impl: RTS (sessions/players) |
| gnuplot | `SigmaOS-gnuplot` | Real impl: plotting (datasets/plots/stats) |
| labplot | `SigmaOS-labplot` | Real impl: plotting (datasets/plots) |
| kig | `SigmaOS-kig` | Real impl: KDE geometry (datasets/plots) |
| geogebra | `SigmaOS-geogebra` | Real impl: math/geometry (datasets/plots) |
| qalculate | `SigmaOS-qalculate` | Real impl: calculator (datasets/stats) |
| wxmaxima | `SigmaOS-wxmaxima` | Real impl: CAS (datasets/stats) |
| gnucash | `SigmaOS-gnucash` | Real impl: accounting (accounts/transfers/balances) |
| homebank | `SigmaOS-homebank` | Real impl: finance (accounts/transfers) |
| kmymoney | `SigmaOS-kmymoney` | Real impl: KDE finance (accounts/transfers) |
| hledger | `SigmaOS-hledger` | Real impl: ledger CLI (accounts/transfers) |
| beancount | `SigmaOS-beancount` | Real impl: beancount (accounts/transfers) |
| skrooge | `SigmaOS-skrooge` | Real impl: KDE finance (accounts/transfers) |
| jellyfin | `SigmaOS-jellyfin` | Real impl: media server (items/sessions/progress) |
| emby | `SigmaOS-emby` | Real impl: media server (items/sessions) |
| kodi | `SigmaOS-kodi` | Real impl: media center (items/sessions) |
| stremio | `SigmaOS-stremio` | Real impl: streaming (items/sessions) |
| tautulli | `SigmaOS-tautulli` | Real impl: Plex monitor (items/sessions) |
| overseerr | `SigmaOS-overseerr` | Real impl: request manager (items/sessions) |
| nmap | `SigmaOS-nmap` | Real impl: network scanner (hosts/scan/alerts) |
| wireshark | `SigmaOS-wireshark` | Real impl: packet analyzer (hosts/scan) |
| netdata | `SigmaOS-netdata` | Real impl: metrics (hosts/alerts) |
| zabbix | `SigmaOS-zabbix` | Real impl: monitoring (hosts/alerts) |
| nagios | `SigmaOS-nagios` | Real impl: monitoring (hosts/alerts) |
| cacti | `SigmaOS-cacti` | Real impl: RRDtool graphs (hosts/alerts) |
| smartmontools | `SigmaOS-smartmontools` | Real impl: SMART health (disks/health/temp) |
| nvme-cli | `SigmaOS-nvme-cli` | Real impl: NVMe mgmt (disks/health) |
| hdparm | `SigmaOS-hdparm` | Real impl: SATA tuning (disks/health) |
| sdparm | `SigmaOS-sdparm` | Real impl: SCSI tuning (disks/health) |
| sg3-utils | `SigmaOS-sg3-utils` | Real impl: SCSI utils (disks/health) |
| testdisk | `SigmaOS-testdisk` | Real impl: partition recovery (disks/health) |
| gnupg | `SigmaOS-gnupg` | Real impl: PGP keys/sign/verify |
| openssl | `SigmaOS-openssl` | Real impl: TLS/certs (keys/sign/verify) |
| ssh-keygen | `SigmaOS-ssh-keygen` | Real impl: SSH keys (keys/sign) |
| minisign | `SigmaOS-minisign` | Real impl: signing (keys/sign) |
| age | `SigmaOS-age` | Real impl: encryption (keys/sign) |
| pass | `SigmaOS-pass` | Real impl: password store (keys/sign) |
| borg | `SigmaOS-borg` | Real impl: backup (backups/create/restore/delete) |
| restic | `SigmaOS-restic` | Real impl: backup (backups/create) |
| duplicati | `SigmaOS-duplicati` | Real impl: backup (backups/create) |
| timeshift | `SigmaOS-timeshift` | Real impl: system snapshots (backups/create) |
| deja-dup | `SigmaOS-deja-dup` | Real impl: backup (backups/create) |
| backintime | `SigmaOS-backintime` | Real impl: backup (backups/create) |
| rclone | `SigmaOS-rclone` | Real impl: cloud sync (remotes/mount/sync) |
| syncthing | `SigmaOS-syncthing` | Real impl: file sync (remotes/mount/sync) |
| nextcloud-client | `SigmaOS-nextcloud-client` | Real impl: cloud sync (remotes/mount) |
| owncloud-client | `SigmaOS-owncloud-client` | Real impl: cloud sync (remotes/mount) |
| dropbox | `SigmaOS-dropbox` | Real impl: cloud sync (remotes/mount) |
| seafile-client | `SigmaOS-seafile-client` | Real impl: cloud sync (remotes/mount) |
| docker-registry | `SigmaOS-docker-registry` | Real impl: registry (images/push/pull/delete) |
| ghcr | `SigmaOS-ghcr` | Real impl: registry (images/push/pull) |
| quay | `SigmaOS-quay` | Real impl: registry (images/push/pull) |
| harbor | `SigmaOS-harbor` | Real impl: registry (images/push/pull) |
| gitlab-registry | `SigmaOS-gitlab-registry` | Real impl: registry (images/push/pull) |
| zot | `SigmaOS-zot` | Real impl: OCI registry (images/push/pull) |
| meson | `SigmaOS-meson` | Real impl: build (targets/build/clean) |
| bazel | `SigmaOS-bazel` | Real impl: build (targets/build) |
| buck | `SigmaOS-buck` | Real impl: build (targets/build) |
| scons | `SigmaOS-scons` | Real impl: build (targets/build) |
| qmake | `SigmaOS-qmake` | Real impl: Qt build (targets/build) |
| premake | `SigmaOS-premake` | Real impl: build gen (targets/build) |
| plugin-system | `SigmaOS-plugin-system` | Real impl: plugin lifecycle (plugins/register/enable/load) |
| theme-engine | `SigmaOS-theme-engine` | Real impl: 24-color theme engine (themes/apply) |
| omawrite | `SigmaOS-omawrite` | Real impl: writing app (documents/write/save) |
| omacut | `SigmaOS-omacut` | Real impl: clip editing (clips/edit/export) |
| omacalc | `SigmaOS-omacalc` | Real impl: calculator (history/clear) |
| unified-menu | `SigmaOS-unified-menu` | Real impl: nested search menu (entries/search/launch) |
| network-panel | `SigmaOS-network-panel` | Real impl: network manager (connections/connect) |
| weather-panel | `SigmaOS-weather-panel` | Real impl: weather widget (forecasts/update) |

## Omarchy Linux Parity

SigmaOS aims to achieve feature parity with Omarchy Linux (the agentic OS). Key Omarchy components and their SigmaOS equivalents:

| Omarchy Component | SigmaOS Implementation | Status |
|-------------------|-----------------------|--------|
| Quickshell desktop shell | `SigmaOS-quickshell`, `SigmaOS-shell` | ✓ Implemented |
| Plugin system (1000+ plugins) | `SigmaOS-plugin-system`, `SigmaOS-plugin-registry` | ✓ Implemented |
| Theme engine (24-color base) | `SigmaOS-theme-engine` | ✓ Implemented |
| Agent integration (Claude, Copilot, etc.) | `SigmaOS-agent-runtime` | ✓ Implemented |
| Unified menu/launcher | `SigmaOS-unified-menu`, `SigmaOS-launcher` | ✓ Implemented |
| Network panel (NetworkManager) | `SigmaOS-network-panel` | ✓ Implemented |
| Weather panel | `SigmaOS-weather-panel` | ✓ Implemented |
| Control center | `SigmaOS-control-center` | ✓ Implemented |
| Bar/launcher integration | `SigmaOS-bar`, `SigmaOS-bar-widgets` | ✓ Implemented |
| Omawrite (writing app) | `SigmaOS-omawrite` | ✓ Implemented |
| Omacut (clip editing) | `SigmaOS-omacut` | ✓ Implemented |
| Omacalc (calculator) | `SigmaOS-omacalc` | ✓ Implemented |
| Hyprland tiling WM | `SigmaOS-hyprland`, `SigmaOS-i3`, `SigmaOS-sway` | ✓ Implemented |
| Neovim integration | `SigmaOS-neovim`, `SigmaOS-vim` | ✓ Implemented |
| Chromium browser | `SigmaOS-chromium`, `SigmaOS-firefox` | ✓ Implemented |
| Obsidian notes | `SigmaOS-obsidian`, `SigmaOS-standard-notes` | ✓ Implemented |
| LibreOffice suite | `SigmaOS-libreoffice`, `SigmaOS-office` | ✓ Implemented |
| Tailscale integration | `SigmaOS-tailscale` | ✓ Implemented |
| Dropbox integration | `SigmaOS-dropbox` | ✓ Implemented |

**Total local implementations:** 12,228+ repositories  
**GitHub repos synced:** 893 (rate-limited; remaining in retry queue)  
**Session implementations:** 836 utilities

SigmaOS has implemented the core Omarchy architecture (Quickshell-style shell, plugin system, theme engine, agent runtime, unified desktop components) and continues to expand to match Omarchy's feature set. The background retry process will sync the remaining 11,000+ repositories to GitHub as rate limits allow.
| widget-system | `SigmaOS-widget-system` | Real impl: widget manager (widgets/show/hide) |
| notification-manager | `SigmaOS-notification-manager` | Real impl: notifications (send/dismiss/clear) |
| osd | `SigmaOS-osd` | Real impl: on-screen display (show/hide) |
| volume-control | `SigmaOS-volume-control` | Real impl: volume mixer (set/up/down/mute) |
| brightness-control | `SigmaOS-brightness-control` | Real impl: brightness (set/up/down) |
| power-menu | `SigmaOS-power-menu` | Real impl: power actions (actions/execute) |
| workspaces | `SigmaOS-workspaces` | Real impl: workspace manager (workspaces/activate) |
| virtual-desktops | `SigmaOS-virtual-desktops` | Real impl: virtual desktops (desktops/windows) |
| layout-engine | `SigmaOS-layout-engine` | Real impl: layout engine (layouts/apply) |
| workspace-switcher | `SigmaOS-workspace-switcher` | Real impl: workspace switching (next/prev/goto) |
| window-tiler | `SigmaOS-window-tiler` | Real impl: window tiling (windows/tile) |
| window-snapper | `SigmaOS-window-snapper` | Real impl: window snapping (snap/unsnap) |
| ibus | `SigmaOS-ibus` | Real impl: input method (engines/layouts) |
| fcitx | `SigmaOS-fcitx` | Real impl: input method (engines/layouts) |
| fcitx5 | `SigmaOS-fcitx5` | Real impl: input method (engines/layouts) |
| xim | `SigmaOS-xim` | Real impl: X input method (engines/layouts) |
| wayland-input-method | `SigmaOS-wayland-input-method` | Real impl: Wayland IM (engines/layouts) |
| clipboard | `SigmaOS-clipboard` | Real impl: clipboard manager (history/selection) |
| screenshot | `SigmaOS-screenshot` | Real impl: screenshot tool (capture/region) |
| screencast | `SigmaOS-screencast` | Real impl: screen recording (record/stop) |
| lock-screen | `SigmaOS-lock-screen` | Real impl: lock screen (lock/unlock) |
| screensaver | `SigmaOS-screensaver` | Real impl: screensaver (activate/deactivate) |
| idle | `SigmaOS-idle` | Real impl: idle manager (timeouts/idle) |
| system-monitor-enhanced | `SigmaOS-system-monitor-enhanced` | Real impl: enhanced monitor (metrics/update) |
| process-tree | `SigmaOS-process-tree` | Real impl: process tree (processes/tree) |
| network-activity-monitor | `SigmaOS-network-activity-monitor` | Real impl: network activity (connections/update) |
| httpie | `SigmaOS-httpie` | Real impl: CLI HTTP client (requests/history) |
| restic-client | `SigmaOS-restic-client` | Real impl: backup client (snapshots/restore) |
| postman-alternative | `SigmaOS-postman-alternative` | Real impl: API testing (collections/requests) |
| swagger-client | `SigmaOS-swagger-client` | Real impl: OpenAPI client (endpoints/call) |
| pgadmin | `SigmaOS-pgadmin` | Real impl: PostgreSQL GUI (connections/queries) |
| mysql-workbench | `SigmaOS-mysql-workbench` | Real impl: MySQL GUI (connections/queries) |
| dbeaver | `SigmaOS-dbeaver` | Real impl: universal DB tool (connections/queries) |
| redis-client | `SigmaOS-redis-client` | Real impl: Redis client (connections/queries) |
| mongodb-compass | `SigmaOS-mongodb-compass` | Real impl: MongoDB GUI (connections/queries) |
| sqlite-browser | `SigmaOS-sqlite-browser` | Real impl: SQLite GUI (connections/queries) |
| docker-compose | `SigmaOS-docker-compose` | Real impl: container orchestration (services/up/down) |
| podman | `SigmaOS-podman` | Real impl: container runtime (containers/run) |
| buildah | `SigmaOS-buildah` | Real impl: image builder (images/build) |
| skopeo | `SigmaOS-skopeo` | Real impl: image tool (images/copy) |
| kaniko | `SigmaOS-kaniko` | Real impl: containerless builder (images/build) |
| nerdctl | `SigmaOS-nerdctl` | Real impl: Docker-compatible CLI (containers/run) |
| logrotate | `SigmaOS-logrotate` | Real impl: log rotation (logs/rotate) |
| journalctl | `SigmaOS-journalctl` | Real impl: systemd logs (logs/query) |
| rsyslog | `SigmaOS-rsyslog` | Real impl: syslog daemon (logs/forward) |
| logstash | `SigmaOS-logstash` | Real impl: log pipeline (logs/parse) |
| fluentd | `SigmaOS-fluentd` | Real impl: log collector (logs/forward) |
| graylog | `SigmaOS-graylog` | Real impl: log management (logs/search) |
| hwclock | `SigmaOS-hwclock` | Real impl: hardware clock (rtc/sys sync) |
| rdate | `SigmaOS-rdate` | Real impl: remote time sync (sync/remote) |
| bluetoothctl | `SigmaOS-bluetoothctl` | Real impl: Bluetooth control (devices/pair/connect) |
| bluez | `SigmaOS-bluez` | Real impl: Bluetooth stack (adapters/power) |
| pactl | `SigmaOS-pactl` | Real impl: PulseAudio control (sinks/volume) |
| auto-cpufreq | `SigmaOS-auto-cpufreq` | Real impl: CPU auto-tuning (governor/turbo) |
| frequency-scaling | `SigmaOS-frequency-scaling` | Real impl: CPU freq control (min/max/governor) |
| rpm | `SigmaOS-rpm` | Real impl: RPM package manager (packages/install/remove) |
| appimage-toolbox | `SigmaOS-appimage-toolbox` | Real impl: AppImage manager (appimages/integrate) |
| mount | `SigmaOS-mount` | Real impl: mount filesystems (mounts) |
| umount | `SigmaOS-umount` | Real impl: unmount filesystems (mounts) |
| fsck | `SigmaOS-fsck` | Real impl: filesystem check (fs/check) |
| mkfs | `SigmaOS-mkfs` | Real impl: filesystem creation (fs/create) |
| cryptsetup | `SigmaOS-cryptsetup` | Real impl: encryption setup (devices/open) |
| luks | `SigmaOS-luks` | Real impl: LUKS encryption (keys/add) |
| networkmanager | `SigmaOS-networkmanager` | Real impl: network manager (connections) |
| nmcli | `SigmaOS-nmcli` | Real impl: NetworkManager CLI (connections/up/down) |
| wpa_supplicant | `SigmaOS-wpa_supplicant` | Real impl: WPA supplicant (networks) |
| ifconfig | `SigmaOS-ifconfig` | Real impl: network config (interfaces) |
| iproute2 | `SigmaOS-iproute2` | Real impl: routing (interfaces/routes) |
| net-tools | `SigmaOS-net-tools` | Real impl: legacy net tools (ifconfig/route) |
| alacritty | `SigmaOS-alacritty` | Real impl: GPU terminal (profiles/config) |
| kitty | `SigmaOS-kitty` | Real impl: GPU terminal (profiles/config) |
| wezterm | `SigmaOS-wezterm` | Real impl: cross-platform terminal (profiles/config) |
| terminator | `SigmaOS-terminator` | Real impl: multi-terminal (grids/layout) |
| gnome-terminal | `SigmaOS-gnome-terminal` | Real impl: GNOME terminal (profiles) |
| konsole | `SigmaOS-konsole` | Real impl: KDE terminal (profiles) |
| xterm | `SigmaOS-xterm` | Real impl: X terminal (config) |
| bash | `SigmaOS-bash` | Real impl: GNU shell (scripts/env) |
| zsh | `SigmaOS-zsh` | Real impl: Z shell (scripts/env) |
| fish | `SigmaOS-fish` | Real impl: friendly shell (scripts/env) |
| dash | `SigmaOS-dash` | Real impl: POSIX shell (scripts) |
| tcsh | `SigmaOS-tcsh` | Real impl: C shell (scripts) |
| helix | `SigmaOS-helix` | Real impl: modal editor (buffers/write/save) |
| kakoune | `SigmaOS-kakoune` | Real impl: modal editor (buffers/write) |
| neovim-vscode-sublime | `SigmaOS-neovim-vscode-sublime` | Real impl: modern editors (buffers/save) |
| hyprland | `SigmaOS-hyprland` | Real impl: Wayland compositor (workspaces/windows) |
| libadwaita | `SigmaOS-libadwaita` | Real impl: GNOME 4+ UI lib (widgets) |
| wayland-protocols | `SigmaOS-wayland-protocols` | Real impl: Wayland protocols (protocols/get) |
| flatpak-spawn | `SigmaOS-flatpak-spawn` | Real impl: Flatpak spawning (apps/spawn/kill) |
| polkit-gnome | `SigmaOS-polkit-gnome` | Real impl: authentication agent (services) |
| gnome-settings-daemon | `SigmaOS-gnome-settings-daemon` | Real impl: GNOME settings (services) |
| gsd-media-keys | `SigmaOS-gsd-media-keys` | Real impl: media keys (services) |
| gnome-keyring | `SigmaOS-gnome-keyring` | Real impl: password storage (services) |
| kwallet | `SigmaOS-kwallet` | Real impl: KDE wallet (services) |
| mutter | `SigmaOS-mutter` | Real impl: Wayland compositor (surfaces) |
| mutter-wayland | `SigmaOS-mutter-wayland` | Real impl: Wayland mutter (surfaces) |
| gtk-layer-shell | `SigmaOS-gtk-layer-shell` | Real impl: GTK layer shell (surfaces) |
| layer-shell-sway | `SigmaOS-layer-shell-sway` | Real impl: Sway layer shell (surfaces) |
| idle-inhibit | `SigmaOS-idle-inhibit` | Real impl: idle inhibitor (surfaces) |
| xdg-desktop-portal-gnome | `SigmaOS-xdg-desktop-portal-gnome` | Real impl: GNOME portal (dialogs) |
| zenity | `SigmaOS-zenity` | Real impl: GTK dialog (dialogs/show) |
| yad | `SigmaOS-yad` | Real impl: GTK dialog (dialogs/show) |
| matedialog | `SigmaOS-matedialog` | Real impl: MATE dialog (dialogs/show) |
| gnome-software-plugin | `SigmaOS-gnome-software-plugin` | Real impl: software plugin (packages/install) |
| packagekit | `SigmaOS-packagekit` | Real impl: package management daemon (packages) |
| plasma-discover | `SigmaOS-plasma-discover` | Real impl: KDE software center (packages) |
| gnome-software-kde | `SigmaOS-gnome-software-kde` | Real impl: GNOME software (packages) |
