# Week 2 -- Day 3 (Wednesday)

# Practical Lab: Setting Up Virtual Machines and Installing Different Operating Systems

## 1. Lab Overview

**Topic:** Virtual machine setup and operating system installation\
**Focus:** Creating virtual machines, configuring virtual hardware,
installing guest operating systems, and preparing a safe cybersecurity
lab.

### Learning Objectives

By the end of this lab, you should be able to:

-   Explain virtualization, virtual machines, and hypervisors.
-   Identify the difference between a host operating system and a guest
    operating system.
-   Download operating system ISO files from official sources.
-   Create and configure a virtual machine in VMware Workstation or
    VirtualBox.
-   Install Kali Linux, Ubuntu, and Windows in separate virtual
    machines.
-   Configure CPU, RAM, storage, and network adapters.
-   Install guest integration tools.
-   Take snapshots and restore a VM to an earlier state.
-   Use safe network settings for cybersecurity practice.

------------------------------------------------------------------------

## 2. Virtualization Fundamentals

### What is virtualization?

Virtualization is a technology that allows one physical computer to run
multiple isolated virtual computers. Each virtual computer can run its
own operating system and applications.

For example, a Windows laptop can run Kali Linux and Ubuntu in virtual
machines without replacing Windows.

### What is a virtual machine?

A **virtual machine (VM)** is a software-based computer. The
virtualization software provides virtual hardware such as a processor,
memory, storage, display, and network adapter.

### Visual: Host and guest operating systems

``` mermaid
flowchart TB
    H["Physical Computer / Hardware"]
    HV["Hypervisor<br/>VMware Workstation or VirtualBox"]
    HOST["Host Operating System<br/>Windows 10 / Windows 11"]
    VM1["Virtual Machine 1<br/>Kali Linux"]
    VM2["Virtual Machine 2<br/>Ubuntu"]
    VM3["Virtual Machine 3<br/>Windows"]
    H --> HV
    HV --> HOST
    HV --> VM1
    HV --> VM2
    HV --> VM3
```

> **Note:** In a desktop setup, VMware Workstation and VirtualBox run on
> top of the host operating system. Hyper-V is a Type 1 hypervisor
> integrated into supported Windows editions.

### Important terminology

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Host OS                             The operating system installed on
                                      the physical computer.

  Guest OS                            The operating system installed
                                      inside a virtual machine.

  Hypervisor                          Software or a platform that creates
                                      and manages virtual machines.

  ISO image                           A file containing an operating
                                      system installation image.

  Virtual disk                        A file that behaves like a VM's
                                      hard drive.

  Snapshot                            A saved point-in-time state of a VM
                                      that can be restored.

  NAT                                 Allows a VM to access external
                                      networks through the host's network
                                      connection.

  Bridged networking                  Connects the VM to the physical
                                      network as a separate device.

  Guest tools                         Drivers and utilities that improve
                                      integration between the guest OS
                                      and host.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 3. Virtualization Platforms

### 3.1 VMware Workstation

VMware Workstation is desktop virtualization software for creating and
running virtual machines on Windows and Linux hosts.

Official website:
https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion

### 3.2 Oracle VirtualBox

VirtualBox is a cross-platform virtualization application used to create
and run virtual machines.

Official website: https://www.virtualbox.org/

### 3.3 Microsoft Hyper-V

Hyper-V is Microsoft's virtualization platform. It is available in
supported Windows editions and Windows Server.

Official documentation:
https://learn.microsoft.com/windows-server/virtualization/hyper-v/

------------------------------------------------------------------------

## 4. Preparing the Physical Computer

Before creating VMs, check that the computer has enough resources.

### Suggested starting resources

These are practical starting points, not fixed requirements. Check the
official requirements for the operating system and leave enough
resources for the host.

  -----------------------------------------------------------------------
  Guest OS                      RAM          CPU cores       Virtual disk
  -------------- ------------------ ------------------ ------------------
  Kali Linux                   4 GB                  2          40--60 GB

  Ubuntu Desktop               4 GB                  2          30--40 GB

  Windows 10           4 GB or more                  2      64 GB or more

  Windows 11     4 GB minimum; 8 GB          2 or more      64 GB or more
                        recommended                    
  -----------------------------------------------------------------------

Running several VMs at the same time requires additional memory, CPU
capacity, and storage.

### Check hardware virtualization in Windows

