# Week 3 – Day 2 (Tuesday)
# Linux User Management, Permissions, and Process Management

**Instructor:** Malik Maaz Mehboob  
**Track:** Cybersecurity – Offensive & Defensive Security

---

## 1. Introduction to Operating Systems

### History of UNIX and Operating Systems

- **1960s:** UNIX was introduced and used as an operating system.
- **UNIX Family:** Different UNIX-based operating systems evolved over time.
- **1980s:** Microsoft Windows and macOS began emerging as popular operating systems.

### UNIX Family – Second Generation of Operating Systems

Examples of UNIX-based operating systems:

- AIX
- Solaris (Sun Solaris)

---

## 2. Linux Operating System Distributions

Linux distributions are designed for different purposes, such as server management, cybersecurity, and general end-user computing.

### 2.1 Server-Based Linux Operating Systems

These distributions are commonly used for servers, enterprise environments, and infrastructure management.

- CentOS
- Red Hat Enterprise Linux (RHEL)
- Debian
- Slackware
- Oracle Linux

### 2.2 Linux Operating Systems for Hacking

These distributions are commonly used in penetration testing, ethical hacking, and cybersecurity research.

- Kali Linux
- Arch Linux
- Parrot OS
- Tails

### 2.3 End-User Linux Operating Systems

These distributions are designed for everyday desktop and personal computing.

- Ubuntu
- Linux Mint
- Fedora
- DSL (Damn Small Linux)

---

## 3. Linux User Management

Linux supports multiple users, each with different permissions and privileges.

### 3.1 Types of Linux Users

#### Super User (Root User)

- The root user is the administrator of the Linux system.
- Has full control over the operating system.
- Can create, modify, and delete users.
- Can access and modify system files.
- Can manage services and processes.

#### System Users

- Created and used by the operating system or services.
- Usually do not have interactive login access.
- Used to run background services and applications.
- Examples include service accounts.

#### Custom Users

- Created by administrators for regular system usage.
- Have their own home directories and permissions.
- Cannot perform administrative tasks unless granted privileges.

Example: `kali`

---

## 4. Creating and Managing Custom Users

### Create a New User

```bash
sudo adduser username
```

This command creates a new user and prompts for details such as password and user information.

### Switch to Another User

```bash
su - username
```

The `-` option loads the target user's login environment.

### Change the Current User's Password

```bash
passwd
```

### Change Another User's Password

```bash
sudo passwd username
```

### View the Password Information File

```bash
cat /etc/shadow
```

- Stores password hashes and password-related information.
- Accessible only to privileged users.
- Important file in Linux user authentication and security.

**Security Note:** Never expose or share the contents of `/etc/shadow`.

---

## 5. Linux File and Directory Permissions

Linux permissions determine who can read, write, or execute files and directories.

### 5.1 Listing File Permissions

```bash
ls -l
```

Displays file properties, including permissions, owner, group, size, date, and filename.

```bash
ls -lh
```

Displays file sizes in a human-readable format (KB, MB, GB).

### Example Output

```text
-rw-r--r-- 1 root root 1024 Dec 15 filename
```

### Understanding the Permission Structure

```text
-rw-r--r--
```

| Symbol | Meaning |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `r` | Read permission |
| `w` | Write permission |
| `x` | Execute permission |
| `-` | Permission not granted |

The first character indicates the file type and is not part of the permission bits.

### Permission Groups

The remaining nine characters are divided into three groups:

```text
-rw-r--r--
  rw- r-- r--
  |   |   |
  |   |   └── Others
  |   └────── Group
  └────────── Owner
```

- **Owner:** Permissions for the file owner.
- **Group:** Permissions for users belonging to the file's group.
- **Others:** Permissions for all other users.

---

## 6. Linux Permission Numeric Values

Linux uses numeric values to represent permissions.

| Permission | Symbol | Numeric Value |
|---|---|---:|
| Read | `r` | 4 |
| Write | `w` | 2 |
| Execute | `x` | 1 |
| No Permission | `-` | 0 |

### Example: Permission Calculation

```text
rw-    r--    ---
Owner  Group  Others
```

Calculation:

- Owner: 4 + 2 + 0 = 6
- Group: 4 + 0 + 0 = 4
- Others: 0 + 0 + 0 = 0

Final permission:

```text
640
```

### Common Permission Examples

| Numeric | Symbolic | Meaning |
|---|---|---|
| 777 | `rwxrwxrwx` | Everyone has full permissions |
| 755 | `rwxr-xr-x` | Owner has full permissions; others can read and execute |
| 644 | `rw-r--r--` | Owner can read/write; others can read |
| 600 | `rw-------` | Only owner can read/write |
| 640 | `rw-r-----` | Owner can read/write; group can read |

---

## 7. Changing File Permissions Using `chmod`

