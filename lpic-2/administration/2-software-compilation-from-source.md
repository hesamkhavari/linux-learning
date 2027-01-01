# Software Compilation and Installation from Source

## 1. Overview

Software can be installed in two main ways:

- **Package Manager:** Install precompiled packages such as `.deb`.
- **Source Compilation:** Compile source code and install the program manually.

Source compilation gives more control over build options and software versions, but requires more manual maintenance.

## 2. Advantages and Disadvantages

**Advantages:**
- Custom build options.
- Access to newer or specific versions.
- Control over enabled features.

**Disadvantages:**
- Manual updates and maintenance.
- Dependency management.
- More complex troubleshooting.
- Package manager may not track installed files.

## 3. Build Tools and Dependencies

Install basic build tools on Debian/Ubuntu:

```bash
sudo apt update
sudo apt install build-essential
```

Useful packages:

- `gcc`: C compiler.
- `g++`: C++ compiler.
- `make`: Build automation tool.
- `libc6-dev`: Development files for the C library.
- `autoconf`: Generate configure scripts.
- `automake`: Generate Makefiles.
- `libtool`: Library build support.
- `pkg-config`: Find installed libraries and their build flags.

Install additional tools when required:

```bash
sudo apt install autoconf automake libtool pkg-config
```

## 4. Compilation Process

Common steps:

1. Download source code.
2. Extract the archive.
3. Read README and INSTALL files.
4. Install required dependencies.
5. Run `./configure`.
6. Run `make`.
7. Run `make install`.

### Example: Build from a Source Archive

Check the installed version:

```bash
curl --version
```

Extract the source archive:

```bash
cd ~/Downloads
tar -xzf curl-7.55.1.tar.gz
cd curl-7.55.1
```

Read documentation:

```bash
less README
less INSTALL
```

Configure the build:

```bash
./configure
```

If required libraries are missing, install their development packages (often ending in `-dev` on Debian/Ubuntu).

Example:

```bash
sudo apt install libssl-dev
```

Build the program:

```bash
make -j"$(nproc)"
```

Install it:

```bash
sudo make install
```

Check the installed version:

```bash
curl --version
```

**Important:** The exact dependencies depend on the source code and enabled features.

## 5. Configure Options

`./configure` checks the system and prepares the Makefile.

Useful options:

```bash
./configure --help
./configure --prefix=/usr/local
./configure --disable-shared
```

- `--help`: Show available build options.
- `--prefix`: Set the installation directory.
- Other options depend on the software.

After changing configuration options, run `make` again.

## 6. Dependency Management

Search for packages:

```bash
apt-cache search libssl
apt-cache search libcurl
```

Show package information:

```bash
apt-cache show libssl-dev
apt-cache policy libssl-dev
```

Install development libraries:

```bash
sudo apt install libssl-dev
```

Development packages usually contain headers and files needed for compilation.

For Debian source packages, build dependencies can be installed with:

```bash
sudo apt-get build-dep package-name
```

This requires configured source repositories (`deb-src`) and applies to Debian source packages.

## 7. Debian Package Build

Building a `.deb` package is different from running `make install`.

If the source package includes Debian packaging files:

```bash
sudo apt-get build-dep package-name
dpkg-buildpackage -us -uc -b
```

Install the resulting package:

```bash
sudo apt install ./package-name.deb
```

Benefits:
- Package manager tracks installed files.
- Easier upgrades and removal.
- Better dependency management.

A normal upstream source archive may not contain the Debian packaging directory, so it cannot automatically be built this way.

## 8. Installation Locations and Removal

Manual installation commonly uses:

```text
/usr/local/bin
/usr/local/lib
/usr/local/include
/usr/local/share
```

Check the executable location:

```bash
which curl
command -v curl
```

Check the version:

```bash
curl --version
```

If supported by the project, uninstall using:

```bash
sudo make uninstall
```

This command is not guaranteed to exist. Keep the build directory and installation records until removal is verified.

## 9. Important Notes

- `build-essential` provides the basic compiler and build tools.
- `./configure` checks dependencies and generates build configuration.
- `make` compiles the source code.
- `make install` copies built files into installation directories.
- `make install` does not normally register the software as an APT package.
- Manually installed software does not automatically receive APT updates.
- Use `/usr/local` to reduce conflicts with distribution-managed files.
- Do not remove the distribution's original package just to test a source build.
- `make -j"$(nproc)"` uses available CPU cores to speed up compilation.
- Some projects use CMake or Meson instead of `./configure` and `make`.

## 10. Useful Build Troubleshooting

Check compiler:

```bash
gcc --version
g++ --version
make --version
```

Check configure options:

```bash
./configure --help
```

Search for missing development packages:

```bash
apt-cache search package-name
```

Clean previous build files:

```bash
make clean
```

For a fresh Autotools configuration:

```bash
make distclean
```

These commands depend on the project's build system.

## 11. Practical Lab

1. Download a small open-source program's source archive.
2. Read its README and INSTALL files.
3. Install the required build dependencies.
4. Configure it with a custom prefix under `/usr/local`.
5. Compile using `make`.
6. Install and test the program.
7. Check its executable location.
8. Remove it if the project supports `make uninstall`.

**Goal:** Understand the source compilation process and the difference between manual installation and package-based installation.
