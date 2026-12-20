# SigmaOS-zeromq

**Engine:** `messaging`  
**Category:** Messaging  
**Language:** rust

No GitHub description is set; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-zeromq

## API surface

- enum `MessageState`
- struct `Message`
- fn `new()`
- fn `with_state()`
- struct `SigmaMQ`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `publish()`
- fn `consume()`
- fn `acknowledge()`
- fn `mark_failed()`
- fn `remove_message()`
- fn `get_message()`
- fn `list_messages()`
- fn `list_by_queue()`
- fn `list_by_state()`
- fn `message_count()`
- fn `queue_stats()`
- fn `init_sigmamq()`
- fn `get_sigmamq()`
- fn `publish_message()`
- enum `ComponentError`
- struct `Component`
- fn `init()`
- fn `is_ready()`
- fn `run()`
- fn `reset()`
