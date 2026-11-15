# User Management Component

## Overview

The SigmaOS User Management system provides comprehensive user and group administration inspired by Arch Linux's useradd, usermod, groupadd, and groupmod tools. It supports user creation, modification, and deletion while maintaining security and simplicity.

## Architecture

### Design Principles

- **Security First**: Strong password policies and access control
- **Simplicity**: Simple, text-based user management
- **Transparency**: All user operations are visible
- **User Control**: Users have control over their accounts
- **Modularity**: User management components can be extended
- **Auditability**: All user operations are logged

### User Management Architecture

```
┌─────────────────────────────────────┐
│         User Management UI          │
├─────────────────────────────────────┤
│         User Control Interface      │
├─────────────────────────────────────┤
│         User Manager Core           │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │   User  │ │  Group  │ │Password │ │
│  │Manager  │ │Manager  │ │Manager  │ │
│  └─────────┘ └─────────┘ └─────────┘ │
├─────────────────────────────────────┤
│         Authentication System       │
├─────────────────────────────────────┤
│         System Files                │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│  │ passwd  │ │ shadow  │ │  group  │ │
│  │         │ │         │ │         │ │
│  └─────────┘ └─────────┘ └─────────┘ │
└─────────────────────────────────────┘
```

## API Reference

### User Manager

```rust
/// User manager
pub struct UserManager {
    pub users: HashMap<String, UserInfo>,
    pub groups: HashMap<String, GroupInfo>,
    pub passwd_file: PathBuf,
    pub shadow_file: PathBuf,
    pub group_file: PathBuf,
    pub gshadow_file: PathBuf,
    pub last_sync: Option<u64>,
}

/// Create user manager
pub fn new() -> Result<UserManager, Error>

/// Load users and groups
pub fn load_system(&mut self) -> Result<(), Error>

/// Save users and groups
pub fn save_system(&self) -> Result<(), Error>

/// Add user
pub fn add_user(&mut self, user: UserInfo) -> Result<(), Error>

/// Remove user
pub fn remove_user(&mut self, username: &str, remove_home: bool) -> Result<(), Error>

/// Get user
pub fn get_user(&self, username: &str) -> Option<&UserInfo>

/// Get user mutably
pub fn get_user_mut(&mut self, username: &str) -> Option<&mut UserInfo>

/// List users
pub fn list_users(&self) -> Vec<&UserInfo>

/// List users by criteria
pub fn list_users_by_criteria(&self, criteria: UserCriteria) -> Vec<&UserInfo>
```

### User Information

```rust
/// User information
pub struct UserInfo {
    pub username: String,
    pub uid: u32,
    pub gid: u32,
    pub gecos: String,
    pub home_dir: PathBuf,
    pub shell: String,
    pub password_hash: Option<String>,
    pub password_last_changed: Option<u64>,
    pub account_expiry: Option<u64>,
    pub password_expiry: Option<u64>,
    pub groups: Vec<String>,
    pub is_locked: bool,
    pub is_system_user: bool,
    pub created_at: u64,
    pub modified_at: u64,
}

/// User criteria
pub struct UserCriteria {
    pub uid_range: Option<(u32, u32)>,
    pub is_system_user: Option<bool>,
    pub is_locked: Option<bool>,
    pub has_expired_password: Option<bool>,
    pub has_expired_account: Option<bool>,
    pub shell: Option<String>,
    pub home_dir: Option<PathBuf>,
}
```

### Group Manager

```rust
/// Group manager
pub struct GroupManager {
    pub groups: HashMap<String, GroupInfo>,
    pub group_file: PathBuf,
    pub gshadow_file: PathBuf,
}

/// Group information
pub struct GroupInfo {
    pub groupname: String,
    pub gid: u32,
    pub members: Vec<String>,
    pub is_system_group: bool,
    pub created_at: u64,
    pub modified_at: u64,
}

/// Add group
pub fn add_group(&mut self, group: GroupInfo) -> Result<(), Error>

/// Remove group
pub fn remove_group(&mut self, groupname: &str) -> Result<(), Error>

/// Get group
pub fn get_group(&self, groupname: &str) -> Option<&GroupInfo>

/// List groups
pub fn list_groups(&self) -> Vec<&GroupInfo>

/// Add user to group
pub fn add_user_to_group(&mut self, username: &str, groupname: &str) -> Result<(), Error>

/// Remove user from group
pub fn remove_user_from_group(&mut self, username: &str, groupname: &str) -> Result<(), Error>
```

### Password Manager

```rust
/// Password manager
pub struct PasswordManager {
    pub password_policy: PasswordPolicy,
    pub password_history: Vec<String>,
}

/// Password policy
pub struct PasswordPolicy {
    pub min_length: usize,
    pub max_length: usize,
    pub require_uppercase: bool,
    pub require_lowercase: bool,
    pub require_digits: bool,
    pub require_special: bool,
    pub min_age: u32,
    pub max_age: u32,
    pub history_size: usize,
    pub lockout_attempts: u32,
    pub lockout_duration: u32,
}

/// Set password
pub fn set_password(&mut self, username: &str, password: &str) -> Result<(), Error>

/// Change password
pub fn change_password(&mut self, username: &str, old_password: &str, new_password: &str) -> Result<(), Error>

/// Verify password
pub fn verify_password(&self, username: &str, password: &str) -> Result<bool, Error>

/// Lock user
pub fn lock_user(&mut self, username: &str) -> Result<(), Error>

/// Unlock user
pub fn unlock_user(&mut self, username: &str) -> Result<(), Error>

/// Check password strength
pub fn check_password_strength(&self, password: &str) -> PasswordStrength
```

