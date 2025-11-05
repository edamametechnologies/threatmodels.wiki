
Linux Threat Model (EN)
=======================

Contents
========

* [EDAMAME helper inactive](#edamame-helper-inactive)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [No antivirus enabled](#no-antivirus-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [No password manager installed](#no-password-manager-installed)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Disk encryption disabled](#disk-encryption-disabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Potentially compromised email address](#potentially-compromised-email-address)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Unverified or unsafe network environment](#unverified-or-unsafe-network-environment)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Unverified or anomalous traffic](#unverified-or-anomalous-traffic)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [File permissions /etc/passwd](#file-permissions-etcpasswd)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [File permissions /etc/shadow](#file-permissions-etcshadow)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [File permissions /etc/fstab](#file-permissions-etcfstab)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [File permissions /etc/group](#file-permissions-etcgroup)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Group Ownership of /etc/group](#group-ownership-of-etcgroup)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Group Ownership of /etc/shadow](#group-ownership-of-etcshadow)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Your OS is not up to date](#your-os-is-not-up-to-date)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Local firewall disabled](#local-firewall-disabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Remote login enabled](#remote-login-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Remote desktop enabled](#remote-desktop-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [File sharing enabled](#file-sharing-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Screen saver requires password disabled](#screen-saver-requires-password-disabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Secure boot disabled](#secure-boot-disabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Weak password policy](#weak-password-policy)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Business rule not respected](#business-rule-not-respected)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)

# EDAMAME helper inactive

## Threat


**Dimension : system services / Severity : 5**

EDAMAME's Helper software is not running or requires an update. It's required for complete Security Score analysis and remediation.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>helper_check</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>https://github.com/edamametechnologies/edamame_helper/releases/download</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|system|<pre><code>apt remove edamame-helper</code></pre>|

# No antivirus enabled

## Threat


**Dimension : applications / Severity : 4**

*Tags : ISO 27001/2,A.12.2.1-Malware Controls, SOC 2,CC6.8-Malware Protection*

You don't have any antivirus enabled (Sentinel One...). We recommend you to enable one.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>sentinel_found=0; forti_found=0; if command -v sentinelctl &gt;/dev/null 2&gt;&amp;1 &amp;&amp; LANG=C sentinelctl version 2&gt;/dev/null &#124; grep -q &quot;Agent version&quot;; then sentinel_found=1; fi; if pgrep -f FortiEDRAvScanner &gt;/dev/null 2&gt;&amp;1; then forti_found=1; fi; if [ $sentinel_found -eq 0 ] &amp;&amp; [ $forti_found -eq 0 ]; then echo &quot;epp_disabled&quot;; fi</code></pre>|

## Remediation


<pre><code>https://help.ubuntu.com/community/Antivirus</code></pre>
## Rollback

# No password manager installed

## Threat


**Dimension : credentials / Severity : 4**

You don't have any password manager installed. It's recommended to install one.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>(command -v pass &#124;&#124; command -v keepassxc &#124;&#124; command -v bw &#124;&#124; command -v lpass &#124;&#124; command -v gopass &#124;&#124; command -v 1password) &gt;/dev/null 2&gt;&amp;1 &#124;&#124; echo &quot;No password manager installed&quot;</code></pre>|

## Remediation


<pre><code>https://en.wikipedia.org/wiki/Password_manager</code></pre>
## Rollback

# Disk encryption disabled

## Threat


**Dimension : system services / Severity : 4**

*Tags : CIS Benchmark Level 2,Configure Disk Encryption, ISO 27001/2,A.8.3.1-Media Protection, SOC 2,CC6.7-Data Protection*

Your main disk and swap are not encrypted. Enabling disk encryption helps protect your data from unauthorized access.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>apt install virt-what -y &gt; /dev/null 2&gt;&amp;1 &amp;&amp; [ -z &quot;$(virt-what)&quot; ] &amp;&amp; { root_dev=$(findmnt -n -o SOURCE /); swap_dev=$(swapon --show=NAME --noheadings 2&gt;/dev/null &#124; head -n1); root_parent=$(lsblk -n -o NAME,TYPE,MOUNTPOINT -p &#124; grep &quot; $(readlink -f &quot;$root_dev&quot;)$&quot; &#124; cut -d&quot; &quot; -f1); lsblk -n -o NAME,TYPE -p &#124; grep -q &quot;^$root_parent.*crypt$&quot; &#124;&#124; echo &quot;root_encryption_disabled&quot;; if [ -n &quot;$swap_dev&quot; ]; then swap_parent=$(lsblk -n -o NAME,TYPE,MOUNTPOINT -p &#124; grep &quot; $(readlink -f &quot;$swap_dev&quot;)$&quot; &#124; cut -d&quot; &quot; -f1); lsblk -n -o NAME,TYPE -p &#124; grep -q &quot;^$swap_parent.*crypt$&quot; &#124;&#124; echo &quot;swap_encryption_disabled&quot;; fi; }</code></pre>|

## Remediation


<pre><code>https://help.ubuntu.com/community/FullDiskEncryptionHowto</code></pre>
## Rollback


<pre><code>https://help.ubuntu.com/community/FullDiskEncryptionHowto</code></pre>
# Potentially compromised email address

## Threat


**Dimension : credentials / Severity : 1**

*Tags : Personal Posture*

Check if your email address might have recently appeared in a data breach.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>pwned -i 365</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line||<pre><code>digitalidentity_manager</code></pre>|

## Rollback


<pre><code>https://haveibeenpwned.com/</code></pre>
# Unverified or unsafe network environment

## Threat


**Dimension : network / Severity : 1**

*Tags : Personal Posture*

The network you are connected to is not a known one or it contains unsafe devices. If you are allowed to scan this network, go to the network tab and verify the presence of potentially dangerous devices.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>lanscan</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line||<pre><code>network_manager</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line||<pre><code>network_manager</code></pre>|

# Unverified or anomalous traffic

## Threat


**Dimension : network / Severity : 1**

*Tags : Personal Posture*

The egress network traffic is not verified or contains anomalous traffic.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>egresscan</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line||<pre><code>session_manager</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line||<pre><code>session_manager</code></pre>|

# File permissions /etc/passwd

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,Verify Password File Permissions*

The /etc/passwd file in Unix and Linux systems contains user account information. The recommended permissions for this file are 644. This means:
The owner (usually root) has read and write permissions (6).
The group and other users have read-only permissions (4).
This setup ensures that only the superuser can modify the file, preserving system security. Meanwhile, other users and processes can still read the information they need from the file. This balance of functionality and security is why 644 permissions are considered good practice for the /etc/passwd file.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>stat /etc/passwd &#124; grep -q &#x27;(0644/-rw-r--r--)&#x27; &#124;&#124; echo bad_permissions</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>chmod 644 /etc/passwd</code></pre>|

## Rollback

# File permissions /etc/shadow

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,Verify Shadow File Permissions*

The /etc/shadow file in Unix and Linux systems stores encrypted password data for each user and has stricter permissions than /etc/passwd. This is because /etc/shadow contains sensitive data.
The recommended permissions for the /etc/shadow file are 640:
6 (read and write) for the owner, who should be the root or superuser. This allows the system to modify the file when passwords are changed.
0 for the group and others. This means no permissions are given to the group or others, meaning they cannot read, write, or execute the file.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>stat /etc/shadow &#124; grep -q &#x27;(0640/-rw-r-----)&#x27; &#124;&#124; echo bad_permissions</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>chmod 640 /etc/shadow</code></pre>|

## Rollback

# File permissions /etc/fstab

## Threat


**Dimension : system integrity / Severity : 5**

The `/etc/fstab` file in Unix and Linux systems provides a table of filesystems that should be mounted automatically at system startup. This file contains important information like what filesystems to mount, where to mount them, and what options to use.
Given its significance, the recommended permissions for the `/etc/fstab` file are `644`:
- `6` (read and write) for the owner, which should be the root or superuser. This allows the system to modify the file when filesystems are added or removed.
- `4` (read-only) for the group and others. This allows users and processes to read the file and understand the system's filesystems, but prevents them from making potentially harmful changes.
This setup ensures only the root user can modify the file, protecting the system's filesystem configuration. Meanwhile, it allows other users and processes to read the file, providing necessary access to filesystem information.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>stat /etc/fstab &#124; grep -q &#x27;(0644/-rw-r--r--)&#x27; &#124;&#124; echo bad_permissions</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>chmod 644 /etc/fstab</code></pre>|

## Rollback

# File permissions /etc/group

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,Verify Group File Permissions*

The `/etc/group` file in Unix and Linux systems stores group information or data. It contains a list of all the groups on the system, along with each group's associated users.
Given its importance, the recommended permissions for the `/etc/group` file are `644`:
- `6` (read and write) for the owner, which should be the root or superuser. This allows the system to add or remove groups or modify group membership.
- `4` (read-only) for the group and others. This allows users and processes to read the file and understand the system's group memberships, but prevents them from making unauthorized changes.
This setup ensures only the root user can modify the file, protecting the system's group configuration. Meanwhile, it allows other users and processes to read the file, providing necessary access to group information.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>stat /etc/group &#124; grep -q &#x27;(0644/-rw-r--r--)&#x27; &#124;&#124; echo bad_permissions</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>chmod 644 /etc/group</code></pre>|

## Rollback

# Group Ownership of /etc/group

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,Verify Group File Ownership*

The `/etc/group` file should be owned by the root group to maintain the integrity and confidentiality of group information stored within. Incorrect group ownership could lead to unauthorized access or modification of this sensitive file, compromising system security.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>ls -l /etc/group &#124; grep -q &quot;root root&quot; &#124;&#124; echo bad_group</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>chown root:root /etc/group</code></pre>|

## Rollback

# Group Ownership of /etc/shadow

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,Verify Shadow File Group Ownership*

The `/etc/shadow` file should be owned by the root group or a specific security or system group. This file contains sensitive user information such as encrypted passwords. Incorrect group ownership could lead to unauthorized access or potential manipulation of this critical file, compromising system security and user confidentiality.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>ls -l /etc/shadow &#124; grep -q &quot;root shadow&quot; &#124;&#124; echo bad_group</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>chown root:shadow /etc/shadow</code></pre>|

## Rollback

# Your OS is not up to date

## Threat


**Dimension : system integrity / Severity : 2**

*Tags : CIS Benchmark Level 1,Ensure package manager repositories are configured*

Your operating system is not up to date, please proceed to upgrade to get the latest security patches.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>LANG=C apt update -qq &gt; /dev/null 2&gt;&amp;1 &#124;&#124; true &amp;&amp; apt list --upgradeable 2&gt;/dev/null &#124; grep -q &quot;upgradable&quot; &amp;&amp; echo os_outdated</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>apt update -qq &gt; /dev/null 2&gt;&amp;1 &#124;&#124; true &amp;&amp; apt upgrade -y</code></pre>|

## Rollback

# Local firewall disabled

## Threat


**Dimension : network / Severity : 3**

*Tags : CIS Benchmark Level 1,Ensure UFW is installed*

Your local firewall is disabled. This is fine in a trusted environment but dangerous if you happened to connect to public networks. You should turn it on by default.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>if command -v ufw &gt;/dev/null 2&gt;&amp;1; then output=$(LANG=C ufw status 2&gt;&amp;1); ufw_exit_code=$?; if [ $ufw_exit_code -eq 0 ]; then echo &quot;$output&quot; &#124; grep -qi &quot;Status: active&quot; &#124;&#124; echo firewall_disabled; fi; fi</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>apt install ufw -y &gt; /dev/null 2&gt;&amp;1 &amp;&amp; ufw enable</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>ufw disable</code></pre>|

# Remote login enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure SSH Server is configured with appropriate ciphers*

Remote login is enabled. This is not necessary unless your are an IT professional. This is unusual and dangerous for most users.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>LANG=C systemctl is-active ssh &#124; grep -q &quot;inactive&quot; &#124;&#124; echo remote_login_enabled</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>systemctl stop ssh &amp;&amp; systemctl disable ssh</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>systemctl enable ssh &amp;&amp; systemctl start ssh</code></pre>|

# Remote desktop enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure remote administration tools are not installed*

Remote desktop is enabled. This is not necessary unless your are an IT professional. This is unusual and dangerous for most users.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>LANG=C systemctl is-active xrdp 2&gt;/dev/null &#124; grep -q &quot;inactive&quot; &#124;&#124; echo rdp_enabled</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>systemctl stop xrdp &amp;&amp; systemctl disable xrdp</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>apt install xrdp -y &gt; /dev/null 2&gt;&amp;1 &amp;&amp; systemctl start xrdp &amp;&amp; systemctl enable xrdp</code></pre>|

# File sharing enabled

## Threat


**Dimension : system services / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure NFS and RPC are not enabled*

File sharing is enabled. While this could be intentional we strongly recommend to turn it off. It's not that easy to configure and can expose your data to unwanted people.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>LANG=C systemctl is-active nfs-kernel-server 2&gt;/dev/null &#124; grep -q &quot;inactive&quot; &#124;&#124; echo nfs_enabled; LANG=C systemctl is-active smbd 2&gt;/dev/null &#124; grep -q &quot;inactive&quot; &#124;&#124; echo smb_enabled</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>systemctl stop smbd &amp;&amp; systemctl disable smbd; systemctl stop nfs-kernel-server &amp;&amp; systemctl disable nfs-kernel-server</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|admin|<pre><code>apt install samba -y &gt; /dev/null 2&gt;&amp;1 &amp;&amp; systemctl start smbd &amp;&amp; systemctl enable smbd &amp;&amp; apt install nfs-kernel-server -y &gt; /dev/null 2&gt;&amp;1 &amp;&amp; systemctl start nfs-kernel-server &amp;&amp; systemctl enable nfs-kernel-server</code></pre>|

# Screen saver requires password disabled

## Threat


**Dimension : credentials / Severity : 3**

*Tags : CIS Benchmark Level 1,Lock inactive user accounts, ISO 27001/2,A.11.2.8-Unattended User Equipment, SOC 2,CC6.1-Logical Access*

When the screen saver is active, we recommend that a password is required to exit it. Otherwise anyone could access your computer while you are away.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>LANG=C gsettings get org.gnome.desktop.screensaver lock-enabled &#124; grep -q &quot;true&quot; &#124;&#124; echo screensaver_lock_disabled</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>gsettings set org.gnome.desktop.screensaver lock-enabled true</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>gsettings set org.gnome.desktop.screensaver lock-enabled false</code></pre>|

# Secure boot disabled

## Threat


**Dimension : system services / Severity : 5**

*Tags : CIS Benchmark Level 2,Ensure Secure Boot is enabled*

Secure Boot is a security standard developed to ensure that a device boots using only software that is trusted by the Original Equipment Manufacturer (OEM). Enabling Secure Boot helps protect against bootloader attacks.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>LANG=C mokutil --sb-state &#124; grep -q &quot;SecureBoot enabled&quot; &#124;&#124; echo secure_boot_disabled</code></pre>|

## Remediation


<pre><code>https://wiki.debian.org/SecureBoot</code></pre>
## Rollback


<pre><code>https://wiki.debian.org/SecureBoot</code></pre>
# Weak password policy

## Threat


**Dimension : credentials / Severity : 4**

*Tags : CIS Benchmark Level 1,Configure Password Policy Requirements*

Enforcing a strong password policy is essential to protect against unauthorized access. Ensure that the system has a robust password policy implemented.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>[ ! -f /etc/security/pwquality.conf ] &amp;&amp; echo &quot;weak password_policy: pwquality is not in use&quot; &#124;&#124; ! grep -qvE &#x27;^\s*#&#124;^\s*$&#x27; /etc/security/pwquality.conf &amp;&amp; echo &quot;weak password policy: conf file uses defaults&quot;</code></pre>|

## Remediation


<pre><code>https://manpages.ubuntu.com/manpages/questing/en/man3/pwquality.3.html</code></pre>
## Rollback


<pre><code>https://manpages.ubuntu.com/manpages/questing/en/man3/pwquality.3.html</code></pre>
# Business rule not respected

## Threat


**Dimension : applications / Severity : 1**

One or more business rules are not respected. Please check the command output for more details. To enable business rules, set the EDAMAME_BUSINESS_RULES_CMD environment variable. See: https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Command line|user|<pre><code>business_rules</code></pre>|

## Remediation


<pre><code>Refer to the business rules documentation for more details.</code></pre>
## Rollback


<pre><code>Refer to the business rules documentation for more details.</code></pre>