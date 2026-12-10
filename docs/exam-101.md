# LPIC-1 Exam 101-500

Official objectives:
https://www.lpi.org/our-certifications/exam-101-102-objectives

## 101 System Architecture

### 101.1 Determine and Configure Hardware Settings

- Hardware identification
- PCI and USB devices
- `lspci`, `lsusb`, `dmesg`
- `/proc` and `/sys`
- Kernel modules

### 101.2 Boot the System

- BIOS and UEFI
- Bootloader, kernel and initramfs
- GRUB2 configuration
- Kernel boot parameters
- Boot messages and troubleshooting

### 101.3 Change Runlevels / Boot Targets and Shutdown or Reboot the System

- SysVinit and runlevels
- systemd targets
- Single-user, rescue and emergency modes
- `systemctl get-default`
- `systemctl set-default`
- `systemctl isolate`
- `shutdown`, `reboot`, `wall`
- Upstart awareness

## 102 Linux Installation and Package Management

### 102.1 Design Hard Disk Layout

- MBR and GPT partitioning
- Root, boot, home, var and swap partitions
- Standard partitions and LVM
- Physical, virtual and cloud installations

### 102.2 Install a Boot Manager

- GRUB2 installation and configuration
- Boot entries
- GRUB configuration files
- Bootloader installation targets

### 102.3 Manage Shared Libraries

- Static and shared libraries
- `ldd`
- `ldconfig`
- `/etc/ld.so.conf`
- `/etc/ld.so.conf.d/`
- `LD_LIBRARY_PATH`

### 102.4 Use Debian Package Management

- Debian package structure
- `dpkg`
- `apt`
- `apt-cache`
- Repositories and dependencies
- Package installation, removal and upgrade
- `/etc/apt/sources.list`

### 102.5 Use RPM and YUM Package Management

- RPM package structure
- `rpm`
- `yum`
- `dnf`
- Repositories and dependencies
- Package installation, removal and upgrade
- Package and file queries

### 102.6 Linux as a Virtualization Guest

- Hypervisors and virtual machines
- Guest and host systems
- Integration tools and drivers
- Resource allocation
- Cloud instances and images

## 103 GNU and Unix Commands

### 103.1 Work on the Command Line

- Shell and command line
- `PATH`
- `man`, `info`, `help`, `type`, `which`
- Quoting and escaping
- Command history
- Aliases
- Wildcards and pathname expansion
- `env` and `export`

### 103.2 Process Text Streams Using Filters

- `cat`, `head`, `tail`
- `cut`, `paste`, `join`
- `sort`, `uniq`, `wc`
- `tr`, `split`, `sed`
- Pipelines

### 103.3 Perform Basic File Management

- `ls`, `cp`, `mv`, `rm`, `touch`
- `mkdir`, `rmdir`
- `find`, `locate`
- `file`, `stat`
- `tar`
- `gzip`, `bzip2`, `xz`
- Basic `dd` usage

### 103.4 Use Streams, Pipes and Redirects

- Standard input, output and error
- `>`, `>>`, `<`, `2>` and `2>&1`
- Pipes
- Here documents and here strings
- `/dev/null`
- Exit status

### 103.5 Create, Monitor and Terminate Processes

- Foreground and background processes
- `ps`, `top`, `pgrep`, `pidof`
- `kill`, `pkill`, `killall`
- `jobs`, `bg`, `fg`
- Signals
- Process trees and `pstree`

### 103.6 Modify Process Execution Priorities

- Priority and nice values
- `nice`
- `renice`

### 103.7 Search Text Files Using Regular Expressions

- Basic and extended regular expressions
- `grep`
- `grep -E`
- `grep -F`
- Anchors, character classes and repetition

### 103.8 Perform Basic File Editing Operations Using vi

- vi and vim modes
- Navigation
- Search and replace
- Copy, delete and undo
- Save and exit

## 104 Devices, Linux Filesystems and the Filesystem Hierarchy Standard

### 104.1 Create Partitions and Filesystems

- `fdisk`, `gdisk`, `parted`
- `mkfs`, `mke2fs`
- ext2, ext3 and ext4
- XFS and Btrfs awareness
- `mkswap`, `swapon`
- LVM: physical volumes, volume groups and logical volumes

### 104.2 Maintain the Integrity of Filesystems

- `fsck`, `e2fsck`
- `dumpe2fs`, `tune2fs`
- `df` and `du`
- Inodes
- Filesystem journaling

### 104.3 Control the Mounting and Unmounting of Filesystems

- `mount`, `umount`
- Mount options
- `/etc/fstab`
- UUIDs and labels
- Bind mounts
- proc, sysfs and tmpfs
- systemd automounting

### 104.4 Deleted Objective

- Removed from the current version 5.0 objectives

### 104.5 Manage File Permissions and Ownership

- User, group and other permissions
- Read, write and execute permissions
- `chmod`, `chown`, `chgrp`
- Symbolic and numeric modes
- SUID, SGID and sticky bit
- `umask`
- ACL awareness

### 104.6 Create and Change Hard and Symbolic Links

- `ln`
- `ln -s`
- Hard links and symbolic links
- Inodes
- Broken symbolic links

### 104.7 Find System Files and Place Files in the Correct Location

- Filesystem Hierarchy Standard
- `/bin`, `/sbin`, `/usr/bin`, `/usr/sbin`
- `/etc`, `/var`, `/home`, `/tmp`, `/opt`
- `find`, `locate`, `xargs`
- Temporary files
