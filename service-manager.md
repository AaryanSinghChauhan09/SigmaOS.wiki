# Service Manager Component

## Overview

The SigmaOS Service Manager provides comprehensive service lifecycle management inspired by Arch Linux's systemd. It supports service dependencies, restart policies, and resource limits while maintaining simplicity and reliability.

## Architecture

### Design Principles

- **Single Responsibility**: Each service has one clear purpose
- **Dependency Management**: Proper handling of service dependencies
- **Fault Tolerance**: Services restart automatically on failure
- **Resource Management**: Enforce resource limits and priorities
- **Transparency**: All service operations are visible
- **User Control**: Users have full control over services

### Service Manager Architecture

```
┌─────────────────────────────────────┐
│         Service Manager UI          │
├─────────────────────────────────────┤
│         Service Control Interface   │
├─────────────────────────────────────┤
│         Service Manager Core        │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │Service  │ │Dependency│ │Resource │ │
│  │Registry │ │Resolver │ │Manager  │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Process Management          │
├─────────────────────────────────────┤
│         System Services             │
└─────────────────────────────────────┘
```

## API Reference

### Service Manager Core

```rust
/// Service manager
pub struct ServiceManager {
    pub services: HashMap<String, Service>,
    pub dependency_graph: DependencyGraph,
    pub resource_manager: ResourceManager,
    pub event_bus: EventBus,
}

/// Create service manager
pub fn new() -> Result<ServiceManager, Error>

/// Register service
pub fn register_service(&mut self, service: Service) -> Result<(), Error>

/// Unregister service
pub fn unregister_service(&mut self, name: &str) -> Result<(), Error>

/// Start service
pub fn start_service(&mut self, name: &str) -> Result<(), Error>

/// Stop service
pub fn stop_service(&mut self, name: &str) -> Result<(), Error>

/// Restart service
pub fn restart_service(&mut self, name: &str) -> Result<(), Error>

/// Get service status
pub fn get_service_status(&self, name: &str) -> Result<ServiceStatus, Error>

/// List services
pub fn list_services(&self) -> Vec<&Service>

/// List running services
pub fn list_running_services(&self) -> Vec<&Service>
```

### Service Definition

```rust
/// Service definition
pub struct Service {
    pub name: String,
    pub description: String,
    pub service_type: ServiceType,
    pub exec_start: String,
    pub exec_stop: Option<String>,
    pub restart_policy: RestartPolicy,
    pub dependencies: Vec<String>,
    pub wanted_by: Vec<String>,
    pub environment: HashMap<String, String>,
    pub resource_limits: ResourceLimits,
    pub security_options: SecurityOptions,
    pub status: ServiceStatus,
}

/// Service types
pub enum ServiceType {
    Simple,
    Forking,
    Notify,
    Idle,
    Dbus,
    Socket,
    Timer,
    Path,
}

/// Restart policies
pub enum RestartPolicy {
    No,
    OnSuccess,
    OnFailure,
    OnAbnormal,
    OnWatchdog,
    OnAbort,
    Always,
}

/// Service status
pub enum ServiceStatus {
    Inactive,
    Activating,
    Active,
    Deactivating,
    Failed,
    Unknown,
}
```

### Dependency Management

```rust
/// Dependency graph
pub struct DependencyGraph {
    pub dependencies: HashMap<String, Vec<String>>,
    pub dependents: HashMap<String, Vec<String>>,
}

/// Add dependency
pub fn add_dependency(&mut self, service: &str, depends_on: &str) -> Result<(), Error>

/// Remove dependency
pub fn remove_dependency(&mut self, service: &str, depends_on: &str) -> Result<(), Error>

/// Get dependencies
pub fn get_dependencies(&self, service: &str) -> Vec<String>

/// Get dependents
pub fn get_dependents(&self, service: &str) -> Vec<String>

/// Check for circular dependencies
pub fn has_circular_dependency(&self, service: &str) -> bool
```

### Resource Management

```rust
/// Resource limits
pub struct ResourceLimits {
    pub cpu_limit: Option<f64>,
    pub memory_limit: Option<u64>,
    pub io_limit: Option<u64>,
    pub tasks_limit: Option<u32>,
    pub nice_level: Option<i32>,
    pub oom_score: Option<i32>,
}

/// Set resource limits
pub fn set_resource_limits(&mut self, service: &str, limits: ResourceLimits) -> Result<(), Error>

/// Get resource usage
pub fn get_resource_usage(&self, service: &str) -> Result<ResourceUsage, Error>
```

## Configuration

### Service Configuration

```rust
/// Service configuration
pub struct ServiceConfig {
    pub name: String,
    pub description: String,
    pub service_type: ServiceType,
    pub exec_start: String,
    pub exec_stop: Option<String>,
    pub restart_policy: RestartPolicy,
    pub dependencies: Vec<String>,
    pub wanted_by: Vec<String>,
    pub environment: HashMap<String, String>,
    pub resource_limits: ResourceLimits,
    pub security_options: SecurityOptions,
    pub working_directory: Option<PathBuf>,
    pub user: Option<String>,
    pub group: Option<String>,
}

/// Security options
pub struct SecurityOptions {
    pub no_new_privileges: bool,
    pub private_tmp: bool,
    pub protect_system: bool,
    pub protect_home: bool,
    pub read_only_paths: Vec<PathBuf>,
    pub read_write_paths: Vec<PathBuf>,
}
```

