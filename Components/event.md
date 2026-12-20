# SigmaOS-event

**Engine:** `common_lib`  
**Category:** Developer Tools  
**Language:** unknown

Typed pub/sub EventBus with wildcard topics, unsubscribe, bounded history; publish/repl/stats CLI

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-event

## API surface

- struct `Event`
- struct `Subscription`
- struct `EventBus`
- fn `new()`
- fn `subscribe()`
- fn `publish()`
- fn `history()`
- fn `subscriber_count()`
- fn `delivered_count()`
- enum `EventType`
- enum `EventAction`
- struct `SystemEvent`
- fn `with_timestamp()`
- struct `SigmaEvent`
- fn `start()`
- fn `stop()`
- fn `is_running()`
- fn `emit_event()`
- fn `remove_event()`
- fn `get_event()`
- fn `list_events()`
- fn `list_by_type()`
- fn `list_by_action()`
- fn `event_count()`
- fn `event_stats()`
- fn `init_sigmaevent()`
- fn `get_sigmaevent()`
- fn `emit_system_event()`
