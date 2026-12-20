# SigmaOS-nvme

**Engine:** `nvme_driver`  
**Category:** Drivers & Hardware  
**Language:** rust

NVMe MMIO controller, queue pairs, DMA-safe submission, and completion

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-nvme

## API surface

- enum `NvmeError`
- enum `NvmeOpcode`
- struct `NvmeCommand`
- fn `read()`
- fn `write()`
- fn `flush()`
- fn `identify()`
- struct `NvmeCompletion`
- fn `success()`
- fn `success_with_data()`
- fn `error()`
- fn `is_success()`
- struct `NvmeQueuePair`
- fn `new()`
- fn `submit()`
- fn `complete()`
- fn `poll_completion()`
- fn `pending_submissions()`
- fn `pending_completions()`
- struct `NvmeNamespace`
- fn `blocks()`
- struct `NvmeController`
- fn `add_namespace()`
- fn `create_queue()`
- fn `process_command()`
- fn `poll_queue()`
- fn `namespace()`
- fn `namespaces()`
- fn `queues()`
- fn `save_to()`
- fn `load_from()`
- fn `hex_encode()`
- fn `hex_decode()`
