# Software RAID Management with mdadm

## 1. Overview

Software RAID combines multiple block devices into one logical device.

Linux uses:
- **MD (Multiple Devices):** Kernel subsystem for Software RAID.
- **mdadm:** Tool to create, manage, monitor, and assemble RAID arrays.

RAID can use complete disks or partitions.

**Important:** RAID improves availability or performance, depending on the level. It is not a replacement for backups.

## 2. Common RAID Levels

| Level | Minimum Disks | Redundancy | Description |
|---|---:|---|---|
| RAID 0 | 2 | No | Striping; high performance, but one disk failure can destroy the array. |
| RAID 1 | 2 | Yes | Mirroring; data is duplicated across disks. |
| RAID 5 | 3 | Yes | Distributed parity; can tolerate one disk failure. |
| RAID 6 | 4 | Yes | Dual parity; can tolerate two disk failures. |
| RAID 10 | 4 | Yes | Striping across mirrored pairs; combines performance and redundancy. |

### Important Notes

- RAID 0 has no fault tolerance.
- RAID 1 writes data to all mirror members. Read performance may improve depending on implementation.
- RAID 5 has parity overhead, especially during writes.
- RAID 10 requires at least four disks and is useful for performance and redundancy.
- Usable capacity depends on RAID level and member sizes.
- RAID members should preferably have similar capacity and performance.
- Different disk brands can be used, but matching specifications are often easier to manage.

## 3. Install mdadm

Debian / Ubuntu:

```bash
sudo apt update
sudo apt install mdadm
```

RHEL-based systems:

```bash
sudo dnf install mdadm
```

## 4. Identify Storage Devices

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
sudo fdisk -l
cat /proc/mdstat
```

- `lsblk`: List disks and partitions.
- `fdisk -l`: Display partition tables.
- `/proc/mdstat`: Show active MD arrays and synchronization progress.

## 5. Prepare RAID Partitions

Example devices:

- `/dev/sdb`
- `/dev/sdc`

Create a partition on each disk using `fdisk` or `parted`.

For MBR partition tables, Linux RAID partition type is `fd` (hexadecimal).

For GPT partition tables, use the Linux RAID partition type.

Example with `fdisk`:

```bash
sudo fdisk /dev/sdb
```

Create a new partition, set its type to Linux RAID, and write the changes.

Repeat for `/dev/sdc`.

Check the result:

```bash
lsblk
```

Example member partitions:

```text
/dev/sdb1
/dev/sdc1
```

**Note:** Partitioning is optional. `mdadm` can also use whole block devices. Do not mix partitioning approaches without a clear design.

## 6. Create a RAID 1 Array

Example: Create a RAID 1 array using two partitions.

```bash
sudo mdadm --create --verbose /dev/md0 \
  --level=1 \
  --raid-devices=2 \
  /dev/sdb1 /dev/sdc1
```

Options:

| Option | Description |
|---|---|
| `--create` | Create a new array. |
| `--verbose` | Display detailed output. |
| `--level=1` | Select RAID 1. |
| `--raid-devices=2` | Number of active RAID members. |

The array is available as:

```text
/dev/md0
```

## 7. Monitor RAID Status

```bash
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

Useful information:
- RAID level
- Active devices
- Failed devices
- Array state
- Resync or recovery progress

## 8. Create a Filesystem and Mount the Array

Create an EXT4 filesystem directly on the RAID device:

```bash
sudo mkfs.ext4 /dev/md0
```

Create a mount point and mount it:

```bash
sudo mkdir -p /mnt/raid
sudo mount /dev/md0 /mnt/raid
```

Check:

```bash
findmnt /mnt/raid
df -h /mnt/raid
```

### Persistent Mounting

Get the filesystem UUID:

```bash
sudo blkid /dev/md0
```

Add an entry to `/etc/fstab`:

```text
UUID=<filesystem-uuid> /mnt/raid ext4 defaults,nofail 0 2
```

Test the configuration:

```bash
sudo mount -a
```

## 9. Save RAID Configuration

The array configuration should be saved so the system can assemble it after reboot.

### Debian / Ubuntu

```bash
sudo mdadm --detail --scan
```

Add the generated ARRAY entry to:

```text
/etc/mdadm/mdadm.conf
```

Then update the initramfs:

```bash
sudo update-initramfs -u
```

### RHEL-based systems

The configuration file is commonly:

```text
/etc/mdadm.conf
```

After updating it, rebuild the initramfs when required:

```bash
sudo dracut --force
```

**Important:** Check the existing configuration before appending entries to avoid duplicate ARRAY definitions.

## 10. RAID Maintenance

### Mark a Device as Failed

```bash
sudo mdadm /dev/md0 --fail /dev/sdc1
```

### Remove a Failed Device

```bash
sudo mdadm /dev/md0 --remove /dev/sdc1
```

### Add a Replacement Device

```bash
sudo mdadm /dev/md0 --add /dev/sdd1
```

The array starts rebuilding or resynchronizing when appropriate.

Monitor progress:

```bash
watch -n 2 cat /proc/mdstat
```

**Warning:** Only use these commands after confirming the correct array and device. Removing or replacing the wrong member can cause data loss.

## 11. Useful Commands

| Command | Purpose |
|---|---|
| `cat /proc/mdstat` | Show RAID status and progress. |
| `mdadm --detail /dev/md0` | Show array details. |
| `mdadm --detail --scan` | Scan and display array configuration. |
| `mdadm --examine /dev/sdb1` | Inspect RAID metadata on a member. |
| `mdadm --assemble --scan` | Assemble arrays from available metadata. |
| `mdadm --stop /dev/md0` | Stop an array. |
| `mdadm --monitor --scan` | Monitor configured arrays. |
| `lsblk` | List block devices. |
| `blkid` | Display filesystem UUIDs and types. |
| `findmnt` | Show mounted filesystems. |

## 12. Important Notes and Troubleshooting

- RAID members should preferably have similar capacity.
- A RAID array may be available while synchronization is still running.
- Do not remove or disconnect a member during synchronization.
- If an array is missing after reboot, check `mdadm.conf`, initramfs, and array metadata.
- If an array is degraded, inspect `/proc/mdstat` and `mdadm --detail`.
- Do not format individual RAID member partitions after creating the array.
- Do not run filesystem repair tools directly on individual RAID members.
- RAID 1 and RAID 5 can tolerate only the failures supported by their design.
- RAID does not protect against accidental deletion, malware, filesystem corruption, or other failures affecting all members.

**Remember:** The filesystem is normally created on the assembled device, such as `/dev/md0`, not on its individual member partitions.
