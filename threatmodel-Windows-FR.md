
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
* [Trafic sortant non vérifié ou non sécurisé](#trafic-sortant-non-vrifi-ou-non-scuris)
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

# EDAMAME Helper inactif

## Menace


**Dimension : system services / Sévérité : 5**

Le logiciel d'assistance d'EDAMAME n'est pas en cours d'exécution ou a besoin d'être mis à jour. Il est requis pour une analyse complète du score de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>helper_check</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>https://github.com/edamametechnologies/edamame_helper/releases/download</code></pre>|

## Retour en arrière


<pre><code>https://github.com/edamametechnologies/edamame_helper</code></pre>
# Activation de la mise en cache des identifiants de connexion

## Menace


**Dimension : credentials / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Interactive logon: Number of previous logons to cache*

Les identifiants de connexion mis en cache représentent un risque pour la sécurité car ils peuvent être utilisés par des pirates pour accéder à votre système. Ils sont stockés sur votre système et peuvent être récupérés par des pirates qui accèdent à votre ordinateur ou à votre réseau. Nous vous recommandons de désactiver les identifiants de connexion mis en cache afin de renforcer la sécurité de votre système.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>if(((Get-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\CredUI&#x27; -Name &#x27;DisablePasswordCaching&#x27; -ErrorAction SilentlyContinue).DisablePasswordCaching) -ne 1) { &#x27;Password caching is not disabled&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\CredUI /v DisablePasswordCaching /t REG_DWORD /d 1 /f</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\CredUI /v DisablePasswordCaching /t REG_DWORD /d 0 /f</code></pre>|

# Pas d'antivirus activé

## Menace


**Dimension : applications / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Configure Microsoft Defender Antivirus, ISO 27001/2,A.12.2.1-Malware Controls, SOC 2,CC6.8-Malware Protection*

Vous n'avez pas d'antivirus installé (Windows Defender, Sentinel One...). Nous vous recommandons d'en activer un.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>Function Get-AVStatus { [cmdletbinding()] Param() Process { $AV = Get-CimInstance -Namespace &#x27;root/SecurityCenter2&#x27; -ClassName &#x27;AntivirusProduct&#x27;; $enabledAVs = $AV &#124; Where-Object { $productState = &#x27;0x{0:x}&#x27; -f $_.ProductState; $enabled = $productState.Substring(3, 2) -match &#x27;10&#124;11&#x27;; return $enabled }; if (-not $enabledAVs) { Write-Output &#x27;epp_disabled&#x27; } } }; Get-AVStatus</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>ms-settings:windowsdefender</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>ms-settings:windowsdefender</code></pre>|

# Pas de gestionnaire de mots de passe installé

## Menace


**Dimension : credentials / Sévérité : 4**

Vous n'avez pas de gestionnaire de mots de passe installé. Nous vous recommandons d'en installer un.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|admin|<pre><code>$installed = @(Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*, HKLM:\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* -ErrorAction SilentlyContinue &#124; Where-Object { $_.DisplayName -match &#x27;1Password&#124;LastPass&#124;KeePass&#124;Bitwarden&#124;Dashlane&#x27; }).Count; if ($installed -eq 0) { Write-Output &#x27;No password manager installed&#x27; }</code></pre>|

## Remédiation


<pre><code>https://fr.wikipedia.org/wiki/Gestionnaire_de_mots_de_passe</code></pre>
## Retour en arrière


<pre><code>https://fr.wikipedia.org/wiki/Gestionnaire_de_mots_de_passe</code></pre>
# Encryption du disque désactivée

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Configure BitLocker Drive Encryption, ISO 27001/2,A.8.3.1-Media Protection, SOC 2,CC6.7-Data Protection*

Votre stockage principal n'est pas crypté. Bien qu'il y ait un petit impact sur les performances en l'activant, nous vous invitons vraiment à le configurer. Sans cela, toute personne accédant physiquement à votre ordinateur peut accéder à vos données.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|admin|<pre><code>if ((Get-WmiObject -Class Win32_ComputerSystem).Model -notmatch &#x27;Virtual&#x27;) { if ((Get-BitLockerVolume).ProtectionStatus -eq &#x27;Off&#x27;) { Write-Output &#x27;File system not encrypted&#x27; } }</code></pre>|

## Remédiation


<pre><code>https://support.microsoft.com/fr-fr/windows/activer-le-chiffrement-de-l-appareil-0c453637-bc88-7d95-5074-dc66c78d6d5b</code></pre>
## Retour en arrière


<pre><code>https://support.microsoft.com/fr-fr/windows/d%C3%A9sactiver-bitlocker-c98bb8d0-0fe7-88d8-7436-c29e90abef0c</code></pre>
# Contrôle de compte d'utilisateur désactivé

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,User Account Control: Admin Approval Mode*

Le Contrôle de compte d'utilisateur (UAC) est une fonctionnalité de sécurité dans Windows qui aide à prévenir les modifications non autorisées sur votre ordinateur. Si UAC est désactivé, il est plus facile pour les logiciels malveillants de faire des changements sur votre système sans votre connaissance. Vous devez activer UAC pour protéger votre système contre de telles attaques.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>if((Get-ItemProperty -Path &#x27;HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System&#x27; -ErrorAction SilentlyContinue).EnableLUA -eq 0) { &#x27;UAC disabled&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System&#x27; -Name EnableLUA -Value 1 -Type DWord</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System&#x27; -Name EnableLUA -Value 0 -Type DWord</code></pre>|

# Connexion automatique activée

## Menace


**Dimension : credentials / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable Automatic Logon*

La connexion automatique permet au système de connecter automatiquement un utilisateur après le démarrage. Cela peut être un risque pour la sécurité si le système n'est pas physiquement sécurisé car n'importe qui peut accéder au système sans fournir de credentials. Il est recommandé de désactiver la connexion automatique.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>if((Get-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon&#x27; -ErrorAction SilentlyContinue).AutoAdminLogon -eq &#x27;1&#x27;) { &#x27;Automatic logon enabled&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon&#x27; -Name AutoAdminLogon -Value 0</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon&#x27; -Name AutoAdminLogon -Value 1</code></pre>|

# Adresse e-mail potentiellement compromise

## Menace


**Dimension : credentials / Sévérité : 1**

*Tags : Personal Posture*

Vérifiez si votre adresse e-mail est peut-être apparue récemment dans une fuite de données.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>pwned -i 365</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande||<pre><code>digitalidentity_manager</code></pre>|

## Retour en arrière


<pre><code>https://www.futura-sciences.com/tech/actualites/internet-voici-savoir-si-vos-donnees-personnelles-internet-ont-ete-piratees-103095/</code></pre>
# Environement réseau non vérifié ou non sécurisé

## Menace


**Dimension : network / Sévérité : 1**

*Tags : Personal Posture*

Le réseau auquel vous êtes connecté n'est pas connu ou contient des appareils non sécurisés. Si vous êtes autorisé à scanner ce réseau, allez dans l'onglet réseau et vérifiez la présence de périphériques potentiellement dangereux.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>lanscan</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande||<pre><code>network_manager</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande||<pre><code>network_manager</code></pre>|

# Trafic sortant non vérifié ou non sécurisé

## Menace


**Dimension : network / Sévérité : 1**

*Tags : Personal Posture*

Le trafic réseau sortant n'est pas vérifié ou contient du trafic anormal.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>egresscan</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande||<pre><code>session_manager</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande||<pre><code>session_manager</code></pre>|

# Windows Script Host activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable Windows Script Host*

Windows Script Host est un environnement de script Windows intégré qui permet l'exécution de VBScript, JScript et d'autres langages de script. Le désactiver peut aider à atténuer certains types d'attaques de logiciels malveillants.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>if((Get-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows Script Host\Settings&#x27; -Name Enabled -ErrorAction SilentlyContinue).Enabled -eq 1) { &#x27;Windows Script Host enabled&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>reg add HKLM\SOFTWARE\Microsoft\&#x27;Windows Script Host&#x27;\Settings /v Enabled /t REG_DWORD /d 0 /f</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>reg add HKLM\SOFTWARE\Microsoft\&#x27;Windows Script Host&#x27;\Settings /v Enabled /t REG_DWORD /d 1 /f</code></pre>|

# Protocole de Bureau à distance (RDP) activé

## Menace


**Dimension : network / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure Remote Desktop Protocol is Configured*

RDP permet aux utilisateurs d'accéder à distance et de contrôler un ordinateur Windows à partir d'un autre emplacement. Bien que cela puisse être pratique, cela présente également un risque de sécurité important s'il est laissé activé et non protégé. Un attaquant pourrait potentiellement accéder à votre ordinateur et compromettre vos données sensibles ou même prendre le contrôle de votre système.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>if((Get-ItemProperty -Path &#x27;HKLM:\System\CurrentControlSet\Control\Terminal Server&#x27; -Name fDenyTSConnections -ErrorAction SilentlyContinue).fDenyTSConnections -eq 0) { &#x27;Terminal Services connections allowed&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\System\CurrentControlSet\Control\Terminal Server&#x27; -Name fDenyTSConnections -Value 1</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\System\CurrentControlSet\Control\Terminal Server&#x27; -Name fDenyTSConnections -Value 0</code></pre>|

# Mise à jour Windows désactivée

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Configure Automatic Updates*

La désactivation de la mise à jour de Windows empêche l'installation des correctifs et des mises à jour de sécurité critiques sur votre système, laissant votre système vulnérable aux exploits et menaces connus. Il est fortement recommandé d'activer la mise à jour de Windows pour garantir que votre système est à jour avec les derniers correctifs de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>$registryPath = &#x27;HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU&#x27;; $noAutoUpdate = (Get-ItemProperty -Path $registryPath -Name NoAutoUpdate -ErrorAction SilentlyContinue).NoAutoUpdate; $useWUServer = (Get-ItemProperty -Path $registryPath -Name UseWUServer -ErrorAction SilentlyContinue).UseWUServer; Write-Output ($(if ($noAutoUpdate -eq 0 -or $useWUServer -eq 1) { &#x27;&#x27; } else { $messages = @(); if ($noAutoUpdate -ne 0) {$messages += &#x27;NoAutoUpdate is set.&#x27;}; if ($useWUServer -ne 1) {$messages += &#x27;Updates are not managed through GPO.&#x27;}; $messages -join &#x27; &#x27; }))</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU /v NoAutoUpdate /t REG_DWORD /d 0 /f</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU /v NoAutoUpdate /t REG_DWORD /d 1 /f</code></pre>|

# Compte Invité activé

## Menace


**Dimension : credentials / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure Guest account status is disabled*

Le compte Invité est un compte par défaut dans Windows, qui permet aux utilisateurs d'accéder au système avec des privilèges limités. Il est recommandé de désactiver ce compte pour empêcher tout accès non autorisé à votre système et à vos données.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>$guestAccount = Get-LocalUser &#124; Where-Object {$_.SID -like &#x27;*-501&#x27;}; if ($guestAccount.Enabled) {&#x27;Guest account is active&#x27;} else {&#x27;&#x27;}</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>$guestAccount = Get-LocalUser &#124; Where-Object {$_.SID -like &#x27;*-501&#x27;}; if ($guestAccount.Enabled) {Disable-LocalUser -Name $guestAccount.Name}</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>$guestAccount = Get-LocalUser &#124; Where-Object {$_.SID -like &#x27;*-501&#x27;}; if (-not $guestAccount.Enabled) {Enable-LocalUser -Name $guestAccount.Name}</code></pre>|

# Compte administrateur intégré activé

## Menace


**Dimension : credentials / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Built-in Administrator account status*

Le compte administrateur intégré est un compte puissant qui a un accès complet au système. Avoir ce compte activé représente un risque de sécurité car c'est une cible courante pour les attaquants. Il devrait être désactivé sauf s'il est absolument nécessaire de l'activer.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>$adminAccount = Get-LocalUser &#124; Where-Object {$_.SID -like &#x27;*-500&#x27;}; if ($adminAccount.Enabled) {&#x27;Built-in Administrator account enabled&#x27;} else {&#x27;&#x27;}</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>$adminAccount = Get-LocalUser &#124; Where-Object {$_.SID -like &#x27;*-500&#x27;}; if ($adminAccount.Enabled) {Disable-LocalUser -Name $adminAccount.Name}</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>$adminAccount = Get-LocalUser &#124; Where-Object {$_.SID -like &#x27;*-500&#x27;}; if (-not $adminAccount.Enabled) {Enable-LocalUser -Name $adminAccount.Name}</code></pre>|

# Pare-feu Windows désactivé

## Menace


**Dimension : network / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Ensure Windows Firewall is Enabled*

Le pare-feu Windows est une fonctionnalité intégrée de Windows qui aide à protéger votre ordinateur contre les accès non autorisés. Lorsqu'il est désactivé, votre ordinateur est vulnérable aux attaques en provenance du réseau. Nous vous recommandons de l'activer.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>if((Get-NetFirewallProfile -All &#124; Where-Object { $_.Enabled -eq &#x27;False&#x27; })) { &#x27;One or more firewall profiles are disabled&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False</code></pre>|

# Service Registre Distant activé

## Menace


**Dimension : system services / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Ensure Remote Registry Service is disabled*

Le Service Registre Distant permet l'accès distant au Registre de Windows. Cela peut être un risque de sécurité si cela n'est pas correctement sécurisé.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>if((Get-Service -Name RemoteRegistry).Status -eq &#x27;Running&#x27;) { &#x27;RemoteRegistry service is running&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>(sc.exe config RemoteRegistry start= disabled) -and (sc.exe stop RemoteRegistry)</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>(sc.exe config RemoteRegistry start= auto) -and (sc.exe start RemoteRegistry)</code></pre>|

# Protocoles LM et NTLMv1 activés

## Menace


**Dimension : credentials / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Network security: LAN Manager authentication level*

Les protocoles LM et NTLMv1 sont des protocoles d'authentification obsolètes et peu sûrs. Ils doivent être désactivés pour prévenir les menaces potentielles à la sécurité. Le fait de laisser ces protocoles activés peut permettre à des attaquants de déchiffrer des mots de passe et d'obtenir un accès non autorisé à des informations sensibles.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 0|Ligne de commande|user|<pre><code>if(((Get-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA&#x27; -ErrorAction SilentlyContinue).LMCompatibilityLevel -lt 5) -or ((Get-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0&#x27; -ErrorAction SilentlyContinue).NtlmMinClientSec -lt 537395200) -or ((Get-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0&#x27; -ErrorAction SilentlyContinue).NtlmMinServerSec -lt 537395200)) { &#x27;Weak NTLM settings&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 0|Ligne de commande|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA&#x27; -Name &#x27;LMCompatibilityLevel&#x27; -Value &#x27;5&#x27; -Type DWord; Set-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0&#x27; -Name &#x27;NtlmMinClientSec&#x27; -Value &#x27;537395200&#x27; -Type DWord; Set-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0&#x27; -Name &#x27;NtlmMinServerSec&#x27; -Value &#x27;537395200&#x27; -Type DWord</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 0|Ligne de commande|system|<pre><code>Set-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA&#x27; -Name &#x27;LmCompatibilityLevel&#x27; -Value &#x27;1&#x27; -Type DWord; Set-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0&#x27; -Name &#x27;NtlmMinClientSec&#x27; -Value &#x27;262144&#x27; -Type DWord; Set-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\LSA\MSV1_0&#x27; -Name &#x27;NtlmMinServerSec&#x27; -Value &#x27;537395200&#x27; -Type DWord</code></pre>|

# Protection du processus Lsass.exe désactivée

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure LSASS is configured to run as a Protected Process*

Lsass.exe est un processus système essentiel qui gère l'authentification de l'utilisateur. Il contient des informations sensibles telles que des mots de passe et des jetons de sécurité. Si ce processus est compromis, cela peut entraîner une violation de sécurité. L'activation de la protection du processus Lsass.exe aide à prévenir les attaques contre ce processus. Ce contenu vous montrera comment activer la protection du processus Lsass.exe.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>if((Get-ItemProperty -Path &#x27;HKLM:\SYSTEM\CurrentControlSet\Control\Lsa&#x27; -Name &#x27;RunAsPPL&#x27; -ErrorAction SilentlyContinue).RunAsPPL -eq 0) { &#x27;RunAsPPL is a REG_DWORD with value 0&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>reg add HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v RunAsPPL /t REG_DWORD /d 1 /f</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>reg add HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v RunAsPPL /t REG_DWORD /d 0 /f</code></pre>|

# La stratégie d'exécution de PowerShell n'est pas sécurisée

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure PowerShell Execution Policy is set to RemoteSigned*

PowerShell est un outil en ligne de commande puissant intégré à Windows, souvent utilisé par des attaquants pour effectuer des activités malveillantes. La stratégie d'exécution détermine les scripts autorisés à s'exécuter sur un système Windows. Si la stratégie d'exécution est pas définie sur Unrestricted, cela pourrait permettre à un attaquant d'exécuter des scripts malveillants sur votre système.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>$currentUserPolicy= Get-ExecutionPolicy -Scope CurrentUser; if($currentUserPolicy -eq &#x27;Unrestricted&#x27;) { &#x27;Execution Policy is unrestricted&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|restart|<pre><code>Set-ExecutionPolicy -ExecutionPolicy Default -Scope CurrentUser -Force</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|restart|<pre><code>Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser -Force</code></pre>|

# Navigateur Chrome non à jour

## Menace


**Dimension : applications / Sévérité : 3**

Votre navigateur Google Chrome n'est pas à jour. Exécuter la dernière version garantit que vous disposez des dernières fonctionnalités de sécurité et des améliorations de performance.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>$path = &#x27;HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\Google Chrome&#x27;; if (Test-Path $path) { $local_version = (Get-ItemProperty -Path $path).DisplayVersion; $web_content = Invoke-WebRequest -UseBasicParsing &#x27;https://chromiumdash.appspot.com/fetch_releases?channel=Stable&amp;platform=Windows&amp;num=1&#x27;; $latest_version = ($web_content.Content &#124; ConvertFrom-Json)[0].version; if ([version]$latest_version -le [version]$local_version) { Write-Output &#x27;&#x27; } else { Write-Output &#x27;Chrome is not up to date (Installed: $local_version, Latest: $latest_version)&#x27;; } } else { Write-Output &#x27;&#x27; }</code></pre>|

## Remédiation


<pre><code>https://support.google.com/chrome/answer/95414?hl=fr</code></pre>
## Retour en arrière


<pre><code>https://support.google.com/chrome/a/answer/6350036?hl=fr</code></pre>
# Protocole SMBv1 activé

## Menace


**Dimension : network / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Ensure SMBv1 protocol is disabled*

Le protocole SMBv1 est activé sur votre système. Ce protocole est obsolète et présente des vulnérabilités connues qui peuvent permettre aux attaquants de prendre le contrôle de votre système. Il devrait être désactivé pour améliorer la sécurité de votre système.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>if((Get-SmbServerConfiguration).EnableSMB1Protocol -eq $true) { &#x27;SMBv1 enabled&#x27; } else { &#x27;&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|restart|<pre><code>Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -norestart</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|restart|<pre><code>Enable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -norestart</code></pre>|

# Aucune option de connexion activée

## Menace


**Dimension : credentials / Sévérité : 5**

Votre système n'a actuellement activé aucune option de connexion. Il est important d'activer des options de connexion telles que des mots de passe, un code PIN ou Windows Hello pour assurer la protection sécurisée de votre appareil.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>$lastLoggedOnProvider = (Get-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\LogonUI&#x27; -Name &#x27;LastLoggedOnProvider&#x27; -ErrorAction SilentlyContinue).LastLoggedOnProvider; if ($null -eq $lastLoggedOnProvider) { &#x27;Registry entry not present&#x27; } elseif ($lastLoggedOnProvider -like &#x27;*NgcPin*&#x27;) { $pinLength = (Get-ItemProperty -Path &#x27;HKLM:\SOFTWARE\Policies\Microsoft\PassportForWork\PINComplexity&#x27; -Name &#x27;MinimumPINLength&#x27; -ErrorAction SilentlyContinue).MinimumPINLength; if ($pinLength -lt 6) { &#x27;Windows Hello PIN does not meet the minimum length requirement.&#x27; } else { &#x27;&#x27; } } else { &#x27;&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande||<pre><code>ms-settings:signinoptions</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande||<pre><code>ms-settings:signinoptions</code></pre>|

# Windows Hello n'est pas disponible

## Menace


**Dimension : credentials / Sévérité : 5**

Windows Hello, une fonctionnalité de sécurité essentielle, n'est pas disponible sur votre système. L'activer fournit des mécanismes de sécurité avancés tels que l'authentification par PIN et biométrique.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>if (Test-Path &#x27;HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Ngc\Status&#x27;) { &#x27;&#x27; } else { &#x27;Windows Hello is not available.&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>ms-settings:signinoptions</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>ms-settings:signinoptions</code></pre>|

# Le verrouillage de l'économiseur d'écran n'est pas correctement configuré

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Machine inactivity limit, ISO 27001/2,A.11.2.8-Unattended User Equipment, SOC 2,CC6.1-Logical Access*

Les paramètres de verrouillage de l'économiseur d'écran ne sont pas correctement configurés. Assurer un économiseur d'écran sécurisé et actif avec un délai raisonnable améliore la sécurité physique de votre système.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>$screensaverTimeout = (Get-ItemProperty -Path &#x27;HKCU:\Control Panel\Desktop&#x27; -Name &#x27;ScreenSaveTimeOut&#x27; -ErrorAction SilentlyContinue).ScreenSaveTimeOut; $screensaverActive = (Get-ItemProperty -Path &#x27;HKCU:\Control Panel\Desktop&#x27; -Name &#x27;ScreenSaveActive&#x27; -ErrorAction SilentlyContinue).ScreenSaveActive; $secureScreensaver = (Get-ItemProperty -Path &#x27;HKCU:\Control Panel\Desktop&#x27; -Name &#x27;ScreenSaverIsSecure&#x27; -ErrorAction SilentlyContinue).ScreenSaverIsSecure; if ($screensaverActive -eq &#x27;1&#x27; -and $secureScreensaver -eq &#x27;1&#x27; -and $screensaverTimeout -le 600) { &#x27;&#x27; } else { &#x27;Screensaver lock is not properly configured.&#x27; }</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|system|<pre><code>Set-ItemProperty -Path &#x27;HKCU:\Control Panel\Desktop&#x27; -Name &#x27;ScreenSaveTimeOut&#x27; -Value 600; Set-ItemProperty -Path &#x27;HKCU:\Control Panel\Desktop&#x27; -Name &#x27;ScreenSaveActive&#x27; -Value 1; Set-ItemProperty -Path &#x27;HKCU:\Control Panel\Desktop&#x27; -Name &#x27;ScreenSaverIsSecure&#x27; -Value 1</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande||<pre><code>ms-settings:lockscreen</code></pre>|

# Règle métier non respectée

## Menace


**Dimension : applications / Sévérité : 1**

Une ou plusieurs règles métier ne sont pas respectées. Veuillez consulter la sortie de la commande pour plus de détails. Pour activer les règles métier, définissez la variable d'environnement EDAMAME_BUSINESS_RULES_CMD. Voir : https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Windows 10|Ligne de commande|user|<pre><code>business_rules</code></pre>|

## Remédiation


<pre><code>Consultez la documentation des règles métier pour plus de détails.</code></pre>
## Retour en arrière


<pre><code>Consultez la documentation des règles métier pour plus de détails.</code></pre>