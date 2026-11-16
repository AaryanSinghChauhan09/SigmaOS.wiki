# SigmaOS-vulkan-loader

**Engine:** `system_library`  
**Category:** System Libraries  
**Language:** rust

Vulkan loader: ICD and layer dispatch

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-vulkan-loader

## API surface

- struct `VulkanLayer`
- struct `Event`
- struct `VulkanLoader`
- enum `VulkanLoaderError`
- fn `add_event()`
- fn `add_vulkan_layer()`
- fn `event_count()`
- fn `get_event()`
- fn `get_vulkan_layer()`
- fn `new()`
- fn `vulkan_layer_count()`
