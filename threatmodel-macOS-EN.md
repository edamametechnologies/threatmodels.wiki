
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
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|user|<pre><code>helper_check</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|user|<pre><code>https://github.com/edamametechnologies/edamame_helper/releases/download</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>/Library/Application\ Support/Edamame/Edamame-Helper/uninstall.sh</code></pre>|

# Response to ping enabled

## Threat


**Dimension : network / Severity : 3**

*Tags : CIS Benchmark Level 1,Enable Stealth Mode*

Your computer will respond if anything on the network is trying to check its presence. This can be very bad and allow anyone to check your presence and possibly attack your computer.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>/usr/libexec/ApplicationFirewall/socketfilterfw --getstealthmode &#124; grep -E &quot;disabled&#124;is off&quot;</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>/usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode on</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>/usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode off</code></pre>|

# MDM profiles installed

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : Personal Posture*

You have one or more Mobile Device Management (MDM) profiles installed on your device. This means that your device is or can be remotely administered by a 3rd party. If this is your personal computer, this is a grave threat and the profiles should be removed.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>profiles -P &#124; grep profileIdentifier &#124; grep -v digital_health_restrictions &#124; grep -v dateandtime</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>profiles remove -all -forced</code></pre>|

## Rollback


<pre><code>https://support.apple.com/en-us/guide/deployment/depc0aadd3fe/web</code></pre>
# JAMF remote administration enabled

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : Personal Posture*

Your computer is or can be remotely administered by a 3rd party using the JAMF MDM framework. If this is your personal computer, this is a grave threat and JAMF should be removed.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|admin|<pre><code>pgrep jamf</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>jamf removeFramework</code></pre>|

## Rollback


<pre><code>https://www.jamf.com/en</code></pre>
# Wake On LAN enabled

## Threat


**Dimension : network / Severity : 1**

*Tags : CIS Benchmark Level 1,Disable Wake on Network Access*

Wake on LAN is a feature that can wake up your computer automatically when something is attempting to connect to it. This is not something you need in most cases and it can allow an attacker to connect to your computer at any time.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>systemsetup getwakeonnetworkaccess &#124; grep -v Off</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>systemsetup -setwakeonnetworkaccess off</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>systemsetup -setwakeonnetworkaccess on</code></pre>|

# Manual Appstore updates

## Threat


**Dimension : applications / Severity : 3**

*Tags : CIS Benchmark Level 1,Enable App Store Automatic Update*

Applications are constantly updated to fix potential security issues. It's your best interest to get updates as soon as you can through automatic updates.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|globalpreferences|<pre><code>defaults read /Library/Preferences/com.apple.commerce.plist AutoUpdate 2&gt;&amp;1 &#124; grep -v 1</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool true</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool false</code></pre>|

# Local firewall disabled

## Threat


**Dimension : network / Severity : 2**

*Tags : CIS Benchmark Level 1,Enable Firewall*

Your local firewall is disabled. This is fine in a trusted environment but dangerous if you happened to connect to public networks. You should turn it on by default.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate &#124; grep disabled</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>/usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>/usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate off</code></pre>|

# Automatic login enabled

## Threat


**Dimension : credentials / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable automatic login*

Automatic login could appear as very handy but in fact it's a major security threat: it allows anyone to access your data without knowing your password.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|globalpreferences|<pre><code>defaults read /Library/Preferences/com.apple.loginwindow &#124; grep autoLoginUser</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>defaults delete /Library/Preferences/com.apple.loginwindow autoLoginUser</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line||<pre><code>x-apple.systempreferences:com.apple.preferences.users</code></pre>|

# Remote login enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable Remote Login*

Remote login is enabled. This is not necessary unless your are an IT professional. This is unusual and dangerous for most users.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|admin|<pre><code>systemsetup -getremotelogin &#124; grep On</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|<pre><code>echo yes &#124; systemsetup -setremotelogin off</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|<pre><code>systemsetup -setremotelogin on</code></pre>|

# Remote desktop enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable Remote Desktop Sharing*

Remote desktop is enabled. This is not necessary unless your are an IT professional. This is unusual and dangerous for most users.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|admin|<pre><code>pgrep ARDAgent</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|<pre><code>/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -deactivate -stop</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|<pre><code>/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -activate</code></pre>|

# File sharing enabled

## Threat


**Dimension : system services / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable File Sharing*

