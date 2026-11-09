# Configuration Management Component

## Overview

The SigmaOS Configuration Management system provides comprehensive configuration management inspired by Arch Linux's configuration files. It supports INI-style configuration files, centralized configuration management, and automatic configuration generation while maintaining simplicity and transparency.

## Architecture

### Design Principles

- **Simplicity**: Simple, text-based configuration files
- **Transparency**: All configuration is visible and understandable
- **User Control**: Users have full control over configuration
- **Modularity**: Configuration can be organized by component
- **Validation**: Configuration validation and error checking
- **Documentation**: Well-documented configuration options

### Configuration Management Architecture

```
┌─────────────────────────────────────┐
│         Configuration UI            │
├─────────────────────────────────────┤
│         Configuration Interface     │
├─────────────────────────────────────┤
│         Configuration Manager       │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │   Parser│ │Validator│ │Generator│ │
│  │         │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Configuration Storage       │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │   INI   │ │   YAML  │ │   JSON  │ │
│  │         │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Configuration Files         │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │pacman.conf│ │mirrorlist│ │mkinitcpio│ │
│  │         │ │         │ │.conf    │ │
│  └─────────┘ └─────────┘ └─────────┘ │
└─────────────────────────────────────┘
```

## API Reference

### Configuration Manager

```rust
/// Configuration manager
pub struct ConfigManager {
    pub configs: HashMap<String, ConfigFile>,
    pub sections: HashMap<String, ConfigSection>,
    pub config_dir: PathBuf,
    pub defaults: HashMap<String, String>,
    pub validation_rules: Vec<ValidationRule>,
}

/// Create configuration manager
pub fn new(config_dir: PathBuf) -> Result<ConfigManager, Error>

/// Initialize configuration manager
pub fn initialize(&mut self) -> Result<(), Error>

/// Load configuration file
pub fn load_config(&mut self, name: &str) -> Result<ConfigFile, Error>

/// Save configuration file
pub fn save_config(&mut self, name: &str) -> Result<(), Error>

/// Get configuration value
pub fn get_value(&self, config_name: &str, section: &str, key: &str) -> Option<String>

/// Set configuration value
pub fn set_value(&mut self, config_name: &str, section: &str, key: &str, value: String) -> Result<(), Error>

/// Get configuration section
pub fn get_section(&self, config_name: &str, section: &str) -> Option<&ConfigSection>

/// Set configuration section
pub fn set_section(&mut self, config_name: &str, section: &str, values: HashMap<String, String>) -> Result<(), Error>

/// Validate configuration
pub fn validate_config(&self, config_name: &str) -> Result<ValidationResult, Error>

/// Generate configuration file
pub fn generate_config(&self, template: &str, values: HashMap<String, String>) -> Result<String, Error>
```

### Configuration File

```rust
/// Configuration file
pub struct ConfigFile {
    pub name: String,
    pub path: PathBuf,
    pub sections: HashMap<String, ConfigSection>,
    pub comments: Vec<Comment>,
    pub format: ConfigFormat,
    pub last_modified: u64,
}

/// Configuration section
pub struct ConfigSection {
    pub name: String,
    pub values: HashMap<String, String>,
    pub comments: Vec<Comment>,
    pub enabled: bool,
}

/// Configuration formats
pub enum ConfigFormat {
    Ini,
    Yaml,
    Json,
    Toml,
}

/// Comment information
pub struct Comment {
    pub line: usize,
    pub text: String,
    pub type_: CommentType,
}

/// Comment types
pub enum CommentType {
    Line,
    Block,
    Documentation,
    Example,
}

/// Parse configuration file
pub fn parse_config(&self, content: &str) -> Result<ConfigFile, Error>

/// Generate configuration content
pub fn generate_content(&self) -> Result<String, Error>

/// Add section
pub fn add_section(&mut self, section: ConfigSection) -> Result<(), Error>

/// Remove section
pub fn remove_section(&mut self, section_name: &str) -> Result<(), Error>

/// Get section
pub fn get_section(&self, section_name: &str) -> Option<&ConfigSection>

/// Set section
pub fn set_section(&mut self, section: ConfigSection) -> Result<(), Error>
```

### Configuration Validator

