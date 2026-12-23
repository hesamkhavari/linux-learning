# Bootloader Recovery and Network Boot

A bootloader loads the Linux kernel and initramfs during system startup.

This document covers GRUB Legacy, GRUB2, alternative bootloaders, and PXE network boot.

## 1. GRUB Legacy (Version 0.97)

GRUB Legacy was used by older Linux distributions, such as CentOS 5 and CentOS 6.

### Configuration Files

```text
/etc/grub.conf
/boot/grub/grub.conf
/boot/grub/device.map
```

On some distributions, `/etc/grub.conf` is a symbolic link to `/boot/grub/grub.conf`.

Example configuration:

```ini
default=0
timeout=5

title Linux
    root (hd0,0)
    kernel /vmlinuz-VERSION ro root=/dev/DEVICE
    initrd /initrd-VERSION.img
```

- `root`: Partition containing the kernel and initrd files.
- `kernel`: Kernel image and kernel parameters.
- `initrd`: Initial RAM disk image.
- `default`: Default boot menu entry.
- `timeout`: Boot menu waiting time.

GRUB Legacy disk and partition numbering starts from zero.

### Backup Configuration

```bash
# Check GRUB version
grub-install --version

# Back up configuration
sudo cp -a /boot/grub/grub.conf /boot/grub/grub.conf.backup

# Check configuration
cat /etc/grub.conf
```

### Booting from the GRUB Legacy Console

If the GRUB configuration is unavailable, the system may open the `grub>` console.

Basic commands:

```text
grub> root (hd0,0)
grub> kernel /vmlinuz-VERSION root=/dev/ROOT_DEVICE ro
grub> initrd /initrd-VERSION.img
grub> boot
```

Use the actual kernel and initrd filenames from the installed system.

**Important:** The GRUB `root` command selects the partition containing boot files. The Linux `root=` kernel parameter identifies the actual Linux root filesystem. They are not necessarily the same partition.

## 2. GRUB2

GRUB2 is the modern GRUB bootloader used by current Linux distributions.

Examples:
- CentOS 7 and later.
- Ubuntu 9.10 and later.
- Debian 8 and later.

### Important Files and Directories

| Path | Purpose |
|---|---|
| `/etc/default/grub` | Main GRUB settings |
| `/etc/grub.d/` | Scripts used to generate configuration |
| `/boot/grub/grub.cfg` | Common Debian/Ubuntu BIOS configuration path |
| `/boot/grub2/grub.cfg` | Common RHEL-family configuration path |
| `/boot/efi/EFI/` | UEFI boot files |

The exact paths depend on the distribution and firmware mode.

**Important:** Do not edit the generated `grub.cfg` directly. Change the source configuration and regenerate it.

## 3. GRUB2 Console Commands

Press `C` in the GRUB menu to open the GRUB command line.

### Identify Partitions

```text
grub> ls
grub> ls (hd0,1)/
grub> ls (hd0,1)/boot/
grub> set
```

GRUB2 disk numbering starts from zero, but partition numbering starts from one.

Examples:

```text
(hd0,1)
(hd0,2)
(hd1,gpt1)
(hd0,msdos1)
```

### Temporary Boot

Example:

```text
grub> set root=(hd0,1)
grub> linux /boot/vmlinuz-VERSION root=/dev/ROOT_DEVICE ro
grub> initrd /boot/initrd.img-VERSION
grub> boot
```

The kernel and initramfs filenames must match the installed kernel version.

### GRUB Rescue Mode

The `grub rescue>` prompt is a limited environment.

Useful commands:

```text
grub rescue> ls
grub rescue> set
grub rescue> set root=(hd0,1)
grub rescue> set prefix=(hd0,1)/boot/grub
grub rescue> insmod normal
grub rescue> normal
```

The `prefix` path depends on where GRUB modules are stored. On some systems, the directory may be `/boot/grub2`.

**Important:** A temporary boot does not permanently repair GRUB. After booting Linux, repair the bootloader configuration and installation if necessary.

## 4. GRUB2 Configuration and Recovery

### Debian / Ubuntu

```bash
# Update GRUB configuration
sudo update-grub

# Generate configuration manually
sudo grub-mkconfig -o /boot/grub/grub.cfg

# Show current boot mode
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS
```

### RHEL / CentOS / Fedora

```bash
# Generate GRUB configuration
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

# Check installed kernels
ls /boot/vmlinuz*
```

### Reinstall GRUB

On BIOS-based systems, after identifying the correct boot disk:

```bash
sudo grub-install /dev/DISK
```

Use the whole disk, not a normal Linux partition.

On UEFI systems, reinstall the appropriate EFI GRUB and shim packages using the distribution's documented procedure.

**Warning:** Do not use the BIOS installation procedure blindly on UEFI systems, especially when Secure Boot is enabled.

