# SigmaOS-akka

**Engine:** `language_runtime`  
**Category:** Languages  
**Language:** rust

GitHub description is a placeholder; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-akka

## API surface

- struct `ActorRef`
- struct `ActorContext`
- struct `Actor`
- struct `ActorInfo`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `ActorManager`
- struct `ManagerExport`
- struct `Message`
- struct `MessageEnvelope`
- struct `Options`
- struct `RouterConfig`
- struct `Router`
- struct `RouterStatistics`
- struct `SupervisorStrategy`
- struct `SystemConfig`
- struct `SystemStatistics`
- struct `ActorSystem`
- struct `SystemExport`
- enum `ActorState`
- enum `MessagePriority`
- enum `Mode`
- enum `RoutingStrategy`
- enum `RestartStrategy`
- enum `EscalateStrategy`
- fn `add_actor_to_router()`
- fn `add_child()`
- fn `add_header()`
- fn `add_route()`
- fn `can_restart()`
- fn `clear_mailbox()`
- fn `create_actor()`
- fn `create_actor_in_system()`
- fn `create_router()`
- fn `create_router_in_system()`
- fn `create_system()`
- fn `create_system_with_config()`
- fn `decrement_mailbox()`
- fn `delete_actor()`
- fn `delete_router()`
- fn `delete_system()`
- fn `export_data()`
- fn `fail()`
- fn `get_actor()`
- fn `get_actor_mut()`
- fn `get_actors_by_state()`
- fn `get_actors_with_high_error_count()`
- fn `get_actors_with_high_message_count()`
- fn `get_age_seconds()`
- fn `get_child_count()`