```rust
/// Configuration validator
pub struct ConfigValidator {
    pub rules: Vec<ValidationRule>,
    pub errors: Vec<ValidationError>,
    pub warnings: Vec<ValidationWarning>,
}

/// Validation rule
pub struct ValidationRule {
    pub name: String,
    pub description: String,
    pub condition: ValidationCondition,
    pub severity: ValidationSeverity,
    pub message: String,
}

/// Validation conditions
pub enum ValidationCondition {
    Required,
    Optional,
    Range(u64, u64),
    Pattern(String),
    Custom(String),
}

/// Validation severity
pub enum ValidationSeverity {
    Error,
    Warning,
    Info,
}

/// Validation error
pub struct ValidationError {
    pub rule: String,
    pub message: String,
    pub location: Option<(usize, usize)>,
}

/// Validation warning
pub struct ValidationWarning {
    pub rule: String,
    pub message: String,
    pub location: Option<(usize, usize)>,
}

/// Validate configuration
pub fn validate(&mut self, config: &ConfigFile) -> Result<ValidationResult, Error>

/// Add validation rule
pub fn add_rule(&mut self, rule: ValidationRule) -> Result<(), Error>

/// Remove validation rule
pub fn remove_rule(&mut self, rule_name: &str) -> Result<(), Error>

/// Get validation errors
pub fn get_errors(&self) -> &[ValidationError]

/// Get validation warnings
pub fn get_warnings(&self) -> &[ValidationWarning]
```

### Configuration Generator

```rust
/// Configuration generator
pub struct ConfigGenerator {
    pub templates: HashMap<String, String>,
    pub generators: HashMap<String, Box<dyn ConfigGeneratorTrait>>,
}

/// Configuration generator trait
pub trait ConfigGeneratorTrait {
    fn generate(&self, values: &HashMap<String, String>) -> Result<String, Error>;
    fn validate(&self, values: &HashMap<String, String>) -> Result<(), Error>;
}

/// Register generator
pub fn register_generator(&mut self, name: String, generator: Box<dyn ConfigGeneratorTrait>) -> Result<(), Error>

/// Generate configuration
pub fn generate(&self, template_name: &str, values: &HashMap<String, String>) -> Result<String, Error>

/// Add template
pub fn add_template(&mut self, name: String, template: String) -> Result<(), Error>

/// Remove template
pub fn remove_template(&mut self, name: &str) -> Result<(), Error>

/// Get template
pub fn get_template(&self, name: &str) -> Option<&String>
```

## Configuration File Formats

### INI Format

```ini
# SigmaOS pacman configuration
# Generated by SigmaOS Configuration Manager

[options]
HoldPkg = linux linux-firmware
IgnorePkg = 
IgnoreGroup = 
NoUpgrade = 
NoExtract = 
Architecture = auto
ParallelDownloads = 5
Color = auto
CheckSpace = auto
VerbosePkgLists = false

[repositories]
SigLevel = Required DatabaseOptional
[core]
Include = /etc/pacman.d/mirrorlist
[extra]
Include = /etc/pacman.d/mirrorlist
[AUR]
SigLevel = Never
Server = https://aur.archlinux.org
```

### YAML Format

```yaml
# SigmaOS network configuration
# Generated by SigmaOS Configuration Manager

hostname: sigmaos

network:
  interfaces:
    eth0:
      dhcp: true
      ipv6: auto
      mtu: 1500
    wlan0:
      ssid: "HomeNetwork"
      password: "password123"
      priority: 10

  dns:
    nameservers:
      - 8.8.8.8
      - 8.8.4.4
    search:
      - example.com
    domain: example.com

  firewall:
    enabled: true
    rules:
      - action: accept
        protocol: tcp
        port: 22
      - action: accept
        protocol: tcp
        port: 80
      - action: drop
        protocol: all
```

### JSON Format

```json
{
  "hostname": "sigmaos",
  "network": {
    "interfaces": {
      "eth0": {
        "dhcp": true,
        "ipv6": "auto",
        "mtu": 1500
      }
    },
    "dns": {
      "nameservers": ["8.8.8.8", "8.8.4.4"],
      "search": ["example.com"],
      "domain": "example.com"
    },
    "firewall": {
      "enabled": true,
      "rules": [
        {"action": "accept", "protocol": "tcp", "port": 22},
        {"action": "accept", "protocol": "tcp", "port": 80},
        {"action": "drop", "protocol": "all"}
      ]
    }
  }
}
```

## Usage Examples

### Basic Configuration Management

```rust
use sigmaos_config::ConfigManager;
use std::path::PathBuf;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create config manager
    let mut cm = ConfigManager::new(PathBuf::from("/etc/sigmaos"))?;
    cm.initialize()?;
    
    // Load configuration
    let config = cm.load_config("pacman.conf")?;
    
    // Get configuration value
    if let Some(parallel) = cm.get_value("pacman.conf", "options", "ParallelDownloads") {
        println!("Parallel downloads: {}", parallel);
    }
    
    // Set configuration value
    cm.set_value("pacman.conf", "options", "Color", "auto".to_string())?;
    
    // Save configuration
    cm.save_config("pacman.conf")?;
    
    println!("Configuration updated successfully");
    
    Ok(())
}
```