File sharing is enabled. While this could be intentional we strongly recommend to turn it off. It's not that easy to configure and can expose your data to unwanted people.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|admin|<pre><code>launchctl list &#124; grep smbd</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>launchctl unload -w /System/Library/LaunchDaemons/com.apple.smbd.plist</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>launchctl load -w /System/Library/LaunchDaemons/com.apple.smbd.plist &amp;&amp; defaults write /Library/Preferences/SystemConfiguration/com.apple.smb.server.plist EnabledServices -array disk</code></pre>|

# Remote events enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable Remote Apple Events*

Remote events are enabled. While this could be intentional we strongly recommend to turn it off. It's unnecessary for most users and has been a target for exploit in the recent past.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|user|<pre><code>launchctl print-disabled system &#124; grep com.apple.AEServer &#124; grep -E &#x27;enabled&#124;false&#x27;</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|<pre><code>systemsetup -setremoteappleevents off</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|fulldisk|<pre><code>systemsetup -setremoteappleevents on</code></pre>|

# Corporate disk recovery key

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : Personal Posture*

It seems your computer hard disk has been encrypted by your employer. It means that they could potentially decrypt it if you give the computer back to them. You should suppress that possibility.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|admin|<pre><code>fdesetup hasinstitutionalrecoverykey &#124; grep true</code></pre>|

## Remediation


<pre><code>https://derflounder.wordpress.com/2019/07/03/managing-macos-mojaves-filevault-2-with-fdesetup/</code></pre>
## Rollback


<pre><code>https://derflounder.wordpress.com/2019/07/03/managing-macos-mojaves-filevault-2-with-fdesetup/</code></pre>
# Disk encryption disabled

## Threat


**Dimension : system services / Severity : 4**

*Tags : CIS Benchmark Level 1,Enable FileVault, ISO 27001/2,A.8.3.1-Media Protection, SOC 2,CC6.7-Data Protection*

Your main storage is not encrypted. While there is a little performance impact by enabling it, we really urge you to set it up. Without that anyone physically accessing your computer can access your data.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|admin|<pre><code>system_profiler SPHardwareDataType &#124; grep -q &#x27;Virtual&#x27; &#124;&#124; fdesetup isactive &#124; grep false</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line||<pre><code>x-apple.systempreferences:com.apple.preference.security?FileVault</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line||<pre><code>x-apple.systempreferences:com.apple.preference.security?FileVault</code></pre>|

# Unsigned applications allowed

## Threat


**Dimension : applications / Severity : 4**

*Tags : CIS Benchmark Level 1,Enable Gatekeeper*

Your computer has been setup to allow unsigned applications to run. This is unusual and dangerous. You should turn this off.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|admin|<pre><code>spctl --status &#124; grep disabled</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>spctl --global-enable</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>spctl --global-disable</code></pre>|

# Manual system updates

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Enable Software Update Automatic Download*

System updates are manual. Your really should turn on automatic system updates to get the latest security fixes for your computer.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|globalpreferences|<pre><code>defaults read /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates 2&gt;/dev/null &#124; grep -q 1 &#124;&#124; echo macosupdate_disabled</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool true; softwareupdate --schedule on</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool false; softwareupdate --schedule off</code></pre>|

# Screen lock disabled

## Threat


**Dimension : credentials / Severity : 3**

*Tags : CIS Benchmark Level 1,Set inactivity interval, ISO 27001/2,A.11.2.8-Unattended User Equipment, SOC 2,CC6.1-Access Control*

Your computer doesn't have a screensaver enabled with a password. It leaves it open for physical access by anyone. This is very dangerous!
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|user|<pre><code>sysadminctl -screenLock status 2&gt;&amp;1 &#124; grep off</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line||<pre><code>x-apple.systempreferences:com.apple.Lock-Screen-Settings.extension</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line||<pre><code>x-apple.systempreferences:com.apple.Lock-Screen-Settings.extension</code></pre>|

# No antivirus enabled

## Threat


**Dimension : applications / Severity : 4**

*Tags : ISO 27001/2,A.12.2.1-Malware Controls, SOC 2,CC6.8-Malware Protection*

You don't have any antivirus installed (MalwareBytes, Sentinel One, BitDefender...). We recommend you to enable one.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|admin|<pre><code>if ! ( pgrep BDLDaemon &gt;/dev/null &#124;&#124; pgrep RTProtectionDaemon &gt;/dev/null &#124;&#124; sentinelctl version 2&gt;/dev/null &#124; grep -q &quot;SentinelOne&quot; &#124;&#124; ( xprotect status 2&gt;/dev/null &#124; grep -q &quot;launch scans: enabled&quot; &amp;&amp; xprotect status 2&gt;/dev/null &#124; grep -q &quot;background scans: enabled&quot; ) ); then echo &quot;epp_disabled&quot;; fi;</code></pre>|

