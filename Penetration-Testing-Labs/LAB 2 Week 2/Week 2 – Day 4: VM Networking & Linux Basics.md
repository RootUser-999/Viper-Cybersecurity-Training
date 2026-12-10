# Week 2 – Day 4 (Thursday)
# Linux Fundamentals & Virtual Machine Network Configuration

## 1. Network Settings in Virtual Machines

Virtualization software such as VMware and VirtualBox provides different network adapter modes. These modes control how a virtual machine communicates with the host computer, other virtual machines, and external networks.

### 1.1 Host-Only Adapter

A Host-Only Adapter creates a private network between the physical host machine and virtual machines.

**Features:**
- Virtual machines can communicate with the physical host machine.
- Virtual machines can communicate with other VMs on the same host-only network.
- Normally, the VM cannot directly access the internet.
- External devices on the physical network generally cannot access the VM.

**Example:**

```text
        Physical Host
             |
       Host-Only Network
          /       \
       Kali VM   Linux VM
```

**Uses:**
- Practicing penetration testing in an isolated environment.
- Creating cybersecurity labs.
- Testing vulnerable machines safely.
- Practicing communication between VMs.

### 1.2 Bridged Adapter

A Bridged Adapter connects the virtual machine directly to the physical network through the host computer's network adapter.

**Features:**
- Virtual machines can communicate with the physical host machine.
- Virtual machines can communicate with other VMs.
- VMs can access the internet if the network provides internet access.
- VMs can communicate with other devices on the same local network.
- The VM usually receives its own IP address from the network's DHCP server.

**Example:**

```text
             Router
                |
        Physical Network
          /     |      \
       Host   Kali VM  Other PC
                |
             Linux VM
```

**Uses:**
- Network scanning and discovery.
- Practicing Nmap.
- Testing network services.
- Understanding real-world network communication.

**Important:** Bridged mode can expose your VM to other devices on the network. Use it carefully when running vulnerable machines.

### Host-Only vs Bridged Adapter

| Feature | Host-Only | Bridged |
|---|---|---|
| Host communication | Yes | Yes |
| VM-to-VM communication | Yes | Yes |
| Internet access | Normally No | Yes, if available |
| Access to LAN devices | Normally No | Yes |
| Isolation | Higher | Lower |
| Common use | Isolated labs | Network testing |

---

## 2. Linux Distributions

Linux is an open-source operating system kernel. A Linux distribution (distro) combines the Linux kernel with software, utilities, package managers, and other components to provide a complete operating system.

There are hundreds of Linux distributions available, each designed for different purposes.

### 2.1 Popular Linux Distributions

| Distribution | Description |
|---|---|
| Debian | Stable Linux distribution and foundation for many other distros. |
| Ubuntu | User-friendly Linux distribution based on Debian. |
| Kali Linux | Designed for penetration testing and cybersecurity. |
| Fedora | Modern Linux distribution focused on newer technologies. |
| Red Hat Enterprise Linux (RHEL) | Enterprise Linux distribution used in business environments. |
| Arch Linux | Lightweight and highly customizable Linux distribution. |
| Linux Mint | Beginner-friendly Linux distribution based on Ubuntu. |
| SUSE Linux | Enterprise and general-purpose Linux distribution. |

### 2.2 Linux Distribution Family Tree

```text
                    Linux
                      |
        +-------------+-------------+
        |             |             |
      Debian        Red Hat        Independent
        |             |             |
   +----+----+     +--+----+       +------+
   |    |    |     |       |       |
 Ubuntu Mint Kali Fedora  RHEL    Arch
```

**Important:**
- Kali Linux is based on Debian.
- Ubuntu is based on Debian.
- Linux Mint is primarily based on Ubuntu.
- Fedora and RHEL belong to the Red Hat ecosystem.
- Arch Linux is independently developed.

---

## 3. Understanding the Kali Linux Terminal Prompt

Example:

```bash
root@kali-[~]#
```

This is a Linux terminal prompt. It displays information about the currently logged-in user and the working environment.

### Breakdown

