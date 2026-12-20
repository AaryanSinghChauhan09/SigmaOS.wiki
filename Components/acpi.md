# SigmaOS-acpi

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** rust

ACPI table parsing primitives for SigmaOS.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-acpi

## API surface

- enum `PowerEvent`
- enum `BatteryState`
- enum `ThermalState`
- struct `BatteryInfo`
- fn `new()`
- fn `with_remaining()`
- fn `with_state()`
- fn `with_voltage()`
- fn `with_temperature()`
- fn `percentage()`
- struct `ThermalZone`
- fn `with_trip_points()`
- fn `update_state()`
- struct `SigmaACPI`
- fn `add_battery()`
- fn `get_battery()`
- fn `get_battery_mut()`
- fn `list_batteries()`
- fn `remove_battery()`
- fn `add_thermal_zone()`
- fn `get_thermal_zone()`
- fn `get_thermal_zone_mut()`
- fn `list_thermal_zones()`
- fn `remove_thermal_zone()`
- fn `set_ac_power()`
- fn `get_ac_power()`
- fn `set_lid_state()`
- fn `get_lid_state()`
- fn `battery_count()`
- fn `thermal_zone_count()`
- fn `refresh_from_sysfs()`
- fn `init_sigmaacpi()`
- fn `get_sigmaacpi()`
- struct `AcpiEvent`
- enum `AcpiError`
- struct `AcpiManager`
- fn `add_event()`
- fn `event_count()`
- fn `get_event()`
