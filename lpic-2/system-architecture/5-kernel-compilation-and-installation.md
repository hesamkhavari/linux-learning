# Linux Kernel Compilation and Installation

Kernel compilation builds a custom Linux kernel from source code. It includes kernel configuration, compilation, module installation, and kernel installation.

## 1. Kernel Build Process

The main steps are:

1. Prepare kernel source code.
2. Configure kernel features and modules.
3. Compile the kernel image.
4. Compile kernel modules.
5. Install modules and kernel image.
6. Configure the bootloader and reboot.

## 2. Clean Previous Build Files

```bash
# Remove most generated build files
make clean

# Remove generated files and kernel configuration
make mrproper

# Remove additional generated files
make distclean
```

**Important:**
- `make clean` keeps `.config`.
- `make mrproper` removes `.config` and generated build files.
- `make distclean` performs additional cleanup.

Save your configuration before using `make mrproper`.

## 3. Kernel Configuration

Kernel configuration controls which features and drivers are included.

```bash
# Text-based configuration
make config

# Text-based menu
make menuconfig

# Enhanced text-based menu
make nconfig

# Qt-based graphical menu
make xconfig

# View current configuration
cat .config

# Update an existing configuration
make oldconfig

# Use default values for new options
make olddefconfig
```

### Kernel Module Options

In the configuration menu, kernel features can have three states:

| Option | Meaning |
|---|---|
| `Y` | Built directly into the kernel |
| `M` | Built as a loadable module |
| `N` | Not included |

Example: `CONFIG_PARPORT`

If Parallel Port support is disabled (`N`), the corresponding module cannot be loaded.

If it is built into the kernel (`Y`), it may not appear in `lsmod`.

If it is configured as a module (`M`), it can be loaded with `modprobe`, if the module is available and compatible.

## 4. Compile the Kernel

### Kernel Image

For x86 and x86_64 systems:

```bash
# Build the compressed kernel image
make -j$(nproc) bzImage
```

The generated image is usually located at:

```text
arch/x86/boot/bzImage
```

### Kernel Modules

```bash
# Compile kernel modules
make -j$(nproc) modules
```

`bzImage` is the compressed bootable kernel image. It is not the same as a RAM disk.

### Build Everything

The default build target normally builds the kernel image and configured modules:

```bash
make -j$(nproc)
```

`nproc` shows the number of available processing units. `-j` allows parallel compilation.

## 5. Install Kernel Modules

```bash
# Install compiled modules
sudo make modules_install
```

Modules are installed under:

```text
/lib/modules/KERNEL_VERSION/
```

Check the installed directory:

```bash
ls /lib/modules/
```

## 6. Install the Kernel

```bash
# Install the kernel using the distribution's install mechanism
sudo make install
```

**Important:** `make install` behavior depends on the distribution and its installation scripts. It may install the kernel image, generate an initramfs, and update the bootloader, but these tasks are not guaranteed to be automatic on every system.

Check your distribution's kernel installation procedure before using it.

## 7. Initramfs and Bootloader

Many Linux distributions use an initramfs during boot.

The initramfs contains tools and modules needed to mount the real root filesystem.

Examples:

```bash
# Debian / Ubuntu: generate initramfs
sudo update-initramfs -c -k KERNEL_VERSION

# Update GRUB configuration on Debian / Ubuntu
sudo update-grub

# Fedora / RHEL: generate initramfs
sudo dracut --force /boot/initramfs-KERNEL_VERSION.img KERNEL_VERSION
```

Use the commands appropriate for your distribution. Do not overwrite an existing initramfs without checking its purpose.

## 8. Verify the New Kernel

After installation:

```bash
# List installed kernels
ls /boot/

# List installed modules
ls /lib/modules/

# Reboot
sudo systemctl reboot

# Check the running kernel
uname -r

# List loaded modules
lsmod

# Load a module
sudo modprobe MODULE_NAME

# Check module information
modinfo MODULE_NAME
```

Keep the previous working kernel available in the boot menu as a fallback.

## 9. Useful Build Commands

```bash
# Show available Make targets
make help

# Show kernel release string
make -s kernelrelease

# Show generated kernel image name
make -s image_name

# Display detailed build commands
make V=1

# Build using a separate output directory
make O=/home/USER/kernel-build menuconfig
make O=/home/USER/kernel-build -j$(nproc)

# Install modules from a separate output directory
sudo make O=/home/USER/kernel-build modules_install
```

When using `O=`, use the same output directory for every build and installation command.

## 10. zImage and bzImage

- `zImage`: An older compressed kernel image format.
- `bzImage`: A newer format designed to support larger kernel images.

The historical 640 KB limitation was related to early boot-loading constraints, not a limit on the total RAM available to the kernel.

`bzImage` does not mean that the kernel is a RAM disk.

## Quick Reference

| Task | Command |
|---|---|
| Clean build files | `make clean` |
| Reset build configuration | `make mrproper` |
| Configure kernel | `make menuconfig` |
| View configuration | `cat .config` |
| Build kernel image | `make bzImage` |
| Build modules | `make modules` |
| Build everything | `make -j$(nproc)` |
| Install modules | `make modules_install` |
| Install kernel | `make install` |
| Show kernel version | `uname -r` |
| Show build targets | `make help` |

**Safety Notes:**
- Practice kernel installation in a virtual machine first.
- Keep the current working kernel as a fallback.
- Use a unique `LOCALVERSION` suffix to avoid overwriting another kernel's module directory.
- Check Secure Boot and module-signing requirements.
- Do not reboot until the kernel image, modules, initramfs, and bootloader configuration have been checked.
