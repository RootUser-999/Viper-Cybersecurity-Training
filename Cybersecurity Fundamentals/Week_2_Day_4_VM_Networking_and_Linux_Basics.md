# Week 2 -- Day 4 (Thursday)

# Virtual Machine Network Settings and Linux Fundamentals

## 1. Learning Objectives

By the end of this lab, you should be able to:

-   Understand Host-only and Bridged networking in virtual machines.
-   Explain the purpose of common Linux distributions.
-   Understand the parts of a Kali Linux terminal prompt.
-   Identify hidden files and directories in Linux.
-   Use essential Linux commands for navigation, file management, and
    system information.

------------------------------------------------------------------------

## 2. Virtual Machine Network Settings

A virtual machine (VM) uses a virtual network adapter to communicate
with the host computer, other VMs, and external networks. The selected
network mode determines which connections are available.

### 2.1 Host-only Adapter

Host-only networking creates a private network between the host computer
and the virtual machines connected to that network.

**What it allows:** - A VM can communicate with the physical host
computer. - VMs connected to the same host-only network can communicate
with each other. - It normally does not provide internet access by
default.

**Common use:** Creating an isolated cybersecurity lab where VMs can
communicate without being directly exposed to the physical local
network.

``` text
             Host Computer
                   |
             Host-only Network
                /       \
             Kali      Ubuntu
               VM        VM

        Private lab network
        Internet: not provided by default
```

### 2.2 Bridged Adapter

Bridged networking connects the VM to the same physical network as the
host computer. The VM behaves like another device on that network and
usually receives its own IP address from the network's DHCP server.

**What it allows:** - The VM can communicate with the physical host,
subject to network and firewall rules. - The VM can communicate with
other devices and VMs on the same network, subject to network and
firewall rules. - The VM can usually access the internet if the physical
network provides internet access. - Other devices on the local network
may be able to reach the VM, depending on firewall and network
configuration.

**Common use:** Testing network services and learning how a VM
communicates with devices on a real local network.

``` text
                 Router
                   |
             Physical Network
              /     |      \
            Host   Kali    Other
                   VM      Devices
                    |
                 Internet
```

> **Important:** Bridged mode does not guarantee access to every device
> on the network. Firewalls, Wi-Fi client isolation, VLANs, and network
> policies can restrict communication. Use bridged mode only on networks
> where you have permission to connect and test devices.

### 2.3 Host-only vs. Bridged

  -----------------------------------------------------------------------
  Feature                 Host-only               Bridged
  ----------------------- ----------------------- -----------------------
  VM ↔ Host communication Yes                     Usually yes

  VM ↔ VM communication   Yes, if on the same     Usually, if on the same
                          host-only network       network

  Internet access         Not by default          Usually, if the network
                                                  provides it

  Appears as a device on  No                      Yes
  the physical LAN                                

  Typical purpose         Isolated lab            Real local-network
                                                  testing
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 3. Linux Distributions

A **Linux distribution (distro)** is an operating system built around
the Linux kernel, together with system tools, software, package
management, and a desktop environment or command-line interface.

There are hundreds of Linux distributions. Some commonly used examples
are:

  -----------------------------------------------------------------------
  Distribution                        Description
  ----------------------------------- -----------------------------------
  **Debian**                          A stable, community-developed Linux
                                      distribution.

  **Ubuntu**                          A user-friendly distribution based
                                      on Debian.

  **Kali Linux**                      A Debian-based distribution
                                      designed for penetration testing
                                      and security auditing.

  **Fedora**                          A community distribution sponsored
                                      by Red Hat, known for newer
                                      technologies.

  **Red Hat Enterprise Linux (RHEL)** A commercial Linux distribution for
                                      enterprise environments.

  **Arch Linux**                      A flexible, lightweight
                                      distribution popular with users who
                                      prefer configuring their systems.

  **Linux Mint**                      A desktop-focused distribution
                                      based on Ubuntu (with a separate
                                      Debian edition).

  **SUSE Linux**                      A Linux distribution family used on
                                      desktops and in enterprise
                                      environments.
  -----------------------------------------------------------------------

