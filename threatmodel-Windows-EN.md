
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
|Windows 10|Command line|user|
  


**Script**
```sh
helper_check
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
https://github.com/edamametechnologies/edamame_helper/releases/download
```
  

## Rollback


```sh
https://github.com/edamametechnologies/edamame_helper
```
# Cached logon credentials enabled

## Threat


**Dimension : credentials / Severity : 4**

*Tags : CIS Benchmark Level 1,Interactive logon: Number of previous logons to cache*

Cached logon credentials are a security risk as they can be used by attackers to gain access to your system. They are stored on your system and can be retrieved by attackers who gain access to your computer or network. We recommend disabling cached logon credentials to increase the security of your system.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if(((Get-ItemProperty -Path ''HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\CredUI'' -Name ''DisablePasswordCaching'' -ErrorAction SilentlyContinue).DisablePasswordCaching) -ne 1) { ''Password caching is not disabled'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\CredUI /v DisablePasswordCaching /t REG_DWORD /d 1 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\CredUI /v DisablePasswordCaching /t REG_DWORD /d 0 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# No antivirus enabled

## Threat


**Dimension : applications / Severity : 5**

*Tags : CIS Benchmark Level 1,Configure Microsoft Defender Antivirus, ISO 27001/2,A.12.2.1-Malware Controls, SOC 2,CC6.8-Malware Protection*

You don't have any antivirus installed (Windows Defender, Sentinel One...). We recommend you to enable one.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('Function Get-AVStatus {', '  [CmdletBinding()]', '  Param()', '  Process {', '    # 1) Primary: Windows Security Center (workstations; some Server SKUs do not populate this)', '    $enabledAVs = @()', '    try {', '      $av = Get-CimInstance -Namespace ''root/SecurityCenter2'' -ClassName ''AntivirusProduct'' -ErrorAction Stop', '      foreach ($p in $av) {', '        $productStateHex = (''0x{0:x}'' -f $p.ProductState)', '        # Your logic: "enabled" when the 3rd byte is 0x10 or 0x11', '        if ($productStateHex.Length -ge 5) {', '          $enabled = $productStateHex.Substring(3,2) -match ''10|11''', '          if ($enabled) { $enabledAVs += $p }', '        }', '      }', '    } catch {', '      # SecurityCenter2 may not exist (e.g., some Server editions) - rely on fallbacks below', '    }', '', '    if ($enabledAVs) { return }  # at least one AV registered as enabled', '', '    # 2) Defender explicit health (if present)', '    $defenderOn = $false', '    try {', '      $mp = Get-MpComputerStatus -ErrorAction Stop', '      if ($mp.RealTimeProtectionEnabled -and $mp.AntiSpywareEnabled -and $mp.AntivirusEnabled) { $defenderOn = $true }', '    } catch { }', '    if ($defenderOn) { return }', '', '    # 3) EDR/EPP fallbacks: services/processes/known install dirs', '    $svcNames = @(', '      # Microsoft Defender AV/XDR', '      ''WinDefend''                                  # MsMpEng.exe service backend', '      # SentinelOne', '      ''SentinelAgent''', '      # CrowdStrike', '      ''CSFalconService''', '      # Sophos', '      ''SEDService'',''SSPService''', '      # Symantec Endpoint Protection', '      ''SepMasterService'',''sepWscSvc''', '      # Trend Micro Apex One', '      ''TMBMSRV'',''TmPfw'',''ntrtscan''', '      # Palo Alto Cortex XDR / Traps (old/new)', '      ''cyserver'',''CyveraService''', '      # Cylance / BlackBerry Protect', '      ''CylanceSvc''', '      # ESET', '      ''ekrn''', '      # Trellix / McAfee Endpoint Security platform bits', '      ''mfemms'',''mfevtps'',''mfefire''', '      # Malwarebytes', '      ''MBAMService''', '      # Bitdefender (service object name sometimes bdservicehost)', '      ''bdservicehost''', '    )', '', '    foreach ($svc in $svcNames) {', '      $s = Get-Service -Name $svc -ErrorAction SilentlyContinue', '      if ($s -and $s.Status -eq ''Running'') { return }', '    }', '', '    # Also consider key processes when service name varies by version', '    $procNames = @(''MsMpEng'',''SentinelAgent'',''CSFalconService'',''ekrn'',''MBAMService'',''bdservicehost'',''ntrtscan'')', '    foreach ($pn in $procNames) {', '      if (Get-Process -Name $pn -ErrorAction SilentlyContinue) { return }', '    }', '', '    # Known install directories that strongly indicate an EDR/EPP', '    $edrDirs = @(', '      ''C:\Program Files\Confer'',                                 # VMware Carbon Black Cloud/Defense (RepCLI path)', '      ''C:\Program Files\SentinelOne'',                            # SentinelOne Agent', '      ''C:\Program Files\Palo Alto Networks\Traps'',               # Cortex XDR / Traps', '      ''C:\Windows\System32\drivers\CrowdStrike'',                 # CrowdStrike driver directory', '      ''C:\Program Files\CrowdStrike''                             # some CS installers', '    )', '    foreach ($d in $edrDirs) {', '      if (Test-Path -LiteralPath $d) { return }', '    }', '', '    # If nothing matched, treat as missing EPP', '    Write-Output ''epp_disabled''', '  }', '}', 'Get-AVStatus'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
ms-settings:windowsdefender
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
ms-settings:windowsdefender
```
  

# No password manager installed

## Threat


**Dimension : credentials / Severity : 4**

You don't have any password manager installed. It's recommended to install one.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|admin|
  


**Script**
```sh
$__EDAMAME_LINES = @('# ------------ Settings ------------', '# App name patterns (installed programs and Store apps)', '$pmNameRegex = ''(1Password|Bitwarden|LastPass|Dashlane|Keeper|Enpass|KeePass|KeePassXC|NordPass|RoboForm|Zoho Vault|Proton Pass|Sticky Password|Kaspersky Password Manager)''', '', '# Known Chromium extension IDs (Chrome/Edge/Brave/Vivaldi/Opera based)', '#   Chrome Web Store IDs:', '$chromeIds = @(', '  ''aeblfdkhhhdcdjpifhhbdiojplfjncoa'', # 1Password - Password Manager', '  ''khgocmkkpikpnmmkgmdnfckapcdkgfaf'', # 1Password Beta', '  ''nngceckbapebfimnlniiiahkandclblb'', # Bitwarden (Chrome)', '  ''hdokiejnpimakedhajhdlcegeplioahd'', # LastPass (Chrome)', '  ''fdjamakpfbbddfjaooikfcpapjohcfmg'', # Dashlane (Chrome)', '  ''bfogiafebfohielmmehodmfbbebbbpei'', # Keeper (Chrome)', '  ''igkpcodhieompeloncfnbekccinhapdb'', # Zoho Vault (Chrome)', '  ''eiaeiblijfjekdanodkjadfinkhbfgcd'', # NordPass (Chrome)', '  ''pnlccmojcmeohlpggmfnbbiapkmbliob'', # RoboForm (Chrome)', '  ''oboonakemofpalcgghocfoadofidjkkk'', # KeePassXC-Browser (Chrome)', '  ''kmcfomidfpdkfieipokbalgegidffkal'', # Enpass (Chrome)', '  ''ghmbeldphafepmbegfdlkpapadhbakde''  # Proton Pass (Chrome)', ')', '#   Microsoft Edge Add-ons IDs (where they differ from Chrome):', '$edgeIds = @(', '  ''dppgmdbiimibapkepcbdbmkaabgiofem'', # 1Password (Edge store)', '  ''jbkfoedolllekgbhcbcoahefnbanhhlh'', # Bitwarden (Edge store)', '  ''pdffhmdngciaglkoonimfcmckehcpafo''  # KeePassXC-Browser (Edge store)', ')', '', '# The account''s folders, as the helper passes them; the environment otherwise.', '$userLocalAppData = if ($EdamameUserLocalAppData) { $EdamameUserLocalAppData } else { $env:LOCALAPPDATA }', '$userAppData = if ($EdamameUserAppData) { $EdamameUserAppData } else { $env:APPDATA }', '', '# Browser profile base directories', '$chromiumBases = @(', '  "$userLocalAppData\Google\Chrome\User Data",', '  "$userLocalAppData\Microsoft\Edge\User Data",', '  "$userLocalAppData\BraveSoftware\Brave-Browser\User Data",', '  "$userLocalAppData\Vivaldi\User Data",', '  "$userAppData\Opera Software\Opera Stable"  # Opera keeps profiles under %AppData%', ')', '', '# Name pattern fallback for extension manifests (catches Edge-store IDs not in our hardcoded list)', '$namePatterns = @(''1Password'',''Bitwarden'',''LastPass'',''Dashlane'',''Keeper'',''Enpass'',''NordPass'',''RoboForm'',''Zoho Vault'',''KeePassXC'',''Proton Pass'')', '', '# ------------ Impl ------------', '$found = $false', '', '# 1) Native installs (machine + per-user), 32/64-bit', '# The account''s own installs are in its registry hive, under HKEY_USERS by', '# its SID when the helper passes the account''s name; HKCU otherwise. A hive', '# that is not loaded leaves them unread; so does a name with no SID, which', '# is reported apart: the name passed is not one Windows knows.', '$userUninstall = ''HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*''', '$userHiveRead = $true', '$userSidMissing = $false', 'if ($edamameUser) {', '  $userHiveRead = $false', '  $userSid = $null', '  try {', '    $userSid = (New-Object System.Security.Principal.NTAccount($edamameUser)).Translate([System.Security.Principal.SecurityIdentifier]).Value', '  } catch { }', '  if (-not $userSid) {', '    $userSidMissing = $true', '  } elseif (Test-Path -LiteralPath "Registry::HKEY_USERS\$userSid") {', '    $userUninstall = "Registry::HKEY_USERS\$userSid\Software\Microsoft\Windows\CurrentVersion\Uninstall\*"', '    $userHiveRead = $true', '  }', '}', '$uninstallHives = @(', '  ''HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*'',', '  ''HKLM:\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*''', ')', 'if ($userHiveRead) { $uninstallHives += $userUninstall }', 'foreach ($h in $uninstallHives) {', '  $items = Get-ItemProperty $h -ErrorAction SilentlyContinue |', '           Where-Object { $_.DisplayName -match $pmNameRegex }', '  if ($items) { $found = $true; break }', '}', '', '# 2) Microsoft Store apps (best-effort; may require user context)', 'if (-not $found) {', '  $keywords = @(''1password'',''bitwarden'',''lastpass'',''dashlane'',''keeper'',''enpass'',''nordpass'',''roboform'',''zoho'',''proton pass'',''keepass'',''keepassxc'')', '  foreach ($k in $keywords) {', '    if (Get-AppxPackage -AllUsers "*$k*" -ErrorAction SilentlyContinue) { $found = $true; break }', '  }', '}', '', '# Helper: scan Chromium profiles for known IDs, else scan manifest.json names', 'function Test-ChromiumPM {', '  param([string[]]$Bases, [string[]]$Ids, [string[]]$Names)', '  foreach ($base in $Bases) {', '    if (-not (Test-Path $base)) { continue }', '    foreach ($profile in Get-ChildItem -Path $base -Directory -ErrorAction SilentlyContinue) {', '      $extRoot = Join-Path $profile.FullName ''Extensions''', '      if (-not (Test-Path $extRoot)) { continue }', '', '      # a) direct ID match', '      foreach ($id in $Ids) {', '        if (Test-Path (Join-Path $extRoot $id)) { return $true }', '      }', '', '      # b) manifest "name" fallback (covers Edge add-ons with different IDs)', '      $manifests = Get-ChildItem -Path $extRoot -Recurse -Filter manifest.json -ErrorAction SilentlyContinue -Depth 2', '      foreach ($m in $manifests) {', '        try {', '          $json = Get-Content -Raw -Path $m.FullName | ConvertFrom-Json', '          foreach ($n in $Names) { if ($json.name -match $n) { return $true } }', '        } catch { }', '      }', '    }', '  }', '  return $false', '}', '', '# 3) Chromium-family extensions (Chrome, Edge, Brave, Vivaldi, Opera)', 'if (-not $found) {', '  $allIds = $chromeIds + $edgeIds', '  if (Test-ChromiumPM -Bases $chromiumBases -Ids $allIds -Names $namePatterns) { $found = $true }', '}', '', '# 4) Firefox extensions (parse extensions.json in each profile)', 'if (-not $found) {', '  $ffRoot = Join-Path $userAppData ''Mozilla\Firefox\Profiles''', '  if (Test-Path $ffRoot) {', '    foreach ($p in Get-ChildItem -Path $ffRoot -Directory -ErrorAction SilentlyContinue) {', '      $ej = Join-Path $p.FullName ''extensions.json''', '      if (Test-Path $ej) {', '        try {', '          $data = Get-Content -Raw $ej | ConvertFrom-Json', '          $addons = @()', '          if ($data.addons) { $addons = $data.addons }', '          if ($addons | Where-Object {', '                ($_.defaultLocale.name -match $pmNameRegex) -or', '                ($_.name -match $pmNameRegex) }) { $found = $true; break }', '        } catch { }', '      }', '    }', '  }', '}', '', 'if (-not $found) {', '  # Nothing found is an answer only when the account''s own installs were read.', '  if ($userSidMissing) {', '    [Console]::Error.WriteLine(''Per-user installs unavailable: the account name has no SID'')', '    exit 1', '  }', '  if (-not $userHiveRead) {', '    [Console]::Error.WriteLine(''check could not tell: per-user installs unavailable, no loaded registry hive for the account'')', '    exit 1', '  }', '  Write-Output ''No password manager installed''', '}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation


```sh
https://en.wikipedia.org/wiki/Password_manager
```
## Rollback

# Disk encryption disabled

## Threat


**Dimension : system services / Severity : 4**

*Tags : CIS Benchmark Level 1,Configure BitLocker Drive Encryption, ISO 27001/2,A.8.3.1-Media Protection, SOC 2,CC6.7-Data Protection*

Your main storage is not encrypted. While there is a little performance impact by enabling it, we really urge you to set it up. Without that anyone physically accessing your computer can access your data.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|admin|
  


**Script**
```sh
$__EDAMAME_LINES = @('# Virtual machines and cloud instances are not judged: their storage is', '# encrypted, or not, by the host. The model names the Hyper-V, Azure, VMware,', '# VirtualBox, Parallels, Xen and Google Compute Engine guests; the', '# manufacturer names the guests whose model is an instance type (Amazon EC2)', '# or a chipset (QEMU, KVM).', '$computerSystem = Get-WmiObject -Class Win32_ComputerSystem', '$isVirtual = ($computerSystem.Model -match ''Virtual|VMware|VirtualBox|KVM|HVM domU|Google Compute Engine'') -or ($computerSystem.Manufacturer -match ''^(Amazon EC2|QEMU|Xen|innotek GmbH)$'')', 'if (-not $isVirtual) {', '  # The system volume decides, the main storage: data and removable volumes', '  # do not count. Three sources, in order; the first that answers for that', '  # volume decides. When none answers, the check says so on stderr with a', '  # non-zero exit code.', '  $systemDrive = [IO.Path]::GetPathRoot([Environment]::SystemDirectory).TrimEnd(''\'')', '  $state = $null', '  $unanswered = @()', '', '  # 1) The BitLocker module. Protection off is the answer even with an', '  # error; protection on only without one.', '  $volume = $null', '  $sourceErrors = @()', '  try {', '    $volume = @(Get-BitLockerVolume -MountPoint $systemDrive -ErrorAction SilentlyContinue -ErrorVariable sourceErrors) | Where-Object { $_.MountPoint -eq $systemDrive } | Select-Object -First 1', '  } catch {', '    $sourceErrors = @($_)', '  }', '  if ($volume -and "$($volume.ProtectionStatus)" -eq ''Off'') {', '    $state = ''off''', '  } elseif ($volume -and "$($volume.ProtectionStatus)" -eq ''On'' -and $sourceErrors.Count -eq 0) {', '    $state = ''on''', '  } else {', '    $unanswered += ''BitLocker module: '' + $(if ($sourceErrors.Count -gt 0) { $sourceErrors[0].Exception.Message } elseif ($volume) { "$systemDrive protection status $($volume.ProtectionStatus)" } else { "$systemDrive not listed" })', '  }', '', '  # 2) The BitLocker WMI class, also present for device encryption.', '  # ProtectionStatus 0 is protection off, the module''s Off; 1 is on.', '  if (-not $state) {', '    $volume = $null', '    $sourceError = $null', '    try {', '      $volume = @(Get-CimInstance -Namespace ''root\cimv2\Security\MicrosoftVolumeEncryption'' -ClassName Win32_EncryptableVolume -ErrorAction Stop) | Where-Object { $_.DriveLetter -eq $systemDrive } | Select-Object -First 1', '    } catch {', '      $sourceError = $_.Exception.Message', '    }', '    if ($volume -and $volume.ProtectionStatus -eq 0) {', '      $state = ''off''', '    } elseif ($volume -and $volume.ProtectionStatus -eq 1) {', '      $state = ''on''', '    } else {', '      $unanswered += ''Win32_EncryptableVolume: '' + $(if ($sourceError) { $sourceError } elseif (-not $volume) { "$systemDrive not listed" } elseif ($null -eq $volume.ProtectionStatus) { "$systemDrive protection status not given" } else { "$systemDrive protection status $($volume.ProtectionStatus)" })', '    }', '  }', '', '  # 3) manage-bde from the system directory, read without its words, which', '  # follow the display language. With -protectionaserrorlevel an exit code', '  # of 0 is "protected"; any other code is "not protected" or a failure. The', '  # status of a volume it can read has one value that is a percentage, the', '  # share encrypted: below 100 the volume is not protected. At 100 the', '  # protection is asked again, and stays unread unless that answer is 0.', '  if (-not $state) {', '    $manageBde = Join-Path ([Environment]::SystemDirectory) ''manage-bde.exe''', '    if (-not (Test-Path -LiteralPath $manageBde)) {', '      $unanswered += ''manage-bde: not present''', '    } else {', '      $null = & $manageBde -status $systemDrive -protectionaserrorlevel 2>&1', '      $firstCode = $LASTEXITCODE', '      $percent = $null', '      if ($firstCode -ne 0) {', '        $percentLines = @(& $manageBde -status $systemDrive 2>&1 | ForEach-Object { "$_" } | Where-Object { $_ -match '':\s*[0-9]+([.,][0-9]+)?\s*%\s*$'' })', '        if ($percentLines.Count -eq 1 -and $percentLines[0] -match '':\s*([0-9]+)([.,][0-9]+)?\s*%\s*$'') {', '          $percent = [int]$matches[1]', '        }', '      }', '      if ($firstCode -eq 0) {', '        $state = ''on''', '      } elseif ($null -ne $percent -and $percent -lt 100) {', '        $state = ''off''', '      } elseif ($percent -eq 100) {', '        $null = & $manageBde -status $systemDrive -protectionaserrorlevel 2>&1', '        if ($LASTEXITCODE -eq 0) {', '          $state = ''on''', '        } else {', '          $unanswered += "manage-bde: $systemDrive fully encrypted, protection not confirmed (exit code $LASTEXITCODE)"', '        }', '      } else {', '        $unanswered += "manage-bde: $systemDrive unread (exit code $firstCode)"', '      }', '    }', '  }', '', '  if ($state -eq ''off'') {', '    Write-Output ''File system not encrypted''', '  } elseif (-not $state) {', '    [Console]::Error.WriteLine(''check could not tell: no BitLocker source answered ('' + ($unanswered -join ''; '') + '')'')', '    exit 1', '  }', '}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation


```sh
https://support.microsoft.com/en-us/windows/device-encryption-in-windows-cf7e2b6f-3e70-4882-9532-18633605b7df
```
## Rollback


```sh
https://support.microsoft.com/en-us/windows/bitlocker-drive-encryption-76b92ac9-1040-48d6-9f5f-d14b3c5fa178
```
# User Account Control disabled

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,User Account Control: Admin Approval Mode*

User Account Control (UAC) is a security feature in Windows that helps prevent unauthorized changes to your computer. If UAC is disabled, it's easier for malware to make changes to your system without your knowledge. You should enable UAC to protect your system from such attacks.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-ItemProperty -Path ''HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System'' -ErrorAction SilentlyContinue).EnableLUA -eq 0) { ''UAC disabled'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System'' -Name EnableLUA -Value 1 -Type DWord'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System'' -Name EnableLUA -Value 0 -Type DWord'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Automatic logon enabled

## Threat


**Dimension : credentials / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable Automatic Logon*

Automatic logon allows the system to automatically log on a user after booting up. This can be a security risk if the system is not physically secured as anyone can access the system without providing any credentials. It is recommended to disable automatic logon.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-ItemProperty -Path ''HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon'' -ErrorAction SilentlyContinue).AutoAdminLogon -eq ''1'') { ''Automatic logon enabled'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon'' -Name AutoAdminLogon -Value 0'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon'' -Name AutoAdminLogon -Value 1'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Potentially compromised email address

## Threat


**Dimension : credentials / Severity : 1**

*Tags : Personal Posture*

Check if your email address might have recently appeared in a data breach.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
pwned -i 365
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
lanscan
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
network_manager
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
lanscan_host
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
network_manager
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
egresscan
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
session_manager
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
vulnerabilities
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
security_agent
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
divergence
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
divergence_manager
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
escalated
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
security_agent
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
security_agent
```
  

# Windows Script Host enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Disable Windows Script Host*

Windows Script Host is a built-in Windows scripting environment that allows running of VBScript, JScript, and other scripting languages. Disabling it can help mitigate some types of malware attacks.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-ItemProperty -Path ''HKLM:\SOFTWARE\Microsoft\Windows Script Host\Settings'' -Name Enabled -ErrorAction SilentlyContinue).Enabled -eq 1) { ''Windows Script Host enabled'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SOFTWARE\Microsoft\''Windows Script Host''\Settings /v Enabled /t REG_DWORD /d 0 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SOFTWARE\Microsoft\''Windows Script Host''\Settings /v Enabled /t REG_DWORD /d 1 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Remote Desktop Protocol (RDP) enabled

## Threat


**Dimension : network / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure Remote Desktop Protocol is Configured*

RDP allows users to remotely access and control a Windows computer from another location. While this can be convenient, it also presents a significant security risk if left enabled and unprotected. An attacker could potentially gain access to your computer and compromise your sensitive data or even take control of your system.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-ItemProperty -Path ''HKLM:\System\CurrentControlSet\Control\Terminal Server'' -Name fDenyTSConnections -ErrorAction SilentlyContinue).fDenyTSConnections -eq 0) { ''Terminal Services connections allowed'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\System\CurrentControlSet\Control\Terminal Server'' -Name fDenyTSConnections -Value 1'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\System\CurrentControlSet\Control\Terminal Server'' -Name fDenyTSConnections -Value 0'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Windows Update disabled

## Threat


**Dimension : system integrity / Severity : 5**

*Tags : CIS Benchmark Level 1,Configure Automatic Updates*

Disabling Windows Update prevents critical security patches and updates from being installed on your system, leaving your system vulnerable to known exploits and threats. It is highly recommended that you enable Windows Update to ensure your system is up to date with the latest security patches.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('$registryPath = ''HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU''', '$noAutoUpdate = (Get-ItemProperty -Path $registryPath -Name NoAutoUpdate -ErrorAction SilentlyContinue).NoAutoUpdate', '$useWUServer = (Get-ItemProperty -Path $registryPath -Name UseWUServer -ErrorAction SilentlyContinue).UseWUServer', 'Write-Output ($(if ($noAutoUpdate -eq 0 -or $useWUServer -eq 1) { '''' } else { $messages = @()', 'if ($noAutoUpdate -ne 0) {$messages += ''NoAutoUpdate is set.''}', 'if ($useWUServer -ne 1) {$messages += ''Updates are not managed through GPO.''}', '$messages -join '' '' }))'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU /v NoAutoUpdate /t REG_DWORD /d 0 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU /v NoAutoUpdate /t REG_DWORD /d 1 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Guest account enabled

## Threat


**Dimension : credentials / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure Guest account status is disabled*

The Guest account is a default account in Windows, which allows users to access the system with limited privileges. It's recommended to disable this account to prevent unauthorized access to your system and data.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('$guestAccount = Get-LocalUser | Where-Object {$_.SID -like ''*-501''}', 'if ($guestAccount.Enabled) {''Guest account is active''} else {''''}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('$guestAccount = Get-LocalUser | Where-Object {$_.SID -like ''*-501''}', 'if ($guestAccount.Enabled) {Disable-LocalUser -Name $guestAccount.Name}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('$guestAccount = Get-LocalUser | Where-Object {$_.SID -like ''*-501''}', 'if (-not $guestAccount.Enabled) {Enable-LocalUser -Name $guestAccount.Name}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Built-in Administrator account enabled

## Threat


**Dimension : credentials / Severity : 5**

*Tags : CIS Benchmark Level 1,Built-in Administrator account status*

The Built-in Administrator account is a powerful account that has full access to the system. Having this account enabled is a security risk as it is a common target for attackers. It should be disabled unless it is absolutely necessary to enable it.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('$adminAccount = Get-LocalUser | Where-Object {$_.SID -like ''*-500''}', 'if ($adminAccount.Enabled) {''Built-in Administrator account enabled''} else {''''}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('$adminAccount = Get-LocalUser | Where-Object {$_.SID -like ''*-500''}', 'if ($adminAccount.Enabled) {Disable-LocalUser -Name $adminAccount.Name}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('$adminAccount = Get-LocalUser | Where-Object {$_.SID -like ''*-500''}', 'if (-not $adminAccount.Enabled) {Enable-LocalUser -Name $adminAccount.Name}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Windows Firewall disabled

## Threat


**Dimension : network / Severity : 5**

*Tags : CIS Benchmark Level 1,Ensure Windows Firewall is Enabled*

Windows Firewall is a built-in feature of Windows that helps to protect your computer from unauthorized access. When it's disabled, your computer is vulnerable to attacks from the network. We recommend that you enable it.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-NetFirewallProfile -All | Where-Object { $_.Enabled -eq ''False'' })) { ''One or more firewall profiles are disabled'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Remote Registry Service enabled

## Threat


**Dimension : system services / Severity : 3**

*Tags : CIS Benchmark Level 1,Ensure Remote Registry Service is disabled*

The Remote Registry Service allows remote access to the Windows Registry. This can be a security risk if not properly secured.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-Service -Name RemoteRegistry).Status -eq ''Running'') { ''RemoteRegistry service is running'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('(sc.exe config RemoteRegistry start= disabled) -and (sc.exe stop RemoteRegistry)'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('(sc.exe config RemoteRegistry start= auto) -and (sc.exe start RemoteRegistry)'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# LM and NTLMv1 protocols enabled

## Threat


**Dimension : credentials / Severity : 5**

*Tags : CIS Benchmark Level 1,Network security: LAN Manager authentication level*

The LM and NTLMv1 protocols are outdated and insecure authentication protocols. They should be disabled to prevent potential security threats. Leaving these protocols enabled can allow attackers to potentially crack passwords and gain unauthorized access to sensitive information.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 0|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if(((Get-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA'' -ErrorAction SilentlyContinue).LMCompatibilityLevel -lt 5) -or ((Get-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0'' -ErrorAction SilentlyContinue).NtlmMinClientSec -lt 537395200) -or ((Get-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0'' -ErrorAction SilentlyContinue).NtlmMinServerSec -lt 537395200)) { ''Weak NTLM settings'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 0|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA'' -Name ''LMCompatibilityLevel'' -Value ''5'' -Type DWord', 'Set-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0'' -Name ''NtlmMinClientSec'' -Value ''537395200'' -Type DWord', 'Set-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0'' -Name ''NtlmMinServerSec'' -Value ''537395200'' -Type DWord'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 0|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA'' -Name ''LmCompatibilityLevel'' -Value ''1'' -Type DWord', 'Set-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0'' -Name ''NtlmMinClientSec'' -Value ''262144'' -Type DWord', 'Set-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0'' -Name ''NtlmMinServerSec'' -Value ''537395200'' -Type DWord'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Lsass.exe process protection not enabled

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure LSASS is configured to run as a Protected Process*

Lsass.exe is a critical system process that handles user authentication. It contains sensitive information such as passwords and security tokens. If this process is compromised, it could lead to a security breach. Enabling Lsass.exe process protection helps prevent attacks against this process. This content will show you how to enable Lsass.exe process protection.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\Lsa'' -Name ''RunAsPPL'' -ErrorAction SilentlyContinue).RunAsPPL -eq 0) { ''RunAsPPL is a REG_DWORD with value 0'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v RunAsPPL /t REG_DWORD /d 1 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v RunAsPPL /t REG_DWORD /d 0 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# PowerShell execution policy not securely configured

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Ensure PowerShell Execution Policy is set to RemoteSigned*

PowerShell is a powerful command-line tool that is built into Windows, and is often used by attackers to carry out malicious activities. The execution policy determines which scripts are allowed to run on a Windows system. If the execution policy is set to Unrestricted, it could allow an attacker to run malicious scripts on your system.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('$currentUserPolicy= Get-ExecutionPolicy -Scope CurrentUser', 'if($currentUserPolicy -eq ''Unrestricted'') { ''Execution Policy is unrestricted'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|restart|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ExecutionPolicy -ExecutionPolicy Default -Scope CurrentUser -Force'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|restart|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser -Force'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Chrome browser not up to date

## Threat


**Dimension : applications / Severity : 3**

Your Google Chrome browser is not up to date. Running the latest version ensures you have the latest security features and performance improvements.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$path = 'HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\Google Chrome'
if (Test-Path $path) { $local_version = (Get-ItemProperty -Path $path).DisplayVersion
$web_content = Invoke-WebRequest -UseBasicParsing 'https://chromiumdash.appspot.com/fetch_releases?channel=Stable&platform=Windows&num=1'
$latest_version = ($web_content.Content | ConvertFrom-Json)[0].version
if ([version]$latest_version -le [version]$local_version) { Write-Output '' } else { Write-Output 'Chrome is not up to date (Installed: $local_version, Latest: $latest_version)'
} } else { Write-Output '' }
```
  

## Remediation


```sh
https://support.google.com/chrome/answer/95414?hl=en
```
## Rollback


```sh
https://support.google.com/chrome/a/answer/6350036?hl=en
```
# SMBv1 Protocol Enabled

## Threat


**Dimension : network / Severity : 5**

*Tags : CIS Benchmark Level 1,Ensure SMBv1 protocol is disabled*

The SMBv1 protocol is enabled on your system. This protocol is outdated and has known vulnerabilities that can allow attackers to take over your system. It should be disabled to improve your system's security.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-SmbServerConfiguration).EnableSMB1Protocol -eq $true) { ''SMBv1 enabled'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|restart|
  


**Script**
```sh
$__EDAMAME_LINES = @('Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -norestart'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|restart|
  


**Script**
```sh
$__EDAMAME_LINES = @('Enable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -norestart'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# No sign-in options enabled

## Threat


**Dimension : credentials / Severity : 5**

Your system currently does not have any sign-in options enabled. It is important to enable sign-in options like passwords, PIN, or Windows Hello to ensure your device is securely protected.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('$lastLoggedOnProvider = (Get-ItemProperty -Path ''HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\LogonUI'' -Name ''LastLoggedOnProvider'' -ErrorAction SilentlyContinue).LastLoggedOnProvider', 'if ($null -eq $lastLoggedOnProvider) { ''Registry entry not present'' } elseif ($lastLoggedOnProvider -like ''*NgcPin*'') { $pinLength = (Get-ItemProperty -Path ''HKLM:\SOFTWARE\Policies\Microsoft\PassportForWork\PINComplexity'' -Name ''MinimumPINLength'' -ErrorAction SilentlyContinue).MinimumPINLength', 'if ($pinLength -lt 6) { ''Windows Hello PIN does not meet the minimum length requirement.'' } else { '''' } } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
ms-settings:signinoptions
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
ms-settings:signinoptions
```
  

# Windows Hello is not available

## Threat


**Dimension : credentials / Severity : 5**

Windows Hello, a crucial security feature, is not available on your system. Enabling it provides advanced security mechanisms such as PIN and biometric authentication.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('$helloAvailable = $false', '$sawHelloProvider = $false', '', '$credentialProvidersPath = ''HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Providers''', '$excludedProvidersPath = ''HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System''', '$excludedProviders = @((Get-ItemProperty -Path $excludedProvidersPath -Name ExcludedCredentialProviders -ErrorAction SilentlyContinue).ExcludedCredentialProviders)', '$helloProviderGuids = @(', '    ''{D6886603-9D2F-4EB2-B667-1971041FA96B}'', # Windows Hello PIN / NGC', '    ''{8AF662BF-65A0-4D0A-A540-A338A999D36F}'', # Facial recognition', '    ''{BEC09223-B018-416D-A0AC-523971B639F5}''  # Fingerprint recognition', ')', '', 'foreach ($providerGuid in $helloProviderGuids) {', '    $providerPath = Join-Path $credentialProvidersPath $providerGuid', '    if (Test-Path $providerPath) {', '        $sawHelloProvider = $true', '        $provider = Get-ItemProperty -Path $providerPath -Name Disabled -ErrorAction SilentlyContinue', '        $providerExcluded = $excludedProviders -contains $providerGuid', '        if (($null -eq $provider.Disabled -or [int]$provider.Disabled -ne 1) -and -not $providerExcluded) {', '            $helloAvailable = $true', '            break', '        }', '    }', '}', '', 'if (-not $helloAvailable -and -not $sawHelloProvider -and (Test-Path ''HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Ngc\Status'')) {', '    $helloAvailable = $true', '}', '', 'if ($helloAvailable) { '''' } else { ''Windows Hello is not available.'' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
ms-settings:signinoptions
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
ms-settings:signinoptions
```
  

# Screensaver lock is not properly configured

## Threat


**Dimension : system integrity / Severity : 4**

*Tags : CIS Benchmark Level 1,Machine inactivity limit, ISO 27001/2,A.11.2.8-Unattended User Equipment, SOC 2,CC6.1-Logical Access*

The screensaver lock settings are not properly configured. Ensuring a secure and active screensaver with a reasonable timeout enhances the physical security of your system.
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('# The account''s screensaver settings: those a policy sets, else its own.', '# The session locks only when a screen saver program is set, the screen', '# saver is active and secure, and it starts within 600 seconds. Numbers are', '# compared as numbers; a missing value fails.', '$policy = Get-ItemProperty -Path ''HKCU:\Software\Policies\Microsoft\Windows\Control Panel\Desktop'' -ErrorAction SilentlyContinue', '$own = Get-ItemProperty -Path ''HKCU:\Control Panel\Desktop'' -ErrorAction SilentlyContinue', 'function Get-DesktopValue([string]$name) {', '  if ($policy -and $null -ne $policy.$name) { return [string]$policy.$name }', '  if ($own -and $null -ne $own.$name) { return [string]$own.$name }', '  return $null', '}', '$timeout = 0', '$active = 0', '$secure = 0', '$timeoutSet = [int]::TryParse((Get-DesktopValue ''ScreenSaveTimeOut''), [ref]$timeout)', '$null = [int]::TryParse((Get-DesktopValue ''ScreenSaveActive''), [ref]$active)', '$null = [int]::TryParse((Get-DesktopValue ''ScreenSaverIsSecure''), [ref]$secure)', '$program = Get-DesktopValue ''SCRNSAVE.EXE''', '$programSet = [bool]$program -and (Test-Path -LiteralPath ([Environment]::ExpandEnvironmentVariables($program)) -PathType Leaf)', 'if ($programSet -and $active -eq 1 -and $secure -eq 1 -and $timeoutSet -and $timeout -gt 0 -and $timeout -le 600) { '''' } else { ''Screensaver lock is not properly configured.'' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|admin|
  


**Script**
```sh
$__EDAMAME_LINES = @('# The account''s own settings: its registry hive under HKEY_USERS, by its SID,', '# when the helper passes the account''s name; HKCU otherwise. Windows reads', '# these values as strings. The lock needs a screen saver program: when none', '# is set, or the one set is missing, the blank screen saver of the system is', '# chosen. Windows reads the values at the account''s next sign-in.', '$desktopKey = ''HKCU:\Control Panel\Desktop''', 'if ($edamameUser) {', '  $userSid = $null', '  try {', '    $userSid = (New-Object System.Security.Principal.NTAccount($edamameUser)).Translate([System.Security.Principal.SecurityIdentifier]).Value', '  } catch { }', '  if (-not $userSid) {', '    [Console]::Error.WriteLine(''Screensaver settings not written: the account name has no SID'')', '    exit 1', '  }', '  if (-not (Test-Path -LiteralPath "Registry::HKEY_USERS\$userSid")) {', '    [Console]::Error.WriteLine(''Screensaver settings not written: no loaded registry hive for the account'')', '    exit 1', '  }', '  $desktopKey = "Registry::HKEY_USERS\$userSid\Control Panel\Desktop"', '}', '$blankScreenSaver = Join-Path ([Environment]::SystemDirectory) ''scrnsave.scr''', 'try {', '  $program = [string](Get-ItemProperty -LiteralPath $desktopKey -Name ''SCRNSAVE.EXE'' -ErrorAction SilentlyContinue).''SCRNSAVE.EXE''', '  if (-not $program -or -not (Test-Path -LiteralPath ([Environment]::ExpandEnvironmentVariables($program)) -PathType Leaf)) {', '    if (-not (Test-Path -LiteralPath $blankScreenSaver -PathType Leaf)) {', '      throw "no screen saver program at $blankScreenSaver"', '    }', '    Set-ItemProperty -LiteralPath $desktopKey -Name ''SCRNSAVE.EXE'' -Value $blankScreenSaver -Type String -ErrorAction Stop', '  }', '  Set-ItemProperty -LiteralPath $desktopKey -Name ''ScreenSaveTimeOut'' -Value ''600'' -Type String -ErrorAction Stop', '  Set-ItemProperty -LiteralPath $desktopKey -Name ''ScreenSaveActive'' -Value ''1'' -Type String -ErrorAction Stop', '  Set-ItemProperty -LiteralPath $desktopKey -Name ''ScreenSaverIsSecure'' -Value ''1'' -Type String -ErrorAction Stop', '} catch {', '  [Console]::Error.WriteLine("Screensaver settings not written: $($_.Exception.Message)")', '  exit 1', '}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
ms-settings:lockscreen
```
  

# Business rule not respected

## Threat


**Dimension : applications / Severity : 1**

One or more business rules are not respected. Please check the command output for more details. To enable business rules, set the EDAMAME_BUSINESS_RULES_CMD environment variable. See: https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules
## Implementation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line|user|
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
unsecured_cursor
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
unsecured_claude_code
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
unsecured_claude_desktop
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
unsecured_openclaw
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
agents_with_blast_radius
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agents_exposure
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
agents_without_harness
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agents_exposure
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
harness_divergence
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agents_exposure
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
mcp_risk
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agents_exposure
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
unsecured_codex
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
unsecured_hermes
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
unsecured_cline
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
unsecured_paseo
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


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
|Windows 10|Command line|user|
  


**Script**
```sh
unsecured_pi
```
  

## Remediation
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  

## Rollback
  

|Tested for|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Command line||
  


**Script**
```sh
agentic_ai_settings
```
  