1.  Press `Ctrl + Shift + Esc` to open Task Manager.
2.  Select **Performance**.
3.  Select **CPU**.
4.  Find the **Virtualization** status.
5.  It should show **Enabled**.

If it shows Disabled, check the computer's BIOS/UEFI settings for Intel
VT-x or AMD-V/SVM and enable the feature if supported.

### Visual: VM resource allocation

``` mermaid
flowchart TD
    PC["Physical computer resources"]
    RAM["Physical RAM"]
    CPU["Physical CPU"]
    DISK["Physical storage"]
    PC --> RAM
    PC --> CPU
    PC --> DISK
    RAM --> R1["Allocate a portion to each VM"]
    CPU --> C1["Allocate virtual CPU cores"]
    DISK --> D1["Create virtual disk files"]
    R1 --> VM["Guest operating systems"]
    C1 --> VM
    D1 --> VM
```

**Important:** A VM uses resources from the physical computer. Do not
allocate all available RAM or CPU cores to virtual machines.

------------------------------------------------------------------------

## 5. Downloading Operating System Images

Download ISO files or prebuilt VM images from official sources.

### 5.1 Kali Linux

Kali Linux is a Debian-based distribution designed for penetration
testing, security auditing, and digital forensics.

Official download: https://www.kali.org/get-kali/

Available options include: - Installer ISO for a manual installation. -
Prebuilt VMware image. - Prebuilt VirtualBox image.

For learning the installation process, use the installer ISO. For a
quicker setup, use an official prebuilt VM image.

### 5.2 Ubuntu

Ubuntu is a Linux distribution commonly used for desktop computing,
software development, and servers.

Official download: https://ubuntu.com/download/desktop

Recommended option: Ubuntu Desktop ISO.

### 5.3 Windows

Windows is a proprietary operating system developed by Microsoft.

Official download: https://www.microsoft.com/software-download/

Use an appropriate installation ISO or evaluation image. Follow
Microsoft's licensing and evaluation terms.

### ISO download checklist

-   [ ] Download from the official vendor website.
-   [ ] Select the correct architecture, normally 64-bit (x86_64/AMD64).
-   [ ] Save the ISO in a clearly named folder.
-   [ ] Check the file size and checksum if the vendor provides one.
-   [ ] Keep enough free storage for the VM and its snapshots.

------------------------------------------------------------------------

## 6. Create a Virtual Machine in VMware Workstation

The following example uses VMware Workstation. The labels may vary
slightly between versions.

### Step 1: Open VMware

1.  Install VMware Workstation from its official website.
2.  Open VMware Workstation.
3.  Select **Create a New Virtual Machine**.

### Step 2: Choose the configuration type

VMware may offer:

-   **Typical:** Uses common default settings.
-   **Custom:** Provides more control over virtual hardware.

Choose **Typical** for a basic lab VM.

### Step 3: Select the installation source

1.  Select **Installer disc image file (ISO)**.
2.  Click **Browse**.
3.  Select the downloaded ISO file.
4.  Continue.

Example filename: `kali-linux-installer-amd64.iso`

### Step 4: Select the guest operating system

Choose the operating system family and the closest matching version.

Examples: - Kali Linux: Linux / Debian 64-bit, using the closest
available version. - Ubuntu: Linux / Ubuntu 64-bit. - Windows: Microsoft
Windows / the matching Windows version.

### Step 5: Name the VM and choose its location

Use a clear name, such as:

-   `Kali-Linux-Lab`
-   `Ubuntu-Lab`
-   `Windows-Test-Lab`

Choose a drive with sufficient free space. Store the VM's configuration
and virtual disk together in a dedicated folder.

### Step 6: Configure the virtual disk

Choose a virtual disk capacity appropriate for the guest OS.

For example: - Kali Linux: 40--60 GB. - Ubuntu Desktop: 30--40 GB. -
Windows: 64 GB or more, depending on the version and usage.

A dynamically allocated virtual disk generally grows as data is written,
up to its configured maximum. It does not necessarily occupy its full
maximum size immediately.

### Step 7: Customize virtual hardware

Before finishing, open **Customize Hardware**.

Example configuration for a basic Linux lab:

  Component         Starting configuration
  ----------------- ------------------------
  Memory            4 GB
  Processors        2 virtual CPU cores
  Hard disk         40--60 GB
  Network adapter   NAT
  Display           Default

Click **Finish** to create the VM.

### Visual: VM creation workflow

