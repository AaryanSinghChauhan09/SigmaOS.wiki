# SigmaOS-numa-management

**Engine:** `kernel_subsystem`  
**Category:** Kernel  
**Language:** rust

numa management component

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-numa-management

## API surface

- struct `NumaNode`
- fn `mem_total_gb()`
- fn `mem_free_gb()`
- fn `parse_cpulist()`
- fn `parse_node_meminfo()`
- fn `topology()`
- fn `local_node()`
- fn `cpu_only_nodes()`
- fn `mem_imbalance()`