## Remediation


<pre><code>https://www.malwarebytes.com/</code></pre>
## Rollback


<pre><code>https://www.apple.com/fr/macos/security/</code></pre>
# No password manager installed

## Threat


**Dimension : credentials / Severity : 4**

You don't have any password manager installed. It's recommended to install one.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|admin|<pre><code>([ -d &quot;/Applications/1Password.app&quot; ] &#124;&#124; [ -d &quot;/Applications/LastPass.app&quot; ] &#124;&#124; [ -d &quot;/Applications/KeePassXC.app&quot; ] &#124;&#124; [ -d &quot;/Applications/1Password7.app&quot; ] &#124;&#124; [ -d &quot;$HOME/Applications/Chrome Apps.localized/Google Password Manager.app&quot; ] &#124;&#124; [ -d &quot;/Applications/Bitwarden.app&quot; ]) &gt;/dev/null 2&gt;&amp;1 &#124;&#124; echo &quot;No password manager installed&quot;</code></pre>|

## Remediation


<pre><code>https://en.wikipedia.org/wiki/Password_manager</code></pre>
## Rollback

# System Integrity Protection disabled

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,Ensure System Integrity Protection is enabled*

System Integrity Protection is a great ability of macOS that prevents any software to change system files and components. To some extent it's a 'good enough' antivirus for your Mac. Having it disabled is... unusual and dangerous. It should be enabled by default on your Mac. This content will explain a way to enable it again. Bear with me .. it's somewhat hard to achieve!
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|user|<pre><code>csrutil status &#124; grep disabled</code></pre>|

## Remediation


<pre><code>https://support.apple.com/en-us/HT204899</code></pre>
## Rollback


<pre><code>https://support.apple.com/en-us/HT204899</code></pre>
# Guest account enabled

## Threat


**Dimension : system services / Severity : 2**

*Tags : CIS Benchmark Level 1,Disable Guest account*

Guest account is enabled. This is usually fine but it's not that easy to limit access to your data. You should disable it.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|user|<pre><code>sysadminctl -guestAccount status 2&gt;&amp;1 &#124; grep enabled</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>sysadminctl -guestAccount off</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>sysadminctl -guestAccount on</code></pre>|

# Root user enabled

## Threat


**Dimension : system integrity / Severity : 3**

*Tags : CIS Benchmark Level 1,Disable root account*

A special system user has been configured on your computer. This is unusual and should be disabled immediately.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|user|<pre><code>dscl . -read /Users/root Password &#124; grep &#x27;\*\*&#x27;</code></pre>|

## Remediation


<pre><code>https://support.apple.com/HT204012</code></pre>
## Rollback


<pre><code>https://support.apple.com/HT204012</code></pre>
# Unprotected system changes

## Threat


**Dimension : system integrity / Severity : 3**

*Tags : CIS Benchmark Level 1,Enable system wide preferences*

Your computer system settings can be modified by any users. You should restrict it.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|user|<pre><code>security authorizationdb read system.preferences 2&gt; /dev/null &#124; grep -A1 shared &#124; grep true</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>security authorizationdb read system.preferences &gt; /tmp/system.preferences.plist; /usr/libexec/PlistBuddy -c &quot;Set :shared false&quot; /tmp/system.preferences.plist; security authorizationdb write system.preferences &lt; /tmp/system.preferences.plist</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>security authorizationdb read system.preferences &gt; /tmp/system.preferences.plist; /usr/libexec/PlistBuddy -c &quot;Set :shared true&quot; /tmp/system.preferences.plist; security authorizationdb write system.preferences &lt; /tmp/system.preferences.plist</code></pre>|

# Potentially compromised email address

## Threat


**Dimension : credentials / Severity : 1**

*Tags : Personal Posture*

Check if your email address might have recently appeared in a data breach.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|user|<pre><code>pwned -i 365</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line||<pre><code>digitalidentity_manager</code></pre>|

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
|macOS 12|Command line|user|<pre><code>lanscan</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line||<pre><code>network_manager</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line||<pre><code>network_manager</code></pre>|

# Unverified or anomalous traffic

## Threat


**Dimension : network / Severity : 1**

*Tags : Personal Posture*

The egress network traffic is not verified or contains anomalous traffic.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|user|<pre><code>egresscan</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line||<pre><code>session_manager</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line||<pre><code>session_manager</code></pre>|

# Your OS is not up to date

## Threat


**Dimension : system integrity / Severity : 2**

*Tags : CIS Benchmark Level 1,Enable Software Update*

Your operating system is not up to date, please proceed to upgrade to get the latest security patches.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|globalpreferences|<pre><code>defaults read /Library/Preferences/com.apple.SoftwareUpdate.plist &#124; grep macOS</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line||<pre><code>x-apple.systempreferences:com.apple.preferences.softwareupdate</code></pre>|

## Rollback


<pre><code>https://www.macworld.com/article/673171/how-to-install-older-versions-of-macos-or-os-x.html</code></pre>
# Chrome browser not up to date

## Threat


**Dimension : applications / Severity : 3**

Your Google Chrome browser is not up to date. Running the latest version ensures you have the latest security features and performance improvements.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|user|<pre><code>defaults read /Applications/Google\ Chrome.app/Contents/Info.plist CFBundleShortVersionString &amp;&gt;/dev/null &amp;&amp; { local_version=$(defaults read /Applications/Google\ Chrome.app/Contents/Info.plist CFBundleShortVersionString); latest_version=$(curl -s &quot;https://formulae.brew.sh/api/cask/google-chrome.json&quot; &#124; sed -n &#x27;s/.*\&quot;version\&quot;: \&quot;\([^\&quot;]*\)\&quot;.*/\1/p&#x27;); if [ &quot;$(printf &#x27;%s
%s
&#x27; &quot;$local_version&quot; &quot;$latest_version&quot; &#124; sort -V &#124; tail -n1)&quot; = &quot;$latest_version&quot; ] &amp;&amp; [ &quot;$local_version&quot; != &quot;$latest_version&quot; ]; then echo &quot;Chrome is not up to date (Installed: $local_version, Latest: $latest_version)&quot;; fi; }</code></pre>|

## Remediation


<pre><code>https://support.google.com/chrome/answer/95414</code></pre>
## Rollback


<pre><code>https://support.google.com/chrome/a/answer/6350036</code></pre>
# Business rule not respected

## Threat


**Dimension : applications / Severity : 1**

One or more business rules are not respected. Please check the command output for more details. To enable business rules, set the EDAMAME_BUSINESS_RULES_CMD environment variable. See: https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|user|<pre><code>business_rules</code></pre>|

## Remediation


<pre><code>Refer to the business rules documentation for more details.</code></pre>
## Rollback


<pre><code>Refer to the business rules documentation for more details.</code></pre>
# CLI not restricted for standard users

## Threat


**Dimension : system integrity / Severity : 3**

*Tags : Personal Posture*

Command-line interface (CLI) access is not restricted for standard users. Non-administrator users can access interactive shell environments, which may allow unauthorized system modifications or circumvention of security policies.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|admin|<pre><code>grep -q &quot;BEGIN RESTRICT_ZSH_NONADMINS&quot; /etc/zshrc &#124;&#124; echo CLI not restricted</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>grep -q &quot;BEGIN RESTRICT_ZSH_NONADMINS&quot; /etc/zshrc &#124;&#124; cat &lt;&lt;&#x27;EOF&#x27; &gt;&gt; /etc/zshrc
# BEGIN RESTRICT_ZSH_NONADMINS
## Prevent non-admin users from using interactive zsh shells
if [[ -t 1 ]]; then
  if ! id -Gn &#124; grep -qw admin; then
    echo &quot;&quot;
    echo &quot;Command-line access is restricted by your administrator.&quot;
    osascript -e &quot;display alert \&quot;Access Restricted\&quot; message \&quot;Command-line tools are blocked for standard users.\&quot; buttons {\&quot;OK\&quot;}&quot; 2&gt;/dev/null &#124;&#124; true
    exit 1
  fi
fi
# END RESTRICT_ZSH_NONADMINS
EOF</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Command line|system|<pre><code>python3 - &lt;&lt;&#x27;PY&#x27;
skip = False
lines = []
with open(&quot;/etc/zshrc&quot;) as src:
    for line in src:
        if &quot;BEGIN RESTRICT_ZSH_NONADMINS&quot; in line:
            skip = True
            continue
        if &quot;END RESTRICT_ZSH_NONADMINS&quot; in line:
            skip = False
            continue
        if not skip:
            lines.append(line)
with open(&quot;/etc/zshrc&quot;, &quot;w&quot;) as dst:
    dst.writelines(lines)
print(&quot;[OK] zsh block removed&quot;)
PY
</code></pre>|
