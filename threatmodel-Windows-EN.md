
Windows Threat Model (EN)
=========================

Contents
========

* [EDAMAME helper inactive](#edamame-helper-inactive)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Cached logon credentials enabled](#cached-logon-credentials-enabled)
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
* [User Account Control disabled](#user-account-control-disabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Automatic logon enabled](#automatic-logon-enabled)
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
* [Windows Script Host enabled](#windows-script-host-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Remote Desktop Protocol (RDP) enabled](#remote-desktop-protocol-rdp-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Windows Update disabled](#windows-update-disabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Guest account enabled](#guest-account-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Built-in Administrator account enabled](#built-in-administrator-account-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Windows Firewall disabled](#windows-firewall-disabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Remote Registry Service enabled](#remote-registry-service-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [LM and NTLMv1 protocols enabled](#lm-and-ntlmv1-protocols-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Lsass.exe process protection not enabled](#lsassexe-process-protection-not-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [PowerShell execution policy not securely configured](#powershell-execution-policy-not-securely-configured)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Chrome browser not up to date](#chrome-browser-not-up-to-date)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [SMBv1 Protocol Enabled](#smbv1-protocol-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [No sign-in options enabled](#no-sign-in-options-enabled)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Windows Hello is not available](#windows-hello-is-not-available)
	* [Threat](#threat)
	* [Implementation](#implementation)
	* [Remediation](#remediation)
	* [Rollback](#rollback)
* [Screensaver lock is not properly configured](#screensaver-lock-is-not-properly-configured)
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
|Windows 10|Command line|user|<pre><code>helper_check</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>https://github.com/edamametechnologies/edamame_helper/releases/download</code></pre>|

## Rollback


<pre><code>https://github.com/edamametechnologies/edamame_helper</code></pre>
# Cached logon credentials enabled

## Threat


**Dimension : credentials / Severity : 4**

*Tags : CIS Benchmark Level 1,Interactive logon: Number of previous logons to cache*

Cached logon credentials are a security risk as they can be used by attackers to gain access to your system. They are stored on your system and can be retrieved by attackers who gain access to your computer or network. We recommend disabling cached logon credentials to increase the security of your system.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>if(((Get-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\CredUI&#x27; -Name &#x27;DisablePasswordCaching&#x27; -ErrorAction SilentlyContinue).DisablePasswordCaching) -ne 1) { &#x27;Password caching is not disabled&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\CredUI /v DisablePasswordCaching /t REG_DWORD /d 1 /f</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\CredUI /v DisablePasswordCaching /t REG_DWORD /d 0 /f</code></pre>|

# No antivirus enabled

## Threat


**Dimension : applications / Severity : 5**

*Tags : CIS Benchmark Level 1,Configure Microsoft Defender Antivirus, ISO 27001/2,A.12.2.1-Malware Controls, SOC 2,CC6.8-Malware Protection*

You don't have any antivirus installed (Windows Defender, Sentinel One...). We recommend you to enable one.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>Function Get-AVStatus { [cmdletbinding()] Param() Process { $AV = Get-CimInstance -Namespace &#x27;root/SecurityCenter2&#x27; -ClassName &#x27;AntivirusProduct&#x27;; $enabledAVs = $AV &#124; Where-Object { $productState = &#x27;0x{0:x}&#x27; -f $_.ProductState; $enabled = $productState.Substring(3, 2) -match &#x27;10&#124;11&#x27;; return $enabled }; if (-not $enabledAVs) { Write-Output &#x27;epp_disabled&#x27; } } }; Get-AVStatus</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>ms-settings:windowsdefender</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>ms-settings:windowsdefender</code></pre>|

# No password manager installed

## Threat


**Dimension : credentials / Severity : 4**

You don't have any password manager installed. It's recommended to install one.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|admin|<pre><code>$installed = @(Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*, HKLM:\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* -ErrorAction SilentlyContinue &#124; Where-Object { $_.DisplayName -match &#x27;1Password&#124;LastPass&#124;KeePass&#124;Bitwarden&#124;Dashlane&#x27; }).Count; if ($installed -eq 0) { Write-Output &#x27;No password manager installed&#x27; }</code></pre>|

## Remediation


<pre><code>https://en.wikipedia.org/wiki/Password_manager</code></pre>
## Rollback

# Disk encryption disabled

## Threat


**Dimension : system services / Severity : 4**

*Tags : CIS Benchmark Level 1,Configure BitLocker Drive Encryption, ISO 27001/2,A.8.3.1-Media Protection, SOC 2,CC6.7-Data Protection*

Your main storage is not encrypted. While there is a little performance impact by enabling it, we really urge you to set it up. Without that anyone physically accessing your computer can access your data.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|admin|<pre><code>if ((Get-WmiObject -Class Win32_ComputerSystem).Model -notmatch &#x27;Virtual&#x27;) { if ((Get-BitLockerVolume).ProtectionStatus -eq &#x27;Off&#x27;) { Write-Output &#x27;File system not encrypted&#x27; } }</code></pre>|

## Remediation


<pre><code>https://support.microsoft.com/en-us/windows/turn-on-device-encryption-0c453637-bc88-7d95-5074-dc66c78d6d5b</code></pre>
## Rollback


<pre><code>https://support.microsoft.com/en-us/windows/turn-off-bitlocker-drive-encryption-0026063e-abe0-0e75-12dc-f6239c715f5d</code></pre>
# User Account Control disabled

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,User Account Control: Admin Approval Mode*

User Account Control (UAC) is a security feature in Windows that helps prevent unauthorized changes to your computer. If UAC is disabled, it's easier for malware to make changes to your system without your knowledge. You should enable UAC to protect your system from such attacks.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>if((Get-ItemProperty -Path &#x27;HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System&#x27; -ErrorAction SilentlyContinue).EnableLUA -eq 0) { &#x27;UAC disabled&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System&#x27; -Name EnableLUA -Value 1 -Type DWord</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System&#x27; -Name EnableLUA -Value 0 -Type DWord</code></pre>|

# Automatic logon enabled

## Threat


**Dimension : credentials / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable Automatic Logon*

Automatic logon allows the system to automatically log on a user after booting up. This can be a security risk if the system is not physically secured as anyone can access the system without providing any credentials. It is recommended to disable automatic logon.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>if((Get-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon&#x27; -ErrorAction SilentlyContinue).AutoAdminLogon -eq &#x27;1&#x27;) { &#x27;Automatic logon enabled&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon&#x27; -Name AutoAdminLogon -Value 0</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon&#x27; -Name AutoAdminLogon -Value 1</code></pre>|

# Potentially compromised email address

## Threat


**Dimension : credentials / Severity : 1**

*Tags : Personal Posture*

Check if your email address might have recently appeared in a data breach.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>pwned -i 365</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line||<pre><code>digitalidentity_manager</code></pre>|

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
|Windows 10|Command line|user|<pre><code>lanscan</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line||<pre><code>network_manager</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line||<pre><code>network_manager</code></pre>|

# Unverified or anomalous traffic

## Threat


**Dimension : network / Severity : 1**

*Tags : Personal Posture*

The egress network traffic is not verified or contains anomalous traffic.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>egresscan</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line||<pre><code>session_manager</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line||<pre><code>session_manager</code></pre>|

# Windows Script Host enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable Windows Script Host*

Windows Script Host is a built-in Windows scripting environment that allows running of VBScript, JScript, and other scripting languages. Disabling it can help mitigate some types of malware attacks.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>if((Get-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows Script Host\Settings&#x27; -Name Enabled -ErrorAction SilentlyContinue).Enabled -eq 1) { &#x27;Windows Script Host enabled&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>reg add HKLM\SOFTWARE\Microsoft\&#x27;Windows Script Host&#x27;\Settings /v Enabled /t REG_DWORD /d 0 /f</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>reg add HKLM\SOFTWARE\Microsoft\&#x27;Windows Script Host&#x27;\Settings /v Enabled /t REG_DWORD /d 1 /f</code></pre>|

# Remote Desktop Protocol (RDP) enabled

## Threat


**Dimension : network / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure Remote Desktop Protocol is Configured*

RDP allows users to remotely access and control a Windows computer from another location. While this can be convenient, it also presents a significant security risk if left enabled and unprotected. An attacker could potentially gain access to your computer and compromise your sensitive data or even take control of your system.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>if((Get-ItemProperty -Path &#x27;HKLM:\System\CurrentControlSet\Control\Terminal Server&#x27; -Name fDenyTSConnections -ErrorAction SilentlyContinue).fDenyTSConnections -eq 0) { &#x27;Terminal Services connections allowed&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\System\CurrentControlSet\Control\Terminal Server&#x27; -Name fDenyTSConnections -Value 1</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\System\CurrentControlSet\Control\Terminal Server&#x27; -Name fDenyTSConnections -Value 0</code></pre>|

# Windows Update disabled

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,Configure Automatic Updates*

Disabling Windows Update prevents critical security patches and updates from being installed on your system, leaving your system vulnerable to known exploits and threats. It is highly recommended that you enable Windows Update to ensure your system is up to date with the latest security patches.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>$registryPath = &#x27;HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU&#x27;; $noAutoUpdate = (Get-ItemProperty -Path $registryPath -Name NoAutoUpdate -ErrorAction SilentlyContinue).NoAutoUpdate; $useWUServer = (Get-ItemProperty -Path $registryPath -Name UseWUServer -ErrorAction SilentlyContinue).UseWUServer; Write-Output ($(if ($noAutoUpdate -eq 0 -or $useWUServer -eq 1) { &#x27;&#x27; } else { $messages = @(); if ($noAutoUpdate -ne 0) {$messages += &#x27;NoAutoUpdate is set.&#x27;}; if ($useWUServer -ne 1) {$messages += &#x27;Updates are not managed through GPO.&#x27;}; $messages -join &#x27; &#x27; }))</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU /v NoAutoUpdate /t REG_DWORD /d 0 /f</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU /v NoAutoUpdate /t REG_DWORD /d 1 /f</code></pre>|

# Guest account enabled

## Threat


**Dimension : credentials / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure Guest account status is disabled*

The Guest account is a default account in Windows, which allows users to access the system with limited privileges. It's recommended to disable this account to prevent unauthorized access to your system and data.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>$guestAccount = Get-LocalUser &#124; Where-Object {$_.SID -like &#x27;*-501&#x27;}; if ($guestAccount.Enabled) {&#x27;Guest account is active&#x27;} else {&#x27;&#x27;}</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>$guestAccount = Get-LocalUser &#124; Where-Object {$_.SID -like &#x27;*-501&#x27;}; if ($guestAccount.Enabled) {Disable-LocalUser -Name $guestAccount.Name}</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>$guestAccount = Get-LocalUser &#124; Where-Object {$_.SID -like &#x27;*-501&#x27;}; if (-not $guestAccount.Enabled) {Enable-LocalUser -Name $guestAccount.Name}</code></pre>|

# Built-in Administrator account enabled

## Threat


**Dimension : credentials / Severity : 5**

*Tags : CIS Benchmark Level 1,Built-in Administrator account status*

The Built-in Administrator account is a powerful account that has full access to the system. Having this account enabled is a security risk as it is a common target for attackers. It should be disabled unless it is absolutely necessary to enable it.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>$adminAccount = Get-LocalUser &#124; Where-Object {$_.SID -like &#x27;*-500&#x27;}; if ($adminAccount.Enabled) {&#x27;Built-in Administrator account enabled&#x27;} else {&#x27;&#x27;}</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>$adminAccount = Get-LocalUser &#124; Where-Object {$_.SID -like &#x27;*-500&#x27;}; if ($adminAccount.Enabled) {Disable-LocalUser -Name $adminAccount.Name}</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>$adminAccount = Get-LocalUser &#124; Where-Object {$_.SID -like &#x27;*-500&#x27;}; if (-not $adminAccount.Enabled) {Enable-LocalUser -Name $adminAccount.Name}</code></pre>|

# Windows Firewall disabled

## Threat


**Dimension : network / Severity : 5**

*Tags : CIS Benchmark Level 1,Ensure Windows Firewall is Enabled*

Windows Firewall is a built-in feature of Windows that helps to protect your computer from unauthorized access. When it's disabled, your computer is vulnerable to attacks from the network. We recommend that you enable it.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>if((Get-NetFirewallProfile -All &#124; Where-Object { $_.Enabled -eq &#x27;False&#x27; })) { &#x27;One or more firewall profiles are disabled&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False</code></pre>|

# Remote Registry Service enabled

## Threat


**Dimension : system services / Severity : 3**

*Tags : CIS Benchmark Level 1,Ensure Remote Registry Service is disabled*

The Remote Registry Service allows remote access to the Windows Registry. This can be a security risk if not properly secured.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>if((Get-Service -Name RemoteRegistry).Status -eq &#x27;Running&#x27;) { &#x27;RemoteRegistry service is running&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>(sc.exe config RemoteRegistry start= disabled) -and (sc.exe stop RemoteRegistry)</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>(sc.exe config RemoteRegistry start= auto) -and (sc.exe start RemoteRegistry)</code></pre>|

# LM and NTLMv1 protocols enabled

## Threat


**Dimension : credentials / Severity : 5**

*Tags : CIS Benchmark Level 1,Network security: LAN Manager authentication level*

The LM and NTLMv1 protocols are outdated and insecure authentication protocols. They should be disabled to prevent potential security threats. Leaving these protocols enabled can allow attackers to potentially crack passwords and gain unauthorized access to sensitive information.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 0|Command line|user|<pre><code>if(((Get-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA&#x27; -ErrorAction SilentlyContinue).LMCompatibilityLevel -lt 5) -or ((Get-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0&#x27; -ErrorAction SilentlyContinue).NtlmMinClientSec -lt 537395200) -or ((Get-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0&#x27; -ErrorAction SilentlyContinue).NtlmMinServerSec -lt 537395200)) { &#x27;Weak NTLM settings&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 0|Command line|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA&#x27; -Name &#x27;LMCompatibilityLevel&#x27; -Value &#x27;5&#x27; -Type DWord; Set-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0&#x27; -Name &#x27;NtlmMinClientSec&#x27; -Value &#x27;537395200&#x27; -Type DWord; Set-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0&#x27; -Name &#x27;NtlmMinServerSec&#x27; -Value &#x27;537395200&#x27; -Type DWord</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 0|Command line|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA&#x27; -Name &#x27;LmCompatibilityLevel&#x27; -Value &#x27;1&#x27; -Type DWord; Set-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0&#x27; -Name &#x27;NtlmMinClientSec&#x27; -Value &#x27;262144&#x27; -Type DWord; Set-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0&#x27; -Name &#x27;NtlmMinServerSec&#x27; -Value &#x27;537395200&#x27; -Type DWord</code></pre>|

# Lsass.exe process protection not enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure LSASS is configured to run as a Protected Process*

Lsass.exe is a critical system process that handles user authentication. It contains sensitive information such as passwords and security tokens. If this process is compromised, it could lead to a security breach. Enabling Lsass.exe process protection helps prevent attacks against this process. This content will show you how to enable Lsass.exe process protection.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>if((Get-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\Lsa&#x27; -Name &#x27;RunAsPPL&#x27; -ErrorAction SilentlyContinue).RunAsPPL -eq 0) { &#x27;RunAsPPL is a REG_DWORD with value 0&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>reg add HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v RunAsPPL /t REG_DWORD /d 1 /f</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>reg add HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v RunAsPPL /t REG_DWORD /d 0 /f</code></pre>|

# PowerShell execution policy not securely configured

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure PowerShell Execution Policy is set to RemoteSigned*

PowerShell is a powerful command-line tool that is built into Windows, and is often used by attackers to carry out malicious activities. The execution policy determines which scripts are allowed to run on a Windows system. If the execution policy is set to Unrestricted, it could allow an attacker to run malicious scripts on your system.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>$currentUserPolicy= Get-ExecutionPolicy -Scope CurrentUser; if($currentUserPolicy -eq &#x27;Unrestricted&#x27;) { &#x27;Execution Policy is unrestricted&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|restart|<pre><code>Set-ExecutionPolicy -ExecutionPolicy Default -Scope CurrentUser -Force</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|restart|<pre><code>Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser -Force</code></pre>|

# Chrome browser not up to date

## Threat


**Dimension : applications / Severity : 3**

Your Google Chrome browser is not up to date. Running the latest version ensures you have the latest security features and performance improvements.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>$path = &#x27;HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\Google Chrome&#x27;; if (Test-Path $path) { $local_version = (Get-ItemProperty -Path $path).DisplayVersion; $web_content = Invoke-WebRequest -UseBasicParsing &#x27;https://chromiumdash.appspot.com/fetch_releases?channel=Stable&amp;platform=Windows&amp;num=1&#x27;; $latest_version = ($web_content.Content &#124; ConvertFrom-Json)[0].version; if ([version]$latest_version -le [version]$local_version) { Write-Output &#x27;&#x27; } else { Write-Output &#x27;Chrome is not up to date (Installed: $local_version, Latest: $latest_version)&#x27;; } } else { Write-Output &#x27;&#x27; }</code></pre>|

## Remediation


<pre><code>https://support.google.com/chrome/answer/95414?hl=en</code></pre>
## Rollback


<pre><code>https://support.google.com/chrome/a/answer/6350036?hl=en</code></pre>
# SMBv1 Protocol Enabled

## Threat


**Dimension : network / Severity : 5**

*Tags : CIS Benchmark Level 1,Ensure SMBv1 protocol is disabled*

The SMBv1 protocol is enabled on your system. This protocol is outdated and has known vulnerabilities that can allow attackers to take over your system. It should be disabled to improve your system's security.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>if((Get-SmbServerConfiguration).EnableSMB1Protocol -eq $true) { &#x27;SMBv1 enabled&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|restart|<pre><code>Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -norestart</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|restart|<pre><code>Enable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -norestart</code></pre>|

# No sign-in options enabled

## Threat


**Dimension : credentials / Severity : 5**

Your system currently does not have any sign-in options enabled. It is important to enable sign-in options like passwords, PIN, or Windows Hello to ensure your device is securely protected.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>$lastLoggedOnProvider = (Get-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\LogonUI&#x27; -Name &#x27;LastLoggedOnProvider&#x27; -ErrorAction SilentlyContinue).LastLoggedOnProvider; if ($null -eq $lastLoggedOnProvider) { &#x27;Registry entry not present&#x27; } elseif ($lastLoggedOnProvider -like &#x27;*NgcPin*&#x27;) { $pinLength = (Get-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Policies\Microsoft\PassportForWork\PINComplexity&#x27; -Name &#x27;MinimumPINLength&#x27; -ErrorAction SilentlyContinue).MinimumPINLength; if ($pinLength -lt 6) { &#x27;Windows Hello PIN does not meet the minimum length requirement.&#x27; } else { &#x27;&#x27; } } else { &#x27;&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line||<pre><code>ms-settings:signinoptions</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line||<pre><code>ms-settings:signinoptions</code></pre>|

# Windows Hello is not available

## Threat


**Dimension : credentials / Severity : 5**

Windows Hello, a crucial security feature, is not available on your system. Enabling it provides advanced security mechanisms such as PIN and biometric authentication.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>if (Test-Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Ngc\Status&#x27;) { &#x27;&#x27; } else { &#x27;Windows Hello is not available.&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>ms-settings:signinoptions</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>ms-settings:signinoptions</code></pre>|

# Screensaver lock is not properly configured

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Machine inactivity limit, ISO 27001/2,A.11.2.8-Unattended User Equipment, SOC 2,CC6.1-Logical Access*

The screensaver lock settings are not properly configured. Ensuring a secure and active screensaver with a reasonable timeout enhances the physical security of your system.
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>$screensaverTimeout = (Get-ItemProperty -Path &#x27;HKCU:\Control Panel\Desktop&#x27; -Name &#x27;ScreenSaveTimeOut&#x27; -ErrorAction SilentlyContinue).ScreenSaveTimeOut; $screensaverActive = (Get-ItemProperty -Path &#x27;HKCU:\Control Panel\Desktop&#x27; -Name &#x27;ScreenSaveActive&#x27; -ErrorAction SilentlyContinue).ScreenSaveActive; $secureScreensaver = (Get-ItemProperty -Path &#x27;HKCU:\Control Panel\Desktop&#x27; -Name &#x27;ScreenSaverIsSecure&#x27; -ErrorAction SilentlyContinue).ScreenSaverIsSecure; if ($screensaverActive -eq &#x27;1&#x27; -and $secureScreensaver -eq &#x27;1&#x27; -and $screensaverTimeout -le 600) { &#x27;&#x27; } else { &#x27;Screensaver lock is not properly configured.&#x27; }</code></pre>|

## Remediation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|system|<pre><code>Set-ItemProperty -Path &#x27;HKCU:\Control Panel\Desktop&#x27; -Name &#x27;ScreenSaveTimeOut&#x27; -Value 600; Set-ItemProperty -Path &#x27;HKCU:\Control Panel\Desktop&#x27; -Name &#x27;ScreenSaveActive&#x27; -Value 1; Set-ItemProperty -Path &#x27;HKCU:\Control Panel\Desktop&#x27; -Name &#x27;ScreenSaverIsSecure&#x27; -Value 1</code></pre>|

## Rollback
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line||<pre><code>ms-settings:lockscreen</code></pre>|

# Business rule not respected

## Threat


**Dimension : applications / Severity : 1**

One or more business rules are not respected. Please check the command output for more details. To enable business rules, set the EDAMAME_BUSINESS_RULES_CMD environment variable. See: https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules
## Implementation
  

|Tested for|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Command line|user|<pre><code>business_rules</code></pre>|

## Remediation


<pre><code>Refer to the business rules documentation for more details.</code></pre>
## Rollback


<pre><code>Refer to the business rules documentation for more details.</code></pre>