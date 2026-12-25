# XFS Filesystem Management

## 1. What Is XFS?

XFS is a high-performance journaling filesystem designed for scalability and large storage systems.

- Supports large files and filesystems.
- Supports parallel I/O operations.
- Uses Allocation Groups (AGs) to improve scalability.
- Supports online filesystem growth.
- Supports journaling for metadata recovery.
- Commonly used on servers and storage systems.

**Important:**

- XFS is not always faster than EXT4. Performance depends on the workload.
- XFS supports filesystem repair with `xfs_repair`.
- XFS can grow, but shrinking is not supported.
- Choose the filesystem based on system requirements.

## 2. Install XFS Tools

The `xfsprogs` package provides XFS administration tools.

Debian / Ubuntu:

```bash
sudo apt install xfsprogs
```

RHEL / Fedora:

```bash
sudo dnf install xfsprogs
```

## 3. Create an XFS Filesystem

Identify the correct partition:

```bash
lsblk -f
sudo blkid
```

Create an XFS filesystem:

```bash
sudo mkfs.xfs /dev/sdb1
```

Force creation over an existing filesystem:

```bash
sudo mkfs.xfs -f /dev/sdb1
```

**Warning:** Formatting destroys existing data. Use `-f` only when intentionally replacing an existing filesystem.

Create a filesystem with a label:

```bash
sudo mkfs.xfs -L DataDisk /dev/sdb1
```

## 4. Mount and Unmount XFS

Create a mount point:

```bash
sudo mkdir -p /mnt/20GB
```

Mount:

```bash
sudo mount -t xfs /dev/sdb1 /mnt/20GB
```

Verify:

```bash
findmnt /mnt/20GB
df -hT
mount
```

Unmount:

```bash
sudo umount /mnt/20GB
```

XFS can also be configured for permanent mounting through `/etc/fstab`, using its UUID.

Get UUID:

```bash
sudo blkid /dev/sdb1
```

Example `/etc/fstab` entry:

```text
UUID=<filesystem-uuid> /mnt/20GB xfs defaults 0 0
```

Test:

```bash
sudo mount -a
findmnt /mnt/20GB
```

## 5. Display XFS Information

Display filesystem information:

```bash
sudo xfs_info /mnt/20GB
```

Display filesystem usage:

```bash
df -hT /mnt/20GB
```

Display UUID and filesystem type:

```bash
sudo blkid /dev/sdb1
```

Important XFS information:

- `bsize`: Filesystem block size.
- `agcount`: Number of Allocation Groups.
- `agsize`: Allocation Group size.
- `sectsz`: Sector size.
- `log`: Filesystem journal information.

## 6. Check and Repair XFS

XFS uses `xfs_repair` to check and repair filesystem metadata.

First, unmount the filesystem:

```bash
sudo umount /mnt/20GB
```

Check without making changes:

```bash
sudo xfs_repair -n /dev/sdb1
```

Repair:

```bash
sudo xfs_repair /dev/sdb1
```

After repair:

```bash
sudo mount /dev/sdb1 /mnt/20GB
findmnt /mnt/20GB
```

**Important:**

- Run `xfs_repair` on an unmounted filesystem.
- `-n` performs a no-modify check.
- XFS normally replays its journal when mounted after an unclean shutdown.
- Do not use `xfs_repair -L` as a normal repair option. It clears the log and can cause data loss. It is a last-resort operation when normal log recovery is impossible.

## 7. Grow an XFS Filesystem

XFS supports online filesystem growth.

First, increase the size of the underlying partition or logical volume.

Then grow the mounted filesystem:

```bash
sudo xfs_growfs /mnt/20GB
```

Check the new size:

```bash
df -hT /mnt/20GB
```

**Important:**

- XFS must be mounted when using `xfs_growfs`.
- The underlying block device must have additional available space.
- XFS does not support shrinking.

## 8. Additional XFS Tools

| Command | Description |
|---|---|
| `xfs_info` | Display filesystem information |
| `xfs_repair` | Check and repair XFS metadata |
| `xfs_growfs` | Increase filesystem size |
| `xfs_admin` | Display or change filesystem parameters |
| `xfs_quota` | Manage XFS quotas |
| `xfs_metadump` | Save filesystem metadata for analysis |
| `xfs_mdrestore` | Restore a metadata dump |
| `xfs_scrub` | Check filesystem metadata online, where supported |
| `xfs_fsr` | Defragment an XFS filesystem |

Change filesystem label:

```bash
sudo xfs_admin -L NewLabel /dev/sdb1
```

Display XFS quota information:

```bash
sudo xfs_quota -x -c 'report -h' /mnt/20GB
```

## Quick Reference

| Task | Command |
|---|---|
| Create XFS | `mkfs.xfs DEVICE` |
| Force format | `mkfs.xfs -f DEVICE` |
| Mount | `mount DEVICE DIRECTORY` |
| Unmount | `umount DIRECTORY` |
| Show information | `xfs_info MOUNTPOINT` |
| Check without changes | `xfs_repair -n DEVICE` |
| Repair | `xfs_repair DEVICE` |
| Grow filesystem | `xfs_growfs MOUNTPOINT` |
| Change label | `xfs_admin -L LABEL DEVICE` |
| Show usage | `df -hT` |

## EXT4 vs XFS

| Feature | EXT4 | XFS |
|---|---|---|
| Create | `mkfs.ext4` | `mkfs.xfs` |
| Check / Repair | `e2fsck` | `xfs_repair` |
| Grow | `resize2fs` | `xfs_growfs` |
| Shrink | Supported | Not supported |
| Information | `tune2fs`, `dumpe2fs` | `xfs_info` |
| Quotas | Supported | Supported |

**Summary:** EXT4 is a flexible general-purpose filesystem. XFS is a scalable filesystem often suitable for large storage and parallel I/O workloads.
