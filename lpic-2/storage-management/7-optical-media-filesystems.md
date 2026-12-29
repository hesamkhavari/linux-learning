# Optical Media Filesystems (CD-ROM and DVD-ROM)

## 1. Overview

Optical media use filesystems to organize and store data.

- **CD-ROM / DVD-ROM:** Normally read-only media.
- **ISO Image (`.iso`):** A file that contains a complete optical disc image.
- ISO images can be mounted, inspected, and burned to optical media.

## 2. Common Filesystems and Extensions

| Technology | Purpose |
|---|---|
| ISO 9660 | Standard filesystem for CD, DVD, and Blu-ray data images. |
| Joliet | Supports longer filenames and Unicode characters, mainly for Windows compatibility. |
| Rock Ridge | Adds Unix/Linux metadata such as permissions, ownership, symbolic links, and long filenames. |
| El Torito | Boot specification for bootable CD/DVD media. |
| UDF | Filesystem standard commonly used on DVD and Blu-ray media; also supports rewritable optical media. |

**Important:**
- Joliet, Rock Ridge, and El Torito are extensions or specifications related to optical media, not separate filesystems equivalent to ISO 9660.
- Rock Ridge does not make a finalized CD writable.
- UDF is not simply a Windows package; it is a filesystem standard supported by multiple operating systems.
- ISO 9660 is not limited to CDs. It is also used for DVD and Blu-ray images.

## 3. Creating an ISO Image

### Install the required tools

```bash
sudo apt update
sudo apt install xorriso genisoimage
```

`xorriso` is a modern tool for creating, inspecting, and writing ISO images. `genisoimage` is an older alternative.

### Create an ISO image

Example: Create an ISO from the `Deploy` directory.

```bash
mkisofs -r -J -o cdfs.iso /home/hesam/Deploy
```

Modern alternative:

```bash
xorriso -as mkisofs -r -J -V DEPLOY -o cdfs.iso /home/hesam/Deploy
```

**Options:**

| Option | Description |
|---|---|
| `-r` | Create Rock Ridge information with normalized permissions. |
| `-R` | Preserve Unix file attributes using Rock Ridge. |
| `-J` | Enable Joliet extensions. |
| `-o` | Specify the output ISO file. |
| `-V` | Set the volume label. |
| `-v` | Display detailed output. |

The source directory is the last argument.

### Check the ISO file

```bash
ls -lh cdfs.iso
file cdfs.iso
```

## 4. Inspecting and Mounting an ISO

### Inspect ISO contents

```bash
xorriso -indev cdfs.iso -find /
```

### Mount an ISO image

```bash
sudo mkdir -p /mnt/iso
sudo mount -o loop,ro cdfs.iso /mnt/iso
```

### View files

```bash
ls -lah /mnt/iso
```

### Unmount

```bash
sudo umount /mnt/iso
```

## 5. Burning an ISO to DVD

First, identify the optical drive:

```bash
lsblk
```

A common device name is `/dev/sr0`, but always check the actual device.

Install the required tool:

```bash
sudo apt install dvd+rw-tools
```

Burn an existing ISO to a DVD:

```bash
sudo growisofs -dvd-compat -Z /dev/sr0=cdfs.iso
```

**Important:**
- Burning an ISO is different from creating an ISO.
- `growisofs` can also create the filesystem image and burn a directory directly.
- Finalized write-once media such as DVD-R cannot be reused.
- Rewritable media such as DVD-RW can be erased and written again.

## 6. Useful Commands

| Command | Purpose |
|---|---|
| `mkisofs --help` | Show available options. |
| `xorriso -version` | Display xorriso version. |
| `xorriso -devices` | List available optical drives. |
| `xorriso -indev image.iso -toc` | Inspect image sessions and contents. |
| `lsblk` | List storage devices. |
| `blkid` | Display filesystem information. |
| `mount -o loop,ro image.iso /mnt/iso` | Mount an ISO read-only. |
| `umount /mnt/iso` | Unmount the image. |
| `eject /dev/sr0` | Eject the optical drive. |

## 7. Troubleshooting and Important Notes

- **Permission denied:** Use `sudo` for mounting or accessing the optical drive when required.
- **Device not found:** Check the drive name with `lsblk` or `xorriso -devices`.
- **Missing long filenames:** Create the image with `-J` for Joliet support.
- **Missing Unix permissions or symbolic links:** Use Rock Ridge support (`-r` or `-R`).
- **ISO does not boot:** The image must contain the correct boot files and El Torito boot configuration. Adding `-J` or `-R` alone does not make an ISO bootable.
- **ISO is read-only:** This is normal. Modify the source directory and create a new image.

**Remember:** ISO 9660 is commonly used for read-only optical images. UDF is another important filesystem standard, especially for DVD and Blu-ray media.
