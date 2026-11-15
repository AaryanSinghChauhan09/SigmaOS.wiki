# Userland & Syscalls

Ring-3 user programs run on isolated per-process page directories and
reach the kernel via `int 0x80`. ABI: `eax`=nr, args in `ebx/ecx/edx`,
return in `eax` (0/-1 or value).

## Syscall table (28)

| nr | name | args | result |
|----|------|------|--------|
| 0 | SYS_EXIT | — | terminate |
| 1 | SYS_WRITE | ebx=ptr | NUL-string write to console |
| 2 | SYS_GETCHAR | — | blocking char |
| 3 | SYS_TICKS | — | PIT tick count |
| 4 | SYS_OPEN | ebx=name | fd or -1 |
| 5 | SYS_READ | ebx=fd, ecx=buf, edx=len | bytes read |
| 6 | SYS_CLOSE | ebx=fd | 0/-1 |
| 7 | SYS_SEEK | ebx=fd, ecx=off | 0/-1 |
| 8 | SYS_WRITE_LEN | ebx=ptr, ecx=len | binary-safe write |
| 9 | SYS_UNLINK | ebx=name | delete file |
| 10 | SYS_MKDIR | ebx=name | create dir |
| 11 | SYS_CREAT | ebx=name | create empty file |
| 12 | SYS_WRITE_FILE | ebx=name, ecx=buf, edx=len | create/overwrite (multi-cluster, ≤1MB) |
| 13 | SYS_RENAME | ebx=old, ecx=new | rename in cwd |
| 14 | SYS_APPEND | ebx=name, ecx=buf, edx=len | append to file |
| 15 | SYS_FSTAT | ebx=fd | size in eax, -1 bad fd |
| 16 | SYS_STAT | ebx=name | size in eax, -1 err |
| 17 | SYS_GETCWD | ebx=buf, ecx=len | cwd string, eax=len |
| 18 | SYS_CHDIR | ebx=name | chdir, eax=0/-1 |
| 19 | SYS_READDIR | ebx=buf, ecx=len | "name\n" list of cwd |
| 20 | SYS_READDIRX | ebx=buf, ecx=len | "d|f name size\n" records |
| 21 | SYS_STATFS | ebx=buf | 3xu32 {free,total,clus_bytes} |
| 22 | SYS_UNAME | ebx=buf, ecx=len | uname string |
| 23 | SYS_STATX | ebx=name | eax=(is_dir<<31)\|size, -1 |
| 24 | SYS_LINK | ebx=old, ecx=new | hardlink, eax=0/-1 |
| 25 | SYS_RMDIR | ebx=name | remove empty dir, eax=0/-1 |
| 26 | SYS_TRUNC | ebx=name, ecx=size | shrink file, eax=0/-1 |
| 27 | SYS_CHMOD | ebx=name, ecx=mode | FAT RO attr, eax=0/-1 |

## User programs (userdisk, FAT12)

| file | syscall demo |
|------|--------------|
| HELLO.BIN / ELFHELLO.ELF | console output (flat + ELF32) |
| CAT.BIN | open/read/close file |
| RM.BIN / MKDIR.BIN / TOUCH.BIN | unlink / mkdir / creat |
| MV.BIN | rename |
| APPEND.BIN | append |
| STAT.BIN | stat |
| PWD.BIN / CD.BIN | getcwd / chdir |

Build: `make -C user` (32-bit gcc, `objcopy -O binary`, PIC `call/pop`
for string refs). Image: `scripts/make_userdisk.sh` →
`sigmaos-userdisk.img`.