## Configuration

### User Configuration

```rust
/// User configuration
pub struct UserConfig {
    pub default_shell: String,
    pub default_home: PathBuf,
    pub default_groups: Vec<String>,
    pub password_policy: PasswordPolicy,
    pub password_hashing: HashingAlgorithm,
    pub useradd_options: Vec<String>,
    pub usermod_options: Vec<String>,
}

/// Hashing algorithms
pub enum HashingAlgorithm {
    Sha512,
    Sha256,
    Md5,
    Blowfish,
    Argon2,
}
```

## Usage Examples

### Creating a User

```rust
use sigmaos_user::UserManager;
use sigmaos_user::config::UserInfo;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut um = UserManager::new()?;
    um.load_system()?;
    
    // Create user
    let user = UserInfo::new("john.doe", 1001, 1001)
        .gecos("John Doe")
        .shell("/bin/bash")
        .home_dir(Path::new("/home/john.doe"))
        .password_hash("$6$hashedpassword")
        .add_group("wheel")
        .add_group("users");
    
    um.add_user(user)?;
    um.save_system()?;
    
    println!("User created successfully");
    
    Ok(())
}
```

### Managing Groups

```rust
use sigmaos_user::UserManager;
use sigmaos_user::config::GroupInfo;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut um = UserManager::new()?;
    um.load_system()?;
    
    // Create group
    let group = GroupInfo::new("developers", 1001)
        .add_member("john.doe")
        .add_member("jane.smith");
    
    um.add_group(group)?;
    
    // Add user to group
    um.add_user_to_group("bob.johnson", "developers")?;
    
    um.save_system()?;
    
    println!("Group management completed");
    
    Ok(())
}
```

### Password Management

```rust
use sigmaos_user::PasswordManager;
use sigmaos_user::config::PasswordPolicy;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut pm = PasswordManager::new(PasswordPolicy::default())?;
    
    // Set password
    pm.set_password("john.doe", "SecureP@ssw0rd123")?;
    
    // Verify password
    let valid = pm.verify_password("john.doe", "SecureP@ssw0rd123")?;
    println!("Password valid: {}", valid);
    
    // Check password strength
    let strength = pm.check_password_strength("SecureP@ssw0rd123");
    println!("Password strength: {:?}", strength);
    
    // Change password
    pm.change_password("john.doe", "SecureP@ssw0rd123", "NewP@ssw0rd456")?;
    
    Ok(())
}
```

### User Information

```rust
use sigmaos_user::UserManager;
use sigmaos_user::config::UserCriteria;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let um = UserManager::new()?;
    um.load_system()?;
    
    // Get user info
    if let Some(user) = um.get_user("john.doe") {
        println!("Username: {}", user.username);
        println!("UID: {}", user.uid);
        println!("GID: {}", user.gid);
        println!("GECOS: {}", user.gecos);
        println!("Home: {}", user.home_dir.display());
        println!("Shell: {}", user.shell);
        println!("Groups: {:?}", user.groups);
        println!("Locked: {}", user.is_locked);
    }
    
    // List users by criteria
    let criteria = UserCriteria::new()
        .uid_range(1000, 2000)
        .is_system_user(false)
        .is_locked(false);
    
    let users = um.list_users_by_criteria(criteria);
    for user in users {
        println!("User: {} (UID: {})", user.username, user.uid);
    }
    
    Ok(())
}
```

## Best Practices

### User Creation

1. **Unique UIDs**: Ensure each user has a unique UID
2. **Strong Passwords**: Use strong password policies
3. **Minimal Groups**: Assign only necessary groups
4. **Home Directory**: Create appropriate home directories
5. **Shell Selection**: Choose appropriate shells

### Security

1. **Password Policies**: Implement strong password policies
2. **Account Lockout**: Implement account lockout mechanisms
3. **Audit Logging**: Log all user operations
4. **Least Privilege**: Grant minimal necessary permissions
5. **Regular Reviews**: Regularly review user accounts

### Group Management

1. **Logical Grouping**: Group users by function or department
2. **Minimal Membership**: Keep group membership minimal
3. **Regular Cleanup**: Remove unused groups
4. **Documentation**: Document group purposes
5. **Access Control**: Implement proper access controls

## Troubleshooting

### Common Issues

1. **User can't login**: Check password, account status, and shell
2. **Permission denied**: Check group membership and file permissions
3. **Home directory issues**: Check directory permissions and ownership
4. **Password problems**: Check password policy and hash format
5. **Group membership issues**: Check group file and user groups

### Debugging Tools

- **passwd**: Check password information
- **id**: Show user and group IDs
- **groups**: Show user group membership
- **finger**: Show user information
- **last**: Show login history

## See Also

- [Authentication System](authentication-system.md) - Login and authentication
- [Permission Management](permission-management.md) - File permissions
- [Group Management](group-management.md) - Group administration
- [Password Policies](password-policies.md) - Password requirements
- [User Security](user-security.md) - Security measures

---

*Last updated: $(date)*
*Version: 1.0.0*