``` mermaid
flowchart TD
    A["Open VMware"] --> B["Create New Virtual Machine"]
    B --> C["Choose Typical or Custom"]
    C --> D["Select ISO file"]
    D --> E["Choose guest OS type and version"]
    E --> F["Name VM and select storage location"]
    F --> G["Configure virtual disk"]
    G --> H["Configure RAM, CPU and network"]
    H --> I["Finish and power on VM"]
    I --> J["Install guest operating system"]
```

------------------------------------------------------------------------

## 7. Install Kali Linux in VMware

### Step 1: Start the VM

1.  Select the Kali Linux VM.
2.  Click **Power On**.
3.  Wait for the Kali boot menu.

### Step 2: Select installation mode

Choose **Graphical Install** to use the graphical installer.

### Step 3: Configure language, location, and keyboard

1.  Select a language, such as English.
2.  Select your location, such as Pakistan.
3.  Select the appropriate keyboard layout, such as English (US).

### Step 4: Configure the network

The installer may detect the virtual network adapter automatically.

1.  Allow DHCP configuration if appropriate for your lab.
2.  Set a hostname, for example `kali-lab`.
3.  Set a domain name only if your environment requires one.

### Step 5: Create a user account

Enter the requested user information and create a strong password. Store
the credentials securely.

### Step 6: Partition the virtual disk

For a simple lab installation:

1.  Select **Guided -- use entire disk**.
2.  Select the VM's virtual hard disk.
3.  Choose **All files in one partition** for a basic setup.
4.  Review the proposed partition layout.
5.  Confirm writing changes to disk.

**Safety check:** Make sure the selected disk is the VM's virtual disk.
Do not select or attach your physical computer's disk.

### Step 7: Install the system

1.  Confirm the installation choices.
2.  Wait for the base system to install.
3.  Select the desktop environment and tools appropriate for your lab.
4.  Install the GRUB bootloader when prompted.
5.  Select the VM's virtual disk as the bootloader destination.

### Step 8: Reboot into Kali

1.  Complete the installation.
2.  Reboot the VM.
3.  Disconnect the installer ISO from the virtual CD/DVD drive if it
    boots into the installer again.
4.  Log in using the account created during installation.

### Step 9: Update Kali

After connecting to the internet, open a terminal:

``` bash
sudo apt update
sudo apt full-upgrade -y
```

Restart if required.

------------------------------------------------------------------------

## 8. Install Ubuntu in VMware

### Step 1: Create the VM

1.  Open VMware.
2.  Select **Create a New Virtual Machine**.
3.  Select the Ubuntu Desktop ISO.
4.  Choose Linux / Ubuntu 64-bit or the closest available version.

### Step 2: Configure hardware

Suggested starting configuration:

-   RAM: 4 GB.
-   CPU: 2 virtual cores.
-   Disk: 30--40 GB.
-   Network: NAT.

### Step 3: Start the installer

1.  Power on the VM.
2.  Select **Try or Install Ubuntu**.
3.  Select language and keyboard layout.
4.  Follow the installer's prompts.
5.  Choose the installation type and required options.

### Step 4: Configure the user

Create a username and strong password.

### Step 5: Install and reboot

1.  Review the installation summary.
2.  Confirm installation to the VM's virtual disk.
3.  Wait for installation to complete.
4.  Restart the VM.
5.  Disconnect the ISO if needed.
6.  Log in to Ubuntu.

### Step 6: Update Ubuntu

Open Terminal and run:

``` bash
sudo apt update
sudo apt upgrade -y
```

------------------------------------------------------------------------

## 9. Install Windows in VMware

### Step 1: Create the VM

1.  Open VMware.
2.  Select **Create a New Virtual Machine**.
3.  Select the Windows ISO.
4.  Choose the matching Windows version.

### Step 2: Configure virtual hardware

Suggested starting configuration:

-   RAM: 4--8 GB.
-   CPU: 2--4 virtual cores.
-   Disk: 64--80 GB or more.
-   Network: NAT.

For Windows 11, configure the required virtual hardware, including UEFI,
Secure Boot, and TPM 2.0 where required by the hypervisor. Check
Microsoft's current requirements.

### Step 3: Start Windows Setup

1.  Power on the VM.
2.  Select language, time, and keyboard settings.
3.  Select **Install Windows**.
4.  Enter a valid product key or choose an available evaluation option.
5.  Select the appropriate edition.
6.  Accept the license terms.
7.  Choose **Custom installation** when prompted.
8.  Select the VM's virtual hard disk.
9.  Continue with installation.

