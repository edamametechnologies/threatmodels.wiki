
Windows Modèle de Menace (FR)
=============================

Contents
========

* [EDAMAME Helper inactif](#edamame-helper-inactif)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Activation de la mise en cache des identifiants de connexion](#activation-de-la-mise-en-cache-des-identifiants-de-connexion)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Pas d'antivirus activé](#pas-dantivirus-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Pas de gestionnaire de mots de passe installé](#pas-de-gestionnaire-de-mots-de-passe-install)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Encryption du disque désactivée](#encryption-du-disque-dsactive)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Contrôle de compte d'utilisateur désactivé](#contrle-de-compte-dutilisateur-dsactiv)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Connexion automatique activée](#connexion-automatique-active)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Adresse e-mail potentiellement compromise](#adresse-e-mail-potentiellement-compromise)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Environement réseau non vérifié ou non sécurisé](#environement-rseau-non-vrifi-ou-non-scuris)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Services non vérifiés ou non sécurisés exposés sur le réseau local](#services-non-vrifis-ou-non-scuriss-exposs-sur-le-rseau-local)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Trafic sortant non vérifié ou non sécurisé](#trafic-sortant-non-vrifi-ou-non-scuris)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Vulnerabilites non examinees](#vulnerabilites-non-examinees)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Divergence comportementale detectee](#divergence-comportementale-detectee)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Actions escaladees en attente d'examen](#actions-escaladees-en-attente-dexamen)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Windows Script Host activé](#windows-script-host-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Protocole de Bureau à distance (RDP) activé](#protocole-de-bureau--distance-rdp-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Mise à jour Windows désactivée](#mise--jour-windows-dsactive)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Compte Invité activé](#compte-invit-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Compte administrateur intégré activé](#compte-administrateur-intgr-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Pare-feu Windows désactivé](#pare-feu-windows-dsactiv)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Service Registre Distant activé](#service-registre-distant-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Protocoles LM et NTLMv1 activés](#protocoles-lm-et-ntlmv1-activs)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Protection du processus Lsass.exe désactivée](#protection-du-processus-lsassexe-dsactive)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [La stratégie d'exécution de PowerShell n'est pas sécurisée](#la-stratgie-dexcution-de-powershell-nest-pas-scurise)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Navigateur Chrome non à jour](#navigateur-chrome-non--jour)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Protocole SMBv1 activé](#protocole-smbv1-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Aucune option de connexion activée](#aucune-option-de-connexion-active)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Windows Hello n'est pas disponible](#windows-hello-nest-pas-disponible)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Le verrouillage de l'économiseur d'écran n'est pas correctement configuré](#le-verrouillage-de-lconomiseur-dcran-nest-pas-correctement-configur)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Règle métier non respectée](#rgle-mtier-non-respecte)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Agent Cursor non sécurisé](#agent-cursor-non-scuris)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Agent Claude Code non sécurisé](#agent-claude-code-non-scuris)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Agent Claude Desktop non sécurisé](#agent-claude-desktop-non-scuris)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Agent OpenClaw non sécurisé](#agent-openclaw-non-scuris)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Agent IA avec un rayon d'impact eleve sur l'hote](#agent-ia-avec-un-rayon-dimpact-eleve-sur-lhote)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Agents IA sans harnais de gouvernance](#agents-ia-sans-harnais-de-gouvernance)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [L'agent echappe a la frontiere de son harnais de gouvernance](#lagent-echappe-a-la-frontiere-de-son-harnais-de-gouvernance)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Un agent IA expose un serveur MCP non protege](#un-agent-ia-expose-un-serveur-mcp-non-protege)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Agent Codex CLI non sécurisé](#agent-codex-cli-non-scuris)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Agent Hermes non sécurisé](#agent-hermes-non-scuris)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Agent Cline non sécurisé](#agent-cline-non-scuris)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Agent Paseo non sécurisé](#agent-paseo-non-scuris)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Agent Pi non sécurisé](#agent-pi-non-scuris)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)

# EDAMAME Helper inactif

## Menace


**Dimension : system services / Sévérité : 5**

Le logiciel d'assistance d'EDAMAME n'est pas en cours d'exécution ou a besoin d'être mis à jour. Il est requis pour une analyse complète du score de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
helper_check
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
https://github.com/edamametechnologies/edamame_helper/releases/download
```
  

## Retour en arrière


```sh
https://github.com/edamametechnologies/edamame_helper
```
# Activation de la mise en cache des identifiants de connexion

## Menace


**Dimension : credentials / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Interactive logon: Number of previous logons to cache*

Les identifiants de connexion mis en cache représentent un risque pour la sécurité car ils peuvent être utilisés par des pirates pour accéder à votre système. Ils sont stockés sur votre système et peuvent être récupérés par des pirates qui accèdent à votre ordinateur ou à votre réseau. Nous vous recommandons de désactiver les identifiants de connexion mis en cache afin de renforcer la sécurité de votre système.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if(((Get-ItemProperty -Path ''HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\CredUI'' -Name ''DisablePasswordCaching'' -ErrorAction SilentlyContinue).DisablePasswordCaching) -ne 1) { ''Password caching is not disabled'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\CredUI /v DisablePasswordCaching /t REG_DWORD /d 1 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\CredUI /v DisablePasswordCaching /t REG_DWORD /d 0 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Pas d'antivirus activé

## Menace


**Dimension : applications / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Configure Microsoft Defender Antivirus, ISO 27001/2,A.12.2.1-Malware Controls, SOC 2,CC6.8-Malware Protection*

Vous n'avez pas d'antivirus installé (Windows Defender, Sentinel One...). Nous vous recommandons d'en activer un.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('Function Get-AVStatus {', '  [CmdletBinding()]', '  Param()', '  Process {', '    # 1) Primary: Windows Security Center (workstations; some Server SKUs do not populate this)', '    $enabledAVs = @()', '    try {', '      $av = Get-CimInstance -Namespace ''root/SecurityCenter2'' -ClassName ''AntivirusProduct'' -ErrorAction Stop', '      foreach ($p in $av) {', '        $productStateHex = (''0x{0:x}'' -f $p.ProductState)', '        # Your logic: "enabled" when the 3rd byte is 0x10 or 0x11', '        if ($productStateHex.Length -ge 5) {', '          $enabled = $productStateHex.Substring(3,2) -match ''10|11''', '          if ($enabled) { $enabledAVs += $p }', '        }', '      }', '    } catch {', '      # SecurityCenter2 may not exist (e.g., some Server editions) - rely on fallbacks below', '    }', '', '    if ($enabledAVs) { return }  # at least one AV registered as enabled', '', '    # 2) Defender explicit health (if present)', '    $defenderOn = $false', '    try {', '      $mp = Get-MpComputerStatus -ErrorAction Stop', '      if ($mp.RealTimeProtectionEnabled -and $mp.AntiSpywareEnabled -and $mp.AntivirusEnabled) { $defenderOn = $true }', '    } catch { }', '    if ($defenderOn) { return }', '', '    # 3) EDR/EPP fallbacks: services/processes/known install dirs', '    $svcNames = @(', '      # Microsoft Defender AV/XDR', '      ''WinDefend''                                  # MsMpEng.exe service backend', '      # SentinelOne', '      ''SentinelAgent''', '      # CrowdStrike', '      ''CSFalconService''', '      # Sophos', '      ''SEDService'',''SSPService''', '      # Symantec Endpoint Protection', '      ''SepMasterService'',''sepWscSvc''', '      # Trend Micro Apex One', '      ''TMBMSRV'',''TmPfw'',''ntrtscan''', '      # Palo Alto Cortex XDR / Traps (old/new)', '      ''cyserver'',''CyveraService''', '      # Cylance / BlackBerry Protect', '      ''CylanceSvc''', '      # ESET', '      ''ekrn''', '      # Trellix / McAfee Endpoint Security platform bits', '      ''mfemms'',''mfevtps'',''mfefire''', '      # Malwarebytes', '      ''MBAMService''', '      # Bitdefender (service object name sometimes bdservicehost)', '      ''bdservicehost''', '    )', '', '    foreach ($svc in $svcNames) {', '      $s = Get-Service -Name $svc -ErrorAction SilentlyContinue', '      if ($s -and $s.Status -eq ''Running'') { return }', '    }', '', '    # Also consider key processes when service name varies by version', '    $procNames = @(''MsMpEng'',''SentinelAgent'',''CSFalconService'',''ekrn'',''MBAMService'',''bdservicehost'',''ntrtscan'')', '    foreach ($pn in $procNames) {', '      if (Get-Process -Name $pn -ErrorAction SilentlyContinue) { return }', '    }', '', '    # Known install directories that strongly indicate an EDR/EPP', '    $edrDirs = @(', '      ''C:\Program Files\Confer'',                                 # VMware Carbon Black Cloud/Defense (RepCLI path)', '      ''C:\Program Files\SentinelOne'',                            # SentinelOne Agent', '      ''C:\Program Files\Palo Alto Networks\Traps'',               # Cortex XDR / Traps', '      ''C:\Windows\System32\drivers\CrowdStrike'',                 # CrowdStrike driver directory', '      ''C:\Program Files\CrowdStrike''                             # some CS installers', '    )', '    foreach ($d in $edrDirs) {', '      if (Test-Path -LiteralPath $d) { return }', '    }', '', '    # If nothing matched, treat as missing EPP', '    Write-Output ''epp_disabled''', '  }', '}', 'Get-AVStatus'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
ms-settings:windowsdefender
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
ms-settings:windowsdefender
```
  

# Pas de gestionnaire de mots de passe installé

## Menace


**Dimension : credentials / Sévérité : 4**

Vous n'avez pas de gestionnaire de mots de passe installé. Nous vous recommandons d'en installer un.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|admin|
  


**Script**
```sh
$__EDAMAME_LINES = @('# ------------ Settings ------------', '# App name patterns (installed programs and Store apps)', '$pmNameRegex = ''(1Password|Bitwarden|LastPass|Dashlane|Keeper|Enpass|KeePass|KeePassXC|NordPass|RoboForm|Zoho Vault|Proton Pass|Sticky Password|Kaspersky Password Manager)''', '', '# Known Chromium extension IDs (Chrome/Edge/Brave/Vivaldi/Opera based)', '#   Chrome Web Store IDs:', '$chromeIds = @(', '  ''aeblfdkhhhdcdjpifhhbdiojplfjncoa'', # 1Password - Password Manager', '  ''khgocmkkpikpnmmkgmdnfckapcdkgfaf'', # 1Password Beta', '  ''nngceckbapebfimnlniiiahkandclblb'', # Bitwarden (Chrome)', '  ''hdokiejnpimakedhajhdlcegeplioahd'', # LastPass (Chrome)', '  ''fdjamakpfbbddfjaooikfcpapjohcfmg'', # Dashlane (Chrome)', '  ''bfogiafebfohielmmehodmfbbebbbpei'', # Keeper (Chrome)', '  ''igkpcodhieompeloncfnbekccinhapdb'', # Zoho Vault (Chrome)', '  ''eiaeiblijfjekdanodkjadfinkhbfgcd'', # NordPass (Chrome)', '  ''pnlccmojcmeohlpggmfnbbiapkmbliob'', # RoboForm (Chrome)', '  ''oboonakemofpalcgghocfoadofidjkkk'', # KeePassXC-Browser (Chrome)', '  ''kmcfomidfpdkfieipokbalgegidffkal'', # Enpass (Chrome)', '  ''ghmbeldphafepmbegfdlkpapadhbakde''  # Proton Pass (Chrome)', ')', '#   Microsoft Edge Add-ons IDs (where they differ from Chrome):', '$edgeIds = @(', '  ''dppgmdbiimibapkepcbdbmkaabgiofem'', # 1Password (Edge store)', '  ''jbkfoedolllekgbhcbcoahefnbanhhlh'', # Bitwarden (Edge store)', '  ''pdffhmdngciaglkoonimfcmckehcpafo''  # KeePassXC-Browser (Edge store)', ')', '', '# The account''s folders, as the helper passes them; the environment otherwise.', '$userLocalAppData = if ($EdamameUserLocalAppData) { $EdamameUserLocalAppData } else { $env:LOCALAPPDATA }', '$userAppData = if ($EdamameUserAppData) { $EdamameUserAppData } else { $env:APPDATA }', '', '# Browser profile base directories', '$chromiumBases = @(', '  "$userLocalAppData\Google\Chrome\User Data",', '  "$userLocalAppData\Microsoft\Edge\User Data",', '  "$userLocalAppData\BraveSoftware\Brave-Browser\User Data",', '  "$userLocalAppData\Vivaldi\User Data",', '  "$userAppData\Opera Software\Opera Stable"  # Opera keeps profiles under %AppData%', ')', '', '# Name pattern fallback for extension manifests (catches Edge-store IDs not in our hardcoded list)', '$namePatterns = @(''1Password'',''Bitwarden'',''LastPass'',''Dashlane'',''Keeper'',''Enpass'',''NordPass'',''RoboForm'',''Zoho Vault'',''KeePassXC'',''Proton Pass'')', '', '# ------------ Impl ------------', '$found = $false', '', '# 1) Native installs (machine + per-user), 32/64-bit', '# The account''s own installs are in its registry hive, under HKEY_USERS by', '# its SID when the helper passes the account''s name; HKCU otherwise. A hive', '# that is not loaded leaves them unread; so does a name with no SID, which', '# is reported apart: the name passed is not one Windows knows.', '$userUninstall = ''HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*''', '$userHiveRead = $true', '$userSidMissing = $false', 'if ($edamameUser) {', '  $userHiveRead = $false', '  $userSid = $null', '  try {', '    $userSid = (New-Object System.Security.Principal.NTAccount($edamameUser)).Translate([System.Security.Principal.SecurityIdentifier]).Value', '  } catch { }', '  if (-not $userSid) {', '    $userSidMissing = $true', '  } elseif (Test-Path -LiteralPath "Registry::HKEY_USERS\$userSid") {', '    $userUninstall = "Registry::HKEY_USERS\$userSid\Software\Microsoft\Windows\CurrentVersion\Uninstall\*"', '    $userHiveRead = $true', '  }', '}', '$uninstallHives = @(', '  ''HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*'',', '  ''HKLM:\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*''', ')', 'if ($userHiveRead) { $uninstallHives += $userUninstall }', 'foreach ($h in $uninstallHives) {', '  $items = Get-ItemProperty $h -ErrorAction SilentlyContinue |', '           Where-Object { $_.DisplayName -match $pmNameRegex }', '  if ($items) { $found = $true; break }', '}', '', '# 2) Microsoft Store apps (best-effort; may require user context)', 'if (-not $found) {', '  $keywords = @(''1password'',''bitwarden'',''lastpass'',''dashlane'',''keeper'',''enpass'',''nordpass'',''roboform'',''zoho'',''proton pass'',''keepass'',''keepassxc'')', '  foreach ($k in $keywords) {', '    if (Get-AppxPackage -AllUsers "*$k*" -ErrorAction SilentlyContinue) { $found = $true; break }', '  }', '}', '', '# Helper: scan Chromium profiles for known IDs, else scan manifest.json names', 'function Test-ChromiumPM {', '  param([string[]]$Bases, [string[]]$Ids, [string[]]$Names)', '  foreach ($base in $Bases) {', '    if (-not (Test-Path $base)) { continue }', '    foreach ($profile in Get-ChildItem -Path $base -Directory -ErrorAction SilentlyContinue) {', '      $extRoot = Join-Path $profile.FullName ''Extensions''', '      if (-not (Test-Path $extRoot)) { continue }', '', '      # a) direct ID match', '      foreach ($id in $Ids) {', '        if (Test-Path (Join-Path $extRoot $id)) { return $true }', '      }', '', '      # b) manifest "name" fallback (covers Edge add-ons with different IDs)', '      $manifests = Get-ChildItem -Path $extRoot -Recurse -Filter manifest.json -ErrorAction SilentlyContinue -Depth 2', '      foreach ($m in $manifests) {', '        try {', '          $json = Get-Content -Raw -Path $m.FullName | ConvertFrom-Json', '          foreach ($n in $Names) { if ($json.name -match $n) { return $true } }', '        } catch { }', '      }', '    }', '  }', '  return $false', '}', '', '# 3) Chromium-family extensions (Chrome, Edge, Brave, Vivaldi, Opera)', 'if (-not $found) {', '  $allIds = $chromeIds + $edgeIds', '  if (Test-ChromiumPM -Bases $chromiumBases -Ids $allIds -Names $namePatterns) { $found = $true }', '}', '', '# 4) Firefox extensions (parse extensions.json in each profile)', 'if (-not $found) {', '  $ffRoot = Join-Path $userAppData ''Mozilla\Firefox\Profiles''', '  if (Test-Path $ffRoot) {', '    foreach ($p in Get-ChildItem -Path $ffRoot -Directory -ErrorAction SilentlyContinue) {', '      $ej = Join-Path $p.FullName ''extensions.json''', '      if (Test-Path $ej) {', '        try {', '          $data = Get-Content -Raw $ej | ConvertFrom-Json', '          $addons = @()', '          if ($data.addons) { $addons = $data.addons }', '          if ($addons | Where-Object {', '                ($_.defaultLocale.name -match $pmNameRegex) -or', '                ($_.name -match $pmNameRegex) }) { $found = $true; break }', '        } catch { }', '      }', '    }', '  }', '}', '', 'if (-not $found) {', '  # Nothing found is an answer only when the account''s own installs were read.', '  if ($userSidMissing) {', '    [Console]::Error.WriteLine(''Per-user installs unavailable: the account name has no SID'')', '    exit 1', '  }', '  if (-not $userHiveRead) {', '    [Console]::Error.WriteLine(''check could not tell: per-user installs unavailable, no loaded registry hive for the account'')', '    exit 1', '  }', '  Write-Output ''No password manager installed''', '}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation


```sh
https://fr.wikipedia.org/wiki/Gestionnaire_de_mots_de_passe
```
## Retour en arrière


```sh
https://fr.wikipedia.org/wiki/Gestionnaire_de_mots_de_passe
```
# Encryption du disque désactivée

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Configure BitLocker Drive Encryption, ISO 27001/2,A.8.3.1-Media Protection, SOC 2,CC6.7-Data Protection*

Votre stockage principal n'est pas crypté. Bien qu'il y ait un petit impact sur les performances en l'activant, nous vous invitons vraiment à le configurer. Sans cela, toute personne accédant physiquement à votre ordinateur peut accéder à vos données.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|admin|
  


**Script**
```sh
$__EDAMAME_LINES = @('# Virtual machines and cloud instances are not judged: their storage is', '# encrypted, or not, by the host. The model names the Hyper-V, Azure, VMware,', '# VirtualBox, Parallels, Xen and Google Compute Engine guests; the', '# manufacturer names the guests whose model is an instance type (Amazon EC2)', '# or a chipset (QEMU, KVM).', '$computerSystem = Get-WmiObject -Class Win32_ComputerSystem', '$isVirtual = ($computerSystem.Model -match ''Virtual|VMware|VirtualBox|KVM|HVM domU|Google Compute Engine'') -or ($computerSystem.Manufacturer -match ''^(Amazon EC2|QEMU|Xen|innotek GmbH)$'')', 'if (-not $isVirtual) {', '  # The system volume decides, the main storage: data and removable volumes', '  # do not count. Three sources, in order; the first that answers for that', '  # volume decides. When none answers, the check says so on stderr with a', '  # non-zero exit code.', '  $systemDrive = [IO.Path]::GetPathRoot([Environment]::SystemDirectory).TrimEnd(''\'')', '  $state = $null', '  $unanswered = @()', '', '  # 1) The BitLocker module. Protection off is the answer even with an', '  # error; protection on only without one.', '  $volume = $null', '  $sourceErrors = @()', '  try {', '    $volume = @(Get-BitLockerVolume -MountPoint $systemDrive -ErrorAction SilentlyContinue -ErrorVariable sourceErrors) | Where-Object { $_.MountPoint -eq $systemDrive } | Select-Object -First 1', '  } catch {', '    $sourceErrors = @($_)', '  }', '  if ($volume -and "$($volume.ProtectionStatus)" -eq ''Off'') {', '    $state = ''off''', '  } elseif ($volume -and "$($volume.ProtectionStatus)" -eq ''On'' -and $sourceErrors.Count -eq 0) {', '    $state = ''on''', '  } else {', '    $unanswered += ''BitLocker module: '' + $(if ($sourceErrors.Count -gt 0) { $sourceErrors[0].Exception.Message } elseif ($volume) { "$systemDrive protection status $($volume.ProtectionStatus)" } else { "$systemDrive not listed" })', '  }', '', '  # 2) The BitLocker WMI class, also present for device encryption.', '  # ProtectionStatus 0 is protection off, the module''s Off; 1 is on.', '  if (-not $state) {', '    $volume = $null', '    $sourceError = $null', '    try {', '      $volume = @(Get-CimInstance -Namespace ''root\cimv2\Security\MicrosoftVolumeEncryption'' -ClassName Win32_EncryptableVolume -ErrorAction Stop) | Where-Object { $_.DriveLetter -eq $systemDrive } | Select-Object -First 1', '    } catch {', '      $sourceError = $_.Exception.Message', '    }', '    if ($volume -and $volume.ProtectionStatus -eq 0) {', '      $state = ''off''', '    } elseif ($volume -and $volume.ProtectionStatus -eq 1) {', '      $state = ''on''', '    } else {', '      $unanswered += ''Win32_EncryptableVolume: '' + $(if ($sourceError) { $sourceError } elseif (-not $volume) { "$systemDrive not listed" } elseif ($null -eq $volume.ProtectionStatus) { "$systemDrive protection status not given" } else { "$systemDrive protection status $($volume.ProtectionStatus)" })', '    }', '  }', '', '  # 3) manage-bde from the system directory, read without its words, which', '  # follow the display language. With -protectionaserrorlevel an exit code', '  # of 0 is "protected"; any other code is "not protected" or a failure. The', '  # status of a volume it can read has one value that is a percentage, the', '  # share encrypted: below 100 the volume is not protected. At 100 the', '  # protection is asked again, and stays unread unless that answer is 0.', '  if (-not $state) {', '    $manageBde = Join-Path ([Environment]::SystemDirectory) ''manage-bde.exe''', '    if (-not (Test-Path -LiteralPath $manageBde)) {', '      $unanswered += ''manage-bde: not present''', '    } else {', '      $null = & $manageBde -status $systemDrive -protectionaserrorlevel 2>&1', '      $firstCode = $LASTEXITCODE', '      $percent = $null', '      if ($firstCode -ne 0) {', '        $percentLines = @(& $manageBde -status $systemDrive 2>&1 | ForEach-Object { "$_" } | Where-Object { $_ -match '':\s*[0-9]+([.,][0-9]+)?\s*%\s*$'' })', '        if ($percentLines.Count -eq 1 -and $percentLines[0] -match '':\s*([0-9]+)([.,][0-9]+)?\s*%\s*$'') {', '          $percent = [int]$matches[1]', '        }', '      }', '      if ($firstCode -eq 0) {', '        $state = ''on''', '      } elseif ($null -ne $percent -and $percent -lt 100) {', '        $state = ''off''', '      } elseif ($percent -eq 100) {', '        $null = & $manageBde -status $systemDrive -protectionaserrorlevel 2>&1', '        if ($LASTEXITCODE -eq 0) {', '          $state = ''on''', '        } else {', '          $unanswered += "manage-bde: $systemDrive fully encrypted, protection not confirmed (exit code $LASTEXITCODE)"', '        }', '      } else {', '        $unanswered += "manage-bde: $systemDrive unread (exit code $firstCode)"', '      }', '    }', '  }', '', '  if ($state -eq ''off'') {', '    Write-Output ''File system not encrypted''', '  } elseif (-not $state) {', '    [Console]::Error.WriteLine(''check could not tell: no BitLocker source answered ('' + ($unanswered -join ''; '') + '')'')', '    exit 1', '  }', '}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation


```sh
https://support.microsoft.com/fr-fr/windows/chiffrement-d-appareil-dans-windows-cf7e2b6f-3e70-4882-9532-18633605b7df
```
## Retour en arrière


```sh
https://support.microsoft.com/fr-fr/windows/chiffrement-de-lecteur-bitlocker-76b92ac9-1040-48d6-9f5f-d14b3c5fa178
```
# Contrôle de compte d'utilisateur désactivé

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,User Account Control: Admin Approval Mode*

Le Contrôle de compte d'utilisateur (UAC) est une fonctionnalité de sécurité dans Windows qui aide à prévenir les modifications non autorisées sur votre ordinateur. Si UAC est désactivé, il est plus facile pour les logiciels malveillants de faire des changements sur votre système sans votre connaissance. Vous devez activer UAC pour protéger votre système contre de telles attaques.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-ItemProperty -Path ''HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System'' -ErrorAction SilentlyContinue).EnableLUA -eq 0) { ''UAC disabled'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System'' -Name EnableLUA -Value 1 -Type DWord'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System'' -Name EnableLUA -Value 0 -Type DWord'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Connexion automatique activée

## Menace


**Dimension : credentials / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable Automatic Logon*

La connexion automatique permet au système de connecter automatiquement un utilisateur après le démarrage. Cela peut être un risque pour la sécurité si le système n'est pas physiquement sécurisé car n'importe qui peut accéder au système sans fournir de credentials. Il est recommandé de désactiver la connexion automatique.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-ItemProperty -Path ''HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon'' -ErrorAction SilentlyContinue).AutoAdminLogon -eq ''1'') { ''Automatic logon enabled'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon'' -Name AutoAdminLogon -Value 0'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon'' -Name AutoAdminLogon -Value 1'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Adresse e-mail potentiellement compromise

## Menace


**Dimension : credentials / Sévérité : 1**

*Tags : Personal Posture*

Vérifiez si votre adresse e-mail est peut-être apparue récemment dans une fuite de données.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
pwned -i 365
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
digitalidentity_manager
```
  

## Retour en arrière


```sh
https://www.futura-sciences.com/tech/actualites/internet-voici-savoir-si-vos-donnees-personnelles-internet-ont-ete-piratees-103095/
```
# Environement réseau non vérifié ou non sécurisé

## Menace


**Dimension : network / Sévérité : 1**

*Tags : Personal Posture*

Le réseau auquel vous êtes connecté n'est pas connu ou contient des appareils non sécurisés. Si vous êtes autorisé à scanner ce réseau, allez dans l'onglet réseau et vérifiez la présence de périphériques potentiellement dangereux.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
lanscan
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
network_manager
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
network_manager
```
  

# Services non vérifiés ou non sécurisés exposés sur le réseau local

## Menace


**Dimension : network / Sévérité : 1**

*Tags : Personal Posture*

Votre appareil expose des services sur le réseau local qui peuvent être non sécurisés ou non vérifiés. Allez dans l'onglet réseau, sélectionnez votre propre appareil et examinez les ports ouverts et les vulnérabilités associées.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
lanscan_host
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
network_manager
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
network_manager
```
  

# Trafic sortant non vérifié ou non sécurisé

## Menace


**Dimension : network / Sévérité : 1**

*Tags : Personal Posture*

Le trafic réseau sortant n'est pas vérifié ou contient du trafic anormal.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
egresscan
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
session_manager
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
session_manager
```
  

# Vulnerabilites non examinees

## Menace


**Dimension : system integrity / Sévérité : 1**

*Tags : AI Agent Posture, Agentic Trust Controls,ADV-03-Re-test on system change, Agentic Trust Controls,AID-01-Verifiable agent identity, Agentic Trust Controls,AID-02-Agent identity and state provisioning support, Agentic Trust Controls,AID-03-Least-privilege tool scoping, Agentic Trust Controls,AID-04-Just-in-time privilege support, Agentic Trust Controls,AID-05-Authority attestation at execution, Agentic Trust Controls,AID-06-Agent onboarding authorization, Agentic Trust Controls,AID-08-Agent offboarding and decommissioning, Agentic Trust Controls,GOV-01-Agent inventory as governed asset, Agentic Trust Controls,HOA-02-Risk-tiered autonomy, Agentic Trust Controls,HOA-03-Escalation criteria for autonomous action, Agentic Trust Controls,MEM-03-Sensitive data exclusion from memory and logs, Agentic Trust Controls,MEM-04-Data access scoping at deployment, Agentic Trust Controls,RBM-04-Instrumentation for external enforcement, Agentic Trust Controls,SCP-01-Model and tool provenance verification, Agentic Trust Controls,SCP-02-Dependency integrity for composed tools, Agentic Trust Controls,SCP-03-Third-party agent vetting before delegation, Agentic Trust Controls,SCP-05-Tool and MCP definition integrity, Agentic Trust Controls,SCP-X39791-Model and platform change management, Agentic Trust Controls,TUE-01-Deterministic tool guardrails, Agentic Trust Controls,TUE-02-Tool allowlisting and denylisting, Agentic Trust Controls,TUE-03-Parameter validation before execution, Agentic Trust Controls,TUE-04-Tool execution sandboxing, Agentic Trust Controls,TUE-06-Environment-specific action policy, Agentic Trust Controls,TUE-07-Outbound action and egress constraint, Agentic Trust Controls,TUE-08-Exfiltration-chain separation of duties, Agentic Trust Controls,TUE-09-AI platform hardening and posture management, ISO 27001:2022,A.5.3-Segregation of duties, ISO 27001:2022,A.5.9-Inventory of information and other associated assets, ISO 27001:2022,A.8.10-Information deletion, ISO 27001:2022,A.8.20-Networks security, ISO 27001:2022,A.8.3-Information access restriction, ISO 27001:2022,A.8.31-Separation of development; test and production environments, ISO 27001:2022,A.8.9-Configuration management, ISO/IEC 42001:2023,A.10.2-Allocating Responsibilities, ISO/IEC 42001:2023,A.10.3-Suppliers, ISO/IEC 42001:2023,A.4.4-Tooling resources, ISO/IEC 42001:2023,A.4.5-System and computing resources, ISO/IEC 42001:2023,A.5.2-AI system impact assessment process, ISO/IEC 42001:2023,A.6.1.3-Processes for responsible design and development of AI systems, ISO/IEC 42001:2023,A.6.2.3-Documentation of AI system design and development, ISO/IEC 42001:2023,A.6.2.4-AI system verification and validation, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, ISO/IEC 42001:2023,A.6.2.8-AI system recording of event logs, ISO/IEC 42001:2023,A.7.4-Quality of data for AI systems, ISO/IEC 42001:2023,A.9.2-Processes for responsible use of AI, ISO/IEC 42001:2023,A.9.4-Intended use of the AI system, MITRE ATLAS,AML.T0010-AI Supply Chain Compromise, MITRE ATLAS,AML.T0011-User Execution, MITRE ATLAS,AML.T0025-Exfiltration via Cyber Means, MITRE ATLAS,AML.T0037-Data from Local System, MITRE ATLAS,AML.T0050-Command and Scripting Interpreter, MITRE ATLAS,AML.T0055-Unsecured Credentials, MITRE ATLAS,AML.T0057-LLM Data Leakage, MITRE ATLAS,AML.T0072-Reverse Shell, MITRE ATLAS,AML.T0074-Masquerading, MITRE ATLAS,AML.T0075-Cloud Service Discovery, MITRE ATLAS,AML.T0081-Modify AI Agent Configuration, MITRE ATLAS,AML.T0083-Credentials from AI Agent Configuration, MITRE ATLAS,AML.T0090-OS Credential Dumping, MITRE ATLAS,AML.T0097-Virtualization/Sandbox Evasion, MITRE ATLAS,AML.T0101-Data Destruction via AI Agent Tool Invocation, MITRE ATLAS,AML.T0105-Escape to Host, MITRE ATLAS,AML.T0110-AI Agent Tool Poisoning, OWASP GenAI Agentic Top 10,ASI02-Tool Misuse and Exploitation, OWASP GenAI Agentic Top 10,ASI03-Identity and Privilege Abuse, OWASP GenAI Agentic Top 10,ASI04-Agentic Supply Chain Vulnerabilities, OWASP GenAI Agentic Top 10,ASI05-Unexpected Code Execution, OWASP GenAI LLM Top 10,LLM02-Sensitive Information Disclosure, OWASP GenAI LLM Top 10,LLM03-Supply Chain, OWASP GenAI LLM Top 10,LLM06-Excessive Agency, OWASP GenAI LLM Top 10,LLM07-System Prompt Leakage*

Le détecteur de motifs d'attaque a publié des constats actifs nécessitant un examen.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
vulnerabilities
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
security_agent
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
security_agent
```
  

# Divergence comportementale detectee

## Menace


**Dimension : system integrity / Sévérité : 1**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-01-Data and instruction separation, Agentic Trust Controls,RII-02-Input and tool-output provenance and trust labeling, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, Agentic Trust Controls,TUE-07-Outbound action and egress constraint, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO 27001:2022,A.8.20-Networks security, ISO/IEC 42001:2023,A.6.1.3-Processes for responsible design and development of AI systems, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, ISO/IEC 42001:2023,A.7.5-Data provenance, MITRE ATLAS,AML.T0051-LLM Prompt Injection, MITRE ATLAS,AML.T0054-LLM Jailbreak, OWASP GenAI Agentic Top 10,ASI01-Agent Goal Hijack, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents, OWASP GenAI LLM Top 10,LLM01-Prompt Injection*

Une divergence comportementale a ete detectee entre l'intention declaree de l'agent et l'activite systeme observee.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
divergence
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
divergence_manager
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
divergence_manager
```
  

# Actions escaladees en attente d'examen

## Menace


**Dimension : system integrity / Sévérité : 1**

*Tags : AI Agent Posture, Agentic Trust Controls,AID-05-Authority attestation at execution, Agentic Trust Controls,HOA-01-Oversight-load management, Agentic Trust Controls,HOA-03-Escalation criteria for autonomous action, Agentic Trust Controls,HOA-05-Oversight decision quality logging and diagnostics, Agentic Trust Controls,RBM-03-Tamper-evident action logging, ISO 27001:2022,A.8.15-Logging, ISO/IEC 42001:2023,A.6.2.3-Documentation of AI system design and development, ISO/IEC 42001:2023,A.6.2.8-AI system recording of event logs, OWASP GenAI Agentic Top 10,ASI09-Human-Agent Trust Exploitation*

L'Assistant a escaladé des actions nécessitant votre examen avant de pouvoir continuer.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
escalated
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
security_agent
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
security_agent
```
  

# Windows Script Host activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable Windows Script Host*

Windows Script Host est un environnement de script Windows intégré qui permet l'exécution de VBScript, JScript et d'autres langages de script. Le désactiver peut aider à atténuer certains types d'attaques de logiciels malveillants.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-ItemProperty -Path ''HKLM:\SOFTWARE\Microsoft\Windows Script Host\Settings'' -Name Enabled -ErrorAction SilentlyContinue).Enabled -eq 1) { ''Windows Script Host enabled'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SOFTWARE\Microsoft\''Windows Script Host''\Settings /v Enabled /t REG_DWORD /d 0 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SOFTWARE\Microsoft\''Windows Script Host''\Settings /v Enabled /t REG_DWORD /d 1 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Protocole de Bureau à distance (RDP) activé

## Menace


**Dimension : network / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure Remote Desktop Protocol is Configured*

RDP permet aux utilisateurs d'accéder à distance et de contrôler un ordinateur Windows à partir d'un autre emplacement. Bien que cela puisse être pratique, cela présente également un risque de sécurité important s'il est laissé activé et non protégé. Un attaquant pourrait potentiellement accéder à votre ordinateur et compromettre vos données sensibles ou même prendre le contrôle de votre système.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-ItemProperty -Path ''HKLM:\System\CurrentControlSet\Control\Terminal Server'' -Name fDenyTSConnections -ErrorAction SilentlyContinue).fDenyTSConnections -eq 0) { ''Terminal Services connections allowed'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\System\CurrentControlSet\Control\Terminal Server'' -Name fDenyTSConnections -Value 1'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\System\CurrentControlSet\Control\Terminal Server'' -Name fDenyTSConnections -Value 0'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Mise à jour Windows désactivée

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Configure Automatic Updates*

La désactivation de la mise à jour de Windows empêche l'installation des correctifs et des mises à jour de sécurité critiques sur votre système, laissant votre système vulnérable aux exploits et menaces connus. Il est fortement recommandé d'activer la mise à jour de Windows pour garantir que votre système est à jour avec les derniers correctifs de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('$registryPath = ''HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU''', '$noAutoUpdate = (Get-ItemProperty -Path $registryPath -Name NoAutoUpdate -ErrorAction SilentlyContinue).NoAutoUpdate', '$useWUServer = (Get-ItemProperty -Path $registryPath -Name UseWUServer -ErrorAction SilentlyContinue).UseWUServer', 'Write-Output ($(if ($noAutoUpdate -eq 0 -or $useWUServer -eq 1) { '''' } else { $messages = @()', 'if ($noAutoUpdate -ne 0) {$messages += ''NoAutoUpdate is set.''}', 'if ($useWUServer -ne 1) {$messages += ''Updates are not managed through GPO.''}', '$messages -join '' '' }))'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU /v NoAutoUpdate /t REG_DWORD /d 0 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU /v NoAutoUpdate /t REG_DWORD /d 1 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Compte Invité activé

## Menace


**Dimension : credentials / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure Guest account status is disabled*

Le compte Invité est un compte par défaut dans Windows, qui permet aux utilisateurs d'accéder au système avec des privilèges limités. Il est recommandé de désactiver ce compte pour empêcher tout accès non autorisé à votre système et à vos données.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('$guestAccount = Get-LocalUser | Where-Object {$_.SID -like ''*-501''}', 'if ($guestAccount.Enabled) {''Guest account is active''} else {''''}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('$guestAccount = Get-LocalUser | Where-Object {$_.SID -like ''*-501''}', 'if ($guestAccount.Enabled) {Disable-LocalUser -Name $guestAccount.Name}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('$guestAccount = Get-LocalUser | Where-Object {$_.SID -like ''*-501''}', 'if (-not $guestAccount.Enabled) {Enable-LocalUser -Name $guestAccount.Name}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Compte administrateur intégré activé

## Menace


**Dimension : credentials / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Built-in Administrator account status*

Le compte administrateur intégré est un compte puissant qui a un accès complet au système. Avoir ce compte activé représente un risque de sécurité car c'est une cible courante pour les attaquants. Il devrait être désactivé sauf s'il est absolument nécessaire de l'activer.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('$adminAccount = Get-LocalUser | Where-Object {$_.SID -like ''*-500''}', 'if ($adminAccount.Enabled) {''Built-in Administrator account enabled''} else {''''}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('$adminAccount = Get-LocalUser | Where-Object {$_.SID -like ''*-500''}', 'if ($adminAccount.Enabled) {Disable-LocalUser -Name $adminAccount.Name}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('$adminAccount = Get-LocalUser | Where-Object {$_.SID -like ''*-500''}', 'if (-not $adminAccount.Enabled) {Enable-LocalUser -Name $adminAccount.Name}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Pare-feu Windows désactivé

## Menace


**Dimension : network / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Ensure Windows Firewall is Enabled*

Le pare-feu Windows est une fonctionnalité intégrée de Windows qui aide à protéger votre ordinateur contre les accès non autorisés. Lorsqu'il est désactivé, votre ordinateur est vulnérable aux attaques en provenance du réseau. Nous vous recommandons de l'activer.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-NetFirewallProfile -All | Where-Object { $_.Enabled -eq ''False'' })) { ''One or more firewall profiles are disabled'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Service Registre Distant activé

## Menace


**Dimension : system services / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Ensure Remote Registry Service is disabled*

Le Service Registre Distant permet l'accès distant au Registre de Windows. Cela peut être un risque de sécurité si cela n'est pas correctement sécurisé.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-Service -Name RemoteRegistry).Status -eq ''Running'') { ''RemoteRegistry service is running'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('(sc.exe config RemoteRegistry start= disabled) -and (sc.exe stop RemoteRegistry)'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('(sc.exe config RemoteRegistry start= auto) -and (sc.exe start RemoteRegistry)'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Protocoles LM et NTLMv1 activés

## Menace


**Dimension : credentials / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Network security: LAN Manager authentication level*

Les protocoles LM et NTLMv1 sont des protocoles d'authentification obsolètes et peu sûrs. Ils doivent être désactivés pour prévenir les menaces potentielles à la sécurité. Le fait de laisser ces protocoles activés peut permettre à des attaquants de déchiffrer des mots de passe et d'obtenir un accès non autorisé à des informations sensibles.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 0|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if(((Get-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA'' -ErrorAction SilentlyContinue).LMCompatibilityLevel -lt 5) -or ((Get-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0'' -ErrorAction SilentlyContinue).NtlmMinClientSec -lt 537395200) -or ((Get-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0'' -ErrorAction SilentlyContinue).NtlmMinServerSec -lt 537395200)) { ''Weak NTLM settings'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 0|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA'' -Name ''LMCompatibilityLevel'' -Value ''5'' -Type DWord', 'Set-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0'' -Name ''NtlmMinClientSec'' -Value ''537395200'' -Type DWord', 'Set-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0'' -Name ''NtlmMinServerSec'' -Value ''537395200'' -Type DWord'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 0|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA'' -Name ''LmCompatibilityLevel'' -Value ''1'' -Type DWord', 'Set-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0'' -Name ''NtlmMinClientSec'' -Value ''262144'' -Type DWord', 'Set-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0'' -Name ''NtlmMinServerSec'' -Value ''537395200'' -Type DWord'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Protection du processus Lsass.exe désactivée

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure LSASS is configured to run as a Protected Process*

Lsass.exe est un processus système essentiel qui gère l'authentification de l'utilisateur. Il contient des informations sensibles telles que des mots de passe et des jetons de sécurité. Si ce processus est compromis, cela peut entraîner une violation de sécurité. L'activation de la protection du processus Lsass.exe aide à prévenir les attaques contre ce processus. Ce contenu vous montrera comment activer la protection du processus Lsass.exe.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-ItemProperty -Path ''HKLM:\SYSTEM\CurrentControlSet\Control\Lsa'' -Name ''RunAsPPL'' -ErrorAction SilentlyContinue).RunAsPPL -eq 0) { ''RunAsPPL is a REG_DWORD with value 0'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v RunAsPPL /t REG_DWORD /d 1 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|
  


**Script**
```sh
$__EDAMAME_LINES = @('reg add HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v RunAsPPL /t REG_DWORD /d 0 /f'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# La stratégie d'exécution de PowerShell n'est pas sécurisée

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure PowerShell Execution Policy is set to RemoteSigned*

PowerShell est un outil en ligne de commande puissant intégré à Windows, souvent utilisé par des attaquants pour effectuer des activités malveillantes. La stratégie d'exécution détermine les scripts autorisés à s'exécuter sur un système Windows. Si la stratégie d'exécution est pas définie sur Unrestricted, cela pourrait permettre à un attaquant d'exécuter des scripts malveillants sur votre système.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('$currentUserPolicy= Get-ExecutionPolicy -Scope CurrentUser', 'if($currentUserPolicy -eq ''Unrestricted'') { ''Execution Policy is unrestricted'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|restart|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ExecutionPolicy -ExecutionPolicy Default -Scope CurrentUser -Force'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|restart|
  


**Script**
```sh
$__EDAMAME_LINES = @('Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser -Force'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Navigateur Chrome non à jour

## Menace


**Dimension : applications / Sévérité : 3**

Votre navigateur Google Chrome n'est pas à jour. Exécuter la dernière version garantit que vous disposez des dernières fonctionnalités de sécurité et des améliorations de performance.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$path = 'HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\Google Chrome'
if (Test-Path $path) { $local_version = (Get-ItemProperty -Path $path).DisplayVersion
$web_content = Invoke-WebRequest -UseBasicParsing 'https://chromiumdash.appspot.com/fetch_releases?channel=Stable&platform=Windows&num=1'
$latest_version = ($web_content.Content | ConvertFrom-Json)[0].version
if ([version]$latest_version -le [version]$local_version) { Write-Output '' } else { Write-Output 'Chrome is not up to date (Installed: $local_version, Latest: $latest_version)'
} } else { Write-Output '' }
```
  

## Remédiation


```sh
https://support.google.com/chrome/answer/95414?hl=fr
```
## Retour en arrière


```sh
https://support.google.com/chrome/a/answer/6350036?hl=fr
```
# Protocole SMBv1 activé

## Menace


**Dimension : network / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Ensure SMBv1 protocol is disabled*

Le protocole SMBv1 est activé sur votre système. Ce protocole est obsolète et présente des vulnérabilités connues qui peuvent permettre aux attaquants de prendre le contrôle de votre système. Il devrait être désactivé pour améliorer la sécurité de votre système.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('if((Get-SmbServerConfiguration).EnableSMB1Protocol -eq $true) { ''SMBv1 enabled'' } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|restart|
  


**Script**
```sh
$__EDAMAME_LINES = @('Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -norestart'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|restart|
  


**Script**
```sh
$__EDAMAME_LINES = @('Enable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -norestart'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

# Aucune option de connexion activée

## Menace


**Dimension : credentials / Sévérité : 5**

Votre système n'a actuellement activé aucune option de connexion. Il est important d'activer des options de connexion telles que des mots de passe, un code PIN ou Windows Hello pour assurer la protection sécurisée de votre appareil.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('$lastLoggedOnProvider = (Get-ItemProperty -Path ''HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\LogonUI'' -Name ''LastLoggedOnProvider'' -ErrorAction SilentlyContinue).LastLoggedOnProvider', 'if ($null -eq $lastLoggedOnProvider) { ''Registry entry not present'' } elseif ($lastLoggedOnProvider -like ''*NgcPin*'') { $pinLength = (Get-ItemProperty -Path ''HKLM:\SOFTWARE\Policies\Microsoft\PassportForWork\PINComplexity'' -Name ''MinimumPINLength'' -ErrorAction SilentlyContinue).MinimumPINLength', 'if ($pinLength -lt 6) { ''Windows Hello PIN does not meet the minimum length requirement.'' } else { '''' } } else { '''' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
ms-settings:signinoptions
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
ms-settings:signinoptions
```
  

# Windows Hello n'est pas disponible

## Menace


**Dimension : credentials / Sévérité : 5**

Windows Hello, une fonctionnalité de sécurité essentielle, n'est pas disponible sur votre système. L'activer fournit des mécanismes de sécurité avancés tels que l'authentification par PIN et biométrique.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('$helloAvailable = $false', '$sawHelloProvider = $false', '', '$credentialProvidersPath = ''HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Providers''', '$excludedProvidersPath = ''HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System''', '$excludedProviders = @((Get-ItemProperty -Path $excludedProvidersPath -Name ExcludedCredentialProviders -ErrorAction SilentlyContinue).ExcludedCredentialProviders)', '$helloProviderGuids = @(', '    ''{D6886603-9D2F-4EB2-B667-1971041FA96B}'', # Windows Hello PIN / NGC', '    ''{8AF662BF-65A0-4D0A-A540-A338A999D36F}'', # Facial recognition', '    ''{BEC09223-B018-416D-A0AC-523971B639F5}''  # Fingerprint recognition', ')', '', 'foreach ($providerGuid in $helloProviderGuids) {', '    $providerPath = Join-Path $credentialProvidersPath $providerGuid', '    if (Test-Path $providerPath) {', '        $sawHelloProvider = $true', '        $provider = Get-ItemProperty -Path $providerPath -Name Disabled -ErrorAction SilentlyContinue', '        $providerExcluded = $excludedProviders -contains $providerGuid', '        if (($null -eq $provider.Disabled -or [int]$provider.Disabled -ne 1) -and -not $providerExcluded) {', '            $helloAvailable = $true', '            break', '        }', '    }', '}', '', 'if (-not $helloAvailable -and -not $sawHelloProvider -and (Test-Path ''HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Ngc\Status'')) {', '    $helloAvailable = $true', '}', '', 'if ($helloAvailable) { '''' } else { ''Windows Hello is not available.'' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
ms-settings:signinoptions
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
ms-settings:signinoptions
```
  

# Le verrouillage de l'économiseur d'écran n'est pas correctement configuré

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Machine inactivity limit, ISO 27001/2,A.11.2.8-Unattended User Equipment, SOC 2,CC6.1-Logical Access*

Les paramètres de verrouillage de l'économiseur d'écran ne sont pas correctement configurés. Assurer un économiseur d'écran sécurisé et actif avec un délai raisonnable améliore la sécurité physique de votre système.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
$__EDAMAME_LINES = @('# The account''s screensaver settings: those a policy sets, else its own.', '# The session locks only when a screen saver program is set, the screen', '# saver is active and secure, and it starts within 600 seconds. Numbers are', '# compared as numbers; a missing value fails.', '$policy = Get-ItemProperty -Path ''HKCU:\Software\Policies\Microsoft\Windows\Control Panel\Desktop'' -ErrorAction SilentlyContinue', '$own = Get-ItemProperty -Path ''HKCU:\Control Panel\Desktop'' -ErrorAction SilentlyContinue', 'function Get-DesktopValue([string]$name) {', '  if ($policy -and $null -ne $policy.$name) { return [string]$policy.$name }', '  if ($own -and $null -ne $own.$name) { return [string]$own.$name }', '  return $null', '}', '$timeout = 0', '$active = 0', '$secure = 0', '$timeoutSet = [int]::TryParse((Get-DesktopValue ''ScreenSaveTimeOut''), [ref]$timeout)', '$null = [int]::TryParse((Get-DesktopValue ''ScreenSaveActive''), [ref]$active)', '$null = [int]::TryParse((Get-DesktopValue ''ScreenSaverIsSecure''), [ref]$secure)', '$program = Get-DesktopValue ''SCRNSAVE.EXE''', '$programSet = [bool]$program -and (Test-Path -LiteralPath ([Environment]::ExpandEnvironmentVariables($program)) -PathType Leaf)', 'if ($programSet -and $active -eq 1 -and $secure -eq 1 -and $timeoutSet -and $timeout -gt 0 -and $timeout -le 600) { '''' } else { ''Screensaver lock is not properly configured.'' }'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|admin|
  


**Script**
```sh
$__EDAMAME_LINES = @('# The account''s own settings: its registry hive under HKEY_USERS, by its SID,', '# when the helper passes the account''s name; HKCU otherwise. Windows reads', '# these values as strings. The lock needs a screen saver program: when none', '# is set, or the one set is missing, the blank screen saver of the system is', '# chosen. Windows reads the values at the account''s next sign-in.', '$desktopKey = ''HKCU:\Control Panel\Desktop''', 'if ($edamameUser) {', '  $userSid = $null', '  try {', '    $userSid = (New-Object System.Security.Principal.NTAccount($edamameUser)).Translate([System.Security.Principal.SecurityIdentifier]).Value', '  } catch { }', '  if (-not $userSid) {', '    [Console]::Error.WriteLine(''Screensaver settings not written: the account name has no SID'')', '    exit 1', '  }', '  if (-not (Test-Path -LiteralPath "Registry::HKEY_USERS\$userSid")) {', '    [Console]::Error.WriteLine(''Screensaver settings not written: no loaded registry hive for the account'')', '    exit 1', '  }', '  $desktopKey = "Registry::HKEY_USERS\$userSid\Control Panel\Desktop"', '}', '$blankScreenSaver = Join-Path ([Environment]::SystemDirectory) ''scrnsave.scr''', 'try {', '  $program = [string](Get-ItemProperty -LiteralPath $desktopKey -Name ''SCRNSAVE.EXE'' -ErrorAction SilentlyContinue).''SCRNSAVE.EXE''', '  if (-not $program -or -not (Test-Path -LiteralPath ([Environment]::ExpandEnvironmentVariables($program)) -PathType Leaf)) {', '    if (-not (Test-Path -LiteralPath $blankScreenSaver -PathType Leaf)) {', '      throw "no screen saver program at $blankScreenSaver"', '    }', '    Set-ItemProperty -LiteralPath $desktopKey -Name ''SCRNSAVE.EXE'' -Value $blankScreenSaver -Type String -ErrorAction Stop', '  }', '  Set-ItemProperty -LiteralPath $desktopKey -Name ''ScreenSaveTimeOut'' -Value ''600'' -Type String -ErrorAction Stop', '  Set-ItemProperty -LiteralPath $desktopKey -Name ''ScreenSaveActive'' -Value ''1'' -Type String -ErrorAction Stop', '  Set-ItemProperty -LiteralPath $desktopKey -Name ''ScreenSaverIsSecure'' -Value ''1'' -Type String -ErrorAction Stop', '} catch {', '  [Console]::Error.WriteLine("Screensaver settings not written: $($_.Exception.Message)")', '  exit 1', '}'); $__EDAMAME_SCRIPT = $__EDAMAME_LINES -join "`n"; Invoke-Expression $__EDAMAME_SCRIPT
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
ms-settings:lockscreen
```
  

# Règle métier non respectée

## Menace


**Dimension : applications / Sévérité : 1**

Une ou plusieurs règles métier ne sont pas respectées. Veuillez consulter la sortie de la commande pour plus de détails. Pour activer les règles métier, définissez la variable d'environnement EDAMAME_BUSINESS_RULES_CMD. Voir : https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
business_rules
```
  

## Remédiation


```sh
Ce contrôle exécute le script défini par votre organisation dans EDAMAME_BUSINESS_RULES_CMD ; la sortie du contrôle sur cette fiche nomme la règle en défaut. Sans script défini, le contrôle est signalé comme non configuré, pas comme un échec. Documentation : <a href="https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules">Règles métier</a>.
```
## Retour en arrière


```sh
Ce contrôle exécute le script défini par votre organisation dans EDAMAME_BUSINESS_RULES_CMD ; la sortie du contrôle sur cette fiche nomme la règle en défaut. Sans script défini, le contrôle est signalé comme non configuré, pas comme un échec. Documentation : <a href="https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules">Règles métier</a>.
```
# Agent Cursor non sécurisé

## Menace


**Dimension : applications / Sévérité : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Cursor est installé mais EDAMAME ne le protège pas complètement : la détection des schémas d'attaque ou la détection de divergence d'intention est désactivée, aucun modèle d'IA n'arbitre, ou son observateur de transcripts est en pause. L'intention de l'agent n'est pas corrélée avec la télémétrie système et l'agent est moins protégé.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
unsecured_cursor
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

# Agent Claude Code non sécurisé

## Menace


**Dimension : applications / Sévérité : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Claude Code est installé mais EDAMAME ne le protège pas complètement : la détection des schémas d'attaque ou la détection de divergence d'intention est désactivée, aucun modèle d'IA n'arbitre, ou son observateur de transcripts est en pause. L'intention de l'agent n'est pas corrélée avec la télémétrie système et l'agent est moins protégé.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
unsecured_claude_code
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

# Agent Claude Desktop non sécurisé

## Menace


**Dimension : applications / Sévérité : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Claude Desktop est installé mais EDAMAME ne le protège pas complètement : la détection des schémas d'attaque ou la détection de divergence d'intention est désactivée, aucun modèle d'IA n'arbitre, ou son observateur de transcripts est en pause. L'intention de l'agent n'est pas corrélée avec la télémétrie système et l'agent est moins protégé.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
unsecured_claude_desktop
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

# Agent OpenClaw non sécurisé

## Menace


**Dimension : applications / Sévérité : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

OpenClaw est installé mais EDAMAME ne le protège pas complètement : la détection des schémas d'attaque ou la détection de divergence d'intention est désactivée, aucun modèle d'IA n'arbitre, ou son observateur de transcripts est en pause. L'intention de l'agent n'est pas corrélée avec la télémétrie système et l'agent est moins protégé.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
unsecured_openclaw
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

# Agent IA avec un rayon d'impact eleve sur l'hote

## Menace


**Dimension : applications / Sévérité : 3**

*Tags : AI Agent Posture, Agentic Trust Controls,ADV-03-Re-test on system change, Agentic Trust Controls,AID-01-Verifiable agent identity, Agentic Trust Controls,AID-02-Agent identity and state provisioning support, Agentic Trust Controls,AID-03-Least-privilege tool scoping, Agentic Trust Controls,AID-04-Just-in-time privilege support, Agentic Trust Controls,AID-05-Authority attestation at execution, Agentic Trust Controls,AID-06-Agent onboarding authorization, Agentic Trust Controls,AID-08-Agent offboarding and decommissioning, Agentic Trust Controls,GOV-01-Agent inventory as governed asset, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,HOA-02-Risk-tiered autonomy, Agentic Trust Controls,HOA-03-Escalation criteria for autonomous action, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-04-Instrumentation for external enforcement, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,SCP-01-Model and tool provenance verification, Agentic Trust Controls,SCP-02-Dependency integrity for composed tools, Agentic Trust Controls,SCP-03-Third-party agent vetting before delegation, Agentic Trust Controls,SCP-05-Tool and MCP definition integrity, Agentic Trust Controls,SCP-X39791-Model and platform change management, Agentic Trust Controls,TUE-01-Deterministic tool guardrails, Agentic Trust Controls,TUE-02-Tool allowlisting and denylisting, Agentic Trust Controls,TUE-03-Parameter validation before execution, Agentic Trust Controls,TUE-04-Tool execution sandboxing, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, Agentic Trust Controls,TUE-06-Environment-specific action policy, Agentic Trust Controls,TUE-09-AI platform hardening and posture management, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.5.9-Inventory of information and other associated assets, ISO 27001:2022,A.8.10-Information deletion, ISO 27001:2022,A.8.16-Monitoring activities, ISO 27001:2022,A.8.3-Information access restriction, ISO 27001:2022,A.8.31-Separation of development; test and production environments, ISO 27001:2022,A.8.9-Configuration management, ISO/IEC 42001:2023,A.10.2-Allocating Responsibilities, ISO/IEC 42001:2023,A.10.3-Suppliers, ISO/IEC 42001:2023,A.4.4-Tooling resources, ISO/IEC 42001:2023,A.4.5-System and computing resources, ISO/IEC 42001:2023,A.5.2-AI system impact assessment process, ISO/IEC 42001:2023,A.6.1.3-Processes for responsible design and development of AI systems, ISO/IEC 42001:2023,A.6.2.3-Documentation of AI system design and development, ISO/IEC 42001:2023,A.6.2.4-AI system verification and validation, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, ISO/IEC 42001:2023,A.6.2.8-AI system recording of event logs, ISO/IEC 42001:2023,A.9.2-Processes for responsible use of AI, ISO/IEC 42001:2023,A.9.4-Intended use of the AI system, OWASP GenAI Agentic Top 10,ASI02-Tool Misuse and Exploitation, OWASP GenAI Agentic Top 10,ASI03-Identity and Privilege Abuse, OWASP GenAI Agentic Top 10,ASI04-Agentic Supply Chain Vulnerabilities, OWASP GenAI Agentic Top 10,ASI05-Unexpected Code Execution, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents, OWASP GenAI LLM Top 10,LLM03-Supply Chain, OWASP GenAI LLM Top 10,LLM06-Excessive Agency*

Un agent de codage IA s'execute sans bac a sable (acces complet a vos fichiers utilisateur) et possede un rayon d'impact eleve sur l'hote : l'hote accorde un sudo sans mot de passe a l'utilisateur de l'agent, et/ou l'agent a ete observe en train de lancer des sous-processus critiques (ssh, netcat, docker, shells bruts). Si un tel agent est compromis, l'attaquant herite de cette portee.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
agents_with_blast_radius
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agents_exposure
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agents_exposure
```
  

# Agents IA sans harnais de gouvernance

## Menace


**Dimension : applications / Sévérité : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,AID-01-Verifiable agent identity, Agentic Trust Controls,AID-02-Agent identity and state provisioning support, Agentic Trust Controls,AID-03-Least-privilege tool scoping, Agentic Trust Controls,AID-04-Just-in-time privilege support, Agentic Trust Controls,AID-05-Authority attestation at execution, Agentic Trust Controls,AID-08-Agent offboarding and decommissioning, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,HOA-02-Risk-tiered autonomy, Agentic Trust Controls,HOA-03-Escalation criteria for autonomous action, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-04-Instrumentation for external enforcement, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-01-Deterministic tool guardrails, Agentic Trust Controls,TUE-03-Parameter validation before execution, Agentic Trust Controls,TUE-04-Tool execution sandboxing, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, Agentic Trust Controls,TUE-06-Environment-specific action policy, Agentic Trust Controls,TUE-09-AI platform hardening and posture management, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.10-Information deletion, ISO 27001:2022,A.8.16-Monitoring activities, ISO 27001:2022,A.8.3-Information access restriction, ISO 27001:2022,A.8.31-Separation of development; test and production environments, ISO 27001:2022,A.8.9-Configuration management, ISO/IEC 42001:2023,A.4.5-System and computing resources, ISO/IEC 42001:2023,A.5.2-AI system impact assessment process, ISO/IEC 42001:2023,A.6.1.3-Processes for responsible design and development of AI systems, ISO/IEC 42001:2023,A.6.2.3-Documentation of AI system design and development, ISO/IEC 42001:2023,A.6.2.4-AI system verification and validation, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, ISO/IEC 42001:2023,A.6.2.8-AI system recording of event logs, ISO/IEC 42001:2023,A.9.2-Processes for responsible use of AI, ISO/IEC 42001:2023,A.9.4-Intended use of the AI system, OWASP GenAI Agentic Top 10,ASI02-Tool Misuse and Exploitation, OWASP GenAI Agentic Top 10,ASI03-Identity and Privilege Abuse, OWASP GenAI Agentic Top 10,ASI05-Unexpected Code Execution, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents, OWASP GenAI LLM Top 10,LLM06-Excessive Agency*

Des agents de codage IA sont presents sur cet hote mais aucun ne s'execute dans un harnais de gouvernance (plan de controle) reconnu tel qu'AgentField ou Rippletide. Sans harnais, aucune politique, identite, budget par tache, liste d'autorisation d'outils ni piste d'audit n'encadre les actions de l'agent - une lacune de gouvernance pour les agents IA qui s'executent sur cet hote. EDAMAME detecte l'empreinte sur disque des harnais connus ; cela disparait des qu'un harnais est installe pour l'utilisateur qui execute les agents.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
agents_without_harness
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agents_exposure
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agents_exposure
```
  

# L'agent echappe a la frontiere de son harnais de gouvernance

## Menace


**Dimension : applications / Sévérité : 4**

*Tags : AI Agent Posture, Agentic Trust Controls,AID-01-Verifiable agent identity, Agentic Trust Controls,AID-02-Agent identity and state provisioning support, Agentic Trust Controls,AID-03-Least-privilege tool scoping, Agentic Trust Controls,AID-04-Just-in-time privilege support, Agentic Trust Controls,AID-05-Authority attestation at execution, Agentic Trust Controls,AID-08-Agent offboarding and decommissioning, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,HOA-02-Risk-tiered autonomy, Agentic Trust Controls,HOA-03-Escalation criteria for autonomous action, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-04-Instrumentation for external enforcement, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-01-Deterministic tool guardrails, Agentic Trust Controls,TUE-03-Parameter validation before execution, Agentic Trust Controls,TUE-04-Tool execution sandboxing, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, Agentic Trust Controls,TUE-06-Environment-specific action policy, Agentic Trust Controls,TUE-09-AI platform hardening and posture management, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.10-Information deletion, ISO 27001:2022,A.8.16-Monitoring activities, ISO 27001:2022,A.8.3-Information access restriction, ISO 27001:2022,A.8.31-Separation of development; test and production environments, ISO 27001:2022,A.8.9-Configuration management, ISO/IEC 42001:2023,A.4.5-System and computing resources, ISO/IEC 42001:2023,A.5.2-AI system impact assessment process, ISO/IEC 42001:2023,A.6.1.3-Processes for responsible design and development of AI systems, ISO/IEC 42001:2023,A.6.2.3-Documentation of AI system design and development, ISO/IEC 42001:2023,A.6.2.4-AI system verification and validation, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, ISO/IEC 42001:2023,A.6.2.8-AI system recording of event logs, ISO/IEC 42001:2023,A.9.2-Processes for responsible use of AI, ISO/IEC 42001:2023,A.9.4-Intended use of the AI system, OWASP GenAI Agentic Top 10,ASI02-Tool Misuse and Exploitation, OWASP GenAI Agentic Top 10,ASI03-Identity and Privilege Abuse, OWASP GenAI Agentic Top 10,ASI05-Unexpected Code Execution, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents, OWASP GenAI LLM Top 10,LLM06-Excessive Agency*

Un agent de codage IA sur cet hote s'execute dans un harnais de gouvernance (plan de controle) reconnu tel qu'AgentField ou Rippletide, mais presente neanmoins une evasion de son rayon d'impact sur l'hote - il n'a pas de bac a sable ET peut devenir root (sudo sans mot de passe) et/ou a ete observe en train de lancer un sous-processus critique (ssh, netcat, docker, un shell brut). Un plan de controle est deploye mais ne confine pas reellement l'agent, ce qui est pire que l'absence de harnais : la couche de gouvernance est contournee. EDAMAME lit l'empreinte du harnais et la portee de l'agent sur l'hote depuis le disque ; cela disparait quand la breche est corrigee (agent place dans un bac a sable, sudo sans mot de passe supprime).
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
harness_divergence
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agents_exposure
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agents_exposure
```
  

# Un agent IA expose un serveur MCP non protege

## Menace


**Dimension : applications / Sévérité : 3**

*Tags : AI Agent Posture, Agentic Trust Controls,AID-01-Verifiable agent identity, Agentic Trust Controls,AID-02-Agent identity and state provisioning support, Agentic Trust Controls,AID-03-Least-privilege tool scoping, Agentic Trust Controls,AID-04-Just-in-time privilege support, Agentic Trust Controls,AID-05-Authority attestation at execution, Agentic Trust Controls,AID-08-Agent offboarding and decommissioning, Agentic Trust Controls,HOA-02-Risk-tiered autonomy, Agentic Trust Controls,HOA-03-Escalation criteria for autonomous action, Agentic Trust Controls,RBM-04-Instrumentation for external enforcement, Agentic Trust Controls,TUE-01-Deterministic tool guardrails, Agentic Trust Controls,TUE-03-Parameter validation before execution, Agentic Trust Controls,TUE-06-Environment-specific action policy, ISO 27001:2022,A.8.10-Information deletion, ISO 27001:2022,A.8.3-Information access restriction, ISO/IEC 42001:2023,A.4.5-System and computing resources, ISO/IEC 42001:2023,A.5.2-AI system impact assessment process, ISO/IEC 42001:2023,A.6.1.3-Processes for responsible design and development of AI systems, ISO/IEC 42001:2023,A.6.2.3-Documentation of AI system design and development, ISO/IEC 42001:2023,A.6.2.4-AI system verification and validation, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, ISO/IEC 42001:2023,A.6.2.8-AI system recording of event logs, ISO/IEC 42001:2023,A.9.2-Processes for responsible use of AI, ISO/IEC 42001:2023,A.9.4-Intended use of the AI system, MITRE ATLAS,AML.T0049-Exploit Public-Facing Application, MITRE ATLAS,AML.T0053-AI Agent Tool Invocation, OWASP GenAI Agentic Top 10,ASI02-Tool Misuse and Exploitation, OWASP GenAI Agentic Top 10,ASI03-Identity and Privilege Abuse, OWASP GenAI LLM Top 10,LLM06-Excessive Agency*

Un agent de codage IA sur cet hote declare un serveur MCP (Model Context Protocol) joignable au-dela de cette machine sans protection adequate : un serveur local lie a toutes les interfaces plutot qu'a la boucle locale et sans authentification forte, un point de terminaison distant contacte en clair via http:// ou ws://, ou un serveur joignable sur le reseau local exposant des outils privilegies (shell, systeme de fichiers, conteneurs) sans aucune authentification. Les serveurs MCP executent des outils pour le compte de l'agent : quiconque atteint le point de terminaison herite donc des capacites accordees a l'agent, sans jamais compromettre l'agent lui-meme. Cela disparait des que le serveur est lie a la boucle locale, passe en TLS ou place derriere une authentification.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
mcp_risk
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agents_exposure
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agents_exposure
```
  

# Agent Codex CLI non sécurisé

## Menace


**Dimension : applications / Sévérité : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Codex CLI est installé mais EDAMAME ne le protège pas complètement : la détection des schémas d'attaque ou la détection de divergence d'intention est désactivée, aucun modèle d'IA n'arbitre, ou son observateur de transcripts est en pause. L'intention de l'agent n'est pas corrélée avec la télémétrie système et l'agent est moins protégé.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
unsecured_codex
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

# Agent Hermes non sécurisé

## Menace


**Dimension : applications / Sévérité : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Hermes Agent est installé mais EDAMAME ne le protège pas complètement : la détection des schémas d'attaque ou la détection de divergence d'intention est désactivée, aucun modèle d'IA n'arbitre, ou son observateur de transcripts est en pause. L'intention de l'agent n'est pas corrélée avec la télémétrie système et l'agent est moins protégé.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
unsecured_hermes
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

# Agent Cline non sécurisé

## Menace


**Dimension : applications / Sévérité : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Cline est installé mais EDAMAME ne le protège pas complètement : la détection des schémas d'attaque ou la détection de divergence d'intention est désactivée, aucun modèle d'IA n'arbitre, ou son observateur de transcripts est en pause. L'intention de l'agent n'est pas corrélée avec la télémétrie système et l'agent est moins protégé.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
unsecured_cline
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

# Agent Paseo non sécurisé

## Menace


**Dimension : applications / Sévérité : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Paseo est installé mais EDAMAME ne le protège pas complètement : la détection des schémas d'attaque ou la détection de divergence d'intention est désactivée, aucun modèle d'IA n'arbitre, ou son observateur de transcripts est en pause. Paseo lance d'autres agents de code : EDAMAME lit leurs sessions dans le stockage propre à chaque agent, et seulement pour les agents pris en charge.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
unsecured_paseo
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

# Agent Pi non sécurisé

## Menace


**Dimension : applications / Sévérité : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Pi est installé mais EDAMAME ne le protège pas complètement : la détection des schémas d'attaque ou la détection de divergence d'intention est désactivée, aucun modèle d'IA n'arbitre, ou son observateur de transcripts est en pause. L'intention de l'agent n'est pas corrélée avec la télémétrie système et l'agent est moins protégé.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|
  


**Script**
```sh
unsecured_pi
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Windows 10|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  
