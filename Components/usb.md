# SigmaOS-usb

**Engine:** `hardware_driver`  
**Category:** Device Drivers  
**Language:** rust

SigmaOS SigmaOS-usb

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-usb

## API surface

- enum `WriteState`
- enum `ImageFormat`
- struct `USBDevice`
- fn `new()`
- fn `set_busy()`
- fn `is_device_busy()`
- fn `is_suitable()`
- struct `WriteJob`
- fn `set_state()`
- fn `add_bytes_written()`
- fn `add_bytes_verified()`
- fn `update_progress()`
- fn `set_error()`
- fn `is_complete()`
- fn `is_failed()`
- fn `is_active()`
- struct `SigmaUSBWriter`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `add_device()`
- fn `remove_device()`
- fn `get_device()`
- fn `list_devices()`
- fn `list_suitable_devices()`
- fn `create_write_job()`
- fn `get_write_job()`
- fn `list_write_jobs()`
- fn `list_active_jobs()`
- fn `start_write_job()`
- fn `cancel_write_job()`
- fn `complete_write_job()`
- fn `fail_write_job()`
- fn `remove_write_job()`
- fn `device_count()`
- fn `write_job_count()`
- fn `init_sigmausbwriter()`
- fn `get_sigmausbwriter()`
- struct `Component`