### Step 4: Complete initial setup

1.  Wait for Windows to install and restart.
2.  Configure region and keyboard.
3.  Complete the account and privacy setup.
4.  Log in to Windows.
5.  Install available updates.

**Important:** Install Windows only to the VM's virtual disk. Use a
valid license or authorized evaluation media.

------------------------------------------------------------------------

## 10. Configure Networking Safely

Networking determines how a VM communicates with the host computer,
other VMs, and external networks.

### Common network modes

  -----------------------------------------------------------------------
  Mode                    How it works            Typical use
  ----------------------- ----------------------- -----------------------
  NAT                     VM accesses external    General internet access
                          networks through the    for a VM.
                          host's connection.      

  Bridged                 VM appears as a         Testing network
                          separate device on the  services on a
                          physical network.       controlled network.

  Host-only               VM communicates with    Isolated host-to-VM
                          the host and other VMs  labs.
                          on that virtual         
                          network.                

  Internal network        VMs communicate with    Isolated multi-VM
                          each other without      practice.
                          direct host or external 
                          network access,         
                          depending on the        
                          hypervisor.             
  -----------------------------------------------------------------------

### Visual: Network modes

``` mermaid
flowchart TB
    INTERNET["Internet / External Network"]
    HOST["Host Computer"]
    NATVM["VM using NAT"]
    BRIDGEVM["VM using Bridged Networking"]
    HOSTONLY["Host-only Virtual Network"]
    VM_A["Lab VM A"]
    VM_B["Lab VM B"]

    HOST --> NATVM
    NATVM --> INTERNET
    BRIDGEVM --> INTERNET
    BRIDGEVM --- HOST
    HOST --- HOSTONLY
    HOSTONLY --- VM_A
    HOSTONLY --- VM_B
```

### Recommended settings for cybersecurity practice

-   Use **NAT** when a VM needs internet access for updates.
-   Use **Host-only** or an isolated internal network for experiments
    that should not reach your physical network.
-   Use **Bridged** only when you understand the exposure and need the
    VM to appear on the physical network.
-   Do not expose intentionally vulnerable lab machines to the public
    internet.
-   Avoid using shared folders or clipboard sharing with untrusted or
    intentionally vulnerable VMs unless required.

------------------------------------------------------------------------

## 11. Install Guest Integration Tools

Guest tools improve communication between the host and guest operating
systems.

### VMware Tools

Depending on the guest OS and VMware version, install VMware Tools or
the appropriate open-source guest packages.

For many Linux guests, open-vm-tools is recommended.

On Kali or Ubuntu:

``` bash
sudo apt update
sudo apt install open-vm-tools open-vm-tools-desktop -y
```

Restart the guest if required.

### VirtualBox Guest Additions

VirtualBox Guest Additions provide features such as improved display
support, mouse integration, and shared clipboard support.

They can be installed from the VirtualBox VM menu using **Devices →
Insert Guest Additions CD Image**, followed by the guest OS installation
instructions.

------------------------------------------------------------------------

## 12. Snapshots and VM Backups

### What is a snapshot?

A snapshot records a VM's state at a particular point in time. It can
help you return to a known state after testing or configuration changes.

### Create a snapshot in VMware

1.  Shut down or prepare the VM as recommended by the hypervisor.
2.  Select the VM.
3.  Open the **Snapshots** menu.
4.  Select **Take Snapshot**.
5.  Give it a descriptive name.

Example:

`Kali-Clean-Installation`

### Suggested snapshot points

  -----------------------------------------------------------------------
  Snapshot name                       When to create it
  ----------------------------------- -----------------------------------
  Clean-Installation                  Immediately after OS installation.

  Updated-System                      After installing system updates.

  Tools-Installed                     After installing required lab
                                      tools.

  Before-Experiment                   Before testing unfamiliar software
                                      or configurations.
  -----------------------------------------------------------------------

### Snapshot versus backup

A snapshot is not a complete backup. Snapshots may depend on the
original virtual disk and can consume additional storage.

For important VMs: - Shut down the VM. - Copy the complete VM folder to
another drive. - Keep the VM configuration and all virtual disk files
together. - Verify the copied VM by opening it from the new location.

------------------------------------------------------------------------

