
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
* [Unverified or unsafe services exposed to the LAN](#unverified-or-unsafe-services-exposed-to-the-lan)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Unverified or anomalous traffic](#unverified-or-anomalous-traffic)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Unreviewed vulnerability findings](#unreviewed-vulnerability-findings)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Behavioral divergence detected](#behavioral-divergence-detected)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Escalated actions pending review](#escalated-actions-pending-review)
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
* [Cursor agent unsecured](#cursor-agent-unsecured)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Claude Code agent unsecured](#claude-code-agent-unsecured)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Claude Desktop agent unsecured](#claude-desktop-agent-unsecured)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [OpenClaw agent unsecured](#openclaw-agent-unsecured)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [AI agent with high host blast radius](#ai-agent-with-high-host-blast-radius)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [AI agents run without a governance harness](#ai-agents-run-without-a-governance-harness)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Agent escapes its governance harness boundary](#agent-escapes-its-governance-harness-boundary)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [AI agent exposes an unprotected MCP server](#ai-agent-exposes-an-unprotected-mcp-server)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Codex CLI agent unsecured](#codex-cli-agent-unsecured)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Hermes agent unsecured](#hermes-agent-unsecured)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Cline agent unsecured](#cline-agent-unsecured)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Paseo agent unsecured](#paseo-agent-unsecured)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Pi agent unsecured](#pi-agent-unsecured)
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
' '# Metric: edamame helper disabled' '' 'if command -v apk >/dev/null 2>&1; then' '    apk del edamame_helper' 'else' 'apt remove edamame_helper' 'fi' | /bin/sh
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
' 'service_active() {' '  # systemd, sysvinit, openrc' '  if command -v systemctl >/dev/null 2>&1; then' '    systemctl is-active --quiet "$1"' '  elif command -v service >/dev/null 2>&1; then' '    service "$1" status >/dev/null 2>&1' '  elif command -v rc-service >/dev/null 2>&1; then' '    rc-service "$1" status >/dev/null 2>&1' '  else' '    return 1' '  fi' '}' '' 'has_sentinelone() {' '  # SentinelOne (Linux)' '  if [ -x /opt/sentinelone/bin/sentinelctl ]; then' '  /opt/sentinelone/bin/sentinelctl version 2>/dev/null | grep -q . && return 0' '  fi' '  command -v sentinelctl >/dev/null 2>&1 && sentinelctl version 2>/dev/null | grep -q . && return 0' '  return 1' '}' '' 'has_crowdstrike() {' '  # CrowdStrike Falcon on Linux' '  service_active "falcon-sensor" && return 0' '  if [ -x /opt/CrowdStrike/falconctl ]; then' '     /opt/CrowdStrike/falconctl -g --version 2>/dev/null | grep -q . && return 0' '  fi' '  return 1' '}' '' 'has_ms_defender() {' '  # Microsoft Defender for Endpoint (Linux)' '  command -v mdatp >/dev/null 2>&1 || return 1' '  mdatp health --field real_time_protection_enabled 2>/dev/null | grep -qi "true" && return 0' '  mdatp --version >/dev/null 2>&1 && return 0' '  return 1' '}' '' 'has_carbon_black() {' '  # VMware Carbon Black Cloud sensor' '  if [ -x /opt/carbonblack/psc/bin/repcli ]; then' '     /opt/carbonblack/psc/bin/repcli status >/dev/null 2>&1 && return 0' '  fi' '  [ -d /opt/carbonblack/psc/bin ] && return 0' '  return 1' '}' '' 'has_cortex_xdr() {' '  # Palo Alto Networks Cortex XDR / Traps' '  if [ -x /opt/traps/bin/cytool ]; then' '     /opt/traps/bin/cytool runtime query >/dev/null 2>&1 && return 0' '  fi' '  [ -d /opt/traps/bin ] && return 0' '  return 1' '}' '' 'has_cisco_secure_endpoint() {' '  # Cisco Secure Endpoint (AMP) CLI' '  if [ -x /opt/cisco/amp/bin/ampcli ]; then' '     /opt/cisco/amp/bin/ampcli status >/dev/null 2>&1 && return 0' '  fi' '  if [ -x /opt/cisco/amp/ampcli ]; then' '     /opt/cisco/amp/ampcli status >/dev/null 2>&1 && return 0' '  fi' '  [ -d /opt/cisco/amp ] && return 0' '  return 1' '}' '' 'has_sophos() {' '  # Sophos Protection for Linux (SPL)' '  service_active "sophos-spl.service" && return 0' '  [ -d /opt/sophos-spl ] && return 0' '  return 1' '}' '' 'has_cylance() {' '  # CylancePROTECT' '  service_active "cylancesvc" && return 0' '  return 1' '}' '' 'has_eset() {' '  # ESET Endpoint for Linux' '  pgrep -x esets_daemon >/dev/null 2>&1 && return 0' '  service_active "esets" && return 0' '  return 1' '}' '' 'has_clamav() {' '  # ClamAV daemon (service name varies by distro)' '  service_active "clamav-daemon" && return 0' '  service_active "clamd" && return 0' '  service_active "clamd@scan" && return 0' '  pgrep -x clamd >/dev/null 2>&1 && return 0' '  return 1' '}' '' 'if ! (' '  has_sentinelone ||' '  has_crowdstrike   ||' '  has_ms_defender   ||' '  has_carbon_black  ||' '  has_cortex_xdr    ||' '  has_cisco_secure_endpoint ||' '  has_sophos        ||' '  has_cylance       ||' '  has_eset          ||' '  has_clamav' '); then' '  echo "epp_disabled"' 'fi' | /bin/sh
```
  

## Remediation


```sh
https://wiki.debian.org/ClamAV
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
' 'ensure_home() {' '  if [ -n "${HOME:-}" ] && [ -d "${HOME}" ]; then' '    return' '  fi' '' '  local user' '  user="$(id -un)"' '' '  if command -v getent >/dev/null 2>&1; then' '    HOME="$(getent passwd "${user}" | cut -d: -f6)"' '    if [ -n "${HOME}" ] && [ -d "${HOME}" ]; then' '      return' '    fi' '  fi' '' '  HOME="$(eval echo "~${user}")"' '  if [ -n "${HOME}" ] && [ -d "${HOME}" ]; then' '    return' '  fi' '' '  HOME="/root"' '}' '' '# The account'"'"'s home, as the helper passes it; HOME otherwise.' 'user_home="${EDAMAME_USER_HOME:-}"' 'if [ -z "$user_home" ]; then' '  ensure_home' '  user_home="$HOME"' 'fi' '' 'found_pm=0' '' '# --- Native CLIs ---' '# Looked for as files in the account'"'"'s own directories and the system' '# directories, not through the PATH of the process running the check.' '# Nothing found is run, and nothing the account controls is followed: no' '# directory on the way down from its home may be a link, and an entry that' '# is a link (npm and Flatpak install links) counts by its name. Flatpak' '# exports an application under its ID.' 'pm_bins="1password op keepassxc keepassxc-cli bitwarden bw enpass pass gopass lpass proton-pass protonpass keeper com.bitwarden.desktop org.keepassxc.KeePassXC me.proton.Pass"' '' 'has_pm_bin() {' '  for bin in $pm_bins; do' '    if [ -L "$1/$bin" ] || { [ -f "$1/$bin" ] && [ -x "$1/$bin" ]; }; then' '      return 0' '    fi' '  done' '  return 1' '}' '' 'no_link_below_home() {' '  _rest="${1#"$user_home"/}"' '  _dir="$user_home"' '  _ifs=$IFS' '  IFS=/' '  set -f' '  for _part in $_rest; do' '    _dir="$_dir/$_part"' '    if [ -L "$_dir" ] || [ ! -d "$_dir" ]; then' '      set +f' '      IFS=$_ifs' '      return 1' '    fi' '  done' '  set +f' '  IFS=$_ifs' '  return 0' '}' '' 'has_account_pm_bin() {' '  no_link_below_home "$1" && has_pm_bin "$1"' '}' '' '# The account'"'"'s npm global prefix, read from its ~/.npmrc (npm is not run)' '# when that is a regular file of the account'"'"'s, counts only below its home.' 'npm_bin=""' 'npmrc="$user_home/.npmrc"' 'if [ -f "$npmrc" ] && [ ! -L "$npmrc" ] && [ "$(stat -c %u "$npmrc" 2>/dev/null)" = "$(stat -c %u "$user_home" 2>/dev/null)" ]; then' '  npm_prefix=$(sed -n '"'"'s/^[[:space:]]*prefix[[:space:]]*=[[:space:]]*//p'"'"' "$npmrc" | tail -n 1 | tr -d "\"'"'"'\r")' '  # The prefix is cut by length, not with a quoted pattern inside ${var#...}:' '  # older dash (Ubuntu 18.04, 20.04) and busybox sh misparse that form.' '  case "$npm_prefix" in' '    '"'"'~/'"'"'*) npm_prefix="$user_home/$(printf '"'"'%s'"'"' "$npm_prefix" | cut -c3-)" ;;' '    '"'"'${HOME}/'"'"'*) npm_prefix="$user_home/$(printf '"'"'%s'"'"' "$npm_prefix" | cut -c9-)" ;;' '    '"'"'$HOME/'"'"'*) npm_prefix="$user_home/$(printf '"'"'%s'"'"' "$npm_prefix" | cut -c7-)" ;;' '  esac' '  case "$npm_prefix" in' '    *..*) ;;' '    "$user_home"/?*) npm_bin="$npm_prefix/bin" ;;' '  esac' 'fi' '' 'if has_account_pm_bin "$user_home/.local/bin" || has_account_pm_bin "$user_home/bin" || has_account_pm_bin "$user_home/.cargo/bin" || has_account_pm_bin "$user_home/.local/share/flatpak/exports/bin" || { [ -n "$npm_bin" ] && has_account_pm_bin "$npm_bin"; }; then' '  found_pm=1' 'else' '  for dir in /usr/local/bin /usr/local/sbin /usr/bin /usr/sbin /bin /sbin /snap/bin /var/lib/flatpak/exports/bin; do' '    if has_pm_bin "$dir"; then' '      found_pm=1' '      break' '    fi' '  done' 'fi' '' 'if [ "$found_pm" -eq 1 ]; then' '    exit 0' 'fi' '' '# --- Chrome Extensions ---' 'ext_ids="aeblfdkhhhdcdjpifhhbdiojplfjncoa nngceckbapebfimnlniiiahkandclblb hdokiejnpimakedhajhdlcegeplioahd fdjamakpfbbddfjaooikfcpapjohcfmg bfogiafebfohielmmehodmfbbebbbpei oboonakemofpalcgghocfoadofidjkkk kmcfomidfpdkfieipokbalgegidffkal"' '' 'chromium_bases="$user_home/.config/google-chrome $user_home/.config/chromium $user_home/.config/microsoft-edge $user_home/.config/BraveSoftware/Brave-Browser $user_home/.config/vivaldi $user_home/.var/app/com.google.Chrome/config/google-chrome $user_home/.var/app/org.chromium.Chromium/config/chromium $user_home/.var/app/com.microsoft.Edge/config/microsoft-edge $user_home/.var/app/com.brave.Browser/config/BraveSoftware/Brave-Browser $user_home/.var/app/com.vivaldi.Vivaldi/config/vivaldi"' '' 'for base in $chromium_bases; do' '  if [ -d "$base" ]; then' '      # Iterate over profiles (subdirectories)' '      for profile in "$base"/*; do' '        if [ -d "$profile" ] && [ -d "$profile/Extensions" ]; then' '            for id in $ext_ids; do' '                if [ -d "$profile/Extensions/$id" ]; then' '                    found_pm=1' '                    exit 0' '                fi' '            done' '        fi' '      done' '  fi' '  done' '' '# --- Firefox ---' '  ff_root="$user_home/.mozilla/firefox"' 'if [ -d "$ff_root" ]; then' '    # Search for extensions.json containing known names' '    if find "$ff_root" -type f -name '"'"'extensions.json'"'"' -exec grep -Eiq '"'"'"name".*"(1Password|Bitwarden|LastPass|Dashlane|Keeper|KeePassXC|Enpass)"'"'"' {} +; then' '        found_pm=1' '        exit 0' '  fi' 'fi' '' 'if [ "$found_pm" -eq 0 ]; then' '  echo "No password manager installed"' 'fi' | /bin/sh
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
' '# Detect virtualization' 'is_virtual=""' '' 'if command -v apk >/dev/null 2>&1; then' '    # Alpine: virt-what works on aarch64' '    apk add virt-what util-linux >/dev/null 2>&1' '    [ -n "$(virt-what 2>/dev/null)" ] && is_virtual="yes"' 'elif [ "$(uname -m)" = "aarch64" ]; then' '    # Debian/Ubuntu aarch64: virt-what not available, use fast file-based detection' '    # Check /sys/hypervisor (Xen)' '    if [ -d /sys/hypervisor ]; then' '        is_virtual="yes"' '    # Check DMI vendor info' '    elif grep -qiE "qemu|kvm|vmware|virtualbox|xen|microsoft|amazon" /sys/class/dmi/id/sys_vendor 2>/dev/null; then' '        is_virtual="yes"' '    # Check DMI product name' '    elif grep -qiE "virtual|vm|kvm|qemu" /sys/class/dmi/id/product_name 2>/dev/null; then' '        is_virtual="yes"' '    # Check device tree (ARM VMs)' '    elif grep -qiE "qemu|kvm|xen" /sys/firmware/devicetree/base/compatible 2>/dev/null; then' '        is_virtual="yes"' '    # Last resort: systemd-detect-virt with timeout' '    elif command -v systemd-detect-virt >/dev/null 2>&1; then' '        virt_type=$(timeout 5 systemd-detect-virt 2>/dev/null)' '        [ "$virt_type" != "none" ] && [ -n "$virt_type" ] && is_virtual="yes"' '    fi' 'else' '    # Debian/Ubuntu x86_64: virt-what available' '    apt install virt-what -y > /dev/null 2>&1' '    [ -n "$(virt-what 2>/dev/null)" ] && is_virtual="yes"' 'fi' '' 'if [ -z "$is_virtual" ]; then' '    root_dev=$(findmnt -n -o SOURCE /)' '    swap_dev=$(swapon --show=NAME --noheadings 2>/dev/null | head -n1)' '    root_parent=$(lsblk -n -o NAME,TYPE,MOUNTPOINT -p | grep " $(readlink -f "$root_dev")$" | awk '"'"'{print $1}'"'"')' '    lsblk -n -o NAME,TYPE -p | grep -q "^$root_parent.*crypt$" || echo "root_encryption_disabled"' '    if [ -n "$swap_dev" ]; then' '        swap_parent=$(lsblk -n -o NAME,TYPE,MOUNTPOINT -p | grep " $(readlink -f "$swap_dev")$" | awk '"'"'{print $1}'"'"')' '        lsblk -n -o NAME,TYPE -p | grep -q "^$swap_parent.*crypt$" || echo "swap_encryption_disabled"' '    fi' 'fi' | /bin/sh
```
  

## Remediation


```sh
https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system
```
## Rollback


```sh
https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system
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
  

# Unverified or unsafe services exposed to the LAN

## Threat


**Dimension : network / Severity : 1**

*Tags : Personal Posture*

Your device is exposing services to the local network that may be unsafe or unverified. Go to the network tab, select your own device, and review the open ports and associated vulnerabilities.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
lanscan_host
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
  

# Unreviewed vulnerability findings

## Threat


**Dimension : system integrity / Severity : 1**

*Tags : AI Agent Posture, Agentic Trust Controls,ADV-03-Re-test on system change, Agentic Trust Controls,AID-01-Verifiable agent identity, Agentic Trust Controls,AID-02-Agent identity and state provisioning support, Agentic Trust Controls,AID-03-Least-privilege tool scoping, Agentic Trust Controls,AID-04-Just-in-time privilege support, Agentic Trust Controls,AID-05-Authority attestation at execution, Agentic Trust Controls,AID-06-Agent onboarding authorization, Agentic Trust Controls,AID-08-Agent offboarding and decommissioning, Agentic Trust Controls,GOV-01-Agent inventory as governed asset, Agentic Trust Controls,HOA-02-Risk-tiered autonomy, Agentic Trust Controls,HOA-03-Escalation criteria for autonomous action, Agentic Trust Controls,MEM-03-Sensitive data exclusion from memory and logs, Agentic Trust Controls,MEM-04-Data access scoping at deployment, Agentic Trust Controls,RBM-04-Instrumentation for external enforcement, Agentic Trust Controls,SCP-01-Model and tool provenance verification, Agentic Trust Controls,SCP-02-Dependency integrity for composed tools, Agentic Trust Controls,SCP-03-Third-party agent vetting before delegation, Agentic Trust Controls,SCP-05-Tool and MCP definition integrity, Agentic Trust Controls,SCP-X39791-Model and platform change management, Agentic Trust Controls,TUE-01-Deterministic tool guardrails, Agentic Trust Controls,TUE-02-Tool allowlisting and denylisting, Agentic Trust Controls,TUE-03-Parameter validation before execution, Agentic Trust Controls,TUE-04-Tool execution sandboxing, Agentic Trust Controls,TUE-06-Environment-specific action policy, Agentic Trust Controls,TUE-07-Outbound action and egress constraint, Agentic Trust Controls,TUE-08-Exfiltration-chain separation of duties, Agentic Trust Controls,TUE-09-AI platform hardening and posture management, ISO 27001:2022,A.5.3-Segregation of duties, ISO 27001:2022,A.5.9-Inventory of information and other associated assets, ISO 27001:2022,A.8.10-Information deletion, ISO 27001:2022,A.8.20-Networks security, ISO 27001:2022,A.8.3-Information access restriction, ISO 27001:2022,A.8.31-Separation of development; test and production environments, ISO 27001:2022,A.8.9-Configuration management, ISO/IEC 42001:2023,A.10.2-Allocating Responsibilities, ISO/IEC 42001:2023,A.10.3-Suppliers, ISO/IEC 42001:2023,A.4.4-Tooling resources, ISO/IEC 42001:2023,A.4.5-System and computing resources, ISO/IEC 42001:2023,A.5.2-AI system impact assessment process, ISO/IEC 42001:2023,A.6.1.3-Processes for responsible design and development of AI systems, ISO/IEC 42001:2023,A.6.2.3-Documentation of AI system design and development, ISO/IEC 42001:2023,A.6.2.4-AI system verification and validation, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, ISO/IEC 42001:2023,A.6.2.8-AI system recording of event logs, ISO/IEC 42001:2023,A.7.4-Quality of data for AI systems, ISO/IEC 42001:2023,A.9.2-Processes for responsible use of AI, ISO/IEC 42001:2023,A.9.4-Intended use of the AI system, MITRE ATLAS,AML.T0010-AI Supply Chain Compromise, MITRE ATLAS,AML.T0011-User Execution, MITRE ATLAS,AML.T0025-Exfiltration via Cyber Means, MITRE ATLAS,AML.T0037-Data from Local System, MITRE ATLAS,AML.T0050-Command and Scripting Interpreter, MITRE ATLAS,AML.T0055-Unsecured Credentials, MITRE ATLAS,AML.T0057-LLM Data Leakage, MITRE ATLAS,AML.T0072-Reverse Shell, MITRE ATLAS,AML.T0074-Masquerading, MITRE ATLAS,AML.T0075-Cloud Service Discovery, MITRE ATLAS,AML.T0081-Modify AI Agent Configuration, MITRE ATLAS,AML.T0083-Credentials from AI Agent Configuration, MITRE ATLAS,AML.T0090-OS Credential Dumping, MITRE ATLAS,AML.T0097-Virtualization/Sandbox Evasion, MITRE ATLAS,AML.T0101-Data Destruction via AI Agent Tool Invocation, MITRE ATLAS,AML.T0105-Escape to Host, MITRE ATLAS,AML.T0110-AI Agent Tool Poisoning, OWASP GenAI Agentic Top 10,ASI02-Tool Misuse and Exploitation, OWASP GenAI Agentic Top 10,ASI03-Identity and Privilege Abuse, OWASP GenAI Agentic Top 10,ASI04-Agentic Supply Chain Vulnerabilities, OWASP GenAI Agentic Top 10,ASI05-Unexpected Code Execution, OWASP GenAI LLM Top 10,LLM02-Sensitive Information Disclosure, OWASP GenAI LLM Top 10,LLM03-Supply Chain, OWASP GenAI LLM Top 10,LLM06-Excessive Agency, OWASP GenAI LLM Top 10,LLM07-System Prompt Leakage*

The attack pattern detector has published active findings that require review.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
vulnerabilities
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
security_agent
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
security_agent
```
  

# Behavioral divergence detected

## Threat


**Dimension : system integrity / Severity : 1**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-01-Data and instruction separation, Agentic Trust Controls,RII-02-Input and tool-output provenance and trust labeling, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, Agentic Trust Controls,TUE-07-Outbound action and egress constraint, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO 27001:2022,A.8.20-Networks security, ISO/IEC 42001:2023,A.6.1.3-Processes for responsible design and development of AI systems, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, ISO/IEC 42001:2023,A.7.5-Data provenance, MITRE ATLAS,AML.T0051-LLM Prompt Injection, MITRE ATLAS,AML.T0054-LLM Jailbreak, OWASP GenAI Agentic Top 10,ASI01-Agent Goal Hijack, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents, OWASP GenAI LLM Top 10,LLM01-Prompt Injection*

A behavioral divergence has been detected between declared agent intent and observed system activity.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
divergence
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
divergence_manager
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
divergence_manager
```
  

# Escalated actions pending review

## Threat


**Dimension : system integrity / Severity : 1**

*Tags : AI Agent Posture, Agentic Trust Controls,AID-05-Authority attestation at execution, Agentic Trust Controls,HOA-01-Oversight-load management, Agentic Trust Controls,HOA-03-Escalation criteria for autonomous action, Agentic Trust Controls,HOA-05-Oversight decision quality logging and diagnostics, Agentic Trust Controls,RBM-03-Tamper-evident action logging, ISO 27001:2022,A.8.15-Logging, ISO/IEC 42001:2023,A.6.2.3-Documentation of AI system design and development, ISO/IEC 42001:2023,A.6.2.8-AI system recording of event logs, OWASP GenAI Agentic Top 10,ASI09-Human-Agent Trust Exploitation*

The Assistant has escalated actions that require your review before they can proceed.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
escalated
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
security_agent
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
security_agent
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
' '# Use stat -c %a for portable permission check' 'perms=$(stat -c %a /etc/passwd 2>/dev/null)' 'if [ "$perms" != "644" ]; then' 'echo bad_permissions' 'fi' | /bin/sh
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'chmod 644 /etc/passwd' | /bin/sh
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
' '# Use stat -c %a for portable permission check' 'perms=$(stat -c %a /etc/shadow 2>/dev/null)' 'if [ "$perms" != "640" ]; then' 'echo bad_permissions' 'fi' | /bin/sh
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'chmod 640 /etc/shadow' | /bin/sh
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
' '# Use stat -c %a for portable permission check (works on GNU and Busybox)' 'perms=$(stat -c %a /etc/fstab 2>/dev/null)' 'if [ "$perms" != "644" ]; then' 'echo bad_permissions' 'fi' | /bin/sh
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'chmod 644 /etc/fstab' | /bin/sh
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
' 'perms=$(stat -c %a /etc/group 2>/dev/null)' 'if [ "$perms" != "644" ]; then' 'echo bad_permissions' 'fi' | /bin/sh
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'chmod 644 /etc/group' | /bin/sh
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
' '# Use stat -c for portable owner/group check' 'ownership=$(stat -c "%U %G" /etc/group 2>/dev/null)' 'if [ "$ownership" != "root root" ]; then' 'echo bad_group' 'fi' | /bin/sh
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'chown root:root /etc/group' | /bin/sh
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
' '# Use stat -c for portable owner/group check' 'ownership=$(stat -c "%U %G" /etc/shadow 2>/dev/null)' 'if [ "$ownership" != "root shadow" ]; then' 'echo bad_group' 'fi' | /bin/sh
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'chown root:shadow /etc/shadow' | /bin/sh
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
' 'if command -v apk >/dev/null 2>&1; then' '    apk update >/dev/null 2>&1' '    # apk list -u lists upgradeable packages. If output is not empty, updates are available.' '    if [ -n "$(apk list -u 2>/dev/null)" ]; then' 'echo os_outdated' '    fi' 'else' '    LANG=C apt list --upgradeable 2>/dev/null | grep -q '"'"'upgradable'"'"' && echo os_outdated' 'fi' | /bin/sh
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'if command -v apk >/dev/null 2>&1; then' '    apk update >/dev/null 2>&1' '    apk upgrade >/dev/null 2>&1' 'else' '    apt update -qq > /dev/null 2>&1' '    apt upgrade -y > /dev/null 2>&1' 'fi' | /bin/sh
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
' 'if command -v ufw >/dev/null 2>&1; then' '    LANG=C ufw status | grep -qi '"'"'Status: active'"'"' || echo firewall_disabled' 'else' '    # If ufw is missing, report as disabled (remediation will attempt to install)' 'echo firewall_disabled' 'fi' | /bin/sh
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'if command -v apk >/dev/null 2>&1; then' '    apk add ufw >/dev/null 2>&1' '    ufw enable' 'else' '    apt install ufw -y > /dev/null 2>&1' '    ufw enable' 'fi' | /bin/sh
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
' 'if command -v systemctl >/dev/null 2>&1; then' '    # Check both ssh and sshd service names' '    if LANG=C systemctl is-active ssh 2>/dev/null | grep -q '"'"'active'"'"'; then' '        echo remote_login_enabled' '    elif LANG=C systemctl is-active sshd 2>/dev/null | grep -q '"'"'active'"'"'; then' '        echo remote_login_enabled' '    fi' 'elif command -v rc-service >/dev/null 2>&1; then' '    # Alpine typically uses sshd' '    if rc-service sshd status >/dev/null 2>&1; then' '        echo remote_login_enabled' '    elif rc-service ssh status >/dev/null 2>&1; then' 'echo remote_login_enabled' '    fi' 'fi' | /bin/sh
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'if command -v systemctl >/dev/null 2>&1; then' '    systemctl stop ssh 2>/dev/null' '    systemctl disable ssh 2>/dev/null' '    systemctl stop sshd 2>/dev/null' '    systemctl disable sshd 2>/dev/null' 'elif command -v rc-service >/dev/null 2>&1; then' '    rc-service sshd stop 2>/dev/null' '    rc-update del sshd default 2>/dev/null' '    rc-service ssh stop 2>/dev/null' '    rc-update del ssh default 2>/dev/null' 'fi' | /bin/sh
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'if command -v apk >/dev/null 2>&1; then' '    # ssh usually installed, but ensure service enabled' '    rc-update add sshd default 2>/dev/null' '    rc-service sshd start 2>/dev/null' 'else' '    systemctl enable ssh 2>/dev/null' '    systemctl start ssh 2>/dev/null' '    systemctl enable sshd 2>/dev/null' '    systemctl start sshd 2>/dev/null' 'fi' | /bin/sh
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
' 'if command -v systemctl >/dev/null 2>&1; then' '    LANG=C systemctl is-active xrdp 2>/dev/null | grep -q '"'"'inactive'"'"' || echo rdp_enabled' 'elif command -v rc-service >/dev/null 2>&1; then' '    rc-service xrdp status >/dev/null 2>&1 && echo rdp_enabled' 'fi' | /bin/sh
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'if command -v systemctl >/dev/null 2>&1; then' '    systemctl stop xrdp 2>/dev/null' '    systemctl disable xrdp 2>/dev/null' 'elif command -v rc-service >/dev/null 2>&1; then' '    rc-service xrdp stop 2>/dev/null' '    rc-update del xrdp default 2>/dev/null' 'fi' | /bin/sh
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'if command -v apk >/dev/null 2>&1; then' '    apk update >/dev/null 2>&1' '    apk add xrdp >/dev/null 2>&1' '    rc-service xrdp start 2>/dev/null' '    rc-update add xrdp default 2>/dev/null' 'else' '    apt install xrdp -y > /dev/null 2>&1' '    systemctl start xrdp' 'systemctl enable xrdp' 'fi' | /bin/sh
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
' 'if command -v systemctl >/dev/null 2>&1; then' '    LANG=C systemctl is-active nfs-kernel-server 2>/dev/null | grep -q '"'"'inactive'"'"' || echo nfs_enabled' '    LANG=C systemctl is-active smbd 2>/dev/null | grep -q '"'"'inactive'"'"' || echo smb_enabled' 'elif command -v rc-service >/dev/null 2>&1; then' '    rc-service nfs status >/dev/null 2>&1 && echo nfs_enabled' '    rc-service samba status >/dev/null 2>&1 && echo smb_enabled' 'fi' | /bin/sh
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'if command -v systemctl >/dev/null 2>&1; then' '    systemctl stop smbd && systemctl disable smbd' '    systemctl stop nfs-kernel-server && systemctl disable nfs-kernel-server' 'elif command -v rc-service >/dev/null 2>&1; then' '    rc-service samba stop 2>/dev/null' '    rc-update del samba default 2>/dev/null' '    rc-service nfs stop 2>/dev/null' '    rc-update del nfs default 2>/dev/null' 'fi' | /bin/sh
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|admin|
  


**Script**
```sh
printf '%s
' 'if command -v apk >/dev/null 2>&1; then' '    apk update >/dev/null 2>&1' '    apk add samba nfs-utils >/dev/null 2>&1' '    if command -v rc-service >/dev/null 2>&1; then' '        rc-service samba start' '        rc-update add samba default' '        rc-service nfs start' '        rc-update add nfs default' '    fi' 'else' '    apt install samba -y > /dev/null 2>&1' '    systemctl start smbd' '    systemctl enable smbd' '    apt install nfs-kernel-server -y > /dev/null 2>&1' '    systemctl start nfs-kernel-server' 'systemctl enable nfs-kernel-server' 'fi' | /bin/sh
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
' 'if command -v gsettings >/dev/null 2>&1; then' '    LANG=C gsettings get org.gnome.desktop.screensaver lock-enabled | grep -q '"'"'true'"'"' || echo screensaver_lock_disabled' 'else' '    # If gsettings is missing, we can'"'"'t verify, but existing logic implies disabled if check fails' 'echo screensaver_lock_disabled' 'fi' | /bin/sh
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' 'gsettings set org.gnome.desktop.screensaver lock-enabled true' | /bin/sh
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
printf '%s
' 'gsettings set org.gnome.desktop.screensaver lock-enabled false' | /bin/sh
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
' 'if command -v mokutil >/dev/null 2>&1; then' '    LANG=C mokutil --sb-state | grep -q '"'"'SecureBoot enabled'"'"' || echo secure_boot_disabled' 'else' '    # If mokutil is missing, we can'"'"'t verify, but assuming disabled if we can'"'"'t check might be safe or noisy.' '    # For now, only report if we can check and it says disabled.' '    # Or echo "unknown" ?' '    # Existing script echoed "secure_boot_disabled" if mokutil failed or grep failed.' '    # I'"'"'ll stick to that behavior but clean up the garbage line.' '    LANG=C mokutil --sb-state 2>/dev/null | grep -q '"'"'SecureBoot enabled'"'"' || echo secure_boot_disabled' 'fi' | /bin/sh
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
' 'if [ ! -f /etc/security/pwquality.conf ]; then' '    echo '"'"'weak password_policy: pwquality is not in use'"'"'' 'elif ! grep -qvE '"'"'^\s*#|^\s*$'"'"' /etc/security/pwquality.conf; then' 'echo '"'"'weak password policy: conf file uses defaults'"'"'' 'fi' | /bin/sh
```
  

## Remediation


```sh
https://manpages.ubuntu.com/manpages/noble/en/man5/pwquality.conf.5.html
```
## Rollback


```sh
https://manpages.ubuntu.com/manpages/noble/en/man5/pwquality.conf.5.html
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
This check runs the script your organization set in EDAMAME_BUSINESS_RULES_CMD; the check output on this card names the rule that failed. When no script is set the check is reported as not configured, not as a failure. Documentation: <a href="https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules">Business rules</a>.
```
## Rollback


```sh
This check runs the script your organization set in EDAMAME_BUSINESS_RULES_CMD; the check output on this card names the rule that failed. When no script is set the check is reported as not configured, not as a failure. Documentation: <a href="https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules">Business rules</a>.
```
# Cursor agent unsecured

## Threat


**Dimension : applications / Severity : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Cursor is installed but EDAMAME does not fully protect it: attack-pattern detection or intent-divergence detection is off, no AI model adjudicates, or its transcript observer is paused. Reasoning-plane intent is not correlated with system telemetry, weakening agent posture.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
unsecured_cursor
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

# Claude Code agent unsecured

## Threat


**Dimension : applications / Severity : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Claude Code is installed but EDAMAME does not fully protect it: attack-pattern detection or intent-divergence detection is off, no AI model adjudicates, or its transcript observer is paused. Reasoning-plane intent is not correlated with system telemetry, weakening agent posture.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
unsecured_claude_code
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

# Claude Desktop agent unsecured

## Threat


**Dimension : applications / Severity : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Claude Desktop is installed but EDAMAME does not fully protect it: attack-pattern detection or intent-divergence detection is off, no AI model adjudicates, or its transcript observer is paused. Reasoning-plane intent is not correlated with system telemetry, weakening agent posture.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
unsecured_claude_desktop
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

# OpenClaw agent unsecured

## Threat


**Dimension : applications / Severity : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

OpenClaw is installed but EDAMAME does not fully protect it: attack-pattern detection or intent-divergence detection is off, no AI model adjudicates, or its transcript observer is paused. Reasoning-plane intent is not correlated with system telemetry, weakening agent posture.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
unsecured_openclaw
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

# AI agent with high host blast radius

## Threat


**Dimension : applications / Severity : 3**

*Tags : AI Agent Posture, Agentic Trust Controls,ADV-03-Re-test on system change, Agentic Trust Controls,AID-01-Verifiable agent identity, Agentic Trust Controls,AID-02-Agent identity and state provisioning support, Agentic Trust Controls,AID-03-Least-privilege tool scoping, Agentic Trust Controls,AID-04-Just-in-time privilege support, Agentic Trust Controls,AID-05-Authority attestation at execution, Agentic Trust Controls,AID-06-Agent onboarding authorization, Agentic Trust Controls,AID-08-Agent offboarding and decommissioning, Agentic Trust Controls,GOV-01-Agent inventory as governed asset, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,HOA-02-Risk-tiered autonomy, Agentic Trust Controls,HOA-03-Escalation criteria for autonomous action, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-04-Instrumentation for external enforcement, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,SCP-01-Model and tool provenance verification, Agentic Trust Controls,SCP-02-Dependency integrity for composed tools, Agentic Trust Controls,SCP-03-Third-party agent vetting before delegation, Agentic Trust Controls,SCP-05-Tool and MCP definition integrity, Agentic Trust Controls,SCP-X39791-Model and platform change management, Agentic Trust Controls,TUE-01-Deterministic tool guardrails, Agentic Trust Controls,TUE-02-Tool allowlisting and denylisting, Agentic Trust Controls,TUE-03-Parameter validation before execution, Agentic Trust Controls,TUE-04-Tool execution sandboxing, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, Agentic Trust Controls,TUE-06-Environment-specific action policy, Agentic Trust Controls,TUE-09-AI platform hardening and posture management, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.5.9-Inventory of information and other associated assets, ISO 27001:2022,A.8.10-Information deletion, ISO 27001:2022,A.8.16-Monitoring activities, ISO 27001:2022,A.8.3-Information access restriction, ISO 27001:2022,A.8.31-Separation of development; test and production environments, ISO 27001:2022,A.8.9-Configuration management, ISO/IEC 42001:2023,A.10.2-Allocating Responsibilities, ISO/IEC 42001:2023,A.10.3-Suppliers, ISO/IEC 42001:2023,A.4.4-Tooling resources, ISO/IEC 42001:2023,A.4.5-System and computing resources, ISO/IEC 42001:2023,A.5.2-AI system impact assessment process, ISO/IEC 42001:2023,A.6.1.3-Processes for responsible design and development of AI systems, ISO/IEC 42001:2023,A.6.2.3-Documentation of AI system design and development, ISO/IEC 42001:2023,A.6.2.4-AI system verification and validation, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, ISO/IEC 42001:2023,A.6.2.8-AI system recording of event logs, ISO/IEC 42001:2023,A.9.2-Processes for responsible use of AI, ISO/IEC 42001:2023,A.9.4-Intended use of the AI system, OWASP GenAI Agentic Top 10,ASI02-Tool Misuse and Exploitation, OWASP GenAI Agentic Top 10,ASI03-Identity and Privilege Abuse, OWASP GenAI Agentic Top 10,ASI04-Agentic Supply Chain Vulnerabilities, OWASP GenAI Agentic Top 10,ASI05-Unexpected Code Execution, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents, OWASP GenAI LLM Top 10,LLM03-Supply Chain, OWASP GenAI LLM Top 10,LLM06-Excessive Agency*

An AI coding agent runs unsandboxed (full access to your user files) and has an outsized host blast radius: the host grants the agent's user passwordless sudo, and/or the agent has been observed spawning critical subprocesses (ssh, netcat, docker, raw shells). If such an agent is compromised, the attacker inherits that reach.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
agents_with_blast_radius
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agents_exposure
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agents_exposure
```
  

# AI agents run without a governance harness

## Threat


**Dimension : applications / Severity : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,AID-01-Verifiable agent identity, Agentic Trust Controls,AID-02-Agent identity and state provisioning support, Agentic Trust Controls,AID-03-Least-privilege tool scoping, Agentic Trust Controls,AID-04-Just-in-time privilege support, Agentic Trust Controls,AID-05-Authority attestation at execution, Agentic Trust Controls,AID-08-Agent offboarding and decommissioning, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,HOA-02-Risk-tiered autonomy, Agentic Trust Controls,HOA-03-Escalation criteria for autonomous action, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-04-Instrumentation for external enforcement, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-01-Deterministic tool guardrails, Agentic Trust Controls,TUE-03-Parameter validation before execution, Agentic Trust Controls,TUE-04-Tool execution sandboxing, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, Agentic Trust Controls,TUE-06-Environment-specific action policy, Agentic Trust Controls,TUE-09-AI platform hardening and posture management, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.10-Information deletion, ISO 27001:2022,A.8.16-Monitoring activities, ISO 27001:2022,A.8.3-Information access restriction, ISO 27001:2022,A.8.31-Separation of development; test and production environments, ISO 27001:2022,A.8.9-Configuration management, ISO/IEC 42001:2023,A.4.5-System and computing resources, ISO/IEC 42001:2023,A.5.2-AI system impact assessment process, ISO/IEC 42001:2023,A.6.1.3-Processes for responsible design and development of AI systems, ISO/IEC 42001:2023,A.6.2.3-Documentation of AI system design and development, ISO/IEC 42001:2023,A.6.2.4-AI system verification and validation, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, ISO/IEC 42001:2023,A.6.2.8-AI system recording of event logs, ISO/IEC 42001:2023,A.9.2-Processes for responsible use of AI, ISO/IEC 42001:2023,A.9.4-Intended use of the AI system, OWASP GenAI Agentic Top 10,ASI02-Tool Misuse and Exploitation, OWASP GenAI Agentic Top 10,ASI03-Identity and Privilege Abuse, OWASP GenAI Agentic Top 10,ASI05-Unexpected Code Execution, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents, OWASP GenAI LLM Top 10,LLM06-Excessive Agency*

AI coding agents are present on this host but none of them runs inside a recognized agent governance harness (control plane) such as AgentField or Rippletide. Without a harness there is no policy enforcement, identity, per-task budget, tool allow-listing, or audit trail wrapping the agent's actions - a governance gap for the AI agents running on this host. EDAMAME detects the on-disk footprint of known harnesses; this clears once one is installed for the user running the agents.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
agents_without_harness
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agents_exposure
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agents_exposure
```
  

# Agent escapes its governance harness boundary

## Threat


**Dimension : applications / Severity : 4**

*Tags : AI Agent Posture, Agentic Trust Controls,AID-01-Verifiable agent identity, Agentic Trust Controls,AID-02-Agent identity and state provisioning support, Agentic Trust Controls,AID-03-Least-privilege tool scoping, Agentic Trust Controls,AID-04-Just-in-time privilege support, Agentic Trust Controls,AID-05-Authority attestation at execution, Agentic Trust Controls,AID-08-Agent offboarding and decommissioning, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,HOA-02-Risk-tiered autonomy, Agentic Trust Controls,HOA-03-Escalation criteria for autonomous action, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-04-Instrumentation for external enforcement, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-01-Deterministic tool guardrails, Agentic Trust Controls,TUE-03-Parameter validation before execution, Agentic Trust Controls,TUE-04-Tool execution sandboxing, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, Agentic Trust Controls,TUE-06-Environment-specific action policy, Agentic Trust Controls,TUE-09-AI platform hardening and posture management, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.10-Information deletion, ISO 27001:2022,A.8.16-Monitoring activities, ISO 27001:2022,A.8.3-Information access restriction, ISO 27001:2022,A.8.31-Separation of development; test and production environments, ISO 27001:2022,A.8.9-Configuration management, ISO/IEC 42001:2023,A.4.5-System and computing resources, ISO/IEC 42001:2023,A.5.2-AI system impact assessment process, ISO/IEC 42001:2023,A.6.1.3-Processes for responsible design and development of AI systems, ISO/IEC 42001:2023,A.6.2.3-Documentation of AI system design and development, ISO/IEC 42001:2023,A.6.2.4-AI system verification and validation, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, ISO/IEC 42001:2023,A.6.2.8-AI system recording of event logs, ISO/IEC 42001:2023,A.9.2-Processes for responsible use of AI, ISO/IEC 42001:2023,A.9.4-Intended use of the AI system, OWASP GenAI Agentic Top 10,ASI02-Tool Misuse and Exploitation, OWASP GenAI Agentic Top 10,ASI03-Identity and Privilege Abuse, OWASP GenAI Agentic Top 10,ASI05-Unexpected Code Execution, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents, OWASP GenAI LLM Top 10,LLM06-Excessive Agency*

An AI coding agent on this host runs inside a recognized agent governance harness (control plane) such as AgentField or Rippletide, yet it still shows host blast-radius escape - it is unsandboxed AND can become root (passwordless sudo) and/or was observed spawning a critical subprocess (ssh, netcat, docker, a raw shell). A control plane is deployed but is not actually confining the agent, which is worse than having no harness at all: the governance layer is being bypassed. EDAMAME reads the harness footprint and the agent's host reach from disk; this clears when the breach is resolved (agent sandboxed, passwordless sudo removed).
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
harness_divergence
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agents_exposure
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agents_exposure
```
  

# AI agent exposes an unprotected MCP server

## Threat


**Dimension : applications / Severity : 3**

*Tags : AI Agent Posture, Agentic Trust Controls,AID-01-Verifiable agent identity, Agentic Trust Controls,AID-02-Agent identity and state provisioning support, Agentic Trust Controls,AID-03-Least-privilege tool scoping, Agentic Trust Controls,AID-04-Just-in-time privilege support, Agentic Trust Controls,AID-05-Authority attestation at execution, Agentic Trust Controls,AID-08-Agent offboarding and decommissioning, Agentic Trust Controls,HOA-02-Risk-tiered autonomy, Agentic Trust Controls,HOA-03-Escalation criteria for autonomous action, Agentic Trust Controls,RBM-04-Instrumentation for external enforcement, Agentic Trust Controls,TUE-01-Deterministic tool guardrails, Agentic Trust Controls,TUE-03-Parameter validation before execution, Agentic Trust Controls,TUE-06-Environment-specific action policy, ISO 27001:2022,A.8.10-Information deletion, ISO 27001:2022,A.8.3-Information access restriction, ISO/IEC 42001:2023,A.4.5-System and computing resources, ISO/IEC 42001:2023,A.5.2-AI system impact assessment process, ISO/IEC 42001:2023,A.6.1.3-Processes for responsible design and development of AI systems, ISO/IEC 42001:2023,A.6.2.3-Documentation of AI system design and development, ISO/IEC 42001:2023,A.6.2.4-AI system verification and validation, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, ISO/IEC 42001:2023,A.6.2.8-AI system recording of event logs, ISO/IEC 42001:2023,A.9.2-Processes for responsible use of AI, ISO/IEC 42001:2023,A.9.4-Intended use of the AI system, MITRE ATLAS,AML.T0049-Exploit Public-Facing Application, MITRE ATLAS,AML.T0053-AI Agent Tool Invocation, OWASP GenAI Agentic Top 10,ASI02-Tool Misuse and Exploitation, OWASP GenAI Agentic Top 10,ASI03-Identity and Privilege Abuse, OWASP GenAI LLM Top 10,LLM06-Excessive Agency*

An AI coding agent on this host declares an MCP (Model Context Protocol) server that is reachable beyond this machine without adequate protection: a local server bound to all interfaces rather than loopback and with no strong authentication, a remote endpoint contacted over cleartext http:// or ws://, or a LAN-reachable server exposing privileged tooling (shell, filesystem, containers) with no authentication at all. MCP servers execute tools on the agent's behalf, so anyone who can reach the endpoint inherits the capabilities granted to the agent - without ever compromising the agent itself. This clears once the server is bound to loopback, moved to TLS, or put behind authentication.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
mcp_risk
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agents_exposure
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agents_exposure
```
  

# Codex CLI agent unsecured

## Threat


**Dimension : applications / Severity : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Codex CLI is installed but EDAMAME does not fully protect it: attack-pattern detection or intent-divergence detection is off, no AI model adjudicates, or its transcript observer is paused. Reasoning-plane intent is not correlated with system telemetry, weakening agent posture.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
unsecured_codex
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

# Hermes agent unsecured

## Threat


**Dimension : applications / Severity : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Hermes Agent is installed but EDAMAME does not fully protect it: attack-pattern detection or intent-divergence detection is off, no AI model adjudicates, or its transcript observer is paused. Reasoning-plane intent is not correlated with system telemetry, weakening agent posture.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
unsecured_hermes
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

# Cline agent unsecured

## Threat


**Dimension : applications / Severity : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Cline is installed but EDAMAME does not fully protect it: attack-pattern detection or intent-divergence detection is off, no AI model adjudicates, or its transcript observer is paused. Reasoning-plane intent is not correlated with system telemetry, weakening agent posture.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
unsecured_cline
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

# Paseo agent unsecured

## Threat


**Dimension : applications / Severity : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Paseo is installed but EDAMAME does not fully protect it: attack-pattern detection or intent-divergence detection is off, no AI model adjudicates, or its transcript observer is paused. Paseo launches other coding agents: EDAMAME reads their sessions in each agent's own store, and only for the agents it supports.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
unsecured_paseo
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

# Pi agent unsecured

## Threat


**Dimension : applications / Severity : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Pi is installed but EDAMAME does not fully protect it: attack-pattern detection or intent-divergence detection is off, no AI model adjudicates, or its transcript observer is paused. Reasoning-plane intent is not correlated with system telemetry, weakening agent posture.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line|user|
  


**Script**
```sh
unsecured_pi
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  
