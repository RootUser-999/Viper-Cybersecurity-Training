# Week 3 – Day 1 (Monday)
# Linux File Management, Editing & Directory Structure

## 1. Copying and Pasting Files and Directories

The `cp` command is used to copy files and directories from one location to another.

### Copy a File
```bash
cp filename destination
```
Copies a file to the specified destination.

### Copy a File to the Current Directory
```bash
cp file .
```
Copies a file into the current working directory.

### Copy a Directory
```bash
cp -r dirname destination/
```
Copies a directory and all its contents recursively.

## 2. Moving Files and Directories

The `mv` command is used to move files and directories from one location to another.

### Move a File
```bash
mv file destination
```

### Move a Directory
```bash
mv dir destination
```

### Move and Rename a File
```bash
mv file destination/newname
```
Moves a file to another location and changes its name.

**Note:** The `mv` command can also be used to rename files and directories.

## 3. Editing Files Using the vi Editor

The `vi` command is a Linux text editor used to create and edit files.

```bash
vi filename
```

### Important vi Commands

| Command | Description |
|---|---|
| `i` | Enter insert mode to write or edit text. |
| `:x` | Save changes and exit. |
| `:x!` | Force save and exit. |
| `:q!` | Exit without saving changes. |

**Note:** Press `Esc` before entering commands such as `:x` and `:q!`.

## 4. Network Information Using ifconfig

The `ifconfig` command displays network interface configuration and IP addresses.

```bash
ifconfig
```

### Important Network Information

| Term | Description |
|---|---|
| `inet` | IPv4 address of the network interface. |
| `inet6` | IPv6 address of the network interface. |
| `ether` | MAC address of the network interface. |

**Example:**
```text
inet 192.168.1.10
inet6 fe80::1234
ether 00:11:22:33:44:55
```

**Note:** `ifconfig` is a Linux command, while `ipconfig` is used in Windows. On modern Linux systems, `ip addr` is commonly used instead.

## 5. Importance of File Management in Linux

Editing and managing files in Linux is very important because almost everything in Linux is represented, configured, or managed through files.

Examples include:
- Configuration files
- User information
- System settings
- Application data
- Logs
- Device information

Linux uses files and directories to manage its operating system and applications.

## 6. Windows Registry vs Linux Configuration

- **Windows:** Uses the Windows Registry to store many operating system and application settings.
- **Linux:** Primarily uses configuration files stored in directories such as `/etc`.

## 7. Tilde (~) in Linux

The tilde (`~`) represents the current user's home directory.

Example:
```bash
cd ~
```
Moves to the current user's home directory.

## 8. Boot Loader

A boot loader is a program that starts the operating system during the boot process.

Its main responsibility is to load the operating system kernel into memory so the operating system can start.

Examples:
- **Linux:** GRUB (GRand Unified Bootloader).
- **Windows:** Windows Boot Manager (modern Windows systems).

---

# 9. Linux Directory Structure

Linux follows a hierarchical directory structure that starts from the root directory (`/`).

## Important Linux Directories

