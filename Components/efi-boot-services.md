# SigmaOS-efi-boot-services

**Engine:** `boot`  
**Category:** Boot  
**Language:** rust

efi boot services component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-efi-boot-services

## API surface

- struct `BootEntry`
- struct `EfiBoot`
- fn `parse_efibootmgr()`
- fn `current_boot()`
- fn `in_order()`
- fn `entry()`
- fn `order_position()`
- fn `validate_order()`
- struct `Efivar`
- fn `list_efivars()`
- fn `boot_efivars()`
- fn `boot_order_argv()`