### 3.1 Simple Distribution Relationships

``` text
                  Linux Kernel
                       |
          +------------+-------------+
          |            |             |
        Debian       Fedora        Arch
          |
       Ubuntu
          |
      Linux Mint
          |
      Kali Linux
```

This is a simplified learning diagram, not a complete family tree. Kali
is based on Debian, while Ubuntu is also based on Debian. Linux Mint's
main edition is based on Ubuntu.

------------------------------------------------------------------------

## 4. Understanding the Kali Linux Terminal Prompt

Example:

``` bash
root@kali:~#
```

Each part has a meaning:

  -----------------------------------------------------------------------
  Part                                Meaning
  ----------------------------------- -----------------------------------
  `root`                              The current username. `root` is the
                                      administrator (superuser).

  `@`                                 Separates the username from the
                                      hostname.

  `kali`                              The hostname, or computer name.

  `~`                                 The current user's home directory.
                                      For root, this is normally `/root`.

  `#`                                 Common prompt indicator for a root
                                      shell.
  -----------------------------------------------------------------------

A normal user commonly sees a prompt ending in `$`, while a root shell
commonly ends in `#`.

``` bash
shahzeb@kali:~$
root@kali:~#
```

> **Security note:** The prompt symbols are conventions, not security
> controls. Always check which account you are using before running
> commands that change or delete files.

### 4.1 Check the Current User

``` bash
whoami
```

Displays the username of the account currently running the shell.

------------------------------------------------------------------------

## 5. Hidden Files and Directories

In Linux, a filename that begins with a dot (`.`) is treated as hidden
by many standard tools.

Examples:

``` text
.config
.bashrc
.ssh
```

To list normal and hidden files:

``` bash
ls -la
```

**Important:** A leading dot only hides a file from ordinary directory
listings. It does not encrypt the file or protect it from access.

------------------------------------------------------------------------

## 6. Essential Linux Commands

### 6.1 Help and Documentation

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `man command`                       Opens the manual page for a
                                      command. Example: `man ls`

  `info command`                      Opens the Info documentation for a
                                      command, when available.

  `command --help`                    Displays a short help message when
                                      supported. Example: `ls --help`
  -----------------------------------------------------------------------

Example:

``` bash
man ls
```

Press `q` to exit most manual pages.

### 6.2 System Information

  Command      Purpose
  ------------ -----------------------------------------
  `whoami`     Displays the current username.
  `uname -a`   Displays kernel and system information.
  `hostname`   Displays the computer's hostname.

Examples:

``` bash
whoami
uname -a
hostname
```

### 6.3 Viewing and Editing Files

  Command           Purpose
  ----------------- --------------------------------------------------
  `cat file.txt`    Displays the contents of a file.
  `less file.txt`   Opens a file for page-by-page reading.
  `nano file.txt`   Opens or creates a file in the Nano text editor.
  `file filename`   Identifies the type of a file.

Examples:

``` bash
cat notes.txt
less notes.txt
nano notes.txt
file notes.txt
```

**Nano shortcuts:** - `Ctrl + O` --- Save the file. - `Enter` ---
Confirm the filename. - `Ctrl + X` --- Exit Nano.

### 6.4 Basic Navigation Commands

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `pwd`                               Displays the current working
                                      directory.

  `ls`                                Lists files and directories.

  `ls -la`                            Lists all files, including hidden
                                      files, with detailed information.

  `cd`                                Returns to the current user's home
                                      directory.

  `cd ..`                             Moves to the parent directory.

  `cd /path`                          Changes to the specified directory.

  `clear`                             Clears the terminal display.

  `history`                           Displays previously executed
                                      commands.

  `whoami`                            Displays the current username.

  `man command`                       Opens the manual for a command.
  -----------------------------------------------------------------------

Examples:

``` bash
pwd
ls
ls -la
cd
cd ..
cd /home
clear
history
```

