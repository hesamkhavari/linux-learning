# Filesystem Mounting and EXT Maintenance

## 1. Identify Disks and Partitions

Linux uses device files to access storage devices.

```bash
lsblk
lsblk -f
ls /dev/sd*
sudo blkid
sudo fdisk -l
```

- `lsblk`: Lists disks and partitions.
- `lsblk -f`: Shows filesystem types, labels and UUIDs.
- `blkid`: Displays filesystem identifiers.
- `fdisk -l`: Lists partition information.

**Important:** Device names such as `/dev/sdb1` may change. UUID is more reliable for persistent mounting.

## 2. Create an EXT4 Filesystem

Example:

```bash
sudo mkfs.ext4 /dev/sdb1
```

- `mkfs.ext4`: Creates an EXT4 filesystem.
- This operation formats the target partition and destroys its previous filesystem data.

Check the filesystem:

```bash
sudo blkid /dev/sdb1
lsblk -f
```

**Warning:** Always identify the correct partition before using `mkfs`.

## 3. Temporary Mounting

Create a mount point:

```bash
sudo mkdir -p /mnt/20GB
```

Mount the partition:

```bash
sudo mount -t ext4 /dev/sdb1 /mnt/20GB
```

Verify:

```bash
mount
findmnt /mnt/20GB
df -hT
```

- `mount`: Attaches a filesystem to a directory.
- `findmnt`: Shows mount information.
- `df -hT`: Shows filesystem usage and type.

A temporary mount does not automatically survive reboot.

Unmount:

```bash
sudo umount /mnt/20GB
```

You can also use the device:

```bash
sudo umount /dev/sdb1
```

If the filesystem is busy:

```bash
sudo lsof +f -- /mnt/20GB
sudo fuser -vm /mnt/20GB
```

Close applications using the filesystem before unmounting it.

## 4. Permanent Mounting with /etc/fstab

`/etc/fstab` stores filesystems that should be mounted automatically.

Get the partition UUID:

```bash
sudo blkid /dev/sdb1
```

Edit the configuration:

```bash
sudo nano /etc/fstab
```

Example:

```text
UUID=<filesystem-uuid> /mnt/20GB ext4 defaults 0 2
```

The six fields:

| Field | Description |
|---|---|
| 1 | Device, UUID or LABEL |
| 2 | Mount point |
| 3 | Filesystem type |
| 4 | Mount options |
| 5 | Dump backup flag |
| 6 | Filesystem check order |

**Important values:**

- `defaults`: Uses standard mount options.
- `0` in field 5: Disables the legacy dump backup check.
- `0` in field 6: Do not check with fsck at boot.
- `1` in field 6: Check the root filesystem first.
- `2` in field 6: Check other filesystems after root.

For an additional EXT4 data partition, `0 2` is a common configuration.

Test the configuration without rebooting:

```bash
sudo mount -a
findmnt /mnt/20GB
```

If there are no errors, the configuration is likely valid.

**Important:** Always test `/etc/fstab` before rebooting. A wrong entry can cause boot problems.

## 5. Mount Options

Common options:

| Option | Description |
|---|---|
| `defaults` | Standard mount options |
| `ro` | Read-only |
| `rw` | Read and write |
| `noexec` | Prevent execution of programs |
| `nosuid` | Ignore SUID and SGID bits |
| `nodev` | Ignore device files |
| `noatime` | Do not update access time |

Example:

```text
UUID=<filesystem-uuid> /mnt/20GB ext4 defaults,noatime 0 2
```

Remount an existing filesystem:

```bash
sudo mount -o remount,ro /mnt/20GB
sudo mount -o remount,rw /mnt/20GB
```

## 6. /etc/mtab and /proc/mounts

These files provide information about mounted filesystems.

```bash
cat /etc/mtab
cat /proc/mounts
findmnt
```

- `/etc/fstab`: Persistent mount configuration.
- `/etc/mtab`: Current mount information; commonly linked to `/proc/self/mounts`.
- `/proc/mounts`: Kernel-reported mount information.