The `chmod` command is used to change file and directory permissions.

### Syntax

```bash
chmod permissions filename
```

### Examples

```bash
chmod 755 file.txt
```

```bash
chmod 644 file.txt
```

```bash
chmod 600 file.txt
```

### Change Permissions Recursively

```bash
chmod -R 755 directory/
```

Applies permissions recursively to files and directories inside the specified directory.

**Security Note:** Avoid assigning `777` permissions unless absolutely necessary, as it grants everyone full access.

---

## 8. Linux Process Management

A process is a running instance of a program or application.

### 8.1 View Running Processes

```bash
ps -aux
```

Displays running processes, including their users, CPU usage, memory usage, and process IDs (PIDs).

### View Processes Page by Page

```bash
ps -aux | more
```

The `more` command displays output one page at a time.

### Monitor System Resource Usage

```bash
top
```

Displays real-time information about:

- CPU utilization
- Memory utilization
- Running processes
- Process IDs
- System load

---

## 9. Terminating Processes

### Kill a Process Using PID

```bash
kill PID
```

Example:

```bash
kill 1234
```

By default, `kill` sends SIGTERM (signal 15), requesting the process to terminate gracefully.

### Forcefully Terminate a Process

```bash
kill -9 PID
```

Sends SIGKILL (signal 9), which immediately terminates the process.

**Important:** Forceful termination should only be used when necessary, such as during an emergency or when a process is unresponsive.

---

## 10. Managing Services Using systemctl

`systemctl` is used to manage system services on Linux systems using systemd.

### Check Service Status

```bash
systemctl status servicename
```

### Start a Service

```bash
sudo systemctl start servicename
```

### Stop a Service

```bash
sudo systemctl stop servicename
```

### Restart a Service

```bash
sudo systemctl restart servicename
```

### Enable a Service at Boot

```bash
sudo systemctl enable servicename
```

### Disable a Service at Boot

```bash
sudo systemctl disable servicename
```

### Command Summary

| Command | Purpose |
|---|---|
| `systemctl status` | Check service status |
| `systemctl start` | Start a service |
| `systemctl stop` | Stop a service |
| `systemctl restart` | Restart a service |
| `systemctl enable` | Enable service at boot |
| `systemctl disable` | Disable service at boot |

---

## 11. Installing Applications in Linux

### Install an Application Using APT

```bash
sudo apt install appname
```

Example:

```bash
sudo apt install nmap
```

### Update Package Lists

```bash
sudo apt update
```

### Upgrade Installed Packages

```bash
sudo apt upgrade
```

The `apt` package manager is commonly used in Debian-based distributions such as Kali Linux and Ubuntu.

---

## 12. SUDO – Superuser Do

`sudo` stands for **Superuser Do**.

It allows an authorized user to execute commands with elevated privileges.

### Example

```bash
sudo apt install nmap
```

### Add a User to the Sudo Group

```bash
sudo usermod -aG sudo username
```

Explanation:

- `usermod`: Modifies a user account.
- `-a`: Appends the user to a group.
- `-G`: Specifies supplementary groups.
- `sudo`: The group that grants administrative privileges on Debian-based systems.
- `username`: The user to be modified.

**Security Note:** Users in the sudo group can perform administrative operations. Grant this privilege only to trusted users.

---

## 13. Important Commands Summary

| Command | Description |
|---|---|
| `adduser username` | Create a new user |
| `su - username` | Switch to another user |
| `passwd` | Change password |
| `cat /etc/shadow` | View password information file |
| `ls -l` | List file permissions and properties |
| `ls -lh` | List properties with human-readable sizes |
| `chmod 755 file` | Change file permissions |
| `ps -aux` | List running processes |
| `top` | Monitor system resources |
| `kill PID` | Request process termination |
| `kill -9 PID` | Forcefully terminate process |
| `systemctl status` | Check service status |
| `systemctl start` | Start a service |
| `systemctl stop` | Stop a service |
| `systemctl restart` | Restart a service |
| `systemctl enable` | Enable service at boot |
| `systemctl disable` | Disable service at boot |
| `apt install appname` | Install an application |
| `sudo` | Execute commands with elevated privileges |
| `usermod -aG sudo username` | Add a user to the sudo group |

---

## 14. Key Learning Outcomes

In this session, I learned:

- Different types of Linux operating systems and their purposes.
- Linux user management and user account creation.
- The difference between root, system, and custom users.
- Linux file and directory permissions.
- Permission calculation using numeric values.
- How to modify file permissions using `chmod`.
- How to view and manage running processes.
- How to terminate processes using `kill`.
- How to manage services using `systemctl`.
- How to install applications using APT.
- How to grant administrative privileges using `sudo`.

**End of Week 3 – Day 2 Notes**
