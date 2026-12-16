# Cybersecurity Lab Revision — Commands

**Instructor:** Malik Maaz Mehboob

> Run commands in the stated order. Replace placeholders such as `username`, `IP_ADDRESS`, `SERVICE_NAME`, and `PACKAGE_NAME` with real values. Commands requiring administrator privileges should be run with `sudo` or from a root shell.

## 1. Basic Kali/Linux Identification

```bash
pwd
whoami
who
hostname
uname -a
```

## 2. Getting Help

```bash
ls --help
man ls
man COMMAND
```

Replace `COMMAND` with the command whose manual you want to read. Press `q` to exit the manual.

## 3. Network Configuration and Public IP

### Kali/Linux

```bash
ip a
ip route
ifconfig
```

If `ifconfig` is unavailable:

```bash
sudo apt update
sudo apt install net-tools
```

### Windows CMD

```cmd
ipconfig
```

### Public IP

```bash
curl ifconfig.me
```

## 4. Virtual Machine Network Discovery

### Check the default gateway and network interface

```bash
ip route
ip a
```

### Discover live hosts on your authorized lab subnet

```bash
nmap -sn 192.168.1.0/24
```

Replace `192.168.1.0/24` with your actual lab subnet.

## 5. Read Files and System Information

```bash
cat FILENAME
more FILENAME
head FILENAME
tail FILENAME
file FILENAME
more /proc/cpuinfo
```

### Search text in a file

```bash
grep -i "root" /etc/passwd
```

### Search recursively in a directory

```bash
grep -r "port" DIRECTORY/
```

Replace `DIRECTORY/` with the directory you want to search.

## 6. Locate Files and Directories

```bash
locate NAME
find / -size 10M
find / -size -10M
find / -user kali
```

If `locate` does not find recently added files, update its database:

```bash
sudo updatedb
```

## 7. Create and Edit Files

### Open or create a file with Nano

```bash
nano FILENAME
```

### Open or create a file with Vi

```bash
vi FILENAME
```

Inside `vi`:

```text
i       Insert text
Esc     Leave insert mode
:x      Save and exit
:x!     Force save and exit
:q!     Exit without saving
```

## 8. Copy, Move, Rename, and List Files

### List files

```bash
ls
ls -l
ls -lh
```

### Copy a file

```bash
cp FILENAME DESTINATION/
cp FILENAME .
```

### Copy a directory and its contents

```bash
cp -r DIRECTORY/ DESTINATION/
```

### Move a file or directory

```bash
mv FILENAME DESTINATION/
mv DIRECTORY/ DESTINATION/
```

### Rename a file

```bash
mv OLD_FILENAME NEW_FILENAME
```

### Move and rename a file

```bash
mv FILENAME DESTINATION/NEW_FILENAME
```

## 9. Linux User Management

### Create a custom user

```bash
sudo adduser USERNAME
```

### Switch to another user

```bash
su - USERNAME
```

### Change the current user's password

```bash
passwd
```

### Change another user's password (administrator)

```bash
sudo passwd USERNAME
```

### View the password-shadow file (requires administrator privileges)

```bash
sudo cat /etc/shadow
```

### Add a user to the sudo group

```bash
sudo usermod -aG sudo USERNAME
```

## 10. File Permissions

### View file and directory permissions

```bash
ls -l
ls -lh
```

### Change permissions using numeric values

```bash
chmod 640 FILENAME
chmod 750 FILENAME
```

Permission values:

| Permission | Numeric value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |
| No permission (`-`) | 0 |

Example: `640` means owner = read/write, group = read, others = no permission.

## 11. Process Management

### List processes

```bash
ps -aux
ps -aux | more
```

### Monitor processes and CPU usage

```bash
top
```

### Stop a process by PID

```bash
kill PID
```

Replace `PID` with the process ID. Use this only when you are authorized to stop that process.

## 12. Service Management

### Check service status

```bash
systemctl status SERVICE_NAME
```

### Start a service

```bash
sudo systemctl start SERVICE_NAME
```

### Stop a service

```bash
sudo systemctl stop SERVICE_NAME
```

### Restart a service

```bash
sudo systemctl restart SERVICE_NAME
```

### Enable a service at startup

```bash
sudo systemctl enable SERVICE_NAME
```

### Disable a service at startup

```bash
sudo systemctl disable SERVICE_NAME
```

## 13. Install Software with APT

### Refresh package lists

```bash
sudo apt update
```

### Install a package

```bash
sudo apt install PACKAGE_NAME
```

### Upgrade installed packages

```bash
sudo apt upgrade
```

## 14. Network Tools

### Nmap — network scanner

```bash
nmap TARGET_IP
nmap -sn TARGET_SUBNET
```

### fping — host reachability checks

```bash
fping TARGET_IP
```

### tcpdump — capture network packets

```bash
sudo tcpdump -i INTERFACE
```

Capture only DNS traffic:

```bash
sudo tcpdump -i INTERFACE port 53
```

### subnetcalc — subnet calculations

```bash
subnetcalc IP_ADDRESS
```

Install a tool if it is not already available:

```bash
sudo apt install nmap fping tcpdump subnetcalc
```

## 15. Quick Command Reference

| Task | Command |
|---|---|
| Current directory | `pwd` |
| Current user | `whoami` |
| Logged-in users | `who` |
| System information | `uname -a` |
| Computer name | `hostname` |
| Show file content | `cat FILENAME` |
| Read page by page | `more FILENAME` |
| First 10 lines | `head FILENAME` |
| Last 10 lines | `tail FILENAME` |
| Identify file type | `file FILENAME` |
| List files | `ls -lh` |
| Find a file | `locate NAME` |
| Search file content | `grep -i "TEXT" FILENAME` |
| Show IP configuration (Linux) | `ip a` |
| Show routes / gateway | `ip route` |
| Show IP configuration (Windows) | `ipconfig` |
| Show public IP | `curl ifconfig.me` |
| Show processes | `ps -aux` |
| Monitor processes | `top` |
| Install a package | `sudo apt install PACKAGE_NAME` |
