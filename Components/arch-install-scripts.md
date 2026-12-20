# SigmaOS-arch-install-scripts

**Engine:** `messaging`  
**Category:** Messaging  
**Language:** rust

Arch install scripts port — guided install planning (disk layout, pacstrap, users, mirrors)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-arch-install-scripts

## API surface

- enum `Filesystem`
- fn `mkfs_cmd()`
- fn `mount_opts()`
- enum `PartitionTable`
- struct `Partition`
- struct `DiskLayout`
- fn `root()`
- fn `efi()`
- fn `swaps()`
- fn `validate()`
- fn `mount_plan()`
- fn `parted_commands()`
- enum `InstallError`
- struct `LocaleConfig`
- struct `UserAccount`
- fn `user()`
- fn `generate_passwd_entries()`
- fn `generate_group_entries()`
- fn `locale_conf()`
- fn `vconsole_conf()`
- fn `hostname_file()`
- fn `fstab_entries()`
- enum `InstallStep`
- struct `InstallConfig`
- struct `InstallPlan`
- fn `plan_install()`
- fn `pacstrap_cmd()`
- fn `mirrorlist()`