Do not edit `/etc/mtab` manually.

## 7. Filesystem Checking with fsck

`fsck` is a frontend for filesystem-specific checking tools.

For EXT filesystems, the main tool is `e2fsck`.

Check a filesystem:

```bash
sudo umount /mnt/20GB
sudo fsck /dev/sdb1
```

EXT-specific command:

```bash
sudo e2fsck /dev/sdb1
```

Useful options:

```bash
sudo e2fsck -f /dev/sdb1
sudo e2fsck -n /dev/sdb1
```

- `-f`: Force a check even if the filesystem appears clean.
- `-n`: Answer no to changes; useful for a non-modifying check.

**Important:**

- Unmount the filesystem before running a repair check.
- Never run a normal repair operation on a mounted filesystem.
- `-y` automatically answers yes to repair questions. Use it only when you understand the consequences and have a backup.
- EXT4 uses journaling, but journaling does not replace filesystem checking or backups.

## 8. EXT Filesystem Information with tune2fs

`tune2fs` manages parameters of EXT2, EXT3 and EXT4 filesystems.

Display filesystem information:

```bash
sudo tune2fs -l /dev/sdb1
```

Display filesystem information with:

```bash
sudo dumpe2fs -h /dev/sdb1
```

Change filesystem label:

```bash
sudo tune2fs -L Disk_20 /dev/sdb1
```

Set filesystem check interval:

```bash
sudo tune2fs -i 7d /dev/sdb1
```

Set maximum mount count before a check:

```bash
sudo tune2fs -c 3 /dev/sdb1
```

Display the settings:

```bash
sudo tune2fs -l /dev/sdb1
```

**Important options:**

| Option | Description |
|---|---|
| `-l` | List filesystem information |
| `-L` | Change filesystem label |
| `-i` | Set time-based check interval |
| `-c` | Set maximum mount count |
| `-m` | Set reserved block percentage |
| `-U` | Change filesystem UUID |

`tune2fs -c 3` means a check can be triggered after the configured mount-count threshold. It does not mean three reboots.

Time-based and mount-count checks depend on filesystem settings and system tools. Modern EXT filesystems may have mount-count checking disabled by default.

## 9. Troubleshooting

Check mount status:

```bash
findmnt
mount | grep sdb1
df -hT
```

Check filesystem identifiers:

```bash
lsblk -f
sudo blkid
```

Validate fstab entries:

```bash
sudo findmnt --verify
sudo mount -a
```

Check filesystem errors:

```bash
sudo dmesg | grep -i ext4
sudo journalctl -k
```

Common problems:

- `wrong fs type`: Check filesystem type and filesystem integrity.
- `bad superblock`: Filesystem metadata may be damaged.
- `mount point does not exist`: Create the directory first.
- `target is busy`: Find and close processes using the filesystem.
- Boot problems after editing fstab: Check UUID, mount point and options from recovery mode.

## Quick Reference

| Command | Description |
|---|---|
| `lsblk -f` | List disks and filesystem information |
| `blkid` | Display UUID and filesystem type |
| `mkfs.ext4 DEVICE` | Create EXT4 filesystem |
| `mount DEVICE DIR` | Mount filesystem |
| `umount DIR` | Unmount filesystem |
| `findmnt` | Show mounted filesystems |
| `df -hT` | Show filesystem usage |
| `mount -a` | Mount filesystems configured in fstab |
| `findmnt --verify` | Verify fstab configuration |
| `fsck DEVICE` | Check filesystem |
| `e2fsck DEVICE` | Check EXT filesystem |
| `tune2fs -l DEVICE` | Display EXT filesystem parameters |
| `dumpe2fs -h DEVICE` | Display filesystem metadata |

## Important Files

| File | Purpose |
|---|---|
| `/etc/fstab` | Persistent filesystem configuration |
| `/etc/mtab` | Current mount information |
| `/proc/mounts` | Kernel mount information |
| `/dev/` | Device files |
| `/mnt/` | Temporary mount point directory |
| `/media/` | Common location for removable media |