## Usage Examples

### Creating a Service

```rust
use sigmaos_service::ServiceManager;
use sigmaos_service::config::ServiceConfig;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create service manager
    let mut sm = ServiceManager::new()?;
    
    // Define service
    let service = ServiceConfig::new()
        .name("my-service")
        .description("My custom service")
        .service_type(ServiceType::Simple)
        .exec_start("/usr/bin/my-service")
        .restart_policy(RestartPolicy::Always)
        .dependencies(vec!["network.target"])
        .wanted_by(vec!["multi-user.target"]);
    
    // Register service
    sm.register_service(service)?;
    
    // Start service
    sm.start_service("my-service")?;
    
    println!("Service started successfully");
    
    Ok(())
}
```

### Managing Dependencies

```rust
use sigmaos_service::ServiceManager;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut sm = ServiceManager::new()?;
    
    // Register services with dependencies
    sm.register_service(ServiceConfig::new()
        .name("database")
        .exec_start("/usr/bin/database")
        .wanted_by(vec!["multi-user.target"])
    )?;
    
    sm.register_service(ServiceConfig::new()
        .name("web-server")
        .exec_start("/usr/bin/web-server")
        .dependencies(vec!["database"])
        .wanted_by(vec!["multi-user.target"])
    )?;
    
    // Start web-server (will automatically start database)
    sm.start_service("web-server")?;
    
    // Check status
    let db_status = sm.get_service_status("database")?;
    let web_status = sm.get_service_status("web-server")?;
    
    println!("Database: {:?}", db_status);
    println!("Web Server: {:?}", web_status);
    
    Ok(())
}
```

### Resource Management

```rust
use sigmaos_service::ServiceManager;
use sigmaos_service::config::ResourceLimits;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut sm = ServiceManager::new()?;
    
    // Set resource limits
    let limits = ResourceLimits::new()
        .cpu_limit(0.5) // 50% CPU
        .memory_limit(1024 * 1024 * 1024) // 1GB RAM
        .tasks_limit(100);
    
    sm.set_resource_limits("my-service", limits)?;
    
    // Get resource usage
    let usage = sm.get_resource_usage("my-service")?;
    println!("CPU: {}%", usage.cpu_percent);
    println!("Memory: {} MB", usage.memory_bytes / (1024 * 1024));
    
    Ok(())
}
```

### Service Monitoring

```rust
use sigmaos_service::ServiceManager;
use sigmaos_service::events::ServiceEvent;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut sm = ServiceManager::new()?;
    
    // Subscribe to service events
    sm.subscribe_to_events(|event| {
        match event {
            ServiceEvent::Started { service } => {
                println!("Service {} started", service);
            }
            ServiceEvent::Stopped { service } => {
                println!("Service {} stopped", service);
            }
            ServiceEvent::Failed { service, error } => {
                println!("Service {} failed: {}", service, error);
            }
            _ => {}
        }
    });
    
    // Start service
    sm.start_service("my-service")?;
    
    // Monitor service
    loop {
        let status = sm.get_service_status("my-service")?;
        println!("Status: {:?}", status);
        std::thread::sleep(std::time::Duration::from_secs(1));
    }
    
    Ok(())
}
```

## Best Practices

### Service Design

1. **Single Responsibility**: Each service should have one clear purpose
2. **Proper Dependencies**: Declare all dependencies explicitly
3. **Resource Limits**: Set appropriate resource limits
4. **Restart Policies**: Choose appropriate restart policies
5. **Security Options**: Enable security features

### Service Management

1. **Regular Monitoring**: Monitor service health and performance
2. **Dependency Management**: Ensure proper startup order
3. **Resource Management**: Monitor and adjust resource limits
4. **Error Handling**: Handle service failures gracefully
5. **Logging**: Enable comprehensive logging

### Security

1. **Least Privilege**: Run services with minimal privileges
2. **Secure Defaults**: Enable security options by default
3. **Input Validation**: Validate all service inputs
4. **Resource Limits**: Prevent resource exhaustion
5. **Audit Logging**: Log all service operations

## Troubleshooting

### Common Issues

1. **Service won't start**: Check dependencies and permissions
2. **Service crashes**: Check logs and resource limits
3. **Dependency conflicts**: Resolve circular dependencies
4. **Resource exhaustion**: Adjust resource limits
5. **Permission denied**: Check file permissions and ownership

### Debugging Tools

- **Service logs**: Check system logs for service messages
- **Status commands**: Use `systemctl status` equivalent
- **Dependency graph**: Visualize service dependencies
- **Resource monitoring**: Monitor CPU, memory, and I/O usage
- **Event tracing**: Track service events and state changes

## See Also

- [Process Management](process-management.md) - Process control
- [Dependency Resolution](dependency-resolution.md) - Dependency handling
- [Resource Management](resource-management.md) - Resource limits
- [Service Configuration](service-configuration.md) - Configuration options
- [Event System](event-system.md) - Event handling

---

*Last updated: $(date)*
*Version: 1.0.0*
