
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
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
helper_check
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
https://github.com/edamametechnologies/edamame_helper/releases/download
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|system|
  


**Script**
```sh
printf '%s
' '# Metric: edamame helper disabled' '' 'apt remove edamame_helper' | /bin/bash
```
  

# No antivirus enabled

## Threat


**Dimension : applications / Severity : 4**

*Tags : ISO 27001/2,A.12.2.1-Malware Controls, SOC 2,CC6.8-Malware Protection*

You don't have any antivirus enabled (Sentinel One...). We recommend you to enable one.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'set -euo pipefail' '' 'service_active() {' '  # systemd or sysvinit' '  if command -v systemctl >/dev/null 2>&1; then' '    systemctl is-active --quiet "$1"' '  elif command -v service >/dev/null 2>&1; then' '    service "$1" status >/dev/null 2>&1' '  else' '    return 1' '  fi' '}' '' 'has_sentinelone() {' '  # SentinelOne (Linux)' '  # CLI path is typically /opt/sentinelone/bin/sentinelctl' '  /opt/sentinelone/bin/sentinelctl version 2>/dev/null | grep -q . && return 0' '  command -v sentinelctl >/dev/null 2>&1 && sentinelctl version 2>/dev/null | grep -q . && return 0' '  return 1' '}' '' 'has_crowdstrike() {' '  # CrowdStrike Falcon on Linux (service: falcon-sensor; CLI: /opt/CrowdStrike/falconctl)' '  service_active "falcon-sensor" && return 0' '  [[ -x /opt/CrowdStrike/falconctl ]] && /opt/CrowdStrike/falconctl -g --version 2>/dev/null | grep -q . && return 0' '  return 1' '}' '' 'has_ms_defender() {' '  # Microsoft Defender for Endpoint (Linux)' '  command -v mdatp >/dev/null 2>&1 || return 1' '  mdatp health --field real_time_protection_enabled 2>/dev/null | grep -qi "true" && return 0' '  # If the health field isn'"'"'t available, consider presence of the binary as a weak signal:' '  mdatp --version >/dev/null 2>&1 && return 0' '  return 1' '}' '' 'has_carbon_black() {' '  # VMware Carbon Black Cloud sensor (RepCLI present under /opt/carbonblack/psc/bin/)' '  [[ -x /opt/carbonblack/psc/bin/repcli ]] && /opt/carbonblack/psc/bin/repcli status >/dev/null 2>&1 && return 0' '  [[ -d /opt/carbonblack/psc/bin ]] && return 0' '  return 1' '}' '' 'has_cortex_xdr() {' '  # Palo Alto Networks Cortex XDR / Traps (cytool at /opt/traps/bin/cytool)' '  [[ -x /opt/traps/bin/cytool ]] && /opt/traps/bin/cytool runtime query >/dev/null 2>&1 && return 0' '  [[ -d /opt/traps/bin ]] && return 0' '  return 1' '}' '' 'has_cisco_secure_endpoint() {' '  # Cisco Secure Endpoint (AMP) CLI' '  [[ -x /opt/cisco/amp/bin/ampcli ]] && /opt/cisco/amp/bin/ampcli status >/dev/null 2>&1 && return 0' '  [[ -x /opt/cisco/amp/ampcli ]] && /opt/cisco/amp/ampcli status >/dev/null 2>&1 && return 0' '  [[ -d /opt/cisco/amp ]] && return 0' '  return 1' '}' '' 'has_sophos() {' '  # Sophos Protection for Linux (SPL) installs under /opt/sophos-spl and runs sophos-spl.service' '  service_active "sophos-spl.service" && return 0' '  [[ -d /opt/sophos-spl ]] && return 0' '  return 1' '}' '' 'has_cylance() {' '  # CylancePROTECT (Linux service: cylancesvc)' '  service_active "cylancesvc" && return 0' '  return 1' '}' '' 'has_eset() {' '  # ESET Endpoint for Linux (daemon: esets_daemon / service: esets.service)' '  pgrep -x esets_daemon >/dev/null 2>&1 && return 0' '  service_active "esets" && return 0' '  return 1' '}' '' 'if ! (' '  has_sentinelone ||      # your original vendor' '  has_crowdstrike   ||' '  has_ms_defender   ||' '  has_carbon_black  ||' '  has_cortex_xdr    ||' '  has_cisco_secure_endpoint ||' '  has_sophos        ||' '  has_cylance       ||' '  has_eset' '); then' '  echo "epp_disabled"' 'fi' | /bin/bash
```
  

## Remediation


```sh
https://help.ubuntu.com/community/Antivirus
```
## Rollback

# No password manager installed

## Threat


**Dimension : credentials / Severity : 4**

You don't have any password manager installed. It's recommended to install one.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'set -euo pipefail' '' 'ensure_home() {' '  if [[ -n "${HOME:-}" && -d "${HOME}" ]]; then' '    return' '  fi' '' '  local user' '  user="$(id -un)"' '' '  if HOME="$(getent passwd "${user}" | cut -d: -f6)"; then' '    if [[ -n "${HOME}" && -d "${HOME}" ]]; then' '      return' '    fi' '  fi' '' '  if HOME="$(eval echo "~${user}")" && [[ -n "${HOME}" && -d "${HOME}" ]]; then' '    return' '  fi' '' '  HOME="/root"' '}' '' 'ensure_home' '' 'found_pm=0' '' '# --- Native CLIs / desktop apps (best-effort) ---' '# Command names cover common Linux PMs (binary/CLI)' 'for bin in \' '  1password op \' '  keepassxc keepassxc-cli \' '  bitwarden bw \' '  enpass \' '  pass gopass \' '  lpass \' '  proton-pass protonpass \' '  keeper; do' '  if command -v "$bin" >/dev/null 2>&1; then' '    found_pm=1; break' '  fi' 'done' '' '# --- Chromium-family browser extensions (Chrome/Chromium/Edge/Brave/Vivaldi) ---' '# Known Chrome Web Store IDs:' '#  1Password  aeblfdkhhhdcdjpifhhbdiojplfjncoa' '#  Bitwarden  nngceckbapebfimnlniiiahkandclblb' '#  LastPass   hdokiejnpimakedhajhdlcegeplioahd' '#  Dashlane   fdjamakpfbbddfjaooikfcpapjohcfmg' '#  Keeper     bfogiafebfohielmmehodmfbbebbbpei' '#  KeePassXC  oboonakemofpalcgghocfoadofidjkkk' '#  Enpass     kmcfomidfpdkfieipokbalgegidffkal' '' 'if [[ $found_pm -eq 0 ]]; then' '  ext_ids=(' '    aeblfdkhhhdcdjpifhhbdiojplfjncoa' '    nngceckbapebfimnlniiiahkandclblb' '    hdokiejnpimakedhajhdlcegeplioahd' '    fdjamakpfbbddfjaooikfcpapjohcfmg' '    bfogiafebfohielmmehodmfbbebbbpei' '    oboonakemofpalcgghocfoadofidjkkk' '    kmcfomidfpdkfieipokbalgegidffkal' '  )' '' '  chromium_bases=(' '    "$HOME/.config/google-chrome"' '    "$HOME/.config/chromium"' '    "$HOME/.config/microsoft-edge"' '    "$HOME/.config/BraveSoftware/Brave-Browser"' '    "$HOME/.config/vivaldi"' '    # Flatpak variants:' '    "$HOME/.var/app/com.google.Chrome/config/google-chrome"' '    "$HOME/.var/app/org.chromium.Chromium/config/chromium"' '    "$HOME/.var/app/com.microsoft.Edge/config/microsoft-edge"' '    "$HOME/.var/app/com.brave.Browser/config/BraveSoftware/Brave-Browser"' '    "$HOME/.var/app/com.vivaldi.Vivaldi/config/vivaldi"' '  )' '' '  for base in "${chromium_bases[@]}"; do' '    [[ -d "$base" ]] || continue' '    # scan all profiles under the browser data root' '    while IFS= read -r -d '"'"''"'"' profile; do' '      [[ -d "$profile/Extensions" ]] || continue' '      for id in "${ext_ids[@]}"; do' '        if [[ -d "$profile/Extensions/$id" ]]; then' '          found_pm=1; break 3' '        fi' '      done' '    done < <(find "$base" -maxdepth 1 -mindepth 1 -type d -print0 2>/dev/null)' '  done' 'fi' '' '# --- Firefox extensions (search extensions.json for well-known names) ---' 'if [[ $found_pm -eq 0 ]]; then' '  ff_root="$HOME/.mozilla/firefox"' '  if [[ -d "$ff_root" ]]; then' '    while IFS= read -r -d '"'"''"'"' ej; do' '      if grep -Eiq '"'"'"name".*"(1Password|Bitwarden|LastPass|Dashlane|Keeper|KeePassXC|Enpass)"'"'"' "$ej"; then' '        found_pm=1; break' '      fi' '    done < <(find "$ff_root" -type f -name '"'"'extensions.json'"'"' -print0 2>/dev/null)' '  fi' 'fi' '' '# --- Result ---' 'if [[ $found_pm -eq 0 ]]; then' '  echo "No password manager installed"' 'fi' | /bin/bash
```
  

## Remediation


```sh
https://en.wikipedia.org/wiki/Password_manager
```
## Rollback

# Disk encryption disabled

## Threat


**Dimension : system services / Severity : 4**

*Tags : CIS Benchmark Level 2,Configure Disk Encryption, ISO 27001/2,A.8.3.1-Media Protection, SOC 2,CC6.7-Data Protection*

Your main disk and swap are not encrypted. Enabling disk encryption helps protect your data from unauthorized access.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'apt update -qq > /dev/null 2>&1 || true && apt install virt-what -y > /dev/null 2>&1 && [ -z "$(virt-what)" ] && { root_dev=$(findmnt -n -o SOURCE /); swap_dev=$(swapon --show=NAME --noheadings 2>/dev/null | head -n1); root_parent=$(lsblk -n -o NAME,TYPE,MOUNTPOINT -p | grep " $(readlink -f "$root_dev")$" | awk '"'"'{print $1}'"'"'); lsblk -n -o NAME,TYPE -p | grep -q "^$root_parent.*crypt$" || echo "root_encryption_disabled"; if [ -n "$swap_dev" ]; then swap_parent=$(lsblk -n -o NAME,TYPE,MOUNTPOINT -p | grep " $(readlink -f "$swap_dev")$" | awk '"'"'{print $1}'"'"'); lsblk -n -o NAME,TYPE -p | grep -q "^$swap_parent.*crypt$" || echo "swap_encryption_disabled"; fi; }' | /bin/bash
```
  

## Remediation


```sh
https://help.ubuntu.com/community/FullDiskEncryptionHowto
```
## Rollback


```sh
https://help.ubuntu.com/community/FullDiskEncryptionHowto
```
# Potentially compromised email address

## Threat


**Dimension : credentials / Severity : 1**

*Tags : Personal Posture*

Check if your email address might have recently appeared in a data breach.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
pwned -i 365
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
digitalidentity_manager
```
  

## Rollback


```sh
https://haveibeenpwned.com/
```
# Unverified or unsafe network environment

## Threat


**Dimension : network / Severity : 1**

*Tags : Personal Posture*

The network you are connected to is not a known one or it contains unsafe devices. If you are allowed to scan this network, go to the network tab and verify the presence of potentially dangerous devices.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
lanscan
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
network_manager
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
network_manager
```
  

# Unverified or anomalous traffic

## Threat


**Dimension : network / Severity : 1**

*Tags : Personal Posture*

The egress network traffic is not verified or contains anomalous traffic.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
egresscan
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
session_manager
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
session_manager
```
  

# File permissions /etc/passwd

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,Verify Password File Permissions*

The /etc/passwd file in Unix and Linux systems contains user account information. The recommended permissions for this file are 644. This means:
The owner (usually root) has read and write permissions (6).
The group and other users have read-only permissions (4).
This setup ensures that only the superuser can modify the file, preserving system security. Meanwhile, other users and processes can still read the information they need from the file. This balance of functionality and security is why 644 permissions are considered good practice for the /etc/passwd file.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' 'stat /etc/passwd | grep -q '"'"'(0644/-rw-r--r--)'"'"' ||' 'echo bad_permissions' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'chmod 644 /etc/passwd' | /bin/bash
```
  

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
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' 'stat /etc/shadow | grep -q '"'"'(0640/-rw-r-----)'"'"' ||' 'echo bad_permissions' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'chmod 640 /etc/shadow' | /bin/bash
```
  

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
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' 'stat /etc/fstab | grep -q '"'"'(0644/-rw-r--r--)'"'"' ||' 'echo bad_permissions' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'chmod 644 /etc/fstab' | /bin/bash
```
  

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
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' 'stat /etc/group | grep -q '"'"'(0644/-rw-r--r--)'"'"' ||' 'echo bad_permissions' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'chmod 644 /etc/group' | /bin/bash
```
  

## Rollback

# Group Ownership of /etc/group

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,Verify Group File Ownership*

The `/etc/group` file should be owned by the root group to maintain the integrity and confidentiality of group information stored within. Incorrect group ownership could lead to unauthorized access or modification of this sensitive file, compromising system security.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' 'ls -l /etc/group | grep -q '"'"'root root'"'"' ||' 'echo bad_group' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'chown root:root /etc/group' | /bin/bash
```
  

## Rollback

# Group Ownership of /etc/shadow

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,Verify Shadow File Group Ownership*

The `/etc/shadow` file should be owned by the root group or a specific security or system group. This file contains sensitive user information such as encrypted passwords. Incorrect group ownership could lead to unauthorized access or potential manipulation of this critical file, compromising system security and user confidentiality.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' 'ls -l /etc/shadow | grep -q '"'"'root shadow'"'"' ||' 'echo bad_group' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'chown root:shadow /etc/shadow' | /bin/bash
```
  

## Rollback

# Your OS is not up to date

## Threat


**Dimension : system integrity / Severity : 2**

*Tags : CIS Benchmark Level 1,Ensure package manager repositories are configured*

Your operating system is not up to date, please proceed to upgrade to get the latest security patches.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'LANG=C apt update -qq > /dev/null 2>&1 ||' 'true &&' 'apt list --upgradeable 2>/dev/null | grep -q '"'"'upgradable'"'"' &&' 'echo os_outdated' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'apt update -qq > /dev/null 2>&1 ||' 'true &&' 'apt upgrade -y' | /bin/bash
```
  

## Rollback

# Local firewall disabled

## Threat


**Dimension : network / Severity : 3**

*Tags : CIS Benchmark Level 1,Ensure UFW is installed*

Your local firewall is disabled. This is fine in a trusted environment but dangerous if you happened to connect to public networks. You should turn it on by default.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'LANG=C ufw status | grep -qi '"'"'Status: active'"'"' ||' 'echo firewall_disabled' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'apt update -qq > /dev/null 2>&1 ||' 'true &&' 'apt install ufw -y > /dev/null 2>&1 &&' 'ufw enable' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
ufw disable
```
  

# Remote login enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure SSH Server is configured with appropriate ciphers*

Remote login is enabled. This is not necessary unless your are an IT professional. This is unusual and dangerous for most users.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'LANG=C systemctl is-active ssh | grep -q '"'"'inactive'"'"' ||' 'echo remote_login_enabled' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'systemctl stop ssh &&' 'systemctl disable ssh' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'systemctl enable ssh &&' 'systemctl start ssh' | /bin/bash
```
  

# Remote desktop enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure remote administration tools are not installed*

Remote desktop is enabled. This is not necessary unless your are an IT professional. This is unusual and dangerous for most users.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' 'LANG=C systemctl is-active xrdp 2>/dev/null | grep -q '"'"'inactive'"'"' ||' 'echo rdp_enabled' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'systemctl stop xrdp &&' 'systemctl disable xrdp' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'apt update -qq > /dev/null 2>&1 ||' 'true &&' 'apt install xrdp -y > /dev/null 2>&1 &&' 'systemctl start xrdp &&' 'systemctl enable xrdp' | /bin/bash
```
  

# File sharing enabled

## Threat


**Dimension : system services / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure NFS and RPC are not enabled*

File sharing is enabled. While this could be intentional we strongly recommend to turn it off. It's not that easy to configure and can expose your data to unwanted people.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' 'LANG=C systemctl is-active nfs-kernel-server 2>/dev/null | grep -q '"'"'inactive'"'"' ||' 'echo nfs_enabled;' 'LANG=C systemctl is-active smbd 2>/dev/null | grep -q '"'"'inactive'"'"' ||' 'echo smb_enabled' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'systemctl stop smbd &&' 'systemctl disable smbd;' 'systemctl stop nfs-kernel-server &&' 'systemctl disable nfs-kernel-server' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'apt update -qq > /dev/null 2>&1 ||' 'true &&' 'apt install samba -y > /dev/null 2>&1 &&' 'systemctl start smbd &&' 'systemctl enable smbd &&' 'apt install nfs-kernel-server -y > /dev/null 2>&1 &&' 'systemctl start nfs-kernel-server &&' 'systemctl enable nfs-kernel-server' | /bin/bash
```
  

# Screen saver requires password disabled

## Threat


**Dimension : credentials / Severity : 3**

*Tags : CIS Benchmark Level 1,Lock inactive user accounts, ISO 27001/2,A.11.2.8-Unattended User Equipment, SOC 2,CC6.1-Logical Access*

When the screen saver is active, we recommend that a password is required to exit it. Otherwise anyone could access your computer while you are away.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' 'LANG=C gsettings get org.gnome.desktop.screensaver lock-enabled | grep -q '"'"'true'"'"' ||' 'echo screensaver_lock_disabled' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' 'gsettings set org.gnome.desktop.screensaver lock-enabled true' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' 'gsettings set org.gnome.desktop.screensaver lock-enabled false' | /bin/bash
```
  

# Secure boot disabled

## Threat


**Dimension : system services / Severity : 5**

*Tags : CIS Benchmark Level 2,Ensure Secure Boot is enabled*

Secure Boot is a security standard developed to ensure that a device boots using only software that is trusted by the Original Equipment Manufacturer (OEM). Enabling Secure Boot helps protect against bootloader attacks.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' ' and reports the finding using the commands below.' '' 'LANG=C mokutil --sb-state | grep -q '"'"'SecureBoot enabled'"'"' ||' 'echo secure_boot_disabled' | /bin/bash
```
  

## Remediation


```sh
https://wiki.debian.org/SecureBoot
```
## Rollback


```sh
https://wiki.debian.org/SecureBoot
```
# Weak password policy

## Threat


**Dimension : credentials / Severity : 4**

*Tags : CIS Benchmark Level 1,Configure Password Policy Requirements*

Enforcing a strong password policy is essential to protect against unauthorized access. Ensure that the system has a robust password policy implemented.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' '[ ! -f /etc/security/pwquality.conf ] &&' 'echo '"'"'weak password_policy: pwquality is not in use'"'"' ||' '! grep -qvE '"'"'^\s*#|^\s*$'"'"' /etc/security/pwquality.conf &&' 'echo '"'"'weak password policy: conf file uses defaults'"'"'' | /bin/bash
```
  

## Remediation


```sh
https://manpages.ubuntu.com/manpages/questing/en/man3/pwquality.3.html
```
## Rollback


```sh
https://manpages.ubuntu.com/manpages/questing/en/man3/pwquality.3.html
```
# Business rule not respected

## Threat


**Dimension : applications / Severity : 1**

One or more business rules are not respected. Please check the command output for more details. To enable business rules, set the EDAMAME_BUSINESS_RULES_CMD environment variable. See: https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
business_rules
```
  

## Remediation


```sh
Refer to the business rules documentation for more details.
```
## Rollback


```sh
Refer to the business rules documentation for more details.
```