### 1. Root Directory (/)
- The main directory of the Linux filesystem.
- All other directories and files exist under the root directory.
- Similar to the starting point of the Windows drive structure, such as `C:\`.

### 2. /bin
- Contains essential executable commands used by normal users.
- Examples include `ls`, `cp`, `mv`, and `cat`.
- Modern Linux distributions may link `/bin` to `/usr/bin`.

### 3. /sbin
- Contains essential system administration commands.
- Traditionally used for commands mainly needed by the system administrator (root).
- Modern Linux distributions may link `/sbin` to `/usr/sbin`.

### 4. /etc
- Contains system-wide configuration files.
- Used to manage operating system and service settings.
- Examples include:
  - `.conf` configuration files
  - Network settings
  - User and system configuration

### 5. /boot
- Contains files required for the system boot process.
- Includes the Linux kernel and boot-related files.
- Example: `vmlinuz` (Linux kernel image).

### 6. /tmp
- Stores temporary files created by applications and users.
- Temporary data may be deleted automatically during reboot or system cleanup.

### 7. /home
- Contains personal directories and files of normal users.
- Each user generally has their own home directory.
- Example: `/home/maaz`

### 8. /dev
- Contains device files representing physical and virtual devices.
- Examples:
  - `/dev/sda` – disk device
  - `/dev/null` – special device that discards data
  - `/dev/tty` – terminal device

### 9. /proc
- A virtual filesystem containing information about running processes and kernel/system information.
- Provides information about memory, CPU, and processes.
- Example: `/proc/cpuinfo`

### 10. /opt
- Used for installing optional or third-party software packages.
- Applications may store their additional files here.

### 11. /mnt
- Commonly used as a temporary mount point for manually mounted filesystems and storage devices.

### 12. /media
- Commonly used as a mount point for removable storage devices.
- Examples include USB drives and external disks.

### 13. /usr
- Contains user-space programs, libraries, and shared resources.
- Common subdirectories:
  - `/usr/bin` – executable programs.
  - `/usr/sbin` – system administration programs.
  - `/usr/local` – locally installed software.
  - `/usr/share` – architecture-independent shared data.
- Somewhat comparable to `C:\Program Files` in Windows, but their structures and purposes are not exactly the same.

---

# 10. Quick Revision Table

| Directory / Command | Purpose |
|---|---|
| `cp` | Copy files |
| `mv` | Move or rename files |
| `vi` | Edit files |# Week 3 – Day 1 (Monday)
# Linux File Management, Editing & Directory Structure

## 1. Copying and Pasting Files and Directories

The `cp` command is used to copy files and directories from one location to another.

### Copy a File
```bash
cp filename destination
```
Copies a file to the specified destination.

### Copy a File to the Current Directory
```bash
cp file .
```
Copies a file into the current working directory.

### Copy a Directory
```bash
cp -r dirname destination/
```
Copies a directory and all its contents recursively.

## 2. Moving Files and Directories

The `mv` command is used to move files and directories from one location to another.

### Move a File
```bash
mv file destination
```

### Move a Directory
```bash
mv dir destination
```

### Move and Rename a File
```bash
mv file destination/newname
```
Moves a file to another location and changes its name.

**Note:** The `mv` command can also be used to rename files and directories.

## 3. Editing Files Using the vi Editor

The `vi` command is a Linux text editor used to create and edit files.

```bash
vi filename
```

### Important vi Commands

| Command | Description |
|---|---|
| `i` | Enter insert mode to write or edit text. |
| `:x` | Save changes and exit. |
| `:x!` | Force save and exit. |
| `:q!` | Exit without saving changes. |

**Note:** Press `Esc` before entering commands such as `:x` and `:q!`.

## 4. Network Information Using ifconfig

The `ifconfig` command displays network interface configuration and IP addresses.

```bash
ifconfig
```

### Important Network Information

| Term | Description |
|---|---|
| `inet` | IPv4 address of the network interface. |
| `inet6` | IPv6 address of the network interface. |
| `ether` | MAC address of the network interface. |

**Example:**
```text
inet 192.168.1.10
inet6 fe80::1234
ether 00:11:22:33:44:55
```

**Note:** `ifconfig` is a Linux command, while `ipconfig` is used in Windows. On modern Linux systems, `ip addr` is commonly used instead.

## 5. Importance of File Management in Linux

Editing and managing files in Linux is very important because almost everything in Linux is represented, configured, or managed through files.

Examples include:
- Configuration files
- User information
- System settings
- Application data
- Logs
- Device information

Linux uses files and directories to manage its operating system and applications.

## 6. Windows Registry vs Linux Configuration

- **Windows:** Uses the Windows Registry to store many operating system and application settings.
- **Linux:** Primarily uses configuration files stored in directories such as `/etc`.

## 7. Tilde (~) in Linux

The tilde (`~`) represents the current user's home directory.

Example:
```bash
cd ~
```
Moves to the current user's home directory.

## 8. Boot Loader

A boot loader is a program that starts the operating system during the boot process.

Its main responsibility is to load the operating system kernel into memory so the operating system can start.

Examples:
- **Linux:** GRUB (GRand Unified Bootloader).
- **Windows:** Windows Boot Manager (modern Windows systems).

---

# 9. Linux Directory Structure

Linux follows a hierarchical directory structure that starts from the root directory (`/`).

## Important Linux Directories

### 1. Root Directory (/)
- The main directory of the Linux filesystem.
- All other directories and files exist under the root directory.
- Similar to the starting point of the Windows drive structure, such as `C:\`.

### 2. /bin
- Contains essential executable commands used by normal users.
- Examples include `ls`, `cp`, `mv`, and `cat`.
- Modern Linux distributions may link `/bin` to `/usr/bin`.

### 3. /sbin
- Contains essential system administration commands.
- Traditionally used for commands mainly needed by the system administrator (root).
- Modern Linux distributions may link `/sbin` to `/usr/sbin`.

### 4. /etc
- Contains system-wide configuration files.
- Used to manage operating system and service settings.
- Examples include:
  - `.conf` configuration files
  - Network settings
  - User and system configuration

### 5. /boot
- Contains files required for the system boot process.
- Includes the Linux kernel and boot-related files.
- Example: `vmlinuz` (Linux kernel image).

### 6. /tmp
- Stores temporary files created by applications and users.
- Temporary data may be deleted automatically during reboot or system cleanup.

### 7. /home
- Contains personal directories and files of normal users.
- Each user generally has their own home directory.
- Example: `/home/maaz`

### 8. /dev
- Contains device files representing physical and virtual devices.
- Examples:
  - `/dev/sda` – disk device
  - `/dev/null` – special device that discards data
  - `/dev/tty` – terminal device

### 9. /proc
- A virtual filesystem containing information about running processes and kernel/system information.
- Provides information about memory, CPU, and processes.
- Example: `/proc/cpuinfo`

### 10. /opt
- Used for installing optional or third-party software packages.
- Applications may store their additional files here.

### 11. /mnt
- Commonly used as a temporary mount point for manually mounted filesystems and storage devices.

### 12. /media
- Commonly used as a mount point for removable storage devices.
- Examples include USB drives and external disks.

### 13. /usr
- Contains user-space programs, libraries, and shared resources.
- Common subdirectories:
  - `/usr/bin` – executable programs.
  - `/usr/sbin` – system administration programs.
  - `/usr/local` – locally installed software.
  - `/usr/share` – architecture-independent shared data.
- Somewhat comparable to `C:\Program Files` in Windows, but their structures and purposes are not exactly the same.

---

# 10. Quick Revision Table

| Directory / Command | Purpose |
|---|---|
| `cp` | Copy files |
| `mv` | Move or rename files |
| `vi` | Edit files |
| `ifconfig` | Display network configuration |
| `~` | Current user's home directory |
| `/` | Root directory |
| `/bin` | Essential user commands |
| `/sbin` | System administration commands |
| `/etc` | Configuration files |
| `/boot` | Boot-related files |
| `/tmp` | Temporary files |
| `/home` | User directories |
| `/dev` | Device files |
| `/proc` | Process and kernel information |
| `/opt` | Optional software |
| `/mnt` | Temporary mount points |
| `/media` | Removable media mount points |
| `/usr` | User-space programs and resources |

**Key Takeaway:** Linux is a file-oriented operating system. Understanding file management, editing, networking commands, and the Linux directory hierarchy is essential for system administration and cybersecurity.
| `ifconfig` | Display network configuration |
| `~` | Current user's home directory |
| `/` | Root directory |
| `/bin` | Essential user commands |
| `/sbin` | System administration commands |
| `/etc` | Configuration files |
| `/boot` | Boot-related files |
| `/tmp` | Temporary files |
| `/home` | User directories |
| `/dev` | Device files |
| `/proc` | Process and kernel information |
| `/opt` | Optional software |
| `/mnt` | Temporary mount points |
| `/media` | Removable media mount points |
| `/usr` | User-space programs and resources |

**Key Takeaway:** Linux is a file-oriented operating system. Understanding file management, editing, networking commands, and the Linux directory hierarchy is essential for system administration and cybersecurity.
