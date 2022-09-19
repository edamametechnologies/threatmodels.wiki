
macOS Threat Model (EN)
=======================

Contents
========

* [Edamame helper inactive](#edamame-helper-inactive)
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
* [Response to ping enabled](#response-to-ping-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Screen lock disabled](#screen-lock-disabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [No antivirus installed](#no-antivirus-installed)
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

# Edamame helper inactive

## Threat


Edamame's Helper software is not running or requires an update. It's required for maximum Security Score analysis.

**Dimension : system services**
## Implementation


Command line ( elevation admin ) : ps -ef | grep edamame_helper | grep -v grep > /dev/null || echo nohelper
## Remediation


Command line ( elevation user ) : https://edamametechnologies.sharepoint.com/:u:/s/Edamame/EeIiEYDymUtGty6lzLalsq0Bjq2Xkf0SFA5peD7ijrSfww?e=L2hn5R
## Rollback


Command line ( elevation system ) : /Library/Application\ Support/Edamame/Edamame-Helper/uninstall.sh
# MDM profiles installed

## Threat


You have one or more Mobile Device Management (MDM) profiles installed on your computer. This means that your computer is or can be remotely administered by a 3rd party. If this is your personal computer, this is a grave threat and the profiles should be removed.

**Dimension : system integrity**
## Implementation


Command line ( elevation system ) : profiles list | grep profileIdentifier
## Remediation


Command line ( elevation system ) : profiles remove -all
## Rollback


https://en.wikipedia.org/wiki/Mobile_device_management
# JAMF remote administration enabled

## Threat


Your computer is or can be remotely administered by a 3rd party using the JAMF MDM framework. If this is your personal computer, this is a grave threat and JAMF should be removed.

**Dimension : system integrity**
## Implementation


Command line ( elevation admin ) : pgrep jamf
## Remediation


Command line ( elevation system ) : jamf removeFramework
## Rollback


https://www.jamf.com/en
# Wake On LAN enabled

## Threat


Wake on LAN is a feature that can wake up your computer automatically when something is attempting to connect to it. This is not something you need in most cases and it can allow an attacker to connect to your computer at any time.

**Dimension : network**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_wake_network_access_disable*
## Implementation


Command line ( elevation system ) : systemsetup getwakeonnetworkaccess | grep -v Off
## Remediation


Command line ( elevation system ) : systemsetup -setwakeonnetworkaccess off
## Rollback


Command line ( elevation system ) : systemsetup -setwakeonnetworkaccess on
# Manual Appstore updates

## Threat


Applications are constantly updated to fix potential security issues. It's your best interest to get updates as soon as you can through automatic updates.

**Dimension : applications**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_software_update_app_update_enforce*
## Implementation


Command line ( elevation admin ) : defaults read /Library/Preferences/com.apple.commerce.plist AutoUpdate 2>&1 | grep -v 1
## Remediation


Command line ( elevation system ) : defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool true
## Rollback


Command line ( elevation system ) : defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool false
# Local firewall disabled

## Threat


Your local firewall is disabled. This is fine in a trusted environment but dangerous if you happened to connect to public networks. You should turn it on by default.

**Dimension : network**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_firewall_enable*
## Implementation


Command line ( elevation admin ) : defaults read /Library/Preferences/com.apple.alf globalstate | grep 0
## Remediation


Command line ( elevation system ) : defaults write /Library/Preferences/com.apple.alf globalstate -int 2
## Rollback


Command line ( elevation system ) : defaults write /Library/Preferences/com.apple.alf globalstate -int 0
# Automatic login enabled

## Threat


Automatic login could appear as very handy but in fact it's a major security threat: it allows anyone to access your data without knowing your password.

**Dimension : credentials**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_automatic_login_disable*
## Implementation


Command line ( elevation user ) : defaults read /Library/Preferences/com.apple.loginwindow | grep autoLoginUser
## Remediation


Command line ( elevation system ) : defaults delete /Library/Preferences/com.apple.loginwindow autoLoginUser
## Rollback


https://www.youtube.com/watch?v=G89On8uvQuQ
# Remote login enabled

## Threat


Remote login is enabled. This is not necessary unless your are an IT professional. This is unusual and dangerous for most users.

**Dimension : system integrity**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_ssh_disable*
## Implementation


Command line ( elevation system ) : systemsetup -getremotelogin | grep On
## Remediation


Command line ( elevation fulldisk ) : echo yes | systemsetup -setremotelogin off
## Rollback


Command line ( elevation fulldisk ) : systemsetup -setremotelogin on
# Remote desktop enabled

## Threat


Remote desktop is enabled. This is not necessary unless your are an IT professional. This is unusual and dangerous for most users.

**Dimension : system integrity**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_remote_management_disable*
## Implementation


Command line ( elevation admin ) : pgrep ARDAgent
## Remediation


Command line ( elevation system ) : /System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -deactivate -configure -access -off
## Rollback


Command line ( elevation system ) : /System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -restart -agent
# File sharing enabled

## Threat


File sharing is enabled. While this could be intentional we strongly recommend to turn it off. It's not that easy to configure and can expose your data to unwanted people.

**Dimension : system services**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_smbd_disable*
## Implementation


Command line ( elevation admin ) : pgrep smbd
## Remediation


Command line ( elevation system ) : launchctl unload -w /System/Library/LaunchDaemons/com.apple.smbd.plist
## Rollback


Command line ( elevation system ) : launchctl load -w /System/Library/LaunchDaemons/com.apple.smbd.plist; defaults write /Library/Preferences/SystemConfiguration/com.apple.smb.server.plist EnabledServices -array disk
# Remote events enabled

## Threat


Remote events are enabled. While this could be intentional we strongly recommend to turn it off. It's unnecessary for most users and has been a target for exploit in the recent past.

**Dimension : system integrity**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_rae_disable*
## Implementation


Command line ( elevation system ) : launchctl print-disabled system | grep com.apple.AEServer | grep false
## Remediation


Command line ( elevation fulldisk ) : systemsetup -setremoteappleevents off
## Rollback


Command line ( elevation fulldisk ) : systemsetup -setremoteappleevents on
# Corporate disk recovery key

## Threat


It seems your computer hard disk has been encrypted by your employer. It means that they could potentially decrypt it if you give the computer back to them. You should suppress that possibility.

**Dimension : system integrity**
## Implementation


Command line ( elevation system ) : fdesetup hasinstitutionalrecoverykey | grep true
## Remediation


https://derflounder.wordpress.com/2019/07/03/managing-macos-mojaves-filevault-2-with-fdesetup/
## Rollback


https://derflounder.wordpress.com/2019/07/03/managing-macos-mojaves-filevault-2-with-fdesetup/
# Disk encryption disabled

## Threat


Your main storage is not encrypted. While there is a little performance impact by enabling it, we really urge you to set it up. Without that anyone physically accessing your computer can access your data.

**Dimension : system services**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_filevault_enforce*
## Implementation


Command line ( elevation admin ) : fdesetup isactive | grep false
## Remediation


https://www.youtube.com/watch?v=ETgLlx3Npqg
## Rollback


https://www.youtube.com/watch?v=ETgLlx3Npqg
# Unsigned applications allowed

## Threat


Your computer has been setup to allow unsigned applications to run. This is unusual and dangerous. You should turn this off.

**Dimension : applications**

*Tags : CIS Benchmark Level 1, macos_security/os_gatekeeper_enable*
## Implementation


Command line ( elevation admin ) : spctl --status | grep disabled
## Remediation


Command line ( elevation system ) : spctl --global-enable
## Rollback


Command line ( elevation system ) : spctl --global-disable
# Manual system updates

## Threat


System updates are manual. Your really should turn on automatic system updates to get the latest security fixes for your computer.

**Dimension : system integrity**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_install_macos_updates_enforce, macos_security/sysprefs_software_update_download_enforce*
## Implementation


Command line ( elevation admin ) : defaults read /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates 2>&1 | grep -v 1
## Remediation


Command line ( elevation system ) : defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool true; softwareupdate --schedule on
## Rollback


Command line ( elevation system ) : defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool false; softwareupdate --schedule off
# Response to ping enabled

## Threat


Your computer will respond if anything on the network is trying to check its presence. This can be very bad and allow anyone to check your presence and possibly attack your computer.

**Dimension : network**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_firewall_stealth_mode_enable*
## Implementation


Command line ( elevation admin ) : /usr/libexec/ApplicationFirewall/socketfilterfw --getstealthmode | grep disabled
## Remediation


Command line ( elevation system ) : /usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode on
## Rollback


Command line ( elevation system ) : /usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode off
# Screen lock disabled

## Threat


Your computer doesn't have a screensaver enabled with a password. It leaves it open for phsyical access by anyone. This is very dangerous!

**Dimension : credentials**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_screensaver_ask_for_password_delay_enforce*
## Implementation


Command line ( elevation user ) : sysadminctl -screenLock status 2>&1 | grep off
## Remediation


https://www.youtube.com/watch?v=C6of13nZTpM
## Rollback


https://www.youtube.com/watch?v=C6of13nZTpM
# No antivirus installed

## Threat


You don't have any antivirus installed. We recommend you to install one.

**Dimension : applications**
## Implementation


Command line ( elevation admin ) : pgrep RTProtectionDaemon >/dev/null || echo noepp
## Remediation


https://www.malwarebytes.com/
## Rollback


https://support.malwarebytes.com/hc/en-us/articles/360039023473-Uninstall-and-reinstall-Malwarebytes-using-the-Malwarebytes-Support-Tool
# System Integrity Protection disabled

## Threat


System Integrity Protection is a great ability of macOS that prevents any software to change system files and components. To some extent it's a "good enough" antivirus for your Mac. Having it disabled is... unusual and dangerous. It should be enabled by default on your Mac. This content will explain a way to enable it again. Bear with me .. it's somewhat hard to achieve!

**Dimension : system integrity**

*Tags : CIS Benchmark Level 1, macos_security/os_sip_enable*
## Implementation


Command line ( elevation user ) : csrutil status | grep disabled
## Remediation


https://www.youtube.com/watch?v=Fx_1OPFzu88
## Rollback


https://www.youtube.com/watch?v=StAn0ZHiXTc
# Guest account enabled

## Threat


Guest account is enabled. This is usually fine but it's not that easy to limit access to your data. You should disable it.

**Dimension : system services**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_guest_account_disable*
## Implementation


Command line ( elevation user ) : sysadminctl -guestAccount status 2>&1 | grep enabled
## Remediation


Command line ( elevation system ) : sysadminctl -guestAccount off
## Rollback


Command line ( elevation system ) : sysadminctl -guestAccount on
# Root user enabled

## Threat


A special system user has been configured on your computer. This is unusual and should be disabled immediately.

**Dimension : system integrity**
## Implementation


Command line ( elevation user ) : dscl . -read /Users/root Password | grep "\*\*"
## Remediation


https://www.youtube.com/watch?v=Sx8o8C1oqyc
## Rollback


https://www.youtube.com/watch?v=Sx8o8C1oqyc
# Unprotected system changes

## Threat


Your computer system settings can be modified by any users. You should restrict it.

**Dimension : system integrity**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_system_wide_preferences_configure, CCE-91079-4*
## Implementation


Command line ( elevation user ) : security authorizationdb read system.preferences 2> /dev/null | grep -A1 shared | grep true
## Remediation


Command line ( elevation system ) : security authorizationdb read system.preferences > /tmp/system.preferences.plist; /usr/libexec/PlistBuddy -c "Set :shared false" /tmp/system.preferences.plist; security authorizationdb write system.preferences < /tmp/system.preferences.plist
## Rollback


Command line ( elevation system ) : security authorizationdb read system.preferences > /tmp/system.preferences.plist; /usr/libexec/PlistBuddy -c "Set :shared true" /tmp/system.preferences.plist; security authorizationdb write system.preferences < /tmp/system.preferences.plist