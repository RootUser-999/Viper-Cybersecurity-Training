
# Week 4 – Day 1 (Monday)
# Windows Password Auditing & Hacking Fundamentals

## 1.Decrypting Windows Password

### Step 1: Check Mount Directory

```bash
ls /mnt
```

### Step 2: Mount Windows Partition

```bash
mount /dev/sda2/ /mnt
```

### Step 3: List Windows Files

```bash
ls /mnt
```

### Step 4: Create Temporary Directory

```bash
mkdir /temp
```

### Step 5: Copy SAM and SYSTEM Files

```bash
cp /mnt/Windows/System32/config/SAM /temp
cp /mnt/Windows/System32/config/SYSTEM /temp
```

### Step 6: Navigate to Impacket Examples

```bash
cd /usr/share/doc/python3-impacket/examples
```

### Step 7: Understand SecretsDump

The instructor demonstrated Impacket's `secretsdump.py` for extracting Windows account password hashes from SAM and SYSTEM files.

```bash
./secretsdump.py -sam /temp/SAM --system /temp/SYSTEM LOCAL > /temp/PASSWORDS
```

### Step 8: Password Auditing with John the Ripper

```bash
john --format=NT /temp/PASSWORDS
```

**Purpose:** Tests candidate passwords against NT hashes.

---

## 2. Windows User Password Reset

The instructor demonstrated `chntpw`, a Linux utility used to manage local Windows account passwords offline.

### Step 1: Mount Windows Partition

```bash
mount /dev/sda2 /mnt
```

### Step 2: List Windows User Accounts

```bash
chntpw -l /mnt/Windows/System32/config/SAM
```

**Purpose:** Displays the local Windows user accounts.

### Step 3: Open Interactive User Management

```bash
chntpw -i /mnt/Windows/System32/config/SAM
```

**Purpose:** Opens the interactive interface for managing local Windows accounts and password settings.

### Step 4: Reboot

```bash
reboot
```

**Purpose:** Restarts the system after the lab operation.

---

## 3. Lifecycle / Phases of Hacking

1. **Footprinting and Reconnaissance:** Gathering information about the target.
2. **Enumeration and Scanning:** Identifying systems, services, and available information.
3. **Gaining Access:** Attempting to access the target system.
4. **Maintaining Access:** Maintaining access during an authorized security assessment.
5. **Clearing Tracks:** Understanding and evaluating how attackers hide their activities.

---

## 4. Hacker vs Hacking

- **Hacker:** A person who performs hacking activities.
- **Hacking:** The process of identifying and exploiting weaknesses in systems or networks.

---

## 5. Types of Hacking / Security Testing

The three types differ mainly in the amount of information provided about the target.

### A. Black Box Testing

- Little or no information is provided about the target.
- Testing is performed from an external perspective.

### B. White Box Testing

- Detailed information is provided about the target.
- May include network topology and system architecture.
- Allows testing with a clear understanding of the environment.

### C. Grey Box Testing

- Some information about the target is provided.
- Combines aspects of black box and white box testing.

**Main Difference:** The amount of information available to the tester.

---

## 6. Information Warfare

Information warfare involves using information and information systems to influence, disrupt, or gain an advantage over an opponent.

## 7. Hologram

A hologram is a three-dimensional visual representation created using light interference and recording techniques.

---

## Key Takeaways

- Studied Windows SAM and SYSTEM files.
- Learned about Impacket SecretsDump and John the Ripper.
- Explored offline Windows account management using chntpw.
- Studied the lifecycle of hacking.
- Understood the difference between a hacker and hacking.
- Learned black box, white box, and grey box testing.
- Discussed information warfare and holograms.

---

**Week:** 4  
**Day:** 1 – Monday
