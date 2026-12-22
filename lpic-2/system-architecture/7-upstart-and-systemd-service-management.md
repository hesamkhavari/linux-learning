# Upstart and systemd Service Management

Linux uses init systems to start, stop, and manage system services.

Three important init systems are:

- SysVinit: Traditional script-based init system.
- Upstart: Event-based init system.
- systemd: Modern system and service manager.

## 1. Upstart

Upstart was developed for Ubuntu as an alternative to SysVinit.

It uses events to start and stop jobs automatically.

### Main Features

- Event-based service management.
- Supports starting and stopping jobs when events occur.
- Supports legacy SysVinit scripts.
- Supports hardware and hotplug events.
- Allows jobs to start when their dependencies are ready.

Unlike traditional SysVinit scripts, Upstart does not rely only on a fixed execution order.

### Important Directories

```text
/etc/init/
```

Contains Upstart job configuration files.

Example:

```text
/etc/init/serial.conf
/etc/init/rcS.conf
```

### Upstart Commands

```bash
# List all jobs
initctl list

# Show job status
initctl status JOB

# Start a job
sudo initctl start JOB

# Stop a job
sudo initctl stop JOB

# Restart a job
sudo initctl restart JOB

# Reload job configuration
sudo initctl reload-configuration

# Show Upstart version
initctl --version
```

### Upstart Job Configuration

Example of a simple job:

```bash
sudo nano /etc/init/example.conf
```

```ini
description "Example Upstart job"

start on runlevel [2345]
stop on runlevel [016]

exec /usr/bin/example-command
```

This is a basic example. Actual jobs may require additional settings and dependencies.

## 2. Upstart History

| Distribution | Init system |
|---|---|
| Ubuntu 9.10–14.10 | Upstart |
| Ubuntu 15.04 and later | systemd |
| Debian before 8 | SysVinit by default |
| Debian 8 and later | systemd by default |
| CentOS 5 | SysVinit |
| CentOS 6 | Upstart |
| CentOS 7 and later | systemd |

**Important:** Upstart was not the default init system in Debian. Debian used SysVinit before adopting systemd as its default in Debian 8 (Jessie).

## 3. systemd

systemd is a modern system and service manager.

It is usually the first userspace process (PID 1) and manages system services, devices, sockets, mounts, and other units.

### Main Features

- Parallel service startup when dependencies allow it.
- Dependency-based service management.
- On-demand service activation.
- Service monitoring and restart policies.
- Centralized logging through journald.
- Compatibility with many SysVinit scripts.

### Unit Files

systemd uses unit files to define services and other resources.

Common unit types:

| Extension | Purpose |
|---|---|
| `.service` | System service |
| `.target` | Group of units |
| `.socket` | Socket activation |
| `.timer` | Scheduled activation |
| `.mount` | Filesystem mount |
| `.device` | Device unit |
| `.path` | Path-based activation |

### Unit File Locations

```text
/usr/lib/systemd/system/
```
Vendor-provided unit files on many distributions.

```text
/etc/systemd/system/
```
Administrator-created units and configuration overrides.

```text
/run/systemd/system/
```
Runtime unit configuration.

**Important:** `/etc/systemd/system/` is not deprecated. It is the standard location for administrator configuration and overrides.

## 4. systemctl Commands

### Service Management

```bash
# Show service status
systemctl status SERVICE

# Start a service
sudo systemctl start SERVICE

# Stop a service
sudo systemctl stop SERVICE

# Restart a service
sudo systemctl restart SERVICE

# Reload service configuration
sudo systemctl reload SERVICE

# Enable service at boot
sudo systemctl enable SERVICE

# Disable service at boot
sudo systemctl disable SERVICE

# Enable and start immediately
sudo systemctl enable --now SERVICE

# Disable and stop immediately
sudo systemctl disable --now SERVICE
```

### Important Differences

- `start`: Starts a service now.
- `stop`: Stops a service now.
- `enable`: Configures automatic startup at boot.
- `disable`: Removes automatic startup configuration.
- `restart`: Stops and starts the service again.
- `reload`: Asks the running service to reload its configuration, if supported.
- `daemon-reload`: Makes systemd reread unit files. It does not restart services.

### Unit Management

```bash
# List all service unit files
systemctl list-unit-files --type=service

# List active services
systemctl list-units --type=service

# List running services
systemctl list-units --type=service --state=running

# Show failed units
systemctl --failed

# Check whether a service is enabled
systemctl is-enabled SERVICE

# Show the unit file
systemctl cat SERVICE

# Show unit properties
systemctl show SERVICE

# Reload systemd unit files
sudo systemctl daemon-reload
```

## 5. Static, Enabled, and Disabled Units

systemd reports different unit enablement states.

| State | Meaning |
|---|---|
| enabled | Configured for automatic activation |
| disabled | Not configured for automatic activation |
| static | Cannot be enabled directly through a normal Install section |
| masked | Prevents normal activation |
| indirect | Usually activated through another unit |
| generated | Created automatically by a generator |

A **static** service is not necessarily running or enabled at boot.

It may be started automatically by another unit through dependencies or activation mechanisms.

### Mask and Unmask

```bash
# Prevent a service from being started
sudo systemctl mask SERVICE

# Remove the mask
sudo systemctl unmask SERVICE

# Check service state
systemctl is-enabled SERVICE
```

Masking is stronger than disabling. Use it only when you understand the service dependencies.

## 6. Inspect and Troubleshoot Services

```bash
# Check service status
systemctl status SERVICE

# View service logs
journalctl -u SERVICE

# Show recent service logs
journalctl -u SERVICE -n 50

# Follow service logs in real time
journalctl -u SERVICE -f

# Show logs from the current boot
journalctl -b

# List failed services
systemctl --failed

# Show service dependencies
systemctl list-dependencies SERVICE
```

## Quick Reference

| Task | Command |
|---|---|
| List Upstart jobs | `initctl list` |
| Start Upstart job | `initctl start JOB` |
| Stop Upstart job | `initctl stop JOB` |
| List systemd services | `systemctl list-units --type=service` |
| Start service | `systemctl start SERVICE` |
| Enable service | `systemctl enable SERVICE` |
| Restart service | `systemctl restart SERVICE` |
| Reload service config | `systemctl reload SERVICE` |
| Reload unit files | `systemctl daemon-reload` |
| Show failed services | `systemctl --failed` |
| View service logs | `journalctl -u SERVICE` |

**Remember:** Upstart is an event-based init system. systemd is the modern service manager used by most current Linux distributions.
