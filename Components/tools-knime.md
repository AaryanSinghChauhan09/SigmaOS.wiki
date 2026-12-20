# SigmaOS-tools-knime

**Engine:** `component`  
**Category:** Components  
**Language:** rust

KNIME-style workflow pipeline engine with normalization and filter nodes

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-tools-knime

## API surface

- trait `KnimeNode`
- struct `MinMaxNormalizationNode`
- struct `FilterNode`
- struct `KnimePipeline`
- fn `new()`
- fn `add_node()`
- fn `execute()`
