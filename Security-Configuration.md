# SigmaOS Security Configuration

This document describes SigmaOS's security configuration, inspired by Arch Linux.

## 🎯 Security Configuration Philosophy

SigmaOS follows a security configuration philosophy, inspired by Arch Linux:
- **Secure by default**: Secure by default
- **Simple**: Simple security configuration
- **Flexible**: Flexible security options
- **User-controlled**: User controls security
- **Transparent**: Security is transparent

## 📐 Firewall Configuration

### ufw (Uncomplicated Firewall)
```bash
# Enable ufw
ufw enable

# Set default policies
ufw default deny incoming
ufw default allow outgoing

# Allow SSH
ufw allow ssh

# Allow HTTP
ufw allow 80/tcp

# Allow HTTPS
ufw allow 443/tcp

# Show firewall status
ufw status
```

### nftables
```bash
# nftables is the firewall backend
# nftables replaces iptables
# More flexible than ufw
# More complex configuration
```

## 🔧 SSH Configuration

### /etc/ssh/sshd_config
```bash
# /etc/ssh/sshd_config
Port 22
Protocol 2
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
X11Forwarding no
MaxAuthTries 3
```

### SSH Keys
```bash
# Generate SSH key
ssh-keygen -t ed25519

# Copy SSH key to server
ssh-copy-id username@server

# Disable password authentication
PasswordAuthentication no
```

## 🎨 Filesystem Security

### File Permissions
```bash
# Set appropriate permissions
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
chmod 700 ~/.ssh

# Set directory permissions
chmod 755 /home/username
chmod 700 /home/username/.ssh
```

### File Integrity
```bash
# Check file integrity
sha256sum file

# Check directory integrity
sha256sum directory/*

# Use AIDE for file integrity
aide --init
aide --check
```

## 📊 System Hardening

### System Updates
```bash
# Keep system updated
sigpkg update

# Install security updates
sigpkg update --security

# Monitor security advisories
sigpkg news --category security
```

### Security Auditing
```bash
# Install security tools
sigpkg install auditd

# Enable auditd
systemctl enable auditd
systemctl start auditd

# View audit logs
ausearch -m recent
```

## 🔧 Access Control

### sudo Configuration
```bash
# /etc/sudoers
# Limit sudo access
# Use sudo for administrative tasks
# Don't allow root login
PermitRootLogin no

# Require password for sudo
Defaults !targetpw
```

### User Access
```bash
# Limit user access
# Use groups for access control
# Regularly review user accounts
# Remove unused accounts
# Lock unused accounts
```

## 🔄 Security Monitoring

### Log Monitoring
```bash
# Monitor auth logs
journalctl -u sshd -f

# Monitor system logs
journalctl -f

# Monitor security logs
journalctl -p err -f
```

### Intrusion Detection
```bash
# Install intrusion detection
sigpkg install fail2ban

# Enable fail2ban
systemctl enable fail2ban
systemctl start fail2ban

# Configure fail2ban
/etc/fail2ban/jail.local
```

## 🎯 Best Practices

### Security Configuration
- Enable firewall
- Disable root SSH login
- Use SSH keys
- Keep system updated
- Regular security audits

### Security Policies
- Use strong passwords
- Use password aging
- Limit sudo access
- Monitor user activity
- Regular backups

## 🎓 Learning from Arch Linux

### Arch Linux Security
- **Secure by default**: Secure by default
- **Simple**: Simple configuration
- **Flexible**: Flexible options
- **Documented**: Well documented
- **Community**: Community security

### SigmaOS Adaptation
- Adapt Arch Linux approach
- Secure by default
- Keep configuration simple
- Provide flexible options
- Document thoroughly

## ⚠️ Security Troubleshooting

### Common Issues
- Firewall blocking legitimate traffic
- SSH not working
- Permission denied errors
- Authentication failures
- Security blocking functionality

### Troubleshooting Steps
1. Check firewall rules
2. Check SSH configuration
3. Check file permissions
4. Check logs
5. Test security settings

## 🔗 Resources

- [Security](Security.md) - Security features and best practices
- [System Configuration](System-Configuration.md) - System configuration guide
- [User Management](User-Management.md) - User management guide

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
