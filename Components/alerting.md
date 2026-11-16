# SigmaOS-alerting

**Engine:** `observability`  
**Category:** Debugging  
**Language:** rust

GitHub description is a placeholder; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-alerting

## API surface

- struct `Alert`
- struct `NotificationChannel`
- struct `EscalationStep`
- struct `EscalationPolicy`
- struct `Incident`
- struct `IncidentComment`
- struct `TimelineEvent`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `AlertManager`
- struct `ManagerExport`
- struct `Monitor`
- struct `Options`
- struct `AlertRule`
- enum `AlertStatus`
- enum `AlertSeverity`
- enum `AlertSource`
- enum `ChannelType`
- enum `ChannelStatus`
- enum `EscalationTrigger`
- enum `IncidentStatus`
- enum `IncidentSeverity`
- enum `TimelineEventType`
- enum `MonitorType`
- enum `MonitorStatus`
- enum `MonitorTarget`
- enum `Mode`
- enum `RuleType`
- enum `RuleStatus`
- enum `RuleCondition`
- fn `add_alert()`
- fn `add_annotation()`
- fn `add_channel()`
- fn `add_comment()`
- fn `add_label()`
- fn `add_step()`
- fn `add_timeline_event()`
- fn `assign()`
- fn `clear_condition()`
- fn `create_alert()`
- fn `create_channel()`
- fn `create_escalation_policy()`
- fn `create_incident()`
- fn `create_monitor()`
- fn `create_rule()`
- fn `delete_alert()`
- fn `delete_channel()`
- fn `delete_escalation_policy()`
- fn `delete_incident()`
- fn `delete_monitor()`
- fn `delete_rule()`
- fn `disable()`
- fn `disable_channel()`
- fn `disable_monitor()`
- fn `disable_rule()`
