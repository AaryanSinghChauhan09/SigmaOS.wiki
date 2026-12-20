# SigmaOS-volume-manager

**Engine:** `sysadmin`  
**Category:** System Services  
**Language:** unknown

LVM model — PV/VG/LV metadata, allocation, thin pools

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-volume-manager

## API surface

- fn `find_backend()`
- fn `run_backend()`
- enum `PVState`
- enum `VGState`
- enum `LVState`
- struct `PhysicalVolume`
- fn `new()`
- fn `set_state()`
- fn `allocate()`
- fn `free_space()`
- fn `used()`
- struct `VolumeGroup`
- fn `update_size()`
- fn `update_counts()`
- struct `LogicalVolume`
- fn `set_mount_point()`
- fn `is_active()`
- struct `SigmaLVM`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `add_pv()`
- fn `remove_pv()`
- fn `get_pv()`
- fn `list_pvs()`
- fn `list_pvs_by_vg()`
- fn `create_vg()`
- fn `remove_vg()`
- fn `get_vg()`
- fn `list_vgs()`
- fn `extend_vg()`
- fn `create_lv()`
- fn `remove_lv()`
- fn `get_lv()`
- fn `list_lvs()`
- fn `list_lvs_by_vg()`
- fn `activate_lv()`
- fn `deactivate_lv()`
- fn `pv_count()`
- fn `vg_count()`
