# Linux Kernel Compilation: Tools and Prerequisites

The Linux kernel is the core of Linux-based operating systems.

Linux distributions use the same upstream kernel project, but they may use different kernel versions, patches, configurations, and modules.

A custom kernel can be built to support specific hardware, features, or system requirements.

## 1. Kernel Version and Source Code

```bash
# Show the running kernel version
uname -r

# Show complete kernel information
uname -a

# Check available source directories
ls /usr/src/
```

Official source code:

- Website: https://kernel.org
- Download a stable or LTS kernel source archive.

Kernel source files are commonly distributed as `.tar.xz` archives.

### Extract Kernel Source

```bash
# Create a source directory
mkdir -p ~/src

# Extract the source archive
tar -xf ~/Downloads/linux-VERSION.tar.xz -C ~/src/

# Enter the source directory
cd ~/src/linux-VERSION/

# List source files
ls
```

Replace `VERSION` with the actual version in the downloaded archive.

### Important Directories

| Directory | Purpose |
|---|---|
| `Documentation/` | Kernel documentation |
| `arch/` | Architecture-specific code |
| `drivers/` | Hardware drivers |
| `fs/` | Filesystem code |
| `kernel/` | Core kernel code |
| `include/` | Header files |
| `init/` | Kernel initialization |
| `mm/` | Memory management |

## 2. Build Tools and Dependencies

Kernel compilation requires a compiler, build tools, and development libraries.

### Debian / Ubuntu

```bash
sudo apt update

# Basic development tools
sudo apt install build-essential

# Kernel build dependencies
sudo apt install bc binutils bison dwarves flex gcc git make \
openssl perl libssl-dev libelf-dev

# Required for menuconfig
sudo apt install libncurses-dev
```

### Fedora / RHEL

```bash
# Install development tools
sudo dnf group install "Development Tools"

# Kernel build dependencies
sudo dnf install bc binutils bison dwarves flex gcc git make \
openssl openssl-devel elfutils-libelf-devel ncurses-devel perl
```

Package names and additional requirements may vary by distribution and kernel configuration.

## 3. Kernel Configuration Tools

Before compilation, the kernel configuration determines which features and drivers are built.

Important commands:

```bash
# Create a default configuration
make defconfig

# Update an existing configuration
make olddefconfig

# Open text-based configuration menu
make menuconfig

# Open graphical configuration menu (requires Qt development libraries)
make xconfig

# Use the current configuration as a starting point
make oldconfig
```

`make menuconfig` requires the ncurses development library.

## 4. Compilation Commands

```bash
# Show available CPU cores
nproc

# Compile the kernel
make -j$(nproc)

# Compile kernel modules
make modules

# Install modules
sudo make modules_install

# Install the kernel
sudo make install
```

**Important:** Kernel installation and bootloader updates depend on the distribution. Do not assume `make install` is the correct installation method for every system.

## 5. Useful Notes

- `build-essential` installs basic development tools such as GCC and Make.
- `libncurses-dev` is required for `make menuconfig`.
- `libssl-dev` provides OpenSSL development files.
- `libelf-dev` provides ELF development libraries.
- `flex` and `bison` are used to generate parts of the build system.
- `bc` is used by kernel build scripts.
- `dwarves` provides `pahole`, which is used for BTF and debug information.
- `git` is useful for downloading and managing kernel source code.
- Kernel compilation can require significant RAM, disk space, and time.

**Warning:** Test custom kernels in a virtual machine first. Keep the original kernel available as a fallback, and consider Secure Boot and module-signing requirements before installation.
