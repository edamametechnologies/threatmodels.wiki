
macOS Threat Model (EN)
=======================

Contents
========

* [EDAMAME helper inactive](#edamame-helper-inactive)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Response to ping enabled](#response-to-ping-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [MDM profiles installed](#mdm-profiles-installed)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [JAMF remote administration enabled](#jamf-remote-administration-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Wake On LAN enabled](#wake-on-lan-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Manual Appstore updates](#manual-appstore-updates)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Local firewall disabled](#local-firewall-disabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Automatic login enabled](#automatic-login-enabled)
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
* [Remote events enabled](#remote-events-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Corporate disk recovery key](#corporate-disk-recovery-key)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Disk encryption disabled](#disk-encryption-disabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Unsigned applications allowed](#unsigned-applications-allowed)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Manual system updates](#manual-system-updates)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Screen lock disabled](#screen-lock-disabled)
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
* [System Integrity Protection disabled](#system-integrity-protection-disabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Guest account enabled](#guest-account-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Root user enabled](#root-user-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Unprotected system changes](#unprotected-system-changes)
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
* [Your OS is not up to date](#your-os-is-not-up-to-date)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Chrome browser not up to date](#chrome-browser-not-up-to-date)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Business rule not respected](#business-rule-not-respected)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [CLI not restricted for standard users](#cli-not-restricted-for-standard-users)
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
|macOS 12|Command line|user|
  


**Script**
```sh
helper_check
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|user|
  


**Script**
```sh
https://github.com/edamametechnologies/edamame_helper/releases/download
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' '/Library/Application\ Support/Edamame/Edamame-Helper/uninstall.sh' | /bin/bash
```
  

# Response to ping enabled

## Threat


**Dimension : network / Severity : 3**

*Tags : CIS Benchmark Level 1,Enable Stealth Mode*

Your computer will respond if anything on the network is trying to check its presence. This can be very bad and allow anyone to check your presence and possibly attack your computer.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' '/usr/libexec/ApplicationFirewall/socketfilterfw --getstealthmode | grep -E "disabled|is off"' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' '/usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode on' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' '/usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode off' | /bin/bash
```
  

# MDM profiles installed

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : Personal Posture*

You have one or more Mobile Device Management (MDM) profiles installed on your device. This means that your device is or can be remotely administered by a 3rd party. If this is your personal computer, this is a grave threat and the profiles should be removed.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'profiles -P | grep profileIdentifier | grep -v digital_health_restrictions | grep -v dateandtime' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'profiles remove -all -forced' | /bin/bash
```
  

## Rollback


```sh
https://support.apple.com/en-us/guide/deployment/depc0aadd3fe/web
```
# JAMF remote administration enabled

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : Personal Posture*

Your computer is or can be remotely administered by a 3rd party using the JAMF MDM framework. If this is your personal computer, this is a grave threat and JAMF should be removed.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|admin|
  


**Script**
```sh
printf '%s
' 'pgrep jamf' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'jamf removeFramework' | /bin/bash
```
  

## Rollback


```sh
https://www.jamf.com/en
```
# Wake On LAN enabled

## Threat


**Dimension : network / Severity : 1**

*Tags : CIS Benchmark Level 1,Disable Wake on Network Access*

Wake on LAN is a feature that can wake up your computer automatically when something is attempting to connect to it. This is not something you need in most cases and it can allow an attacker to connect to your computer at any time.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'systemsetup getwakeonnetworkaccess | grep -v Off' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'systemsetup -setwakeonnetworkaccess off' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'systemsetup -setwakeonnetworkaccess on' | /bin/bash
```
  

# Manual Appstore updates

## Threat


**Dimension : applications / Severity : 3**

*Tags : CIS Benchmark Level 1,Enable App Store Automatic Update*

Applications are constantly updated to fix potential security issues. It's your best interest to get updates as soon as you can through automatic updates.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|globalpreferences|
  


**Script**
```sh
printf '%s
' 'defaults read /Library/Preferences/com.apple.commerce.plist AutoUpdate 2>&1 | grep -v 1' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool true;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool true;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool true' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool false;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool false;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool false' | /bin/bash
```
  

# Local firewall disabled

## Threat


**Dimension : network / Severity : 2**

*Tags : CIS Benchmark Level 1,Enable Firewall*

Your local firewall is disabled. This is fine in a trusted environment but dangerous if you happened to connect to public networks. You should turn it on by default.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' '/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate | grep disabled' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' '/usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' '/usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate off' | /bin/bash
```
  

# Automatic login enabled

## Threat


**Dimension : credentials / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable automatic login*

Automatic login could appear as very handy but in fact it's a major security threat: it allows anyone to access your data without knowing your password.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|globalpreferences|
  


**Script**
```sh
printf '%s
' 'defaults read /Library/Preferences/com.apple.loginwindow | grep autoLoginUser' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'defaults delete /Library/Preferences/com.apple.loginwindow autoLoginUser' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
x-apple.systempreferences:com.apple.preferences.users
```
  

# Remote login enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable Remote Login*

Remote login is enabled. This is not necessary unless your are an IT professional. This is unusual and dangerous for most users.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|admin|
  


**Script**
```sh
printf '%s
' 'systemsetup -getremotelogin | grep On' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|
  


**Script**
```sh
printf '%s
' '# Disable Remote Login (SSH). Newer macOS releases no longer reliably honor' '# systemsetup -setremotelogin off, so also unload the SSH LaunchDaemon. Try' '# both approaches and ignore individual failures so at least one takes effect.' 'launchctl unload -w /System/Library/LaunchDaemons/ssh.plist 2>/dev/null' 'echo yes | systemsetup -setremotelogin off 2>/dev/null' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|
  


**Script**
```sh
printf '%s
' '# Enable Remote Login (SSH). Newer macOS releases no longer reliably honor' '# systemsetup -setremotelogin on, so also load the SSH LaunchDaemon. Try both' '# approaches and ignore individual failures so at least one takes effect.' 'launchctl load -w /System/Library/LaunchDaemons/ssh.plist 2>/dev/null' 'systemsetup -setremotelogin on 2>/dev/null' | /bin/bash
```
  

# Remote desktop enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable Remote Desktop Sharing*

Remote desktop is enabled. This is not necessary unless your are an IT professional. This is unusual and dangerous for most users.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|admin|
  


**Script**
```sh
printf '%s
' 'pgrep ARDAgent' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|
  


**Script**
```sh
printf '%s
' '/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -deactivate -stop' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|
  


**Script**
```sh
printf '%s
' '/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -activate' | /bin/bash
```
  

# File sharing enabled

## Threat


**Dimension : system services / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable File Sharing*

File sharing is enabled. While this could be intentional we strongly recommend to turn it off. It's not that easy to configure and can expose your data to unwanted people.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|admin|
  


**Script**
```sh
printf '%s
' 'launchctl list | grep smbd' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'launchctl unload -w /System/Library/LaunchDaemons/com.apple.smbd.plist' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'launchctl load -w /System/Library/LaunchDaemons/com.apple.smbd.plist &&' 'defaults write /Library/Preferences/SystemConfiguration/com.apple.smb.server.plist EnabledServices -array disk' | /bin/bash
```
  

# Remote events enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable Remote Apple Events*

Remote events are enabled. While this could be intentional we strongly recommend to turn it off. It's unnecessary for most users and has been a target for exploit in the recent past.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|user|
  


**Script**
```sh
printf '%s
' 'launchctl print-disabled system | grep com.apple.AEServer | grep -E '"'"'enabled|false'"'"'' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|
  


**Script**
```sh
printf '%s
' 'systemsetup -setremoteappleevents off' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|
  


**Script**
```sh
printf '%s
' 'systemsetup -setremoteappleevents on' | /bin/bash
```
  

# Corporate disk recovery key

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : Personal Posture*

It seems your computer hard disk has been encrypted by your employer. It means that they could potentially decrypt it if you give the computer back to them. You should suppress that possibility.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|admin|
  


**Script**
```sh
printf '%s
' 'fdesetup hasinstitutionalrecoverykey | grep true' | /bin/bash
```
  

## Remediation


```sh
https://derflounder.wordpress.com/2019/07/03/managing-macos-mojaves-filevault-2-with-fdesetup/
```
## Rollback


```sh
https://derflounder.wordpress.com/2019/07/03/managing-macos-mojaves-filevault-2-with-fdesetup/
```
# Disk encryption disabled

## Threat


**Dimension : system services / Severity : 4**

*Tags : CIS Benchmark Level 1,Enable FileVault, ISO 27001/2,A.8.3.1-Media Protection, SOC 2,CC6.7-Data Protection*

Your main storage is not encrypted. While there is a little performance impact by enabling it, we really urge you to set it up. Without that anyone physically accessing your computer can access your data.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|admin|
  


**Script**
```sh
printf '%s
' 'system_profiler SPHardwareDataType 2>/dev/null | grep -q '"'"'Virtual'"'"' ||' 'fdesetup isactive | grep false' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
x-apple.systempreferences:com.apple.preference.security?FileVault
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
x-apple.systempreferences:com.apple.preference.security?FileVault
```
  

# Unsigned applications allowed

## Threat


**Dimension : applications / Severity : 4**

*Tags : CIS Benchmark Level 1,Enable Gatekeeper*

Your computer has been setup to allow unsigned applications to run. This is unusual and dangerous. You should turn this off.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|admin|
  


**Script**
```sh
printf '%s
' 'spctl --status | grep disabled' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'spctl --global-enable' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'spctl --global-disable' | /bin/bash
```
  

# Manual system updates

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Enable Software Update Automatic Download*

System updates are manual. Your really should turn on automatic system updates to get the latest security fixes for your computer.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|globalpreferences|
  


**Script**
```sh
printf '%s
' 'defaults read /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates 2>/dev/null | grep -q 1 ||' 'echo macosupdate_disabled' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool true;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool true;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool true;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool true;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool true;' 'softwareupdate --schedule on' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool false;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool false;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool false;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool false;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool false;' 'softwareupdate --schedule off' | /bin/bash
```
  

# Screen lock disabled

## Threat


**Dimension : credentials / Severity : 3**

*Tags : CIS Benchmark Level 1,Set inactivity interval, ISO 27001/2,A.11.2.8-Unattended User Equipment, SOC 2,CC6.1-Access Control*

Your computer doesn't have a screensaver enabled with a password. It leaves it open for physical access by anyone. This is very dangerous!
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|user|
  


**Script**
```sh
printf '%s
' 'sysadminctl -screenLock status 2>&1 | grep off' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
x-apple.systempreferences:com.apple.Lock-Screen-Settings.extension
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
x-apple.systempreferences:com.apple.Lock-Screen-Settings.extension
```
  

# No antivirus enabled

## Threat


**Dimension : applications / Severity : 4**

*Tags : ISO 27001/2,A.12.2.1-Malware Controls, SOC 2,CC6.8-Malware Protection*

You don't have any antivirus installed (MalwareBytes, Sentinel One, BitDefender...). We recommend you to enable one.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|admin|
  


**Script**
```sh
printf '%s
' 'set -euo pipefail' '' 'is_proc()  { pgrep -x "$1" >/dev/null 2>&1; }' 'is_fproc() { pgrep -f "$1" >/dev/null 2>&1; }' '' 'has_crowdstrike() {' '  # CrowdStrike Falcon (system extension + app/CLI)' '  [[ -e "/Library/LaunchDaemons/com.crowdstrike.falcon.Agent.plist" ]] && return 0' '  command -v systemextensionsctl >/dev/null 2>&1 && \' '    systemextensionsctl list 2>/dev/null | grep -Fq "com.crowdstrike.falcon.Agent" && return 0' '  [[ -x "/Applications/Falcon.app/Contents/Resources/falconctl" ]] && return 0' '  return 1' '}' '' 'has_carbonblack() {' '  # VMware Carbon Black Cloud / EDR (daemon plist names)' '  [[ -e "/Library/LaunchDaemons/com.vmware.carbonblack.cloud.daemon.plist" ]] && return 0' '  [[ -e "/Library/LaunchDaemons/com.carbonblack.daemon.plist" ]] && return 0' '  command -v systemextensionsctl >/dev/null 2>&1 && \' '    systemextensionsctl list 2>/dev/null | grep -iq "carbonblack" && return 0' '  return 1' '}' '' 'has_ms_defender() {' '  # Microsoft Defender for Endpoint' '  if command -v mdatp >/dev/null 2>&1; then' '    # Prefer a health probe if available' '    ( mdatp health --field real_time_protection_enabled 2>/dev/null | grep -qi "true" ) && return 0' '    ( mdatp health --field healthy 2>/dev/null | grep -qi "true" ) && return 0' '  fi' '  is_fproc "wdavdaemon" && return 0' '  return 1' '}' '' 'has_sophos() {' '  # Sophos Intercept X / Endpoint' '  is_proc "SophosScanD" && return 0' '  is_fproc "com.sophos" && return 0' '  return 1' '}' '' 'has_symantec() {' '  # Symantec Endpoint Protection' '  is_proc "SymDaemon" && return 0' '  return 1' '}' '' 'has_trendmicro() {' '  # Trend Micro Apex One (macOS)' '  is_proc "iCoreService" && return 0' '  command -v systemextensionsctl >/dev/null 2>&1 && \' '    systemextensionsctl list 2>/dev/null | grep -Fq "com.trendmicro.icore.es" && return 0' '  return 1' '}' '' 'has_cortex_xdr() {' '  # Palo Alto Networks Cortex XDR (aka Traps)' '  [[ -x "/Library/Application Support/PaloAltoNetworks/Traps/bin/cytool" ]] && return 0' '  is_fproc "/Library/Application Support/PaloAltoNetworks/Traps/bin/pmd" && return 0' '  [[ -e "/Library/LaunchDaemons/com.paloaltonetworks.cortex.pmd.plist" ]] && return 0' '  return 1' '}' '' 'has_jamf_protect() {' '  is_proc "JamfProtectAgent" && return 0' '  # protectctl exists but may not be on PATH everywhere' '  if [[ -x "/usr/local/bin/protectctl" ]]; then /usr/local/bin/protectctl version >/dev/null 2>&1 && return 0; fi' '  if command -v protectctl >/dev/null 2>&1; then protectctl version >/dev/null 2>&1 && return 0; fi' '  return 1' '}' '' 'has_cylance() {' '  # Cylance / BlackBerry Protect' '  [[ -e "/Library/LaunchDaemons/com.cylance.agent_service.plist" ]] && return 0' '  is_fproc "CylanceSvc" && return 0' '  return 1' '}' '' 'has_eset() {' '  # ESET Endpoint Security for macOS' '  is_proc "esets_daemon" && return 0' '  return 1' '}' '' 'has_bitdefender() { is_proc "BDLDaemon" && return 0; return 1; }   # Bitdefender' 'has_malwarebytes() { is_proc "RTProtectionDaemon" && return 0; return 1; } # Malwarebytes' 'has_sentinelone() { command -v sentinelctl >/dev/null 2>&1 && sentinelctl version 2>/dev/null | grep -q "SentinelOne" && return 0; return 1; }' '' 'has_xprotect() {' '  # Apple XProtect Remediator (built-in).' '  # macOS 15+ ships the `xprotect` CLI, which reports scan configuration state' '  # deterministically.' '  if command -v xprotect >/dev/null 2>&1; then' '    xprotect status 2>/dev/null | grep -Fq "launch scans: enabled" || return 1' '    xprotect status 2>/dev/null | grep -Fq "background scans: enabled" || return 1' '    return 0' '  fi' '' '  # macOS < 15 has no `xprotect` CLI. Use STABLE signals only, never the transient' '  # scan processes: matching XProtect / XProtectRemediator* with pgrep flaps' '  # between scheduled scans (launchd runs them briefly, then they exit), which is' '  # the cause of the "No antivirus enabled" remediate/rollback flapping on macOS' '  # 13/14. macOS 14+ runs a persistent xprotectd daemon; macOS 12.3-13 only' '  # install the periodic-scan launch daemon on disk (present unless SIP is off,' '  # which is already covered by its own threat).' '  pgrep -x xprotectd >/dev/null 2>&1 && return 0' '  [[ -f "/Library/Apple/System/Library/LaunchDaemons/com.apple.XProtect.daemon.scan.plist" ]] && return 0' '  [[ -f "/Library/Apple/System/Library/LaunchDaemons/com.apple.XProtect.daemon.scan.startup.plist" ]] && return 0' '  return 1' '}' '' 'has_any_edr() {' '  has_bitdefender      && return 0' '  has_malwarebytes     && return 0' '  has_sentinelone      && return 0' '  has_crowdstrike      && return 0' '  has_carbonblack      && return 0' '  has_ms_defender      && return 0' '  has_sophos           && return 0' '  has_symantec         && return 0' '  has_trendmicro       && return 0' '  has_cortex_xdr       && return 0' '  has_jamf_protect     && return 0' '  has_cylance          && return 0' '  has_eset             && return 0' '  has_xprotect         && return 0  # treat “good XProtect status” as EPP present' '  return 1' '}' '' 'if ! has_any_edr; then' '  echo "epp_disabled"' 'fi' | /bin/bash
```
  

## Remediation


```sh
https://www.malwarebytes.com/
```
## Rollback


```sh
https://www.apple.com/fr/macos/security/
```
# No password manager installed

## Threat


**Dimension : credentials / Severity : 4**

You don't have any password manager installed. It's recommended to install one.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|admin|
  


**Script**
```sh
printf '%s
' 'set -euo pipefail' '' 'ensure_home() {' '  if [[ -n "${HOME:-}" && -d "${HOME}" ]]; then' '    return' '  fi' '' '  local user' '  user="$(id -un)"' '' '  # macOS: prefer dscl lookup' '  if HOME="$(/usr/bin/dscl . -read "/Users/${user}" NFSHomeDirectory 2>/dev/null | awk '"'"'{print $2}'"'"')"; then' '    if [[ -n "${HOME}" && -d "${HOME}" ]]; then' '      return' '    fi' '  fi' '' '  # Fallback to tilde expansion' '  if HOME="$(eval echo "~${user}")" && [[ -n "${HOME}" && -d "${HOME}" ]]; then' '    return' '  fi' '' '  # Absolute last resort' '  HOME="/var/root"' '}' '' '# The account'"'"'s home, as the helper passes it; HOME otherwise.' 'user_home="${EDAMAME_USER_HOME:-}"' 'if [ -z "$user_home" ]; then' '  ensure_home' '  user_home="$HOME"' 'fi' '' 'found_pm=0' '' '# Browser extension display names that count as a password manager (matched as a prefix)' 'pm_names='"'"'1Password|Bitwarden|LastPass|Dashlane|Keeper|Enpass|NordPass|RoboForm|Zoho Vault|Proton Pass|KeePassXC'"'"'' 'pm_name_re="(${pm_names})([^[:alpha:]\"][^\"]*)?"' '' '# --- Native (desktop or App Store “container” apps incl. Safari extensions) ---' 'app_names=(' '  "1Password.app"' '  "1Password 7.app"      # legacy' '  "1Password7.app"       # legacy naming' '  "1Password for Safari.app"' '  "Bitwarden.app"' '  "LastPass.app"' '  "LastPass for Safari.app"' '  "Dashlane.app"' '  "Keeper Password Manager.app"' '  "Keeper for Safari.app"' '  "Enpass.app"' '  "KeePassXC.app"' '  "NordPass.app"' '  "RoboForm.app"' '  "Zoho Vault.app"' '  "Proton Pass.app"' '  "Chrome Apps.localized/Google Password Manager.app"' '  "Chrome Apps.localized/Bitwarden.app"   # Bitwarden web vault installed as a Chrome app' '  "Edge Apps.localized/Bitwarden.app"     # same, installed from Edge' ')' '' 'for app_dir in "/Applications" "$user_home/Applications"; do' '  for app in "${app_names[@]}"; do' '    if [[ -d "$app_dir/$app" ]]; then' '      found_pm=1; break 2' '    fi' '  done' 'done' '' '# --- Chromium-family extensions (Chrome, Chromium, Edge, Brave, Vivaldi, Arc, Opera) ---' '# Known extension IDs' 'chrome_ids=(' '  # Chrome Web Store' '  "aeblfdkhhhdcdjpifhhbdiojplfjncoa"   # 1Password – Password Manager (stable)' '  "khgocmkkpikpnmmkgmdnfckapcdkgfaf"   # 1Password Beta' '  "nngceckbapebfimnlniiiahkandclblb"   # Bitwarden' '  "hdokiejnpimakedhajhdlcegeplioahd"   # LastPass' '  "fdjamakpfbbddfjaooikfcpapjohcfmg"   # Dashlane' '  "bfogiafebfohielmmehodmfbbebbbpei"   # Keeper' '  "igkpcodhieompeloncfnbekccinhapdb"   # Zoho Vault' '  "eiaeiblijfjekdanodkjadfinkhbfgcd"   # NordPass' '  "pnlccmojcmeohlpggmfnbbiapkmbliob"   # RoboForm' '  "oboonakemofpalcgghocfoadofidjkkk"   # KeePassXC-Browser' '  "kmcfomidfpdkfieipokbalgegidffkal"   # Enpass' '  "ghmbeldphafepmbegfdlkpapadhbakde"   # Proton Pass' '  # Microsoft Edge Add-ons (where they differ from Chrome)' '  "dppgmdbiimibapkepcbdbmkaabgiofem"   # 1Password' '  "jbkfoedolllekgbhcbcoahefnbanhhlh"   # Bitwarden' '  "pdffhmdngciaglkoonimfcmckehcpafo"   # KeePassXC-Browser' '  "bbcinlkgjjkejfdpemiealijmmooekmp"   # LastPass' '  "gehmmocbbkpblljhkekmfhjpfbkclbph"   # Dashlane' '  "lfochlioelphaglamdcakfjemolpichk"   # Keeper' '  "mpfckamfocjknfipmpjdkkebpnieooca"   # Keeper (second official listing)' '  "aomonpiegmnimnhlnpjkoinpiopofgkc"   # Zoho Vault' '  "oakginmjipboeflcgnbipnjojnpchnpd"   # NordPass' '  "ljfpcifpgbbchoddpjefaipoiigpdmag"   # RoboForm' '  "mliehcloacfoicbanjhhnlimealolgoi"   # Enpass' '  "gcllgfdnfnllodcaambdaknbipemelie"   # Proton Pass' ')' '' 'chromium_bases=(' '  "$user_home/Library/Application Support/Google/Chrome"' '  "$user_home/Library/Application Support/Chromium"' '  "$user_home/Library/Application Support/Microsoft Edge"' '  "$user_home/Library/Application Support/BraveSoftware/Brave-Browser"' '  "$user_home/Library/Application Support/Vivaldi"' '  "$user_home/Library/Application Support/Arc/User Data"' '  "$user_home/Library/Application Support/com.operasoftware.Opera"   # default profile lives at the root' ')' '' '# Display names of an installed extension version: manifest "name"/"short_name",' '# with "__MSG_key__" placeholders resolved from the extension'"'"'s locale files' 'chromium_ext_names() {' '  local ext_dir="$1" manifest locale value key messages' '  manifest="$(tr -d '"'"'\r
'"'"' < "$ext_dir/manifest.json")" || return 0' '  locale="$(printf '"'"'%s'"'"' "$manifest" | sed -n -E '"'"'s/.*"default_locale"[[:space:]]*:[[:space:]]*"([^"]*)".*/\1/p'"'"')"' '' '  while IFS= read -r value; do' '    if [[ "$value" =~ ^__MSG_(.+)__$ ]]; then' '      key="${BASH_REMATCH[1]}"' '      for messages in "$ext_dir/_locales/${locale:-en}/messages.json" "$ext_dir/_locales/en/messages.json"; do' '        [[ -f "$messages" ]] || continue' '        tr -d '"'"'\r
'"'"' < "$messages" \' '          | grep -o -i -E "\"${key}\"[[:space:]]*:[[:space:]]*\{[^}]*\"message\"[[:space:]]*:[[:space:]]*\"[^\"]*\"" \' '          | sed -E '"'"'s/.*"([^"]*)"$/\1/'"'"' || true' '        break' '      done' '    else' '      printf '"'"'%s
'"'"' "$value"' '    fi' '  done < <(printf '"'"'%s'"'"' "$manifest" \' '    | grep -o -E '"'"'"(name|short_name)"[[:space:]]*:[[:space:]]*"[^"]*"'"'"' \' '    | sed -E '"'"'s/.*"([^"]*)"$/\1/'"'"' || true)' '}' '' 'chromium_profile_has_pm() {' '  local ext_root="$1/Extensions" id ext_dir names' '  [[ -d "$ext_root" ]] || return 1' '' '  for id in "${chrome_ids[@]}"; do' '    if [[ -d "$ext_root/$id" ]]; then' '      return 0' '    fi' '  done' '' '  # Name fallback: other stores, self-hosted or policy-deployed builds with unknown IDs' '  for ext_dir in "$ext_root"/*/*/; do' '    [[ -f "$ext_dir/manifest.json" ]] || continue' '    names="$(chromium_ext_names "${ext_dir%/}")"' '    if grep -Eiq "^${pm_name_re}\$" <<< "$names"; then' '      return 0' '    fi' '  done' '  return 1' '}' '' '# Known IDs tested by exact path in the standard profile folders. Since macOS 27, privacy' '# protection stops processes without Full Disk Access from listing a browser'"'"'s data folder' '# (so the glob below finds nothing), but testing a known path still works.' 'chromium_profiles=("Default")' 'for n in $(seq 1 30); do chromium_profiles+=("Profile $n"); done' '' 'chromium_known_id_by_path() {' '  local base="$1" name dir id' '  for name in "" "${chromium_profiles[@]}"; do' '    dir="$base${name:+/$name}"' '    [[ -d "$dir/Extensions" ]] || continue' '    for id in "${chrome_ids[@]}"; do' '      if [[ -d "$dir/Extensions/$id" ]]; then' '        return 0' '      fi' '    done' '  done' '  return 1' '}' '' 'if [[ $found_pm -eq 0 ]]; then' '  for base in "${chromium_bases[@]}"; do' '    [[ -d "$base" ]] || continue' '    if chromium_known_id_by_path "$base"; then' '      found_pm=1; break' '    fi' '    for profile in "$base" "$base"/*; do' '      if [[ -d "$profile" ]] && chromium_profile_has_pm "$profile"; then' '        found_pm=1; break 2' '      fi' '    done' '  done' 'fi' '' '# --- Firefox extensions (look for known names in extensions.json) ---' 'if [[ $found_pm -eq 0 ]]; then' '  ff_root="$user_home/Library/Application Support/Firefox/Profiles"' '  if [[ -d "$ff_root" ]]; then' '    for prof in "$ff_root"/*; do' '      ej="$prof/extensions.json"' '      if [[ -f "$ej" ]] && \' '         grep -Eiq "\"name\"[[:space:]]*:[[:space:]]*\"${pm_name_re}\"" "$ej"; then' '        found_pm=1; break' '      fi' '    done' '  fi' 'fi' '' '# --- Result ---' 'if [[ $found_pm -eq 0 ]]; then' '  echo "No password manager installed"' 'fi' | /bin/bash
```
  

## Remediation


```sh
https://en.wikipedia.org/wiki/Password_manager
```
## Rollback


```sh
https://en.wikipedia.org/wiki/Password_manager
```
# System Integrity Protection disabled

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,Ensure System Integrity Protection is enabled*

System Integrity Protection is a great ability of macOS that prevents any software to change system files and components. To some extent it's a 'good enough' antivirus for your Mac. Having it disabled is... unusual and dangerous. It should be enabled by default on your Mac. This content will explain a way to enable it again. Bear with me .. it's somewhat hard to achieve!
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|user|
  


**Script**
```sh
printf '%s
' 'csrutil status | grep disabled' | /bin/bash
```
  

## Remediation


```sh
https://support.apple.com/en-us/HT204899
```
## Rollback


```sh
https://support.apple.com/en-us/HT204899
```
# Guest account enabled

## Threat


**Dimension : system services / Severity : 2**

*Tags : CIS Benchmark Level 1,Disable Guest account*

Guest account is enabled. This is usually fine but it's not that easy to limit access to your data. You should disable it.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|user|
  


**Script**
```sh
printf '%s
' 'sysadminctl -guestAccount status 2>&1 | grep enabled' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'sysadminctl -guestAccount off' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'sysadminctl -guestAccount on' | /bin/bash
```
  

# Root user enabled

## Threat


**Dimension : system integrity / Severity : 3**

*Tags : CIS Benchmark Level 1,Disable root account*

A special system user has been configured on your computer. This is unusual and should be disabled immediately.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|user|
  


**Script**
```sh
printf '%s
' 'dscl . -read /Users/root Password | grep '"'"'\*\*'"'"'' | /bin/bash
```
  

## Remediation


```sh
https://support.apple.com/HT204012
```
## Rollback


```sh
https://support.apple.com/HT204012
```
# Unprotected system changes

## Threat


**Dimension : system integrity / Severity : 3**

*Tags : CIS Benchmark Level 1,Enable system wide preferences*

Your computer system settings can be modified by any users. You should restrict it.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|user|
  


**Script**
```sh
printf '%s
' 'security authorizationdb read system.preferences 2> /dev/null | grep -A1 shared | grep true' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'security authorizationdb read system.preferences > /tmp/system.preferences.plist;' '/usr/libexec/PlistBuddy -c "Set :shared false" /tmp/system.preferences.plist;' 'security authorizationdb write system.preferences < /tmp/system.preferences.plist' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'security authorizationdb read system.preferences > /tmp/system.preferences.plist;' '/usr/libexec/PlistBuddy -c "Set :shared true" /tmp/system.preferences.plist;' 'security authorizationdb write system.preferences < /tmp/system.preferences.plist' | /bin/bash
```
  

# Potentially compromised email address

## Threat


**Dimension : credentials / Severity : 1**

*Tags : Personal Posture*

Check if your email address might have recently appeared in a data breach.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|user|
  


**Script**
```sh
pwned -i 365
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
lanscan
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
network_manager
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
lanscan_host
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
network_manager
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
egresscan
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
session_manager
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
vulnerabilities
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
security_agent
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
divergence
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
divergence_manager
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
escalated
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
security_agent
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
security_agent
```
  

# Your OS is not up to date

## Threat


**Dimension : system integrity / Severity : 2**

*Tags : CIS Benchmark Level 1,Enable Software Update*

Your operating system is not up to date, please proceed to upgrade to get the latest security patches.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|globalpreferences|
  


**Script**
```sh
printf '%s
' 'defaults read /Library/Preferences/com.apple.SoftwareUpdate.plist | grep macOS' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
x-apple.systempreferences:com.apple.preferences.softwareupdate
```
  

## Rollback


```sh
https://www.macworld.com/article/673171/how-to-install-older-versions-of-macos-or-os-x.html
```
# Chrome browser not up to date

## Threat


**Dimension : applications / Severity : 3**

Your Google Chrome browser is not up to date. Running the latest version ensures you have the latest security features and performance improvements.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|user|
  


**Script**
```sh
printf '%s
' 'defaults read /Applications/Google\ Chrome.app/Contents/Info.plist CFBundleShortVersionString &>/dev/null &&' '{ local_version=$(defaults read /Applications/Google\ Chrome.app/Contents/Info.plist CFBundleShortVersionString);' 'latest_version=$(curl -s "https://formulae.brew.sh/api/cask/google-chrome.json" | sed -n '"'"'s/.*\"version\": \"\([^\"]*\)\".*/\1/p'"'"');' 'if [ "$(printf '"'"'%s
%s
'"'"' "$local_version" "$latest_version" | sort -V | tail -n1)" = "$latest_version" ] &&' '[ "$local_version" != "$latest_version" ];' 'then echo "Chrome is not up to date (Installed: $local_version, Latest: $latest_version)";' 'fi;' '}' | /bin/bash
```
  

## Remediation


```sh
https://support.google.com/chrome/answer/95414
```
## Rollback


```sh
https://support.google.com/chrome/a/answer/6350036
```
# Business rule not respected

## Threat


**Dimension : applications / Severity : 1**

One or more business rules are not respected. Please check the command output for more details. To enable business rules, set the EDAMAME_BUSINESS_RULES_CMD environment variable. See: https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|user|
  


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
# CLI not restricted for standard users

## Threat


**Dimension : system integrity / Severity : 3**

*Tags : Personal Posture*

Command-line interface (CLI) access is not restricted for standard users. Non-administrator users can access interactive shell environments, which may allow unauthorized system modifications or circumvention of security policies.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|admin|
  


**Script**
```sh
printf '%s
' 'grep -q "BEGIN RESTRICT_ZSH_NONADMINS" /etc/zshrc ||' 'echo CLI not restricted' | /bin/bash
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'grep -q "BEGIN RESTRICT_ZSH_NONADMINS" /etc/zshrc ||' 'cat <<'"'"'EOF'"'"' >> /etc/zshrc' '# BEGIN RESTRICT_ZSH_NONADMINS' '## Prevent non-admin users from using interactive zsh shells' 'if [[ -t 1 ]];' 'then' '  if ! id -Gn | grep -qw admin;' 'then' '    echo ""' '    echo "Command-line access is restricted by your administrator."' '    osascript -e "display alert \"Access Restricted\" message \"Command-line tools are blocked for standard users.\" buttons {\"OK\"}" 2>/dev/null ||' 'true' '    exit 1' '  fi' 'fi' '# END RESTRICT_ZSH_NONADMINS' 'EOF' | /bin/bash
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
printf '%s
' 'python3 - <<'"'"'PY'"'"'' 'skip = False' 'lines = []' 'with open("/etc/zshrc") as src:' '    for line in src:' '        if "BEGIN RESTRICT_ZSH_NONADMINS" in line:' '            skip = True' '            continue' '        if "END RESTRICT_ZSH_NONADMINS" in line:' '            skip = False' '            continue' '        if not skip:' '            lines.append(line)' 'with open("/etc/zshrc", "w") as dst:' '    dst.writelines(lines)' 'print("[OK] zsh block removed")' 'PY' | /bin/bash
```
  

# Cursor agent unsecured

## Threat


**Dimension : applications / Severity : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Cursor is installed but EDAMAME does not fully protect it: attack-pattern detection or intent-divergence detection is off, no AI model adjudicates, or its transcript observer is paused. Reasoning-plane intent is not correlated with system telemetry, weakening agent posture.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|user|
  


**Script**
```sh
unsecured_cursor
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
unsecured_claude_code
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
unsecured_claude_desktop
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
unsecured_openclaw
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
agents_with_blast_radius
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agents_exposure
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
agents_without_harness
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agents_exposure
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
harness_divergence
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agents_exposure
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
mcp_risk
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agents_exposure
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
unsecured_codex
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
unsecured_hermes
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
unsecured_cline
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
unsecured_paseo
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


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
|macOS 12|Command line|user|
  


**Script**
```sh
unsecured_pi
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  
