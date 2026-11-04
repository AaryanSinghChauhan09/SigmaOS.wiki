# SigmaOS Troubleshooting Guide

This guide helps you troubleshoot common issues with SigmaOS.

## 🔧 Common Issues

### Build Issues

#### Cargo Check Fails

**Problem:** `cargo check` fails with errors

**Solutions:**
1. Update Rust: `rustup update`
2. Clean build: `cargo clean`
3. Update dependencies: `cargo update`
4. Check Rust version: `rustc --version` (requires stable)

#### Missing Dependencies

**Problem:** Build fails due to missing system dependencies

**Solutions:**
```bash
# Debian/Ubuntu
sudo apt install build-essential git clang libssl-dev pkg-config

# Fedora
sudo dnf install gcc git clang openssl-devel pkg-config

# Arch
sudo pacman -S base-devel git clang openssl pkg-config
```

#### Kernel Compilation Errors

**Problem:** SigmaOS-kernel fails to compile

**Solutions:**
1. Check if klib dependency is available
2. Temporarily disable problematic modules
3. Use minimal kernel configuration
4. Check for feature flag compatibility

### Runtime Issues

#### System Won't Boot

**Problem:** System fails to boot after installation

**Solutions:**
1. Boot into recovery mode
2. Check kernel logs: `dmesg`
3. Check systemd logs: `journalctl -xb`
4. Verify bootloader configuration
5. Try older kernel version

#### Desktop Won't Start

**Problem:** Desktop environment fails to start

**Solutions:**
1. Check X11/Wayland logs
2. Verify GPU drivers are loaded
3. Check display manager status
4. Try different session type
5. Check compositor logs

#### Network Not Working

**Problem:** Network connection unavailable

**Solutions:**
1. Check network service: `systemctl status NetworkManager`
2. Restart network: `sudo systemctl restart NetworkManager`
3. Check interface: `ip link show`
4. Check DNS: `cat /etc/resolv.conf`
5. Check firewall rules

### Package Management Issues

#### Package Installation Fails

**Problem:** Cannot install packages

**Solutions:**
1. Update package lists: `sudo apt update`
2. Fix broken packages: `sudo apt --fix-broken install`
3. Check repository configuration
4. Verify network connection
5. Clear package cache

#### Dependency Conflicts

**Problem:** Package dependency conflicts

**Solutions:**
1. Hold conflicting packages
2. Use dist-upgrade carefully
3. Check aptitude for solutions
4. Review manual dependency resolution
5. Consider repository pinning

### Performance Issues

#### System Slow

**Problem:** System performance degraded

**Solutions:**
1. Check resource usage: `htop`
2. Check disk space: `df -h`
3. Check disk health: `sudo smartctl -a /dev/sda`
4. Check for runaway processes
5. Disable unnecessary services

#### High Memory Usage

**Problem:** Memory usage unusually high

**Solutions:**
1. Check memory usage: `free -h`
2. Identify memory hogs: `ps aux --sort=-%mem`
3. Check for memory leaks
4. Adjust swap configuration
5. Consider upgrading RAM

### Hardware Issues

#### Drivers Not Working

**Problem:** Hardware drivers not loaded

**Solutions:**
1. Check kernel modules: `lsmod`
2. Load module manually: `sudo modprobe <module>`
3. Check dmesg for errors
4. Install firmware packages
5. Check hardware compatibility

#### GPU Issues

**Problem:** Graphics card not working properly

**Solutions:**
1. Check GPU driver status
2. Install proprietary drivers if needed
3. Check X11/Wayland logs
4. Try different driver versions
5. Check GPU temperature

#### USB Not Recognized

**Problem:** USB devices not detected

**Solutions:**
1. Check USB devices: `lsusb`
2. Check kernel logs: `dmesg | grep -i usb`
3. Try different USB port
4. Check USB controller drivers
5. Test device on another system

### Security Issues

#### Permission Denied

**Problem:** Access denied to files or directories

**Solutions:**
1. Check file permissions: `ls -l`
2. Change ownership: `sudo chown user:group file`
3. Change permissions: `chmod 755 file`
4. Check SELinux/AppArmor status
5. Verify user groups

#### Authentication Fails

**Problem:** Cannot authenticate (login, sudo, etc.)

**Solutions:**
1. Check user exists: `id username`
2. Reset password: `sudo passwd username`
3. Check PAM configuration
4. Verify sudoers file
5. Check authentication logs

## 📊 Diagnostic Tools

### System Information

```bash
# System information
uname -a
cat /etc/os-release

# Hardware information
lscpu
lsblk
lspci
lsusb

# Memory information
free -h
cat /proc/meminfo

# Disk information
df -h
du -sh
```

### Logs

```bash
# Kernel log
dmesg
sudo dmesg -T

# System log
journalctl -xb
sudo journalctl -xe

# Application logs
/var/log/
journalctl -u <service>
```

### Network Diagnostics

```bash
# Network status
ip addr show
ip route show

# Connection test
ping -c 4 google.com
curl -I https://google.com

# DNS test
nslookup google.com
dig google.com

# Port scan
nmap localhost
```

### Process Monitoring

```bash
# Process list
ps aux
top
htop

# Process tree
pstree

# System resources
vmstat
iostat
```

## 🆘 Getting Help

### Before Asking for Help

1. Search existing issues
2. Check documentation
3. Try basic troubleshooting
4. Gather diagnostic information
5. Reproduce the issue consistently

### What to Include When Asking

- System information (OS version, kernel version)
- Hardware specifications
- Exact error messages
- Steps to reproduce
- What you've already tried
- Relevant logs
- Screenshots if applicable

### Where to Ask

- GitHub Issues: For bugs and features
- GitHub Discussions: For questions
- Wiki: For documentation
- Community forums: For general help

## 🔍 Advanced Troubleshooting

### Kernel Debugging

```bash
# Enable kernel debugging
echo 8 > /proc/sys/kernel/printk

# Load debug modules
sudo modprobe <module> dyndbg=+p

# Use ftrace
echo function > /sys/kernel/debug/tracing/current_tracer
cat /sys/kernel/debug/tracing/trace
```

### Systemd Debugging

```bash
# Check service status
systemctl status <service>

# View service logs
journalctl -u <service>

# Run service in debug mode
systemctl edit <service>
# Add: Environment=DEBUG=1
```

### Network Debugging

```bash
# Capture network traffic
sudo tcpdump -i any

# Check network statistics
netstat -tuln
ss -tuln

# Trace network connections
strace -e trace=network <command>
```

## 📚 Additional Resources

- [Home](Home.md) - Project overview
- [Getting-Started](Getting-Started.md) - Getting started guide
- [Architecture](Architecture.md) - Architecture documentation
- [Contributing](Contributing.md) - Contributing guide
- [Principles](Principles.md) - Design principles

## 🎯 Prevention Tips

1. **Keep System Updated**: Regular updates prevent many issues
2. **Backup Regularly**: Use Timeshift for system snapshots
3. **Monitor Logs**: Check logs regularly for issues
4. **Test Changes**: Test in non-production environment first
5. **Document Changes**: Keep track of system modifications

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
