# Hello Embedded Linux

A minimal Embedded Linux project built with Buildroot, QEMU, BusyBox, and a custom ARM64 Linux kernel.

## Purpose

The goal of this project is to provide practical exposure to the complete Embedded Linux development workflow, covering the fundamental components involved in building a Linux-based embedded system from scratch.

This project focuses on understanding the interaction between:

- Cross-compilation toolchains
- Linux kernel configuration and build process
- Root filesystem generation
- BusyBox userspace
- QEMU virtual hardware
- Serial console boot flow
- ARM64 architecture
- Embedded userspace applications

## Technology Stack

- Ubuntu WSL
- Buildroot
- Linux Kernel ARM64
- BusyBox
- QEMU
- GCC Cross Toolchain

## System Architecture

```text
Buildroot
 ├── Toolchain
 ├── Linux Kernel
 ├── Root Filesystem
 └── BusyBox
QEMU
 └── Virtual ARM64 Machine
Linux Boot Flow
 ├── Kernel
 ├── Init
 ├── BusyBox
 └── Userspace Application
```

Current Status

Implemented:

- ARM64 Linux kernel build
- BusyBox root filesystem
- QEMU ARM64 boot
- Serial console access
- ext4 root filesystem
- Embedded Linux shell environment

Planned:

-  Custom userspace application
-  RootFS overlay integration
-  Networking
-  U-Boot
-  Device Tree exploration
-  Driver experiments
-  Build Overview

The project uses Buildroot as the build system to generate:

-  ARM64 cross-toolchain
-  Linux kernel image
-  Root filesystem images
-  Bootable QEMU environment
-  Learning Objectives

This project is intended to develop practical understanding of:

-  Embedded Linux architecture
-  Kernel/userspace separation
-  Boot process internals
-  Filesystems and init systems
-  Cross-compilation workflows
-  Embedded deployment pipelines
-  Repository Structure

## Project Architecture

```
hello-embedded/
├── configs/
├── overlay/
├── scripts/
├── app/
├── .gitignore
└── README.md
```

## Build and Run Instructions

This section describes how to reproduce and run the Embedded Linux system on any machine using Buildroot and QEMU.


### 1. Prerequisites

Install required packages on the host system:

- Buildroot dependencies
- QEMU (aarch64 support)
- Git
- Basic build tools (gcc, make, etc.)

On Ubuntu/WSL:

```bash
sudo apt update
sudo apt install -y build-essential git qemu-system-aarch64
```

### 2. Clone the repository

```bash
git clone git@github.com:jordan-will/hello-embedded-linux.git
cd hello-embedded-linux
```


### 3. Download Buildroot

Inside the workspace:

```bash
mkdir -p workspace/embedded-linux
cd workspace/embedded-linux
git clone https://github.com/buildroot/buildroot.git
```


### 4. Apply configuration

From the project directory:

```bash
cd buildroot
make O=../projects/hello-embedded/build defconfig BR2_DEFCONFIG=../configs/buildroot_defconfig
```


### 5. Build the system

```bash
make O=../projects/hello-embedded/build
```

This step may take 20–60 minutes depending on the machine.


### 6. Run on QEMU

After build completion:

```bash
qemu-system-aarch64 \
-M virt \
-cpu cortex-a53 \
-nographic \
-m 512M \
-kernel ../projects/hello-embedded/build/images/Image \
-drive file=../projects/hello-embedded/build/images/rootfs.ext4,format=raw,if=virtio \
-append "console=ttyAMA0 root=/dev/vda rw"
```


### 7. Login

When prompted:

```
login: root
password: (empty)
```

### 8. Expected Result

After boot:

* Linux ARM64 system running in QEMU
* BusyBox shell available
* Basic system commands working

Example commands:

```bash
uname -a
ps
mount
cat /proc/cpuinfo
```

### Notes

* This system is fully reproducible from configuration only.
* No prebuilt binaries are stored in the repository.
* All artifacts are generated via Buildroot.

## Author

Jordan Willian

Contact: jordan.willian.mp@gmail.com