| Component | Meaning |
|---|---|
| `root` | Current user with administrator/superuser privileges. |
| `@` | Separates the username from the hostname. |
| `kali` | Hostname (computer name). |
| `~` | Current directory, representing the current user's home directory. |
| `#` | Indicates a root shell. |

### Difference Between # and $

**Root user:**

```bash
root@kali:~#
```

- `#` indicates root privileges.
- Root has administrative access to the system.

**Normal user:**

```bash
shahzeb@kali:~$
```

- `$` indicates a normal user.
- Administrative privileges require commands such as `sudo`.

**Important:** Avoid running commands as root unnecessarily because mistakes can affect the entire operating system.

---

## 4. Hidden Files and Directories in Linux

In Linux, files and directories whose names begin with a dot (`.`) are treated as hidden files.

### Examples

```text
.bashrc
.profile
.ssh
.config
```

These files and directories are hidden by default in normal directory listings.

### Create a Hidden File

```bash
touch .secret.txt
```

### Create a Hidden Directory

```bash
mkdir .hidden_folder
```

### Show Hidden Files

```bash
ls -a
```

### Show Detailed Information Including Hidden Files

```bash
ls -la
```

**Important:** A dot at the beginning of a filename makes it hidden by convention. It does not provide security or encryption.

---

## 5. Basic Linux Commands

### 5.1 User Information

| Command | Description |
|---|---|
| `whoami` | Displays the current logged-in username. |
| `id` | Displays user ID, group ID, and group memberships. |
| `who` | Shows currently logged-in users. |
| `users` | Displays usernames currently logged in. |
| `hostname` | Displays the computer's hostname. |
| `groups` | Displays groups associated with the current user. |

Examples:

```bash
whoami
id
hostname
groups
```

### 5.2 Getting Help and Manual Information

**man – Manual Pages**

Displays the manual for a Linux command.

```bash
man ls
man cd
man mkdir
```

Useful navigation inside the manual:
- `Space` – Next page.
- `b` – Previous page.
- `/keyword` – Search for a keyword.
- `q` – Quit.

**--help – Quick Command Help**

Displays a short explanation of a command's available options.

```bash
ls --help
mkdir --help
cp --help
```

**info – Detailed Documentation**

Displays GNU information documentation for supported commands.

```bash
info ls
```

### 5.3 System Information Commands

| Command | Description |
|---|---|
| `uname -a` | Displays complete kernel and system information. |
| `uname -r` | Displays the kernel version. |
| `hostname` | Displays the system hostname. |
| `date` | Displays the current date and time. |
| `uptime` | Shows how long the system has been running. |
| `free -h` | Displays memory usage in human-readable format. |
| `df -h` | Displays disk space usage. |
| `lsblk` | Lists available storage devices and partitions. |
| `lscpu` | Displays CPU information. |

Examples:

```bash
uname -a
hostname
date
uptime
free -h
df -h
lsblk
lscpu
```

### 5.4 Directory Navigation Commands

| Command | Description |
|---|---|
| `pwd` | Displays the current working directory. |
| `ls` | Lists files and directories. |
| `ls -l` | Displays files in detailed format. |
| `ls -a` | Displays hidden files too. |
| `ls -la` | Displays all files with detailed information. |
| `cd directory` | Changes the current directory. |
| `cd ..` | Moves one directory backward (parent directory). |
| `cd ~` | Moves to the current user's home directory. |
| `cd /` | Moves to the root directory. |
| `cd -` | Returns to the previous working directory. |

Examples:

```bash
pwd
ls
ls -la
cd Desktop
cd ..
cd ~
cd /
cd -
```

### 5.5 Creating Files and Directories

| Command | Description |
|---|---|
| `touch file.txt` | Creates an empty file. |
| `mkdir folder` | Creates a directory. |
| `mkdir -p a/b/c` | Creates nested directories. |
| `nano file.txt` | Opens or creates a file in Nano editor. |

Examples:

```bash
touch notes.txt
mkdir Cybersecurity
mkdir -p Cybersecurity/Linux/Commands
nano notes.txt
```

### 5.6 Reading File Contents