### 6.5 File and Directory Management

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `mkdir folder`                      Creates a directory.

  `touch file.txt`                    Creates an empty file if it does
                                      not exist, or updates its
                                      timestamp.

  `cp file1 file2`                    Copies a file.

  `cp -r dir1 dir2`                   Copies a directory and its contents
                                      recursively.

  `mv file1 file2`                    Moves or renames a file.

  `rm file.txt`                       Deletes a file.

  `rm -r folder`                      Deletes a directory and its
                                      contents recursively.

  `cat file.txt`                      Displays file contents.

  `less file.txt`                     Reads a file page by page.

  `nano file.txt`                     Opens a file in the Nano editor.

  `file filename`                     Identifies the file type.
  -----------------------------------------------------------------------

**Practice examples:**

``` bash
mkdir cyber-lab
cd cyber-lab
touch notes.txt
nano notes.txt
cat notes.txt
cp notes.txt notes-backup.txt
mv notes-backup.txt backup.txt
file notes.txt
ls -la
```

> **Caution:** `rm` deletes files. In particular, `rm -r` can delete an
> entire directory tree. Check the path carefully before running it.
> Avoid using destructive commands with elevated privileges unless you
> fully understand their effect.

------------------------------------------------------------------------

## 7. Practical Lab Exercises

Complete these exercises in your Kali Linux VM.

### Exercise 1: Identify Your System

``` bash
whoami
hostname
uname -a
pwd
```

Record the username, hostname, and current directory.

### Exercise 2: Explore Directories

``` bash
ls
ls -la
cd ..
pwd
cd
```

Observe how the current directory changes.

### Exercise 3: Create and Edit Files

``` bash
mkdir linux-practice
cd linux-practice
touch day4-notes.txt
nano day4-notes.txt
cat day4-notes.txt
```

Write a few lines in Nano, save the file, and display its contents.

### Exercise 4: Copy, Rename, and Identify Files

``` bash
cp day4-notes.txt copy.txt
mv copy.txt backup.txt
file backup.txt
ls -la
```

Observe the results of each command.

### Exercise 5: Explore Command Documentation

``` bash
man ls
ls --help
```

Read the help information and press `q` to leave the manual page.

### Exercise 6: Compare VM Network Modes

1.  Open the VM's network settings.
2.  Select Host-only mode and start the VM.
3.  Check its network configuration.
4.  Switch to Bridged mode and start the VM again.
5.  Compare the IP address and connectivity in each mode.

Useful commands:

``` bash
ip addr
ip route
```

Only test connectivity on networks and devices you are authorized to
use.

------------------------------------------------------------------------

## 8. Quick Revision

  -----------------------------------------------------------------------
  Topic                               Key Point
  ----------------------------------- -----------------------------------
  Host-only Adapter                   Private communication between the
                                      host and connected VMs; internet is
                                      not provided by default.

  Bridged Adapter                     VM joins the physical local network
                                      as another device.

  Linux Distribution                  An operating system built around
                                      the Linux kernel.

  `root`                              Linux administrator/superuser
                                      account.

  `~`                                 Current user's home directory.

  `#`                                 Common root-shell prompt indicator.

  `$`                                 Common normal-user prompt
                                      indicator.

  Hidden File                         A filename beginning with `.`.

  `pwd`                               Shows the current directory.

  `ls -la`                            Lists all files, including hidden
                                      files.

  `cd ..`                             Moves to the parent directory.

  `whoami`                            Shows the current user.

  `uname -a`                          Shows system and kernel
                                      information.

  `nano`                              Opens the Nano text editor.

  `file`                              Identifies a file's type.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 9. Completion Checklist

-   [ ] Understood Host-only networking.
-   [ ] Understood Bridged networking.
-   [ ] Learned examples of common Linux distributions.
-   [ ] Understood the Kali terminal prompt.
-   [ ] Learned how Linux hidden files work.
-   [ ] Practiced navigation commands.
-   [ ] Practiced creating, copying, moving, and deleting files.
-   [ ] Practiced viewing and editing files.
-   [ ] Tested VM network settings.

**Lab:** Week 2 -- Day 4 (Thursday)\
**Topics:** VM Network Settings, Linux Distributions, Kali Terminal
Basics, and Essential Linux Commands.
