# SigmaOS-omarchy-printer-manager

**Engine:** `printer_manager`  
**Category:** Utilities  
**Language:** `rust`

Printer Manager for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-printer-manager

## API surface

- struct `Printer`
- struct `PrintJob`
- struct `OmarchyPrinterManager`
- enum `ConnectionKind`
- enum `PrinterState`
- enum `JobState`
- enum `PrinterError`
- fn `label()`
- fn `is_active()`
- fn `new()`
- fn `add_printer()`
- fn `get()`
- fn `printers()`
- fn `default_printer()`
- fn `remove_printer()`
- fn `set_enabled()`
- fn `set_paused()`
- fn `set_default()`
- fn `set_error()`
- fn `submit()`
- fn `process_next()`
- fn `cancel()`
- fn `hold()`
- fn `release()`
- fn `job()`
- fn `jobs()`
- fn `jobs_for()`
- fn `active_jobs()`
- fn `printer_line()`
- fn `job_line()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
- fn `queues()`