## 13. Basic VM Troubleshooting

  -----------------------------------------------------------------------
  Problem                             Possible solution
  ----------------------------------- -----------------------------------
  VM does not start                   Check virtualization support and
                                      hypervisor configuration.

  VM is very slow                     Reduce the number of running VMs
                                      and review RAM/CPU allocation.

  No internet in VM                   Check the virtual network adapter
                                      and NAT configuration.

  VM boots into installer repeatedly  Disconnect the ISO after
                                      installation.

  Display resolution is poor          Install guest integration tools.

  Not enough disk space               Free host storage or expand the
                                      virtual disk using the hypervisor's
                                      supported procedure.

  VM cannot find an OS                Verify that the ISO is valid and
                                      connected to the virtual CD/DVD
                                      drive.

  Windows 11 setup fails              Check virtual TPM, UEFI, Secure
                                      Boot, and hardware requirements.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 14. Practical Lab Exercises

Complete these exercises to demonstrate the skills learned.

### Exercise 1: Create a Kali Linux VM

-   [ ] Download Kali Linux from its official website.
-   [ ] Create a new VMware virtual machine.
-   [ ] Allocate RAM, CPU, and storage.
-   [ ] Configure NAT networking.
-   [ ] Install Kali Linux.
-   [ ] Log in successfully.
-   [ ] Update the system.

### Exercise 2: Create an Ubuntu VM

-   [ ] Download Ubuntu Desktop ISO.
-   [ ] Create a new virtual machine.
-   [ ] Configure its virtual hardware.
-   [ ] Install Ubuntu.
-   [ ] Update the operating system.

### Exercise 3: Create a Windows VM

-   [ ] Download official Windows installation or evaluation media.
-   [ ] Create a Windows virtual machine.
-   [ ] Configure the required virtual hardware.
-   [ ] Install Windows.
-   [ ] Complete initial setup.

### Exercise 4: Practice VM management

-   [ ] Start and shut down a VM.
-   [ ] Restart a VM.
-   [ ] Change its network mode.
-   [ ] Create a snapshot.
-   [ ] Restore the snapshot.
-   [ ] Copy a powered-off VM folder to another drive.
-   [ ] Verify that the copied VM starts successfully.

------------------------------------------------------------------------

## 15. Lab Completion Checklist

  Task                              Status
  --------------------------------- --------
  Understand virtualization         ☐
  Identify host and guest OS        ☐
  Check hardware virtualization     ☐
  Download official ISO images      ☐
  Install VMware or VirtualBox      ☐
  Create a Kali Linux VM            ☐
  Create an Ubuntu VM               ☐
  Create a Windows VM               ☐
  Configure VM networking           ☐
  Install guest integration tools   ☐
  Create and restore snapshots      ☐
  Verify VM startup and operation   ☐

------------------------------------------------------------------------

## 16. Quick Revision

1.  **Virtualization:** Running virtual computers on physical hardware.
2.  **VM:** A software-based computer with virtual hardware.
3.  **Host OS:** The operating system running on the physical computer.
4.  **Guest OS:** The operating system running inside a VM.
5.  **Hypervisor:** The platform that creates and manages VMs.
6.  **ISO:** An image file used to install an operating system.
7.  **NAT:** Allows a VM to access external networks through the host.
8.  **Bridged:** Places a VM on the physical network as a separate
    device.
9.  **Host-only:** Provides an isolated network between the host and
    VMs.
10. **Snapshot:** Saves a restorable point in a VM's state.
11. **Guest tools:** Improve integration between a VM and its host.

------------------------------------------------------------------------

## 17. Official References

-   Kali Linux downloads: https://www.kali.org/get-kali/
-   Kali Linux documentation: https://www.kali.org/docs/
-   Ubuntu Desktop download: https://ubuntu.com/download/desktop
-   Ubuntu documentation: https://help.ubuntu.com/
-   Microsoft Windows downloads:
    https://www.microsoft.com/software-download/
-   VMware Workstation:
    https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion
-   Oracle VirtualBox: https://www.virtualbox.org/
-   Microsoft Hyper-V documentation:
    https://learn.microsoft.com/windows-server/virtualization/hyper-v/

------------------------------------------------------------------------

**Training Notes:** Week 2 -- Day 3 (Wednesday)\
**Topic:** Lab -- Setting Up Virtual Machines and Installing Different
Operating Systems\
**Purpose:** Build a virtual environment for operating system practice
and cybersecurity labs.