### Rescue Environment

A common recovery workflow is:

1. Boot from installation or rescue media.
2. Identify the installed Linux root and boot partitions.
3. Mount the installed system.
4. Mount separate `/boot` and EFI System Partition if present.
5. Enter the installed system with `chroot`.
6. Repair GRUB and regenerate its configuration.

Example inspection commands:

```bash
lsblk -f
blkid
findmnt
```

The exact mount and repair commands depend on the partition layout, filesystem, distribution, and firmware mode.

## 5. Alternative Bootloaders

### LILO (Linux Loader)

LILO is an older Linux bootloader that was widely used before GRUB.

Important characteristics:

- Uses `/etc/lilo.conf`.
- Requires running `lilo` after configuration changes.
- Does not dynamically read its configuration at every boot like GRUB.

### SYSLINUX Family

| Bootloader | Main Purpose |
|---|---|
| SYSLINUX | Booting from FAT filesystems |
| EXTLINUX | Booting from Linux filesystems |
| ISOLINUX | Booting from ISO9660 media |
| PXELINUX | Network boot using PXE |

These tools are part of the SYSLINUX project.

## 6. PXE Network Boot

PXE means Preboot Execution Environment.

It allows a computer to start over a network without requiring a local operating system on its disk.

Common uses:
- Network-based OS installation.
- Diskless workstations.
- Automated system deployment.
- Centralized boot environments.

### Requirements

| Component | Purpose |
|---|---|
| PXE Client | Computer starting from the network |
| DHCP Server | Provides IP address and boot information |
| TFTP Server | Transfers initial boot files |
| Bootloader | Loads kernel and initramfs |
| Installation Server | Provides installation files or root filesystem |

An NFS server may provide a remote root filesystem. HTTP, HTTPS, FTP, and other services may provide installation files.

### PXE Boot Process

1. Client firmware starts network boot.
2. Client sends a DHCP request.
3. DHCP provides network settings and boot server information.
4. Client downloads the network bootloader.
5. Bootloader downloads its configuration.
6. Kernel and initramfs are loaded.
7. The installer or remote root filesystem is started.

### PXELINUX Files

A traditional BIOS PXE setup may use:

```text
/var/lib/tftpboot/
├── pxelinux.0
├── ldlinux.c32
├── vmlinuz
├── initrd.img
└── pxelinux.cfg/
    └── default
```

The TFTP root directory depends on the distribution and server configuration.

### PXELINUX Configuration

A simplified example:

```ini
DEFAULT linux
PROMPT 1
TIMEOUT 50

LABEL linux
    KERNEL vmlinuz
    INITRD initrd.img
    APPEND ip=dhcp
```

This example only demonstrates the configuration structure. A real installer needs the correct kernel parameters and installation source.

### DHCP Boot Information

A traditional DHCP configuration can provide:

- `next-server`: TFTP server address.
- `filename`: Initial network boot file.

Example values:

```text
next-server 192.168.1.10;
filename "pxelinux.0";
```

The boot filename must match the client's firmware architecture and boot mode.

### Useful Paths and Commands

```bash
# Common TFTP root on some distributions
ls -l /var/lib/tftpboot/

# Check DHCP service
systemctl status dhcpd

# Check TFTP service
systemctl status tftp

# Check dnsmasq service
systemctl status dnsmasq

# Follow service logs
journalctl -u dnsmasq -f
journalctl -u tftp -f
```

Service names and paths vary by distribution.

### BIOS PXE vs UEFI Network Boot

- Traditional BIOS PXE commonly uses PXELINUX.
- UEFI network boot requires an EFI-compatible bootloader.
- UEFI HTTP Boot is another option when supported by the firmware.
- The bootloader must match the client's architecture and firmware mode.

TFTP is commonly used for initial PXE boot, but HTTP Boot can be more reliable and faster for larger transfers.

## 7. Quick Reference

| Task | Command / Path |
|---|---|
| Check GRUB version | `grub-install --version` |
| Inspect disks | `lsblk -f` |
| Inspect UUIDs | `blkid` |
| Update Debian/Ubuntu GRUB | `update-grub` |
| Generate RHEL GRUB config | `grub2-mkconfig` |
| Install BIOS GRUB | `grub-install /dev/DISK` |
| Check boot mode | `/sys/firmware/efi` |
| Inspect TFTP files | `/var/lib/tftpboot/` |
| Check boot service logs | `journalctl -u SERVICE` |

**Safety Notes:**
- Always back up GRUB configuration before changing it.
- Identify BIOS or UEFI mode before repairing GRUB.
- Never assume the first disk is the correct boot disk.
- Do not overwrite boot sectors with `dd` unless the exact layout and purpose are known.
- Keep a working kernel and recovery media available.
- Test PXE in an isolated lab network with a DHCP server you control.