| Command | Description |
|---|---|
| `cat file.txt` | Displays the complete file contents. |
| `less file.txt` | Displays file contents page by page. |
| `more file.txt` | Displays file contents one screen at a time. |
| `head file.txt` | Displays the first 10 lines. |
| `tail file.txt` | Displays the last 10 lines. |
| `tail -f file.log` | Continuously monitors new lines added to a file. |
| `wc -l file.txt` | Counts the number of lines. |

Examples:

```bash
cat notes.txt
less notes.txt
head notes.txt
tail notes.txt
wc -l notes.txt
```

### 5.7 File Type Identification

The `file` command identifies the type of a file.

```bash
file notes.txt
file image.png
file script.sh
```

It identifies file formats using file contents and metadata rather than relying only on the filename extension.

### 5.8 Copying, Moving and Removing Files

| Command | Description |
|---|---|
| `cp file1 file2` | Copies a file. |
| `cp -r folder1 folder2` | Copies a directory recursively. |
| `mv old new` | Moves or renames files and directories. |
| `rm file.txt` | Deletes a file. |
| `rm -r folder` | Removes a directory and its contents. |
| `rmdir folder` | Removes an empty directory. |

Examples:

```bash
cp notes.txt backup.txt
cp -r Cybersecurity Cybersecurity_backup
mv notes.txt linux_notes.txt
rm backup.txt
mkdir test
rmdir test
```

**Warning:** Be careful with `rm -r` and especially `rm -rf`. These commands can permanently delete files without asking for confirmation.

### 5.9 Searching for Files and Text

| Command | Description |
|---|---|
| `find /path -name file.txt` | Searches for a file by name. |
| `find . -type f` | Lists files recursively. |
| `find . -type d` | Lists directories recursively. |
| `grep "text" file.txt` | Searches for text inside a file. |
| `grep -i "text" file.txt` | Searches without case sensitivity. |
| `grep -r "text" folder/` | Searches recursively inside files. |

Examples:

```bash
find . -name "notes.txt"
find . -type f
grep "password" notes.txt
grep -i "linux" notes.txt
```

### 5.10 Permissions and Ownership

Linux uses permissions to control who can read, write, and execute files.

| Permission | Meaning | Numeric Value |
|---|---|---|
| `r` | Read | 4 |
| `w` | Write | 2 |
| `x` | Execute | 1 |

Important commands:

```bash
ls -l
chmod 755 script.sh
chmod 644 notes.txt
chmod +x script.sh
chown user:user file.txt
```

**Example:**

```bash
-rwxr-xr--
```

This means:
- Owner: Read, Write, Execute.
- Group: Read, Execute.
- Others: Read only.

### 5.11 Process Management

| Command | Description |
|---|---|
| `ps` | Displays processes associated with the current terminal. |
| `ps aux` | Displays running processes. |
| `top` | Displays real-time process information. |
| `htop` | Interactive process monitoring tool (if installed). |
| `pgrep name` | Finds processes by name. |
| `kill PID` | Sends a termination signal to a process. |
| `kill -9 PID` | Forcefully terminates a process. |

Examples:

```bash
ps aux
top
pgrep firefox
kill 1234
```

### 5.12 Network Commands

These commands are especially useful during CEH and penetration-testing training.

| Command | Description |
|---|---|
| `ip addr` | Displays network interfaces and IP addresses. |
| `ip route` | Displays routing information. |
| `ping 8.8.8.8` | Tests network connectivity. |
| `hostname -I` | Displays assigned IP addresses. |
| `ss -tuln` | Displays listening TCP and UDP ports. |
| `ip link` | Displays network interfaces. |
| `curl example.com` | Makes an HTTP request to a website. |
| `wget URL` | Downloads files from the internet. |

Examples:

```bash
ip addr
ip route
hostname -I
ping 8.8.8.8
ss -tuln
curl https://example.com
```

### 5.13 Package Management (Debian-Based Linux)

Kali Linux is based on Debian and uses the APT package management system.

