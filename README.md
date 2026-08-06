# Born2beroot (B2BR)

<div align="center">

![Debian Shield](https://img.shields.io/badge/OS-Debian%2012%20(Bookworm)-A81D24?style=for-the-badge&logo=debian&logoColor=white)
![Security-Hardened](https://img.shields.io/badge/Security-Hardened-00599C?style=for-the-badge&logo=linux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/Virtualization-VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed%20%2B%20Bonus-success?style=for-the-badge)

<p align="center">
  <b>A security-focused System Administration project introducing virtualization, root privilege management, partition encryption, firewall configuration, and server hardening.</b>
</p>

</div>

---

## 📋 Table of Contents
- [Project Overview & Goals](#-project-overview--goals)
- [Distribution Choice: Debian vs. Rocky Linux](#-distribution-choice-debian-vs-rocky-linux)
- [System Architecture & Specifications](#-system-architecture--specifications)
- [Step-by-Step Implementation](#-step-by-step-implementation)
  - [1. Package Installation](#1-package-installation)
  - [2. System & SSH Hardening](#2-system--ssh-hardening)
  - [3. Firewall Setup (UFW)](#3-firewall-setup-ufw)
- [Security Concepts Deep Dive](#-security-concepts-deep-dive)
  - [AppArmor vs. SELinux](#apparmor-vs-selinux)
  - [UFW vs. Firewalld](#ufw-vs-firewalld)
- [Troubleshooting & Key Learnings](#-troubleshooting--key-learnings)
- [Resources & References](#-resources--references)

---

## 📌 Project Overview & Goals

**Born2beroot** is a foundational DevOps and System Administration project. The primary objective is to build and configure a highly secure server environment inside a Virtual Machine (VM) without using a Graphical User Interface (GUI).

### Core Requirements:
* 🔒 **Encrypted LVM Partitions**: Secure storage setup using Linux Unified Key Setup (`LUKS`) and Logical Volume Manager (`LVM`).
* 🔑 **Strict Sudo Configuration**: Granular access control, session limits, and custom security logs.
* 🛡️ **Network Hardening**: Dedicated non-standard SSH port (`Port 4242`), root SSH login disabled.
* 🧱 **Firewall Protection**: Strict active rules using `UFW` to block unauthorized network access.
* 📜 **Monitoring Script**: A custom cron job broadcast script providing system diagnostics every 10 minutes.

---

## 🐧 Distribution Choice: Debian vs. Rocky Linux


<p align="center">
  <img src="./Tux.png" width="120" alt="UFW">

    The subject allows choosing between Debian and Rocky Linux. I selected Debian for this deployment.

</p>

<table align="center" width="100%">
  <thead>
    <tr>
      <th>Feature / Metric</th>
      <th width="40%">Debian</th>
      <th width="40%">Rocky Linux</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Ecosystem / Base</b></td>
      <td>Independent (APT package management)</td>
      <td>RHEL Downstream (DNF / YUM package management)</td>
    </tr>
    <tr>
      <td><b>Default Security Engine</b></td>
      <td><b>AppArmor</b> (Path-based access control)</td>
      <td><b>SELinux</b> (Label/Context-based access control)</td>
    </tr>
    <tr>
      <td><b>Firewall Engine</b></td>
      <td><b>UFW</b> (Uncomplicated Firewall)</td>
      <td><b>firewalld</b> (Zone-based dynamic firewall)</td>
    </tr>
    <tr>
      <td><b>Ease of Use & Stability</b></td>
      <td>High stability, vast documentation, lightweight</td>
      <td>Enterprise-grade, stricter enterprise defaults</td>
    </tr>
  </tbody>
</table>

<p align="center">
  <img src="./Debian-OpenLogo.svg" width="120" alt="Debian Logo">
</p>

### Key Reasons for Choosing Debian:
1. **Familiarity**: Uses `apt`, making it continuous and natural for developers with Ubuntu experience.
2. **Proven Stability**: Highly reliable, long-term support release cycle perfect for server environments.
3. **AppArmor Support**: Built-in support for AppArmor provides straight-forward Mandatory Access Control (MAC) configuration out of the box.

---

## 💻 System Architecture & Specifications
```
+-----------------------------------------------------------------------+
|                            VIRTUAL MACHINE                            |
|  +-----------------------------------------------------------------+  |
|  |                        Debian 12 Server                         |  |
|  |  +-------------------+   +------------------+   +------------+  |  |
|  |  |     AppArmor      |   |    UFW Firewall  |   |  Sudoers   |  |  |
|  |  +-------------------+   +------------------+   +------------+  |  |
|  |  +-----------------------------------------------------------+  |  |
|  |  |                 Encrypted LVM Partitions                  |  |  |
|  |  |                     (LUKS Encryption)                     |  |  |
|  |  +-----------------------------------------------------------+  |  |
|  +-----------------------------------------------------------------+  |
+-----------------------------------------------------------------------+
```

## 🛠️ Step-by-Step Configuration


<p align="center">
  <img src="./GNU_GRUB.webp" width="750" alt="GNU GRUB Boot Menu">
</p>

### 1. Package Management
First, sync repositories and install fundamental software packages:

```bash
# Update local repositories & upgrade installed packages
sudo apt update && sudo apt upgrade -y

# Install key services
sudo apt install -y sudo openssh-server ufw

```
### 2. SSH Configuration & Hardening

Edit `/etc/ssh/sshd_config` to customize and secure SSH:

```bash
# Edit configuration file
sudo nano /etc/ssh/sshd_config

# Set non-standard port & disable root login
Port 4242
PermitRootLogin no
```



### Firewall (UFW) Rules

Enable ufw and configure port restrictions:
```bash
# Enable UFW
sudo ufw enable

# Set standard traffic policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow custom SSH port
sudo ufw allow 4242/tcp

# Check active configuration
sudo ufw status verbose
```

### 4. Sudo Policy & Password Security

Configured custom policies in `/etc/sudoers` to log inputs and enforce security rules, combined with password requirements in `/etc/pam.d/common-password` and `/etc/login.defs`.

---

## 🔐 Security Concepts Deep Dive

### AppArmor vs. SELinux

```
+--------------------------------------------------------------------+
|                   Mandatory Access Control (MAC)                    |
+----------------------------------+---------------------------------+
|             AppArmor             |             SELinux             |
+----------------------------------+---------------------------------+
| • Path-based rule definitions    | • Label/Context-based rules     |
| • Focuses on binary applications | • Applies to system-wide objects|
| • Human-readable profiles        | • High granularity & complexity |
| • Default on Debian & Ubuntu     | • Default on RHEL & Rocky Linux |
+----------------------------------+---------------------------------+
```
### UFW vs. Firewalld

* **UFW (Uncomplicated Firewall)**: Designed for easy command-line configuration as a user-friendly frontend for `iptables`. Ideal for Debian/Ubuntu environments.
* **Firewalld**: Uses dynamic management with zones and dynamic rule updates without breaking existing socket connections. Common on Red Hat systems.

---

## 💡 Lessons Learned & Troubleshooting

* 🛑 **Aborted VM Workaround**: Resolved frequent VM abort issues by executing clean shutdowns (`sudo shutdown -h now`) instead of forcing VirtualBox windows to close or triggering host lockscreens.
* 🌐 **WordPress & Web Hosting**: Configured additional services (web server, database, PHP) and integrated media assets properly during the bonus tasks.
* 👥 **Peer Evaluation Readiness**: Practiced explaining partitioning, password policy mechanics, and command execution flow during peer defenses.

<p>
  <img src="./succes.png" width="525" alt="GNU GRUB Boot Menu">
</p>
---

## 📚 Resources & References

* 🌐 **Debian Download**: [https://www.debian.org/download](https://www.debian.org/download)
* 📖 **Born2beroot Guide**: [https://noreply.gitbook.io/born2beroot](https://noreply.gitbook.io/born2beroot)
