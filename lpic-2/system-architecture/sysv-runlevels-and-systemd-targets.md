# SysVinit Runlevels and systemd Targets

A runlevel defines the operating state of a Linux system.

SysVinit uses runlevels to control which services are started or stopped.

Modern Linux distributions mainly use systemd targets instead of traditional runlevels.

## 1. SysVinit Runlevels

| Runlevel | Purpose |
|---|---|
| 0 | System shutdown |
| 1 | Single-user / rescue mode |
| 2 | Multi-user mode (distribution-dependent) |
| 3 | Multi-user mode with networking, without GUI |
| 4 | Usually unused or custom |
| 5 | Multi-user mode with GUI |
| 6 | System reboot |

**Important:** Runlevels 2, 3, 4, and 5 may have different meanings depending on the distribution.

### Traditional Directory Structure

```text
/etc/rc.d/
├── init.d/
├── rc0.d/
├── rc1.d/
├── rc2.d/
├── rc3.d/
├── rc4.d/
├── rc5.d/
└── rc6.d/
```

- `init.d/`: Contains service init scripts.
- `rc0.d/` to `rc6.d/`: Contain symbolic links to init scripts.
- `S`: Start a service.
- `K`: Stop a service.
- The number defines the execution order.

Example:

```text
S01service
K01service
```

The exact directory layout may differ between distributions.

## 2. SysVinit Configuration

On older CentOS and RHEL systems, the default runlevel was configured in:

```bash
sudo nano /etc/inittab
```

Example:

```ini
id:3:initdefault:
```

This sets runlevel 3 as the default.

This configuration is for traditional SysVinit systems and is not the normal method on modern systemd distributions.

### Useful Commands

```bash
# Show current and previous runlevel
runlevel

# Switch to runlevel 3
sudo init 3

# Switch to runlevel 5
sudo telinit 5

# Check init process
ps -p 1 -o comm=
```

`init` and `telinit` are traditional SysVinit commands. On many systemd systems, they are compatibility interfaces.

## 3. SysVinit Service Management

### Inspect Init Scripts

```bash
# List init scripts
ls -l /etc/init.d/

# List runlevel links
ls -l /etc/rc.d/rc3.d/

# Find links pointing to a service
ls -l /etc/rc.d/rc3.d/
```

### chkconfig (Older RHEL/CentOS)

```bash
# List service settings
chkconfig --list

# Disable service at startup
sudo chkconfig SERVICE off

# Enable service at startup
sudo chkconfig SERVICE on

# Set service to start in selected runlevels
sudo chkconfig --level 35 SERVICE on
```

### update-rc.d (Older Debian)

```bash
# Disable service startup
sudo update-rc.d SERVICE disable

# Enable service startup
sudo update-rc.d SERVICE enable

# Remove service startup links
sudo update-rc.d -f SERVICE remove
```

**Important:** Do not manually rename `K` links to `S` links as a general service-management method. Use the appropriate service management command.

## 4. systemd Targets

Modern Linux systems use systemd targets to define system states.

A target groups services and other units together.

| SysV Runlevel | systemd Target | Purpose |
|---|---|---|
| 0 | `poweroff.target` | Shutdown |
| 1 | `rescue.target` | Rescue mode |
| 2 | `multi-user.target` | Multi-user mode |
| 3 | `multi-user.target` | Multi-user mode |
| 4 | `multi-user.target` | Multi-user mode |
| 5 | `graphical.target` | Graphical mode |
| 6 | `reboot.target` | Reboot |

The mapping is approximate and depends on the distribution.

### Useful Commands

```bash
# Show default target
systemctl get-default

# List available targets
systemctl list-units --type=target

# List installed target unit files
systemctl list-unit-files --type=target

# Set multi-user mode as default
sudo systemctl set-default multi-user.target

# Set graphical mode as default
sudo systemctl set-default graphical.target

# Switch to multi-user mode immediately
sudo systemctl isolate multi-user.target

# Switch to graphical mode immediately
sudo systemctl isolate graphical.target
```

### Important Targets

- `poweroff.target`: Shutdown the system.
- `rescue.target`: Start a minimal rescue environment.
- `emergency.target`: Start a very minimal emergency environment.
- `multi-user.target`: Start multi-user services without a graphical login.
- `graphical.target`: Start graphical login and multi-user services.
- `reboot.target`: Reboot the system.

## 5. Service Management with systemd

```bash
# Show service status
systemctl status SERVICE

# Start a service
sudo systemctl start SERVICE

# Stop a service
sudo systemctl stop SERVICE

# Restart a service
sudo systemctl restart SERVICE

# Enable service at boot
sudo systemctl enable SERVICE

# Disable service at boot
sudo systemctl disable SERVICE

# Enable and start immediately
sudo systemctl enable --now SERVICE

# Disable and stop immediately
sudo systemctl disable --now SERVICE

# Check whether service starts at boot
systemctl is-enabled SERVICE

# List running services
systemctl list-units --type=service --state=running
```

## 6. Security and Hardening

Unused services increase the attack surface and may consume system resources.

Useful checks:

```bash
# List enabled services
systemctl list-unit-files --type=service --state=enabled

# List running services
systemctl list-units --type=service --state=running

# Show listening network sockets
sudo ss -lntup

# Check a specific service
systemctl status SERVICE
```

Disable only services that are not required:

```bash
sudo systemctl disable --now SERVICE
```

**Important:**
- Do not disable networking or SSH if they are needed for remote administration.
- Do not disable essential system services.
- Check service dependencies before making changes.
- Test changes in a virtual machine when possible.

## Quick Reference

| Task | Command |
|---|---|
| Show current SysV runlevel | `runlevel` |
| Change SysV runlevel | `telinit 3` |
| Show default systemd target | `systemctl get-default` |
| Change default target | `systemctl set-default TARGET` |
| Switch target immediately | `systemctl isolate TARGET` |
| Start a service | `systemctl start SERVICE` |
| Enable service at boot | `systemctl enable SERVICE` |
| List running services | `systemctl list-units --type=service --state=running` |
| List enabled services | `systemctl list-unit-files --state=enabled` |

**Remember:** SysVinit runlevels are the traditional method. systemd targets are the modern method used by most current Linux distributions.
