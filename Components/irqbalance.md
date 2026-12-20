# SigmaOS-irqbalance

**Engine:** `component`  
**Category:** Components  
**Language:** rust

SigmaOS SigmaOS-irqbalance component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-irqbalance

## API surface

- enum `IrqType`
- fn `as_str()`
- struct `Interrupt`
- fn `weight()`
- struct `InterruptState`
- fn `balance()`
- fn `load_distribution()`
- fn `needs_rebalance()`
- fn `should_balance()`
- fn `default_affinity()`
- fn `print_irq()`
- fn `print_irq_list()`
- enum `IrqError`
- struct `IrqSample`
- fn `total()`
- fn `parse_proc_interrupts()`
- fn `read_interrupts()`
- fn `read_affinity()`
- fn `write_affinity()`
- fn `irq_type()`
- fn `state_from_samples()`
