# Linux Kernel Module Management

## 1. Overview

Kernel modules extend Linux kernel functionality without rebuilding the entire kernel.

Common examples:
- Network drivers
- Storage drivers
- Filesystem support
- Hardware drivers

Some features are built directly into the kernel and do not appear as loadable modules.

Modules must be compatible with the running kernel.

## 2. Important Directories

```bash
/lib/modules/$(uname -r)/
```

Contains modules and dependency information for the running kernel.

Important files and directories:

- `kernel/`: Kernel module files.
- `modules.dep`: Module dependency information.
- `modules.alias`: Module aliases.
- `modules.symbols`: Module symbol information.

Check the running kernel:

```bash
uname -r
```

List installed module directories:

```bash
ls /lib/modules/
```

List modules for the running kernel:

```bash
find /lib/modules/$(uname -r)/kernel -type f
```

## 3. View Loaded Modules

### lsmod

Shows currently loaded kernel modules.

```bash
lsmod
lsmod | grep MODULE_NAME
```

### /proc/modules

Contains information about loaded modules.

```bash
cat /proc/modules
```

### /sys/module

Provides information about loaded kernel modules.

```bash
ls /sys/module/
```

Note: Built-in kernel features are not listed by `lsmod`.

## 4. Module Information – modinfo

Shows information about a module.

```bash
modinfo MODULE_NAME
modinfo -n MODULE_NAME
modinfo -d MODULE_NAME
```

- `-n`: Show module file path.
- `-d`: Show module description.

Example:

```bash
modinfo e1000e
```

## 5. Load Kernel Modules

### insmod

Loads a module using its file path.

```bash
sudo insmod /path/to/module.ko
```

Important:
- Requires the module file path.
- Does not automatically resolve dependencies.
- Mainly useful for direct module insertion and testing.

### modprobe

Loads a module by name and handles dependencies.

```bash
sudo modprobe MODULE_NAME
```

Examples:

```bash
sudo modprobe loop
sudo modprobe parport
```

Useful options:

```bash
sudo modprobe -v MODULE_NAME
sudo modprobe -n -v MODULE_NAME
```

- `-v`: Show detailed actions.
- `-n`: Dry run; show what would happen without loading the module.

## 6. Remove Kernel Modules

### rmmod

Removes a loaded module by name.

```bash
sudo rmmod MODULE_NAME
```

It does not automatically remove dependent modules.

If a module is in use, removal normally fails.

### modprobe -r

Removes a module and can also remove unused dependencies.

```bash
sudo modprobe -r MODULE_NAME
```

Example:

```bash
sudo modprobe -r ppdev
sudo modprobe -r parport_pc
sudo modprobe -r parport
```

The exact dependency order depends on the loaded modules.

Important:
- Do not force removal of a module that is in use.
- Removing a network or storage driver can interrupt system access.
- Check dependencies before removing modules.

## 7. Module Dependencies – depmod

Modules may depend on other modules.

`depmod` scans module files and updates dependency information.

```bash
sudo depmod -a
```

Important files include:

```text
modules.dep
modules.dep.bin
modules.alias
```

`modprobe` uses this information to resolve module dependencies.

Note: `depmod` updates dependency metadata; it does not load modules.

## 8. Module Configuration

### modprobe.d

Configuration files are commonly stored in:

```text
/etc/modprobe.d/
```

List configuration files:

```bash
ls /etc/modprobe.d/
```

Show current modprobe configuration:

```bash
modprobe -c
```

### Blacklist a Module

A blacklist prevents normal automatic alias-based loading of a module.

Example configuration:

```conf
blacklist MODULE_NAME
```

Save it in a file under `/etc/modprobe.d/`, for example:

```text
/etc/modprobe.d/blacklist-local.conf
```

Note: Blacklisting does not prevent every possible explicit load. Other configuration options may be needed depending on the system.

### Load Modules at Boot

Configuration file:

```text
/etc/modules-load.d/
```

Example:

```bash
sudo nano /etc/modules-load.d/local.conf
```

Add one module name per line:

```text
MODULE_NAME
```

These files are used to configure modules that should be loaded during boot.

## 9. Quick Command Reference

| Purpose | Command |
|---|---|
| Current kernel | `uname -r` |
| List loaded modules | `lsmod` |
| Module information | `modinfo MODULE_NAME` |
| Module file path | `modinfo -n MODULE_NAME` |
| Load module | `sudo modprobe MODULE_NAME` |
| Remove module | `sudo modprobe -r MODULE_NAME` |
| Direct module loading | `sudo insmod /path/module.ko` |
| Direct module removal | `sudo rmmod MODULE_NAME` |
| Update dependencies | `sudo depmod -a` |
| Show module configuration | `modprobe -c` |
| Show loaded module data | `cat /proc/modules` |
| Show module sysfs entries | `ls /sys/module/` |
| Dry-run module loading | `sudo modprobe -n -v MODULE_NAME` |

## Important Notes

- `insmod` loads a module directly and does not resolve dependencies.
- `modprobe` is preferred for normal module management.
- `rmmod` removes a module but does not manage dependent modules.
- `modprobe -r` handles removal with dependency information.
- `depmod` updates module dependency metadata.
- Modules must be compatible with the running kernel.
- Some kernel features are built in and cannot be removed as loadable modules.
- Removing hardware drivers may interrupt system operation.