### Configuration Validation

```rust
use sigmaos_config::ConfigValidator;
use sigmaos_config::config::{ValidationRule, ValidationCondition, ValidationSeverity};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut validator = ConfigValidator::new()?;
    
    // Add validation rules
    validator.add_rule(ValidationRule::new()
        .name("required_hostname")
        .description("Hostname is required")
        .condition(ValidationCondition::Required)
        .severity(ValidationSeverity::Error)
        .message("Hostname must be set"))?;
    
    validator.add_rule(ValidationRule::new()
        .name("valid_port")
        .description("Port must be in valid range")
        .condition(ValidationCondition::Range(1, 65535))
        .severity(ValidationSeverity::Error)
        .message("Port must be between 1 and 65535"))?;
    
    // Validate configuration
    let result = validator.validate(&config_file)?;
    
    if result.is_valid() {
        println!("Configuration is valid");
    } else {
        println!("Configuration has errors:");
        for error in result.errors {
            println!("  {}: {}", error.rule, error.message);
        }
    }
    
    Ok(())
}
```

### Configuration Generation

```rust
use sigmaos_config::ConfigGenerator;
use std::collections::HashMap;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut generator = ConfigGenerator::new()?;
    
    // Add template
    generator.add_template("pacman.conf", include_str!("templates/pacman.conf"))?;
    
    // Generate configuration
    let mut values = HashMap::new();
    values.insert("ParallelDownloads".to_string(), "5".to_string());
    values.insert("Color".to_string(), "auto".to_string());
    values.insert("VerbosePkgLists".to_string(), "false".to_string());
    
    let config = generator.generate("pacman.conf", &values)?;
    println!("{}", config);
    
    Ok(())
}
```

### Configuration File Operations

```rust
use sigmaos_config::ConfigFile;
use sigmaos_config::config::{ConfigSection, ConfigFormat};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create config file
    let mut config = ConfigFile::new("myconfig.conf", ConfigFormat::Ini)?;
    
    // Add sections
    let mut section = ConfigSection::new("options");
    section.set_value("ParallelDownloads".to_string(), "5".to_string());
    section.set_value("Color".to_string(), "auto".to_string());
    
    config.add_section(section)?;
    
    // Add comments
    config.add_comment("# My configuration file".to_string(), CommentType::Documentation)?;
    
    // Generate content
    let content = config.generate_content()?;
    println!("{}", content);
    
    // Save to file
    std::fs::write("myconfig.conf", content)?;
    
    Ok(())
}
```

## Best Practices

### Configuration Design

1. **Simplicity**: Keep configuration simple and readable
2. **Documentation**: Document all configuration options
3. **Validation**: Validate configuration values
4. **Defaults**: Provide sensible defaults
5. **Examples**: Include configuration examples

### File Organization

1. **Logical Structure**: Organize configuration by component
2. **Consistent Naming**: Use consistent naming conventions
3. **Version Control**: Track configuration changes
4. **Backup**: Backup important configuration files
5. **Documentation**: Document configuration file purposes

### Security

1. **Sensitive Data**: Protect sensitive configuration data
2. **File Permissions**: Set appropriate file permissions
3. **Encryption**: Encrypt sensitive configuration files
4. **Access Control**: Implement access controls
5. **Audit Logging**: Log configuration changes

## Troubleshooting

### Common Issues

1. **Configuration not loading**: Check file permissions and syntax
2. **Invalid values**: Check configuration validation
3. **Missing sections**: Check section names and structure
4. **Parse errors**: Check configuration syntax
5. **Permission denied**: Check file permissions

### Debugging Tools

- **Config validators**: Validate configuration files
- **Syntax checkers**: Check configuration syntax
- **Diff tools**: Compare configuration files
- **Log analysis**: Check configuration logs
- **File permissions**: Check file access permissions

## See Also

- [Configuration File Formats](config-formats.md) - File format details
- [Configuration Validation](config-validation.md) - Validation rules
- [Configuration Generation](config-generation.md) - Template system
- [Configuration Security](config-security.md) - Security measures
- [Configuration Examples](config-examples.md) - Example configurations

---

*Last updated: $(date)*
*Version: 1.0.0*
