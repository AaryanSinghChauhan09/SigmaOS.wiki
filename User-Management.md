# SigmaOS User Management

This document describes SigmaOS's user management, inspired by Arch Linux.

## 🎯 User Management Philosophy

SigmaOS follows a user management philosophy, inspired by Arch Linux:
- **Standard**: Follows user management standards
- **Simple**: Simple user management
- **Secure**: Secure user management
- **Flexible**: Flexible user options
- **User-controlled**: User-controlled accounts

## 📐 User Management Basics

### User Accounts
```bash
# Add user
useradd username

# Add user with home directory
useradd -m username

# Add user with specific shell
useradd -m -s /bin/bash username

# Add user with specific UID
useradd -m -u 1000 username
```

### User Information
```bash
# List all users
cat /etc/passwd

# Show user information
id username

# Show user groups
groups username

# Show user login info
finger username
```

## 🔧 User Configuration

### User Configuration Files
```bash
# /etc/passwd - User account information
# /etc/shadow - User password information
# /etc/group - Group information
# /etc/gshadow - Group password information
# /etc/skel/ - Default user files
```

### User Home Directory
```bash
# User home directory
/home/username/

# Default user files copied from /etc/skel/
# .bashrc, .profile, .bash_profile, etc.
```

## 🎨 User Groups

### Common Groups
```bash
# wheel - Administrative access
# audio - Audio device access
# video - Video device access
# network - Network configuration
# storage - Storage device access
# games - Game access
# optical - Optical drive access
# scanner - Scanner access
```

### Add User to Groups
```bash
# Add user to wheel group
usermod -aG wheel username

# Add user to multiple groups
usermod -aG wheel,audio,video username

# Remove user from group
gpasswd -d username group
```

## 📊 Password Management

### Password Changes
```bash
# Change user password
passwd username

# Change own password
passwd

# Lock user account
passwd -l username

# Unlock user account
passwd -u username

# Force password change on next login
chage -d 0 username
```

### Password Policy
```bash
# Set password expiration
chage -M 90 username

# Set password warning days
chage -W 7 username

# Set password inactivity
chage -I 14 username

# Show password aging info
chage -l username
```

## 🔧 User Permissions

### sudo Configuration
```bash
# /etc/sudoers
# Allow wheel group to use sudo
%wheel ALL=(ALL) ALL

# Allow specific user to use sudo
username ALL=(ALL) ALL

# Allow sudo without password
%wheel ALL=(ALL) NOPASSWD: ALL
```

### File Permissions
```bash
# Change file ownership
chown username:group file

# Change directory ownership recursively
chown -R username:group directory

# Change file permissions
chmod 644 file

# Change directory permissions recursively
chmod -R 755 directory
```

## 🔄 User Administration

### User Modification
```bash
# Change user shell
usermod -s /bin/zsh username

# Change user home directory
usermod -d /new/home username

# Change user comment
usermod -c "User Comment" username

# Add user comment
usermod -a "Comment" username
```

### User Deletion
```bash
# Delete user
userdel username

# Delete user and home directory
userdel -r username

# Delete user and force
userdel -rf username
```

## 🎯 Best Practices

### User Management
- Create separate user accounts
- Use strong passwords
- Use sudo for administrative tasks
- Limit root access
- Regularly review user accounts

### Security Best Practices
- Use strong passwords
- Enable password aging
- Lock unused accounts
- Monitor user activity
- Regular security audits

## 🎓 Learning from Arch Linux

### Arch Linux User Management
- **Standard**: Follows standards
- **Simple**: Simple commands
- **Secure**: Secure by default
- **Flexible**: Flexible options
- **Documented**: Well documented

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Follow user management standards
- Keep commands simple
- Maintain security
- Document thoroughly

## ⚠️ User Troubleshooting

### Common Issues
- User cannot login
- sudo not working
- File permission issues
- Group membership issues
- Home directory issues

### Troubleshooting Steps
1. Check user account status
2. Check password status
3. Check group membership
4. Check file permissions
5. Check sudo configuration

## 🔗 Resources

- [System Configuration](System-Configuration.md) - System configuration guide
- [Security](Security.md) - Security features and best practices
- [System Service Management](System-Service-Management.md) - System service management guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