| Command | Description |
|---|---|
| `sudo apt update` | Updates package repository information. |
| `sudo apt upgrade` | Upgrades installed packages. |
| `sudo apt install package` | Installs a package. |
| `sudo apt remove package` | Removes an installed package. |
| `sudo apt search package` | Searches for packages. |
| `sudo apt show package` | Displays package information. |
| `sudo apt autoremove` | Removes automatically installed packages that are no longer needed. |

Examples:

```bash
sudo apt update
sudo apt upgrade
sudo apt install nmap
sudo apt search wireshark
sudo apt remove nmap
```

---

## 6. Important Linux Symbols

| Symbol | Meaning |
|---|---|
| `~` | Current user's home directory. |
| `/` | Root directory of the filesystem. |
| `.` | Current directory or hidden-file prefix, depending on context. |
| `..` | Parent directory. |
| `#` | Root shell prompt. |
| `$` | Normal-user shell prompt. |
| `@` | Separates username and hostname in a prompt. |
| `*` | Wildcard representing zero or more characters. |
| `>` | Redirects output to a file, overwriting it. |
| `>>` | Appends output to a file. |
| `|` | Pipe: sends one command's output to another command. |
| `&&` | Runs the next command if the previous command succeeds. |
| `;` | Separates commands. |

Examples:

```bash
ls *.txt
echo "Hello Linux" > notes.txt
echo "New line" >> notes.txt
cat notes.txt
ps aux | grep firefox
mkdir test && cd test
```

---

## 7. Useful Terminal Keyboard Shortcuts

| Shortcut | Function |
|---|---|
| `Ctrl + C` | Stops the currently running foreground command. |
| `Ctrl + L` | Clears the terminal screen. |
| `Ctrl + D` | Sends EOF; can exit a shell. |
| `Ctrl + A` | Moves cursor to the beginning of the line. |
| `Ctrl + E` | Moves cursor to the end of the line. |
| `Ctrl + U` | Deletes text before the cursor. |
| `Ctrl + K` | Deletes text after the cursor. |
| `Tab` | Autocompletes commands and filenames. |
| `↑` | Shows the previous command. |
| `↓` | Shows the next command in command history. |

---

## 8. Practical Lab Exercises

Practice these commands in your Kali Linux virtual machine.

### Lab 1: Explore the System

```bash
whoami
hostname
uname -a
pwd
date
```

**Goal:** Identify your username, hostname, kernel information, current directory, and system date.

### Lab 2: Create a Cybersecurity Directory

```bash
mkdir Cybersecurity
cd Cybersecurity
mkdir Linux
cd Linux
touch commands.txt
nano commands.txt
```

Write some Linux commands in the file, save it, and exit Nano.

Nano shortcuts:
- `Ctrl + O` – Save.
- `Enter` – Confirm filename.
- `Ctrl + X` – Exit.

### Lab 3: Practice Hidden Files

```bash
touch .secret.txt
mkdir .hidden
ls
ls -a
ls -la
```

**Goal:** Understand how hidden files and directories work.

### Lab 4: File Operations

```bash
touch first.txt
echo "Learning Linux Commands" > first.txt
cat first.txt
cp first.txt second.txt
mv second.txt backup.txt
file first.txt
ls -l
```

**Goal:** Practice creating, writing, reading, copying, renaming, and identifying files.

### Lab 5: Network Information

```bash
ip addr
ip route
hostname -I
ping -c 4 8.8.8.8
ss -tuln
```

**Goal:** Understand network interfaces, IP addresses, routing, connectivity, and listening ports.

---

## 9. Key Takeaways

1. Host-Only networking provides an isolated environment for communication between the host and VMs.
2. Bridged networking connects a VM directly to the physical network.
3. Linux has hundreds of distributions, each designed for different purposes.
4. Kali Linux is a Debian-based distribution designed for cybersecurity and penetration testing.
5. The terminal prompt provides information about the current user, hostname, directory, and privilege level.
6. Files and directories beginning with a dot are hidden by default.
7. Linux commands help manage files, directories, processes, users, permissions, and networks.
8. Learning basic Linux commands is essential before moving toward CEH, penetration testing, and ethical hacking.

**Learning Focus:** Build confidence with Linux terminal commands because they are used frequently in cybersecurity, system administration, penetration testing, and digital forensics.
