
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
* [Unverified or anomalous traffic](#unverified-or-anomalous-traffic)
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
/Library/Application\ Support/Edamame/Edamame-Helper/uninstall.sh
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
/usr/libexec/ApplicationFirewall/socketfilterfw --getstealthmode | grep -E "disabled|is off"
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
/usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode on
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
/usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode off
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
profiles -P | grep profileIdentifier | grep -v digital_health_restrictions | grep -v dateandtime
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
profiles remove -all -forced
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
pgrep jamf
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
jamf removeFramework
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
systemsetup getwakeonnetworkaccess | grep -v Off
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
systemsetup -setwakeonnetworkaccess off
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
systemsetup -setwakeonnetworkaccess on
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
defaults read /Library/Preferences/com.apple.commerce.plist AutoUpdate 2>&1 | grep -v 1
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool true
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool false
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
/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate | grep disabled
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
/usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
/usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate off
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
defaults read /Library/Preferences/com.apple.loginwindow | grep autoLoginUser
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
defaults delete /Library/Preferences/com.apple.loginwindow autoLoginUser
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
systemsetup -getremotelogin | grep On
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|
  


**Script**
```sh
echo yes | systemsetup -setremotelogin off
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|
  


**Script**
```sh
systemsetup -setremotelogin on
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
pgrep ARDAgent
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|
  


**Script**
```sh
/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -deactivate -stop
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|
  


**Script**
```sh
/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -activate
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
launchctl list | grep smbd
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
launchctl unload -w /System/Library/LaunchDaemons/com.apple.smbd.plist
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
launchctl load -w /System/Library/LaunchDaemons/com.apple.smbd.plist && defaults write /Library/Preferences/SystemConfiguration/com.apple.smb.server.plist EnabledServices -array disk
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
launchctl print-disabled system | grep com.apple.AEServer | grep -E 'enabled|false'
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|
  


**Script**
```sh
systemsetup -setremoteappleevents off
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|
  


**Script**
```sh
systemsetup -setremoteappleevents on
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
fdesetup hasinstitutionalrecoverykey | grep true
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
system_profiler SPHardwareDataType | grep -q 'Virtual' || fdesetup isactive | grep false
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
spctl --status | grep disabled
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
spctl --global-enable
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
spctl --global-disable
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
defaults read /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates 2>/dev/null | grep -q 1 || echo macosupdate_disabled
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool true; softwareupdate --schedule on
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool false; softwareupdate --schedule off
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
sysadminctl -screenLock status 2>&1 | grep off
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
if ! ( pgrep BDLDaemon >/dev/null || pgrep RTProtectionDaemon >/dev/null || sentinelctl version 2>/dev/null | grep -q "SentinelOne" || ( xprotect status 2>/dev/null | grep -q "launch scans: enabled" && xprotect status 2>/dev/null | grep -q "background scans: enabled" ) ); then echo "epp_disabled"; fi;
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
([ -d "/Applications/1Password.app" ] || [ -d "/Applications/LastPass.app" ] || [ -d "/Applications/KeePassXC.app" ] || [ -d "/Applications/1Password7.app" ] || [ -d "$HOME/Applications/Chrome Apps.localized/Google Password Manager.app" ] || [ -d "/Applications/Bitwarden.app" ]) >/dev/null 2>&1 || echo "No password manager installed"
```
  

## Remediation


```sh
https://en.wikipedia.org/wiki/Password_manager
```
## Rollback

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
csrutil status | grep disabled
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
sysadminctl -guestAccount status 2>&1 | grep enabled
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
sysadminctl -guestAccount off
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
sysadminctl -guestAccount on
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
dscl . -read /Users/root Password | grep '\*\*'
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
security authorizationdb read system.preferences 2> /dev/null | grep -A1 shared | grep true
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
security authorizationdb read system.preferences > /tmp/system.preferences.plist; /usr/libexec/PlistBuddy -c "Set :shared false" /tmp/system.preferences.plist; security authorizationdb write system.preferences < /tmp/system.preferences.plist
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
security authorizationdb read system.preferences > /tmp/system.preferences.plist; /usr/libexec/PlistBuddy -c "Set :shared true" /tmp/system.preferences.plist; security authorizationdb write system.preferences < /tmp/system.preferences.plist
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
defaults read /Library/Preferences/com.apple.SoftwareUpdate.plist | grep macOS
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
defaults read /Applications/Google\ Chrome.app/Contents/Info.plist CFBundleShortVersionString &>/dev/null && { local_version=$(defaults read /Applications/Google\ Chrome.app/Contents/Info.plist CFBundleShortVersionString); latest_version=$(curl -s "https://formulae.brew.sh/api/cask/google-chrome.json" | sed -n 's/.*\"version\": \"\([^\"]*\)\".*/\1/p'); if [ "$(printf '%s
%s
' "$local_version" "$latest_version" | sort -V | tail -n1)" = "$latest_version" ] && [ "$local_version" != "$latest_version" ]; then echo "Chrome is not up to date (Installed: $local_version, Latest: $latest_version)"; fi; }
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
Refer to the business rules documentation for more details.
```
## Rollback


```sh
Refer to the business rules documentation for more details.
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
grep -q "BEGIN RESTRICT_ZSH_NONADMINS" /etc/zshrc || echo CLI not restricted
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
grep -q "BEGIN RESTRICT_ZSH_NONADMINS" /etc/zshrc || cat <<'EOF' >> /etc/zshrc
# BEGIN RESTRICT_ZSH_NONADMINS
## Prevent non-admin users from using interactive zsh shells
if [[ -t 1 ]]; then
  if ! id -Gn | grep -qw admin; then
    echo ""
    echo "Command-line access is restricted by your administrator."
    osascript -e "display alert \"Access Restricted\" message \"Command-line tools are blocked for standard users.\" buttons {\"OK\"}" 2>/dev/null || true
    exit 1
  fi
fi
# END RESTRICT_ZSH_NONADMINS
EOF
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Command line|system|
  


**Script**
```sh
python3 - <<'PY'
skip = False
lines = []
with open("/etc/zshrc") as src:
    for line in src:
        if "BEGIN RESTRICT_ZSH_NONADMINS" in line:
            skip = True
            continue
        if "END RESTRICT_ZSH_NONADMINS" in line:
            skip = False
            continue
        if not skip:
            lines.append(line)
with open("/etc/zshrc", "w") as dst:
    dst.writelines(lines)
print("[OK] zsh block removed")
PY

```
  
