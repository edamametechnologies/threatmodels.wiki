
macOS Modèle de Menace (FR)
===========================

Contents
========

* [EDAMAME Helper inactif](#edamame-helper-inactif)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Réponse au ping activée](#rponse-au-ping-active)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Profils MDM installés](#profils-mdm-installs)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Administration à distance JAMF installée](#administration--distance-jamf-installe)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Wake On LAN activé](#wake-on-lan-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Mises à jour Appstore manuelles](#mises--jour-appstore-manuelles)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Pare-feu local désactivé](#pare-feu-local-dsactiv)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Login automatique activé](#login-automatique-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Accès à distance activé](#accs--distance-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Bureau à distance activé](#bureau--distance-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Partage de fichiers activé](#partage-de-fichiers-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Événements à distance activés](#vnements--distance-activs)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Clé d'entreprise de récupération de disque](#cl-dentreprise-de-rcupration-de-disque)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Encryption du disque désactivée](#encryption-du-disque-dsactive)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Applications non signées autorisées](#applications-non-signes-autorises)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Mises à jour système manuelles](#mises--jour-systme-manuelles)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Ecran protégé désactivé](#ecran-protg-dsactiv)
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
* [Protection d'intégrité système désactivée](#protection-dintgrit-systme-dsactive)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Compte invité activé](#compte-invit-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Utilisateur root activé](#utilisateur-root-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Changement de paramètres système non protégés](#changement-de-paramtres-systme-non-protgs)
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
* [Votre OS n'est pas à jour](#votre-os-nest-pas--jour)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Navigateur Chrome non à jour](#navigateur-chrome-non--jour)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Règle métier non respectée](#rgle-mtier-non-respecte)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [CLI non restreint pour les utilisateurs standard](#cli-non-restreint-pour-les-utilisateurs-standard)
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
|macOS 12|Ligne de commande|user|<pre><code>helper_check</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|<pre><code>https://github.com/edamametechnologies/edamame_helper/releases/download</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>/Library/Application\ Support/Edamame/Edamame-Helper/uninstall.sh</code></pre>|

# Réponse au ping activée

## Menace


**Dimension : network / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Enable Stealth Mode*

Votre ordinateur répondra si quelque chose essaie de vérifier sa présence. Cela peut être très mauvais et permettre à quiconque de vérifier votre présence sur un réseau et éventuellement d'attaquer votre ordinateur....
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>/usr/libexec/ApplicationFirewall/socketfilterfw --getstealthmode &#124; grep -E &quot;disabled&#124;is off&quot;</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>/usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode on</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>/usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode off</code></pre>|

# Profils MDM installés

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : Personal Posture*

Un ou plusieurs profils de gestion des appareils mobiles (MDM) sont installés sur votre appareil. Cela signifie que votre appareil est, ou peut être, administré à distance par un tiers. S'il s'agit de votre ordinateur personnel, il s'agit d'une grave menace et les profils doivent être supprimés.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>profiles -P &#124; grep profileIdentifier &#124; grep -v digital_health_restrictions &#124; grep -v dateandtime</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>profiles remove -all -forced</code></pre>|

## Retour en arrière


<pre><code>https://support.apple.com/fr-fr/guide/deployment/depc0aadd3fe/web</code></pre>
# Administration à distance JAMF installée

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : Personal Posture*

Votre ordinateur est, ou peut être, administré à distance par un tiers à l'aide du framework JAMF MDM. S'il s'agit de votre ordinateur personnel, il s'agit d'une grave menace et JAMF doit être supprimé.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|<pre><code>pgrep jamf</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>jamf removeFramework</code></pre>|

## Retour en arrière


<pre><code>https://www.jamf.com/fr</code></pre>
# Wake On LAN activé

## Menace


**Dimension : network / Sévérité : 1**

*Tags : CIS Benchmark Level 1,Disable Wake on Network Access*

Wake on LAN est une fonctionnalité qui peut réveiller automatiquement votre ordinateur lorsque quelque chose tente de s'y connecter. Ce n'est pas quelque chose dont vous avez besoin dans la plupart des cas et cela peut permettre à un malfrat de se connecter à votre ordinateur à tout moment.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>systemsetup getwakeonnetworkaccess &#124; grep -v Off</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>systemsetup -setwakeonnetworkaccess off</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>systemsetup -setwakeonnetworkaccess on</code></pre>|

# Mises à jour Appstore manuelles

## Menace


**Dimension : applications / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Enable App Store Automatic Update*

Les applications sont constamment mises à jour pour résoudre les problèmes de sécurité potentiels. Il est dans votre intérêt d'obtenir les mises à jour dès que possible grâce aux mises à jour automatiques.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|globalpreferences|<pre><code>defaults read /Library/Preferences/com.apple.commerce.plist AutoUpdate 2&gt;&amp;1 &#124; grep -v 1</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool true</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool false</code></pre>|

# Pare-feu local désactivé

## Menace


**Dimension : network / Sévérité : 2**

*Tags : CIS Benchmark Level 1,Enable Firewall*

Votre pare-feu local est désactivé. C'est bien dans un environnement de confiance mais dangereux si vous vous connectez à des réseaux publics. Vous devriez l'activer par défaut.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate &#124; grep disabled</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>/usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>/usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate off</code></pre>|

# Login automatique activé

## Menace


**Dimension : credentials / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable automatic login*

La connexion automatique peut sembler très pratique mais en fait c'est une menace majeure pour la sécurité : elle permet à n'importe qui d'accéder à vos données sans connaître votre mot de passe.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|globalpreferences|<pre><code>defaults read /Library/Preferences/com.apple.loginwindow &#124; grep autoLoginUser</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>defaults delete /Library/Preferences/com.apple.loginwindow autoLoginUser</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||<pre><code>x-apple.systempreferences:com.apple.preferences.users</code></pre>|

# Accès à distance activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable Remote Login*

L'accès à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|<pre><code>systemsetup -getremotelogin &#124; grep On</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|fulldisk|<pre><code>echo yes &#124; systemsetup -setremotelogin off</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|fulldisk|<pre><code>systemsetup -setremotelogin on</code></pre>|

# Bureau à distance activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable Remote Desktop Sharing*

La connexion au bureau à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|<pre><code>pgrep ARDAgent</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|fulldisk|<pre><code>/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -deactivate -stop</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|fulldisk|<pre><code>/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -activate</code></pre>|

# Partage de fichiers activé

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable File Sharing*

Le partage de fichiers est activé. Bien que cela puisse être intentionnel, nous vous recommandons fortement de le désactiver. Ce n'est pas si facile à configurer et cela peut exposer vos données à des personnes indésirables.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|<pre><code>launchctl list &#124; grep smbd</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>launchctl unload -w /System/Library/LaunchDaemons/com.apple.smbd.plist</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>launchctl load -w /System/Library/LaunchDaemons/com.apple.smbd.plist &amp;&amp; defaults write /Library/Preferences/SystemConfiguration/com.apple.smb.server.plist EnabledServices -array disk</code></pre>|

# Événements à distance activés

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable Remote Apple Events*

Les événements à distance sont activés. Bien que cela puisse être intentionnel, nous vous recommandons fortement de les désactiver. C'est inutile pour la plupart des utilisateurs et cela a été une cible d'attaques dans un passé récent.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|<pre><code>launchctl print-disabled system &#124; grep com.apple.AEServer &#124; grep -E &#x27;enabled&#124;false&#x27;</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|fulldisk|<pre><code>systemsetup -setremoteappleevents off</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|fulldisk|<pre><code>systemsetup -setremoteappleevents on</code></pre>|

# Clé d'entreprise de récupération de disque

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : Personal Posture*

Il semble que le disque dur de votre ordinateur ait été crypté par votre employeur. Cela signifie qu'ils pourraient potentiellement le déchiffrer si vous leur rendez l'ordinateur. Vous devriez supprimer cette possibilité.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|<pre><code>fdesetup hasinstitutionalrecoverykey &#124; grep true</code></pre>|

## Remédiation


<pre><code>https://derflounder-wordpress-com.translate.goog/2019/07/03/managing-macos-mojaves-filevault-2-with-fdesetup/?_x_tr_sl=auto&amp;_x_tr_tl=fr&amp;_x_tr_hl=en&amp;_x_tr_pto=wapp</code></pre>
## Retour en arrière


<pre><code>https://derflounder-wordpress-com.translate.goog/2019/07/03/managing-macos-mojaves-filevault-2-with-fdesetup/?_x_tr_sl=auto&amp;_x_tr_tl=fr&amp;_x_tr_hl=en&amp;_x_tr_pto=wapp</code></pre>
# Encryption du disque désactivée

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Enable FileVault, ISO 27001/2,A.8.3.1-Media Protection, SOC 2,CC6.7-Data Protection*

Votre stockage principal n'est pas crypté. Bien qu'il y ait un petit impact sur les performances en l'activant, nous vous invitons vraiment à le configurer. Sans cela, toute personne accédant physiquement à votre ordinateur peut accéder à vos données.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|<pre><code>system_profiler SPHardwareDataType &#124; grep -q &#x27;Virtual&#x27; &#124;&#124; fdesetup isactive &#124; grep false</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||<pre><code>x-apple.systempreferences:com.apple.preference.security?FileVault</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||<pre><code>x-apple.systempreferences:com.apple.preference.security?FileVault</code></pre>|

# Applications non signées autorisées

## Menace


**Dimension : applications / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Enable Gatekeeper*

Votre ordinateur a été configuré pour autoriser l'exécution d'applications non signées. C'est inhabituel et dangereux. Vous devriez désactiver cette option.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|<pre><code>spctl --status &#124; grep disabled</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>spctl --global-enable</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>spctl --global-disable</code></pre>|

# Mises à jour système manuelles

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Enable Software Update Automatic Download*

Les mises à jour du système sont manuelles. Vous devriez vraiment activer les mises à jour automatiques du système pour obtenir les derniers correctifs de sécurité pour votre ordinateur.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|globalpreferences|<pre><code>defaults read /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates 2&gt;/dev/null &#124; grep -q 1 &#124;&#124; echo macosupdate_disabled</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool true; softwareupdate --schedule on</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool false; softwareupdate --schedule off</code></pre>|

# Ecran protégé désactivé

## Menace


**Dimension : credentials / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Set inactivity interval, ISO 27001/2,A.11.2.8-Unattended User Equipment, SOC 2,CC6.1-Access Control*

Votre ordinateur n'a pas d'économiseur d'écran activé avec un mot de passe. Il le laisse ouvert à l'accès physique par n'importe qui. C'est très dangereux !
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|<pre><code>sysadminctl -screenLock status 2&gt;&amp;1 &#124; grep off</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||<pre><code>x-apple.systempreferences:com.apple.Lock-Screen-Settings.extension</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||<pre><code>x-apple.systempreferences:com.apple.Lock-Screen-Settings.extension</code></pre>|

# Pas d'antivirus activé

## Menace


**Dimension : applications / Sévérité : 4**

*Tags : ISO 27001/2,A.12.2.1-Malware Controls, SOC 2,CC6.8-Malware Protection*

Vous n'avez pas d'antivirus installé (MalwareBytes, Sentinel One, BitDefender...). Nous vous recommandons d'en activer un.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|<pre><code>if ! ( pgrep BDLDaemon &gt;/dev/null &#124;&#124; pgrep RTProtectionDaemon &gt;/dev/null &#124;&#124; sentinelctl version 2&gt;/dev/null &#124; grep -q &quot;SentinelOne&quot; &#124;&#124; ( xprotect status 2&gt;/dev/null &#124; grep -q &quot;launch scans: enabled&quot; &amp;&amp; xprotect status 2&gt;/dev/null &#124; grep -q &quot;background scans: enabled&quot; ) ); then echo &quot;epp_disabled&quot;; fi;</code></pre>|

## Remédiation


<pre><code>https://www.malwarebytes.com/</code></pre>
## Retour en arrière


<pre><code>https://www.apple.com/fr/macos/security/</code></pre>
# Pas de gestionnaire de mots de passe installé

## Menace


**Dimension : credentials / Sévérité : 4**

Vous n'avez pas de gestionnaire de mots de passe installé. Nous vous recommandons d'en installer un.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|<pre><code>([ -d &quot;/Applications/1Password.app&quot; ] &#124;&#124; [ -d &quot;/Applications/LastPass.app&quot; ] &#124;&#124; [ -d &quot;/Applications/KeePassXC.app&quot; ] &#124;&#124; [ -d &quot;/Applications/1Password7.app&quot; ] &#124;&#124; [ -d &quot;$HOME/Applications/Chrome Apps.localized/Google Password Manager.app&quot; ] &#124;&#124; [ -d &quot;/Applications/Bitwarden.app&quot; ]) &gt;/dev/null 2&gt;&amp;1 &#124;&#124; echo &quot;No password manager installed&quot;</code></pre>|

## Remédiation

## Retour en arrière


<pre><code>https://fr.wikipedia.org/wiki/Gestionnaire_de_mots_de_passe</code></pre>
# Protection d'intégrité système désactivée

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Ensure System Integrity Protection is enabled*

La Protection de l'Intégrité du Système est une capacité clé de macOS qui empêche tous logiciels de modifier les fichiers et les composants du système. Dans une certaine mesure, c'est un antivirus 'assez bon' pour votre Mac. Le désactiver est... inhabituel et dangereux. Il devrait être activé par défaut sur votre Mac. Ce contenu vous expliquera comment l'activer à nouveau. Soyez courageux... c'est un peu difficile à réaliser !
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|<pre><code>csrutil status &#124; grep disabled</code></pre>|

## Remédiation


<pre><code>https://support.apple.com/fr-fr/HT204899</code></pre>
## Retour en arrière


<pre><code>https://support.apple.com/fr-fr/HT204899</code></pre>
# Compte invité activé

## Menace


**Dimension : system services / Sévérité : 2**

*Tags : CIS Benchmark Level 1,Disable Guest account*

Le compte invité est activé. C'est généralement bien, mais il n'est pas si facile de limiter l'accès à vos données. Vous devriez le désactiver.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|<pre><code>sysadminctl -guestAccount status 2&gt;&amp;1 &#124; grep enabled</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>sysadminctl -guestAccount off</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>sysadminctl -guestAccount on</code></pre>|

# Utilisateur root activé

## Menace


**Dimension : system integrity / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Disable root account*

Un utilisateur système spécial a été configuré sur votre ordinateur. Ceci est inhabituel et doit être désactivé immédiatement.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|<pre><code>dscl . -read /Users/root Password &#124; grep &#x27;\*\*&#x27;</code></pre>|

## Remédiation


<pre><code>https://support.apple.com/fr-fr/HT204012</code></pre>
## Retour en arrière


<pre><code>https://support.apple.com/fr-fr/HT204012</code></pre>
# Changement de paramètres système non protégés

## Menace


**Dimension : system integrity / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Enable system wide preferences*

Les paramètres de votre système informatique peuvent être modifiés par tous les utilisateurs. Vous devriez le restreindre.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|<pre><code>security authorizationdb read system.preferences 2&gt; /dev/null &#124; grep -A1 shared &#124; grep true</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>security authorizationdb read system.preferences &gt; /tmp/system.preferences.plist; /usr/libexec/PlistBuddy -c &quot;Set :shared false&quot; /tmp/system.preferences.plist; security authorizationdb write system.preferences &lt; /tmp/system.preferences.plist</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>security authorizationdb read system.preferences &gt; /tmp/system.preferences.plist; /usr/libexec/PlistBuddy -c &quot;Set :shared true&quot; /tmp/system.preferences.plist; security authorizationdb write system.preferences &lt; /tmp/system.preferences.plist</code></pre>|

# Adresse e-mail potentiellement compromise

## Menace


**Dimension : credentials / Sévérité : 1**

*Tags : Personal Posture*

Vérifiez si votre adresse e-mail est peut-être apparue récemment dans une fuite de données.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|<pre><code>pwned -i 365</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||<pre><code>digitalidentity_manager</code></pre>|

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
|macOS 12|Ligne de commande|user|<pre><code>lanscan</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||<pre><code>network_manager</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||<pre><code>network_manager</code></pre>|

# Trafic sortant non vérifié ou non sécurisé

## Menace


**Dimension : network / Sévérité : 1**

*Tags : Personal Posture*

Le trafic réseau sortant n'est pas vérifié ou contient du trafic anormal.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|<pre><code>egresscan</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||<pre><code>session_manager</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||<pre><code>session_manager</code></pre>|

# Votre OS n'est pas à jour

## Menace


**Dimension : system integrity / Sévérité : 2**

*Tags : CIS Benchmark Level 1,Enable Software Update*

Votre système d'exploitation n'est pas à jour, veuillez procéder à sa mise à niveau afin d'obtenir les derniers correctifs de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|globalpreferences|<pre><code>defaults read /Library/Preferences/com.apple.SoftwareUpdate.plist &#124; grep macOS</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||<pre><code>x-apple.systempreferences:com.apple.preferences.softwareupdate</code></pre>|

## Retour en arrière


<pre><code>https://www.techadvisor.com/article/1490855/comment-installer-ancienne-version-macos.html</code></pre>
# Navigateur Chrome non à jour

## Menace


**Dimension : applications / Sévérité : 3**

Votre navigateur Google Chrome n'est pas à jour. Exécuter la dernière version garantit que vous disposez des dernières fonctionnalités de sécurité et des améliorations de performance.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|<pre><code>defaults read /Applications/Google\ Chrome.app/Contents/Info.plist CFBundleShortVersionString &amp;&gt;/dev/null &amp;&amp; { local_version=$(defaults read /Applications/Google\ Chrome.app/Contents/Info.plist CFBundleShortVersionString); latest_version=$(curl -s &quot;https://formulae.brew.sh/api/cask/google-chrome.json&quot; &#124; sed -n &#x27;s/.*\&quot;version\&quot;: \&quot;\([^\&quot;]*\)\&quot;.*/\1/p&#x27;); if [ &quot;$(printf &#x27;%s
%s
&#x27; &quot;$local_version&quot; &quot;$latest_version&quot; &#124; sort -V &#124; tail -n1)&quot; = &quot;$latest_version&quot; ] &amp;&amp; [ &quot;$local_version&quot; != &quot;$latest_version&quot; ]; then echo &quot;Chrome is not up to date (Installed: $local_version, Latest: $latest_version)&quot;; fi; }</code></pre>|

## Remédiation


<pre><code>https://support.google.com/chrome/answer/95414?hl=fr</code></pre>
## Retour en arrière


<pre><code>https://support.google.com/chrome/a/answer/6350036?hl=fr</code></pre>
# Règle métier non respectée

## Menace


**Dimension : applications / Sévérité : 1**

Une ou plusieurs règles métier ne sont pas respectées. Veuillez consulter la sortie de la commande pour plus de détails. Pour activer les règles métier, définissez la variable d'environnement EDAMAME_BUSINESS_RULES_CMD. Voir : https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|<pre><code>business_rules</code></pre>|

## Remédiation


<pre><code>Consultez la documentation des règles métier pour plus de détails.</code></pre>
## Retour en arrière


<pre><code>Consultez la documentation des règles métier pour plus de détails.</code></pre>
# CLI non restreint pour les utilisateurs standard

## Menace


**Dimension : system integrity / Sévérité : 3**

*Tags : Personal Posture*

L'accès à l'interface de ligne de commande (CLI) n'est pas restreint pour les utilisateurs standard. Les utilisateurs non-administrateurs peuvent accéder aux environnements shell interactifs, ce qui peut permettre des modifications système non autorisées ou le contournement des politiques de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|<pre><code>grep -q &quot;BEGIN RESTRICT_ZSH_NONADMINS&quot; /etc/zshrc &#124;&#124; echo CLI not restricted</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>grep -q &quot;BEGIN RESTRICT_ZSH_NONADMINS&quot; /etc/zshrc &#124;&#124; cat &lt;&lt;&#x27;EOF&#x27; &gt;&gt; /etc/zshrc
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

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|<pre><code>python3 - &lt;&lt;&#x27;PY&#x27;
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
