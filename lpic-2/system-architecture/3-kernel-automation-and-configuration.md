# Kernel Automation and Configuration

Linux provides several tools to manage kernel parameters, kernel modules, and hardware events automatically.

## 1. Kernel Parameters (sysctl)

`sysctl` is used to view and change kernel parameters at runtime.

- `/proc/sys/`: Contains current kernel parameter values.
- `/proc/sys/kernel/`: Contains general kernel parameters.
- `/proc/sys/net/`: Contains network parameters.
- `/etc/sysctl.conf`: Legacy configuration file.
- `/etc/sysctl.d/*.conf`: Recommended location for persistent custom settings.
- `sysctl`: Command-line tool for managing kernel parameters.

### Important Commands

```bash
# Show all available kernel parameters
sysctl -a

# Show one parameter
sysctl kernel.hostname

# Change a parameter temporarily
sudo sysctl -w vm.panic_on_oom=0

# Enable IPv4 packet forwarding temporarily
sudo sysctl -w net.ipv4.ip_forward=1

# Load one configuration file
sudo sysctl -p /etc/sysctl.conf

# Apply all system configuration files
sudo sysctl --system
```

### Persistent Configuration

Create a custom configuration file:

```bash
sudo nano /etc/sysctl.d/99-custom.conf
```

Example:

```ini
# Enable IPv4 forwarding
net.ipv4.ip_forward = 1

# Set kernel hostname
kernel.hostname = Hesam
```

Apply the configuration:

```bash
sudo sysctl --system
```

**Important:** Changes made with `sysctl -w` are temporary. To keep them after reboot, add them to a persistent configuration file.

## 2. Kernel Module Automation

Linux uses kernel modules to add support for hardware and other kernel features.

Most hardware modules are loaded automatically when needed.

### Important Paths

| Path | Purpose |
|---|---|
| `/proc/modules` | Currently loaded modules |
| `/sys/module/` | Information about loaded modules |
| `/lib/modules/$(uname -r)/` | Modules for the current kernel |
| `/etc/modprobe.d/*.conf` | Module options and blacklist settings |
| `/etc/modules-load.d/*.conf` | Modules to load at boot |

### Useful Commands

```bash
# List loaded modules
lsmod

# Show module information
modinfo MODULE_NAME

# Load a module
sudo modprobe MODULE_NAME

# Remove a module
sudo modprobe -r MODULE_NAME

# Rebuild module dependency information
sudo depmod -a

# Show module dependencies
modprobe --show-depends MODULE_NAME
```

### Load Modules at Boot

Create a configuration file:

```bash
sudo nano /etc/modules-load.d/custom.conf
```

Add one module name per line:

```ini
MODULE_NAME
```

The `systemd-modules-load.service` reads these files during boot.

```bash
# Check the service
systemctl status systemd-modules-load.service
```

Automatic loading is normally preferred when supported by the hardware and module. Static loading is useful when a module must always be available.

## 3. Prevent Automatic Module Loading (Blacklist)

The `/etc/modprobe.d/` directory contains configuration files for `modprobe`.

Create a blacklist file:

```bash
sudo nano /etc/modprobe.d/blacklist.conf
```

Example:

```ini
# Prevent automatic loading
blacklist MODULE_NAME
```

For stronger blocking of modprobe requests, an additional rule may be used:

```ini
install MODULE_NAME /bin/false
```

**Important:**
- A blacklist can prevent automatic loading through module aliases.
- It does not necessarily block every explicit loading method.
- Never blacklist a module required by storage, networking, or the boot process without understanding the impact.
- Some boot-time changes may require rebuilding the initramfs.

## 4. udev (Device Management)

`udev` manages device events in userspace.

When hardware is connected or removed:

1. The kernel detects the device.
2. The kernel generates a device event.
3. `udev` receives the event.
4. Device information is read from `sysfs`.
5. A suitable driver module may be loaded through `modprobe`.
6. Device nodes and symbolic links are created under `/dev`.

`udev` supports automatic hardware discovery and device management. It does not guarantee that the best or newest driver is selected.

### Important Commands

```bash
# Monitor kernel and udev events
sudo udevadm monitor

# Show detailed device information
udevadm info --query=all --name=/dev/DEVICE

# Reload udev rules
sudo udevadm control --reload

# Trigger device events again
sudo udevadm trigger

# Show udev service status
systemctl status systemd-udevd
```

## 5. Hardware Identification

These commands help identify connected hardware.

```bash
# List USB devices
lsusb

# Show USB device tree
lsusb -t

# List PCI devices
lspci

# Show PCI devices and their drivers
lspci -k

# Show kernel messages
dmesg

# Follow new kernel messages in real time
sudo dmesg -w

# Show device information
lsblk

# Show block devices and filesystem information
lsblk -f
```

`lsdev` is an older utility and may not be installed on modern distributions. Prefer `lspci`, `lsusb`, `lsblk`, and `udevadm`.

## 6. Quick Reference

| Task | Command or Path |
|---|---|
| Show kernel parameters | `sysctl -a` |
| Change a parameter temporarily | `sysctl -w KEY=VALUE` |
| Persistent kernel settings | `/etc/sysctl.d/*.conf` |
| Loaded modules | `lsmod` |
| Load a module | `modprobe MODULE_NAME` |
| Remove a module | `modprobe -r MODULE_NAME` |
| Module information | `modinfo MODULE_NAME` |
| Load modules at boot | `/etc/modules-load.d/*.conf` |
| Module blacklist | `/etc/modprobe.d/*.conf` |
| Monitor device events | `udevadm monitor` |
| List USB devices | `lsusb` |
| List PCI devices | `lspci` |
| Show driver information | `lspci -k` |
| Follow kernel messages | `dmesg -w` |

## 7. Troubleshooting

If a device is detected but does not work:

1. Identify the device using `lsusb` or `lspci`.
2. Check its driver using `lspci -k` or `lsusb`.
3. Check loaded modules using `lsmod`.
4. Find module information using `modinfo`.
5. Check kernel messages using `dmesg`.
6. Monitor device events using `udevadm monitor`.
7. Check module configuration under `/etc/modprobe.d/`.
8. Check whether the module is blacklisted.

**Remember:** Device detection, driver selection, and module loading are related but different operations.
