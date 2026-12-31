# Logical Volume Management (LVM)

## 1. Overview

LVM (Logical Volume Manager) is a Linux storage management system.

It combines storage devices into a storage pool and creates flexible logical volumes.

Benefits:
- Combine multiple disks.
- Extend logical volumes when more space is needed.
- Resize logical volumes.
- Create snapshots.
- Manage storage without depending on fixed disk partitions.

## 2. LVM Architecture

```text
Physical Disks
      |
Partitions (optional)
      |
Physical Volumes (PV)
      |
Volume Group (VG)
      |
Logical Volumes (LV)
      |
Filesystem
      |
Mount Point
```

| Component | Description |
|---|---|
| PV | Physical Volume; a disk or partition initialized for LVM. |
| VG | Volume Group; a storage pool made from one or more PVs. |
| LV | Logical Volume; a virtual block device created from a VG. |

**Important:** LVM is not a SAN. It is a local storage management layer. It can also be used with storage devices provided by SAN or iSCSI.

## 3. Install LVM

### Debian / Ubuntu

```bash
sudo apt update
sudo apt install lvm2
```

### RHEL-based systems

```bash
sudo dnf install lvm2
```

## 4. Identify Storage Devices

```bash
lsblk
sudo fdisk -l
```

Example devices:

```text
/dev/sdb
/dev/sdc
/dev/sdd
```

**Warning:** Use empty test disks or partitions. Creating LVM metadata can overwrite existing storage metadata.

## 5. Create LVM Partitions

Create a partition on each disk:

```bash
sudo fdisk /dev/sdb
```

In `fdisk`:
- `n` : Create a new partition.
- `t` : Change partition type.
- `8e` : Linux LVM type for MBR partition tables.
- `w` : Write changes.

Repeat for the other disks.

For GPT partition tables, select the Linux LVM partition type instead of using the MBR code `8e`.

Check the result:

```bash
lsblk
```

Example:

```text
/dev/sdb1
/dev/sdc1
/dev/sdd1
```

## 6. Create Physical Volumes (PV)

Initialize partitions for LVM:

```bash
sudo pvcreate /dev/sdb1 /dev/sdc1 /dev/sdd1
```

Display PV information:

```bash
sudo pvs
sudo pvdisplay
```

## 7. Create a Volume Group (VG)

Create a VG named `mylvm`:

```bash
sudo vgcreate mylvm /dev/sdb1 /dev/sdc1 /dev/sdd1
```

Display VG information:

```bash
sudo vgs
sudo vgdisplay
sudo vgdisplay mylvm
```

The VG combines the available space from its Physical Volumes.

## 8. Create a Logical Volume (LV)

Create a 2 GB Logical Volume named `music`:

```bash
sudo lvcreate -L 2G -n music mylvm
```

Display LV information:

```bash
sudo lvs
sudo lvdisplay
```

The device is available as:

```text
/dev/mylvm/music
```

It is also accessible through:

```text
/dev/mapper/mylvm-music
```

## 9. Create a Filesystem and Mount

Create an EXT4 filesystem:

```bash
sudo mkfs.ext4 /dev/mylvm/music
```

Create a mount point:

```bash
sudo mkdir -p /mnt/music
```

Mount the Logical Volume:

```bash
sudo mount /dev/mylvm/music /mnt/music
```

Check:

```bash
df -h
findmnt /mnt/music
```

Unmount:

```bash
sudo umount /mnt/music
```

## 10. Extend a Logical Volume

Extend the `music` LV from 2 GB to 3 GB:

```bash
sudo lvextend -L 3G /dev/mylvm/music
```

The LV is now larger, but the filesystem may still have its previous size.

### Extend the filesystem

For EXT4:

```bash
sudo resize2fs /dev/mylvm/music
```

### Recommended method

Use `-r` to extend the LV and resize the filesystem together:

```bash
sudo lvextend -r -L 3G /dev/mylvm/music
```

To add another 1 GB instead of setting the total size:

```bash
sudo lvextend -r -L +1G /dev/mylvm/music
```

## 11. Extend a Volume Group

If the VG has no free space, add another disk or partition.

Initialize the new partition:

```bash
sudo pvcreate /dev/sde1
```

Add it to the existing VG:

```bash
sudo vgextend mylvm /dev/sde1
```

Check free space:

```bash
sudo vgs
sudo pvs
```

You can now extend an LV using the additional VG space.

## 12. Reduce a Logical Volume

Reducing an LV is more dangerous than extending it.

For EXT4, the filesystem must be unmounted and checked before shrinking.

General order:

1. Back up important data.
2. Unmount the filesystem.
3. Check the filesystem.
4. Shrink the filesystem with `resize2fs`.
5. Reduce the LV with `lvreduce`.
6. Check the filesystem again.

**Warning:** Never reduce the LV before shrinking its filesystem. This can destroy data.

XFS cannot be shrunk using the normal XFS tools. Do not use the EXT4 shrinking procedure on XFS.

## 13. LVM Snapshots

Snapshots provide a point-in-time view of an LV.

Create a snapshot:

```bash
sudo lvcreate -L 500M -s -n music_snap /dev/mylvm/music
```

Display snapshots:

```bash
sudo lvs
```

Remove a snapshot:

```bash
sudo lvremove /dev/mylvm/music_snap
```

**Important:**
- Snapshots need additional space.
- They are useful for temporary backups and testing.
- If snapshot space becomes full, the snapshot may become invalid.
- A snapshot is not a replacement for an independent backup.

## 14. Persistent Mounting

Get the filesystem UUID:

```bash
sudo blkid /dev/mylvm/music
```

Add an entry to `/etc/fstab`:

```text
UUID=<filesystem-uuid> /mnt/music ext4 defaults 0 2
```

Test the configuration:

```bash
sudo mount -a
```

## 15. Useful Commands

| Command | Purpose |
|---|---|
| `pvs` | Display Physical Volumes. |
| `pvdisplay` | Show detailed PV information. |
| `pvcreate` | Initialize a disk or partition as a PV. |
| `pvremove` | Remove LVM metadata from a PV. |
| `vgs` | Display Volume Groups. |
| `vgdisplay` | Show detailed VG information. |
| `vgcreate` | Create a Volume Group. |
| `vgextend` | Add a PV to a VG. |
| `vgreduce` | Remove a PV from a VG. |
| `lvs` | Display Logical Volumes. |
| `lvdisplay` | Show detailed LV information. |
| `lvcreate` | Create a Logical Volume. |
| `lvextend` | Extend an LV. |
| `lvreduce` | Reduce an LV. |
| `lvremove` | Remove an LV. |
| `lsblk` | Display block devices. |
| `df -h` | Display filesystem usage. |

## 16. Important Notes

- PVs can be created on whole disks or partitions.
- A VG combines storage from multiple PVs.
- An LV behaves like a block device.
- A filesystem is created on the LV.
- Extending an LV does not always extend its filesystem automatically.
- Use `lvextend -r` when supported to resize both.
- LVM does not automatically provide redundancy. Use an appropriate RAID or storage redundancy solution when required.
- Always keep backups before changing storage layouts.

**Remember:** PV → VG → LV → Filesystem.
