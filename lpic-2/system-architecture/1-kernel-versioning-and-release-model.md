# Linux Kernel Versioning and Release Model

## 1. Kernel Version Format

Modern Linux kernel versions commonly use this format:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
6.12.15
```

- **MAJOR:** Main kernel version.
- **MINOR:** Release series.
- **PATCH:** Bug fixes and security updates.

Linux kernel versioning does not strictly follow Semantic Versioning (SemVer).

## 2. Historical Odd and Even Numbering

Before kernel 2.6:

- Even minor numbers: Stable releases.
- Odd minor numbers: Development releases.

Examples:

```text
2.4.x = Stable
2.5.x = Development
```

This numbering method was abandoned with the 2.6 development model.

Since kernel 2.6, development and stabilization use a different release process.

## 3. Modern Kernel Release Types

### Mainline

- Contains new features and changes.
- Maintained by Linus Torvalds.
- Receives regular releases.

### Stable

- Includes important bug fixes and security updates.
- Maintained by the stable kernel team.
- Based on an existing mainline release.

### Longterm (LTS)

- Receives maintenance for a longer period.
- Useful for systems that need longer support.
- Support duration depends on the selected release and maintenance policy.

### Release Candidate (RC)

- A pre-release version for testing.
- Used to find problems before the final release.
- Identified by the `-rc` suffix.

Example:

```text
6.12-rc1
```

## 4. Distribution Kernel Versions

Linux distributions often add their own information to the kernel version.

Example:

```text
6.8.0-52-generic
```

The additional suffix can identify distribution-specific builds, package revisions, or kernel flavors.

A distribution may also backport security fixes and other patches without changing to the newest upstream kernel version.

## 5. Check Kernel Version

### Show Running Kernel Release

```bash
uname -r
```

### Show All System Information

```bash
uname -a
```

### Show Kernel Version Information

```bash
cat /proc/version
```

### Show Kernel Build Version

```bash
uname -v
```

## 6. Kernel Files and Directories

### /boot

Contains boot-related files, commonly including:

```bash
cd /boot
ls -lh
```

Common files:

- `vmlinuz-*`: Compressed Linux kernel image.
- `initrd.img-*` or `initramfs-*`: Initial RAM filesystem image.
- `System.map-*`: Kernel symbol address map.
- `config-*`: Kernel build configuration.

### /lib/modules

Contains kernel modules for installed kernel versions.

```bash
ls -l /lib/modules/
```

Show modules for the running kernel:

```bash
ls /lib/modules/$(uname -r)/
```

## 7. Useful Module Commands

```bash
lsmod
modinfo MODULE_NAME
```

- `lsmod`: Lists loaded kernel modules.
- `modinfo`: Shows information about a kernel module.

## 8. Quick Command Reference

| Purpose | Command |
|---|---|
| Kernel release | `uname -r` |
| Full system information | `uname -a` |
| Kernel build version | `uname -v` |
| Kernel version details | `cat /proc/version` |
| List boot files | `ls -lh /boot` |
| List installed module directories | `ls /lib/modules/` |
| Running kernel modules | `lsmod` |
| Module information | `modinfo MODULE_NAME` |

## Important Notes

- The odd/even development rule is historical.
- Modern development versions use the `-rc` suffix.
- Mainline, Stable, and Longterm describe different release and maintenance categories.
- Not every stable release is an LTS release.
- Distribution kernels may contain additional patches.
- Always check the distribution's support policy before choosing a kernel for production systems.
