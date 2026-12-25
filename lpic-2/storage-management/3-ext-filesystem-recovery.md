# EXT Filesystem Recovery

## 1. Important Concepts

EXT2, EXT3 and EXT4 use filesystem metadata to manage files and directories.

- **Superblock:** Stores important filesystem information.
- **Backup Superblocks:** Additional copies of superblock metadata.
- **Inode:** Stores file metadata and block references.
- **Journal:** Helps EXT3/EXT4 recover from incomplete filesystem operations.
- **e2fsck:** Checks and repairs EXT filesystems.
- **debugfs:** Examines and debugs EXT filesystem structures.

**Important:** Regular backups are the best protection against data loss. Filesystem repair is not a replacement for backup.

## 2. Identify Filesystem Problems

Check the device and mount status:

```bash
lsblk -f
findmnt
sudo blkid
```

Check kernel messages:

```bash
sudo dmesg | grep -i ext4
sudo journalctl -k | grep -i ext4
```

Before repair:

1. Stop applications using the filesystem.
2. Unmount the filesystem.
3. Preserve a backup or disk image when data is important.
4. Identify the correct partition.

## 3. Display Superblock Information

Use `dumpe2fs` to display EXT filesystem information:

```bash
sudo dumpe2fs /dev/sdb1
```

Display superblock-related information:

```bash
sudo dumpe2fs /dev/sdb1 | grep -i superblock
```

Display only the main superblock information:

```bash
sudo dumpe2fs -h /dev/sdb1
```

**Note:** `dumpe2fs` is a diagnostic tool. It does not repair the filesystem.

## 4. Find Backup Superblocks

EXT filesystems store backup superblocks in different locations.

Use `mke2fs -n` to display possible backup superblock locations without creating a filesystem:

```bash
sudo mke2fs -n /dev/sdb1
```

**Important:**

- `-n` means do not actually create a filesystem.
- Use the original filesystem parameters when calculating backup locations.
- Block size and filesystem layout affect superblock locations.
- Never assume a fixed superblock number such as `555555` or `884736`.

## 5. Repair Using an Alternative Superblock

If the primary superblock is damaged, `e2fsck` can use a backup superblock.

General syntax:

```bash
sudo e2fsck -b SUPERBLOCK_NUMBER /dev/sdb1
```

Example syntax only:

```bash
sudo e2fsck -b <verified-superblock-number> /dev/sdb1
```

After repair, check the filesystem normally:

```bash
sudo e2fsck -f /dev/sdb1
```

Then mount it and verify the data:

```bash
sudo mount /dev/sdb1 /mnt/20GB
ls -la /mnt/20GB
```

**Important:** Use a verified backup superblock location from the actual filesystem. Do not copy example numbers from another system.

## 6. Inspect EXT Filesystems with debugfs

`debugfs` is an interactive tool for examining EXT filesystem structures.

Open a filesystem:

```bash
sudo debugfs /dev/sdb1
```

Useful commands inside debugfs:

```text
stats
ls
ls -l /
stat <inode>
lsdel
quit
```

- `stats`: Displays filesystem statistics.
- `ls`: Lists directory contents.
- `ls -l /`: Lists the root directory.
- `stat`: Displays inode information.
- `lsdel`: Lists some deleted inode information.
- `quit`: Exits debugfs.

**Important:**

- `debugfs` normally opens the filesystem read-only.
- Avoid read-write mode when inspecting a damaged filesystem.
- `lsdel` does not guarantee file recovery. EXT4 journaling and inode reuse can make deleted-file recovery difficult or impossible.

## 7. Useful Recovery Commands

| Command | Description |
|---|---|
| `dumpe2fs -h DEVICE` | Display filesystem metadata |
| `e2fsck -f DEVICE` | Force filesystem check |
| `e2fsck -b NUMBER DEVICE` | Use an alternative superblock |
| `mke2fs -n DEVICE` | Display possible backup superblocks without formatting |
| `debugfs DEVICE` | Open EXT filesystem debugger |
| `lsblk -f` | Identify filesystems and UUIDs |
| `findmnt` | Check mounted filesystems |
| `dmesg` | Read kernel messages |

## 8. Recovery Safety Notes

- Never run `mkfs.ext4` on a damaged filesystem that you want to recover.
- Never run normal repair operations on a mounted filesystem.
- Do not use `e2fsck -y` automatically on important data without understanding the risks.
- If the disk may have physical problems, avoid repeated repair attempts.
- Preserve a disk image before attempting advanced recovery.
- A successful filesystem repair does not guarantee that every file is recoverable.
- Restore important files from a verified backup whenever possible.

## Quick Recovery Workflow

1. Identify the correct partition.
2. Stop writes and unmount the filesystem.
3. Preserve a backup or disk image.
4. Inspect filesystem metadata with `dumpe2fs`.
5. Find backup superblock locations with `mke2fs -n`.
6. Use `e2fsck` with a verified alternative superblock if necessary.
7. Run a normal filesystem check.
8. Mount and verify recovered data.
