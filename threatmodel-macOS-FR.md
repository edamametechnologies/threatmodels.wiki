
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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
helper_check
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
https://github.com/edamametechnologies/edamame_helper/releases/download
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' '/Library/Application\ Support/Edamame/Edamame-Helper/uninstall.sh' | /bin/bash
```
  

# Réponse au ping activée

## Menace


**Dimension : network / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Enable Stealth Mode*

Votre ordinateur répondra si quelque chose essaie de vérifier sa présence. Cela peut être très mauvais et permettre à quiconque de vérifier votre présence sur un réseau et éventuellement d'attaquer votre ordinateur....
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' '/usr/libexec/ApplicationFirewall/socketfilterfw --getstealthmode | grep -E "disabled|is off"' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' '/usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode on' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' '/usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode off' | /bin/bash
```
  

# Profils MDM installés

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : Personal Posture*

Un ou plusieurs profils de gestion des appareils mobiles (MDM) sont installés sur votre appareil. Cela signifie que votre appareil est, ou peut être, administré à distance par un tiers. S'il s'agit de votre ordinateur personnel, il s'agit d'une grave menace et les profils doivent être supprimés.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'profiles -P | grep profileIdentifier | grep -v digital_health_restrictions | grep -v dateandtime' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'profiles remove -all -forced' | /bin/bash
```
  

## Retour en arrière


```sh
https://support.apple.com/fr-fr/guide/deployment/depc0aadd3fe/web
```
# Administration à distance JAMF installée

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : Personal Posture*

Votre ordinateur est, ou peut être, administré à distance par un tiers à l'aide du framework JAMF MDM. S'il s'agit de votre ordinateur personnel, il s'agit d'une grave menace et JAMF doit être supprimé.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'pgrep jamf' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'jamf removeFramework' | /bin/bash
```
  

## Retour en arrière


```sh
https://www.jamf.com/fr
```
# Wake On LAN activé

## Menace


**Dimension : network / Sévérité : 1**

*Tags : CIS Benchmark Level 1,Disable Wake on Network Access*

Wake on LAN est une fonctionnalité qui peut réveiller automatiquement votre ordinateur lorsque quelque chose tente de s'y connecter. Ce n'est pas quelque chose dont vous avez besoin dans la plupart des cas et cela peut permettre à un malfrat de se connecter à votre ordinateur à tout moment.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'systemsetup getwakeonnetworkaccess | grep -v Off' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'systemsetup -setwakeonnetworkaccess off' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'systemsetup -setwakeonnetworkaccess on' | /bin/bash
```
  

# Mises à jour Appstore manuelles

## Menace


**Dimension : applications / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Enable App Store Automatic Update*

Les applications sont constamment mises à jour pour résoudre les problèmes de sécurité potentiels. Il est dans votre intérêt d'obtenir les mises à jour dès que possible grâce aux mises à jour automatiques.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|globalpreferences|
  


**Script**
```sh
printf '%s
' 'defaults read /Library/Preferences/com.apple.commerce.plist AutoUpdate 2>&1 | grep -v 1' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool true;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool true;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool true' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool false;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool false;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool false' | /bin/bash
```
  

# Pare-feu local désactivé

## Menace


**Dimension : network / Sévérité : 2**

*Tags : CIS Benchmark Level 1,Enable Firewall*

Votre pare-feu local est désactivé. C'est bien dans un environnement de confiance mais dangereux si vous vous connectez à des réseaux publics. Vous devriez l'activer par défaut.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' '/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate | grep disabled' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' '/usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' '/usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate off' | /bin/bash
```
  

# Login automatique activé

## Menace


**Dimension : credentials / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable automatic login*

La connexion automatique peut sembler très pratique mais en fait c'est une menace majeure pour la sécurité : elle permet à n'importe qui d'accéder à vos données sans connaître votre mot de passe.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|globalpreferences|
  


**Script**
```sh
printf '%s
' 'defaults read /Library/Preferences/com.apple.loginwindow | grep autoLoginUser' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'defaults delete /Library/Preferences/com.apple.loginwindow autoLoginUser' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
x-apple.systempreferences:com.apple.preferences.users
```
  

# Accès à distance activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable Remote Login*

L'accès à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'systemsetup -getremotelogin | grep On' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|fulldisk|
  


**Script**
```sh
printf '%s
' '# Disable Remote Login (SSH). Newer macOS releases no longer reliably honor' '# systemsetup -setremotelogin off, so also unload the SSH LaunchDaemon. Try' '# both approaches and ignore individual failures so at least one takes effect.' 'launchctl unload -w /System/Library/LaunchDaemons/ssh.plist 2>/dev/null' 'echo yes | systemsetup -setremotelogin off 2>/dev/null' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|fulldisk|
  


**Script**
```sh
printf '%s
' '# Enable Remote Login (SSH). Newer macOS releases no longer reliably honor' '# systemsetup -setremotelogin on, so also load the SSH LaunchDaemon. Try both' '# approaches and ignore individual failures so at least one takes effect.' 'launchctl load -w /System/Library/LaunchDaemons/ssh.plist 2>/dev/null' 'systemsetup -setremotelogin on 2>/dev/null' | /bin/bash
```
  

# Bureau à distance activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable Remote Desktop Sharing*

La connexion au bureau à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'pgrep ARDAgent' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|fulldisk|
  


**Script**
```sh
printf '%s
' '/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -deactivate -stop' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|fulldisk|
  


**Script**
```sh
printf '%s
' '/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -activate' | /bin/bash
```
  

# Partage de fichiers activé

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable File Sharing*

Le partage de fichiers est activé. Bien que cela puisse être intentionnel, nous vous recommandons fortement de le désactiver. Ce n'est pas si facile à configurer et cela peut exposer vos données à des personnes indésirables.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'launchctl list | grep smbd' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'launchctl unload -w /System/Library/LaunchDaemons/com.apple.smbd.plist' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'launchctl load -w /System/Library/LaunchDaemons/com.apple.smbd.plist &&' 'defaults write /Library/Preferences/SystemConfiguration/com.apple.smb.server.plist EnabledServices -array disk' | /bin/bash
```
  

# Événements à distance activés

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Disable Remote Apple Events*

Les événements à distance sont activés. Bien que cela puisse être intentionnel, nous vous recommandons fortement de les désactiver. C'est inutile pour la plupart des utilisateurs et cela a été une cible d'attaques dans un passé récent.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'launchctl print-disabled system | grep com.apple.AEServer | grep -E '"'"'enabled|false'"'"'' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|fulldisk|
  


**Script**
```sh
printf '%s
' 'systemsetup -setremoteappleevents off' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|fulldisk|
  


**Script**
```sh
printf '%s
' 'systemsetup -setremoteappleevents on' | /bin/bash
```
  

# Clé d'entreprise de récupération de disque

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : Personal Posture*

Il semble que le disque dur de votre ordinateur ait été crypté par votre employeur. Cela signifie qu'ils pourraient potentiellement le déchiffrer si vous leur rendez l'ordinateur. Vous devriez supprimer cette possibilité.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'fdesetup hasinstitutionalrecoverykey | grep true' | /bin/bash
```
  

## Remédiation


```sh
https://derflounder-wordpress-com.translate.goog/2019/07/03/managing-macos-mojaves-filevault-2-with-fdesetup/?_x_tr_sl=auto&_x_tr_tl=fr&_x_tr_hl=en&_x_tr_pto=wapp
```
## Retour en arrière


```sh
https://derflounder-wordpress-com.translate.goog/2019/07/03/managing-macos-mojaves-filevault-2-with-fdesetup/?_x_tr_sl=auto&_x_tr_tl=fr&_x_tr_hl=en&_x_tr_pto=wapp
```
# Encryption du disque désactivée

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Enable FileVault, ISO 27001/2,A.8.3.1-Media Protection, SOC 2,CC6.7-Data Protection*

Votre stockage principal n'est pas crypté. Bien qu'il y ait un petit impact sur les performances en l'activant, nous vous invitons vraiment à le configurer. Sans cela, toute personne accédant physiquement à votre ordinateur peut accéder à vos données.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'system_profiler SPHardwareDataType 2>/dev/null | grep -q '"'"'Virtual'"'"' ||' 'fdesetup isactive | grep false' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
x-apple.systempreferences:com.apple.preference.security?FileVault
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
x-apple.systempreferences:com.apple.preference.security?FileVault
```
  

# Applications non signées autorisées

## Menace


**Dimension : applications / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Enable Gatekeeper*

Votre ordinateur a été configuré pour autoriser l'exécution d'applications non signées. C'est inhabituel et dangereux. Vous devriez désactiver cette option.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'spctl --status | grep disabled' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'spctl --global-enable' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'spctl --global-disable' | /bin/bash
```
  

# Mises à jour système manuelles

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Enable Software Update Automatic Download*

Les mises à jour du système sont manuelles. Vous devriez vraiment activer les mises à jour automatiques du système pour obtenir les derniers correctifs de sécurité pour votre ordinateur.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|globalpreferences|
  


**Script**
```sh
printf '%s
' 'defaults read /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates 2>/dev/null | grep -q 1 ||' 'echo macosupdate_disabled' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool true;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool true;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool true;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool true;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool true;' 'softwareupdate --schedule on' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool false;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool false;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool false;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool false;' 'defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool false;' 'softwareupdate --schedule off' | /bin/bash
```
  

# Ecran protégé désactivé

## Menace


**Dimension : credentials / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Set inactivity interval, ISO 27001/2,A.11.2.8-Unattended User Equipment, SOC 2,CC6.1-Access Control*

Votre ordinateur n'a pas d'économiseur d'écran activé avec un mot de passe. Il le laisse ouvert à l'accès physique par n'importe qui. C'est très dangereux !
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'sysadminctl -screenLock status 2>&1 | grep off' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
x-apple.systempreferences:com.apple.Lock-Screen-Settings.extension
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
x-apple.systempreferences:com.apple.Lock-Screen-Settings.extension
```
  

# Pas d'antivirus activé

## Menace


**Dimension : applications / Sévérité : 4**

*Tags : ISO 27001/2,A.12.2.1-Malware Controls, SOC 2,CC6.8-Malware Protection*

Vous n'avez pas d'antivirus installé (MalwareBytes, Sentinel One, BitDefender...). Nous vous recommandons d'en activer un.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'set -euo pipefail' '' 'is_proc()  { pgrep -x "$1" >/dev/null 2>&1; }' 'is_fproc() { pgrep -f "$1" >/dev/null 2>&1; }' '' 'has_crowdstrike() {' '  # CrowdStrike Falcon (system extension + app/CLI)' '  [[ -e "/Library/LaunchDaemons/com.crowdstrike.falcon.Agent.plist" ]] && return 0' '  command -v systemextensionsctl >/dev/null 2>&1 && \' '    systemextensionsctl list 2>/dev/null | grep -Fq "com.crowdstrike.falcon.Agent" && return 0' '  [[ -x "/Applications/Falcon.app/Contents/Resources/falconctl" ]] && return 0' '  return 1' '}' '' 'has_carbonblack() {' '  # VMware Carbon Black Cloud / EDR (daemon plist names)' '  [[ -e "/Library/LaunchDaemons/com.vmware.carbonblack.cloud.daemon.plist" ]] && return 0' '  [[ -e "/Library/LaunchDaemons/com.carbonblack.daemon.plist" ]] && return 0' '  command -v systemextensionsctl >/dev/null 2>&1 && \' '    systemextensionsctl list 2>/dev/null | grep -iq "carbonblack" && return 0' '  return 1' '}' '' 'has_ms_defender() {' '  # Microsoft Defender for Endpoint' '  if command -v mdatp >/dev/null 2>&1; then' '    # Prefer a health probe if available' '    ( mdatp health --field real_time_protection_enabled 2>/dev/null | grep -qi "true" ) && return 0' '    ( mdatp health --field healthy 2>/dev/null | grep -qi "true" ) && return 0' '  fi' '  is_fproc "wdavdaemon" && return 0' '  return 1' '}' '' 'has_sophos() {' '  # Sophos Intercept X / Endpoint' '  is_proc "SophosScanD" && return 0' '  is_fproc "com.sophos" && return 0' '  return 1' '}' '' 'has_symantec() {' '  # Symantec Endpoint Protection' '  is_proc "SymDaemon" && return 0' '  return 1' '}' '' 'has_trendmicro() {' '  # Trend Micro Apex One (macOS)' '  is_proc "iCoreService" && return 0' '  command -v systemextensionsctl >/dev/null 2>&1 && \' '    systemextensionsctl list 2>/dev/null | grep -Fq "com.trendmicro.icore.es" && return 0' '  return 1' '}' '' 'has_cortex_xdr() {' '  # Palo Alto Networks Cortex XDR (aka Traps)' '  [[ -x "/Library/Application Support/PaloAltoNetworks/Traps/bin/cytool" ]] && return 0' '  is_fproc "/Library/Application Support/PaloAltoNetworks/Traps/bin/pmd" && return 0' '  [[ -e "/Library/LaunchDaemons/com.paloaltonetworks.cortex.pmd.plist" ]] && return 0' '  return 1' '}' '' 'has_jamf_protect() {' '  is_proc "JamfProtectAgent" && return 0' '  # protectctl exists but may not be on PATH everywhere' '  if [[ -x "/usr/local/bin/protectctl" ]]; then /usr/local/bin/protectctl version >/dev/null 2>&1 && return 0; fi' '  if command -v protectctl >/dev/null 2>&1; then protectctl version >/dev/null 2>&1 && return 0; fi' '  return 1' '}' '' 'has_cylance() {' '  # Cylance / BlackBerry Protect' '  [[ -e "/Library/LaunchDaemons/com.cylance.agent_service.plist" ]] && return 0' '  is_fproc "CylanceSvc" && return 0' '  return 1' '}' '' 'has_eset() {' '  # ESET Endpoint Security for macOS' '  is_proc "esets_daemon" && return 0' '  return 1' '}' '' 'has_bitdefender() { is_proc "BDLDaemon" && return 0; return 1; }   # Bitdefender' 'has_malwarebytes() { is_proc "RTProtectionDaemon" && return 0; return 1; } # Malwarebytes' 'has_sentinelone() { command -v sentinelctl >/dev/null 2>&1 && sentinelctl version 2>/dev/null | grep -q "SentinelOne" && return 0; return 1; }' '' 'has_xprotect() {' '  # Apple XProtect Remediator (built-in).' '  # macOS 15+ ships the `xprotect` CLI, which reports scan configuration state' '  # deterministically.' '  if command -v xprotect >/dev/null 2>&1; then' '    xprotect status 2>/dev/null | grep -Fq "launch scans: enabled" || return 1' '    xprotect status 2>/dev/null | grep -Fq "background scans: enabled" || return 1' '    return 0' '  fi' '' '  # macOS < 15 has no `xprotect` CLI. Use STABLE signals only, never the transient' '  # scan processes: matching XProtect / XProtectRemediator* with pgrep flaps' '  # between scheduled scans (launchd runs them briefly, then they exit), which is' '  # the cause of the "No antivirus enabled" remediate/rollback flapping on macOS' '  # 13/14. macOS 14+ runs a persistent xprotectd daemon; macOS 12.3-13 only' '  # install the periodic-scan launch daemon on disk (present unless SIP is off,' '  # which is already covered by its own threat).' '  pgrep -x xprotectd >/dev/null 2>&1 && return 0' '  [[ -f "/Library/Apple/System/Library/LaunchDaemons/com.apple.XProtect.daemon.scan.plist" ]] && return 0' '  [[ -f "/Library/Apple/System/Library/LaunchDaemons/com.apple.XProtect.daemon.scan.startup.plist" ]] && return 0' '  return 1' '}' '' 'has_any_edr() {' '  has_bitdefender      && return 0' '  has_malwarebytes     && return 0' '  has_sentinelone      && return 0' '  has_crowdstrike      && return 0' '  has_carbonblack      && return 0' '  has_ms_defender      && return 0' '  has_sophos           && return 0' '  has_symantec         && return 0' '  has_trendmicro       && return 0' '  has_cortex_xdr       && return 0' '  has_jamf_protect     && return 0' '  has_cylance          && return 0' '  has_eset             && return 0' '  has_xprotect         && return 0  # treat “good XProtect status” as EPP present' '  return 1' '}' '' 'if ! has_any_edr; then' '  echo "epp_disabled"' 'fi' | /bin/bash
```
  

## Remédiation


```sh
https://www.malwarebytes.com/
```
## Retour en arrière


```sh
https://www.apple.com/fr/macos/security/
```
# Pas de gestionnaire de mots de passe installé

## Menace


**Dimension : credentials / Sévérité : 4**

Vous n'avez pas de gestionnaire de mots de passe installé. Nous vous recommandons d'en installer un.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'set -euo pipefail' '' 'ensure_home() {' '  if [[ -n "${HOME:-}" && -d "${HOME}" ]]; then' '    return' '  fi' '' '  local user' '  user="$(id -un)"' '' '  # macOS: prefer dscl lookup' '  if HOME="$(/usr/bin/dscl . -read "/Users/${user}" NFSHomeDirectory 2>/dev/null | awk '"'"'{print $2}'"'"')"; then' '    if [[ -n "${HOME}" && -d "${HOME}" ]]; then' '      return' '    fi' '  fi' '' '  # Fallback to tilde expansion' '  if HOME="$(eval echo "~${user}")" && [[ -n "${HOME}" && -d "${HOME}" ]]; then' '    return' '  fi' '' '  # Absolute last resort' '  HOME="/var/root"' '}' '' '# The account'"'"'s home, as the helper passes it; HOME otherwise.' 'user_home="${EDAMAME_USER_HOME:-}"' 'if [ -z "$user_home" ]; then' '  ensure_home' '  user_home="$HOME"' 'fi' '' 'found_pm=0' '' '# Browser extension display names that count as a password manager (matched as a prefix)' 'pm_names='"'"'1Password|Bitwarden|LastPass|Dashlane|Keeper|Enpass|NordPass|RoboForm|Zoho Vault|Proton Pass|KeePassXC'"'"'' 'pm_name_re="(${pm_names})([^[:alpha:]\"][^\"]*)?"' '' '# --- Native (desktop or App Store “container” apps incl. Safari extensions) ---' 'app_names=(' '  "1Password.app"' '  "1Password 7.app"      # legacy' '  "1Password7.app"       # legacy naming' '  "1Password for Safari.app"' '  "Bitwarden.app"' '  "LastPass.app"' '  "LastPass for Safari.app"' '  "Dashlane.app"' '  "Keeper Password Manager.app"' '  "Keeper for Safari.app"' '  "Enpass.app"' '  "KeePassXC.app"' '  "NordPass.app"' '  "RoboForm.app"' '  "Zoho Vault.app"' '  "Proton Pass.app"' '  "Chrome Apps.localized/Google Password Manager.app"' '  "Chrome Apps.localized/Bitwarden.app"   # Bitwarden web vault installed as a Chrome app' '  "Edge Apps.localized/Bitwarden.app"     # same, installed from Edge' ')' '' 'for app_dir in "/Applications" "$user_home/Applications"; do' '  for app in "${app_names[@]}"; do' '    if [[ -d "$app_dir/$app" ]]; then' '      found_pm=1; break 2' '    fi' '  done' 'done' '' '# --- Chromium-family extensions (Chrome, Chromium, Edge, Brave, Vivaldi, Arc, Opera) ---' '# Known extension IDs' 'chrome_ids=(' '  # Chrome Web Store' '  "aeblfdkhhhdcdjpifhhbdiojplfjncoa"   # 1Password – Password Manager (stable)' '  "khgocmkkpikpnmmkgmdnfckapcdkgfaf"   # 1Password Beta' '  "nngceckbapebfimnlniiiahkandclblb"   # Bitwarden' '  "hdokiejnpimakedhajhdlcegeplioahd"   # LastPass' '  "fdjamakpfbbddfjaooikfcpapjohcfmg"   # Dashlane' '  "bfogiafebfohielmmehodmfbbebbbpei"   # Keeper' '  "igkpcodhieompeloncfnbekccinhapdb"   # Zoho Vault' '  "eiaeiblijfjekdanodkjadfinkhbfgcd"   # NordPass' '  "pnlccmojcmeohlpggmfnbbiapkmbliob"   # RoboForm' '  "oboonakemofpalcgghocfoadofidjkkk"   # KeePassXC-Browser' '  "kmcfomidfpdkfieipokbalgegidffkal"   # Enpass' '  "ghmbeldphafepmbegfdlkpapadhbakde"   # Proton Pass' '  # Microsoft Edge Add-ons (where they differ from Chrome)' '  "dppgmdbiimibapkepcbdbmkaabgiofem"   # 1Password' '  "jbkfoedolllekgbhcbcoahefnbanhhlh"   # Bitwarden' '  "pdffhmdngciaglkoonimfcmckehcpafo"   # KeePassXC-Browser' '  "bbcinlkgjjkejfdpemiealijmmooekmp"   # LastPass' '  "gehmmocbbkpblljhkekmfhjpfbkclbph"   # Dashlane' '  "lfochlioelphaglamdcakfjemolpichk"   # Keeper' '  "mpfckamfocjknfipmpjdkkebpnieooca"   # Keeper (second official listing)' '  "aomonpiegmnimnhlnpjkoinpiopofgkc"   # Zoho Vault' '  "oakginmjipboeflcgnbipnjojnpchnpd"   # NordPass' '  "ljfpcifpgbbchoddpjefaipoiigpdmag"   # RoboForm' '  "mliehcloacfoicbanjhhnlimealolgoi"   # Enpass' '  "gcllgfdnfnllodcaambdaknbipemelie"   # Proton Pass' ')' '' 'chromium_bases=(' '  "$user_home/Library/Application Support/Google/Chrome"' '  "$user_home/Library/Application Support/Chromium"' '  "$user_home/Library/Application Support/Microsoft Edge"' '  "$user_home/Library/Application Support/BraveSoftware/Brave-Browser"' '  "$user_home/Library/Application Support/Vivaldi"' '  "$user_home/Library/Application Support/Arc/User Data"' '  "$user_home/Library/Application Support/com.operasoftware.Opera"   # default profile lives at the root' ')' '' '# Display names of an installed extension version: manifest "name"/"short_name",' '# with "__MSG_key__" placeholders resolved from the extension'"'"'s locale files' 'chromium_ext_names() {' '  local ext_dir="$1" manifest locale value key messages' '  manifest="$(tr -d '"'"'\r
'"'"' < "$ext_dir/manifest.json")" || return 0' '  locale="$(printf '"'"'%s'"'"' "$manifest" | sed -n -E '"'"'s/.*"default_locale"[[:space:]]*:[[:space:]]*"([^"]*)".*/\1/p'"'"')"' '' '  while IFS= read -r value; do' '    if [[ "$value" =~ ^__MSG_(.+)__$ ]]; then' '      key="${BASH_REMATCH[1]}"' '      for messages in "$ext_dir/_locales/${locale:-en}/messages.json" "$ext_dir/_locales/en/messages.json"; do' '        [[ -f "$messages" ]] || continue' '        tr -d '"'"'\r
'"'"' < "$messages" \' '          | grep -o -i -E "\"${key}\"[[:space:]]*:[[:space:]]*\{[^}]*\"message\"[[:space:]]*:[[:space:]]*\"[^\"]*\"" \' '          | sed -E '"'"'s/.*"([^"]*)"$/\1/'"'"' || true' '        break' '      done' '    else' '      printf '"'"'%s
'"'"' "$value"' '    fi' '  done < <(printf '"'"'%s'"'"' "$manifest" \' '    | grep -o -E '"'"'"(name|short_name)"[[:space:]]*:[[:space:]]*"[^"]*"'"'"' \' '    | sed -E '"'"'s/.*"([^"]*)"$/\1/'"'"' || true)' '}' '' 'chromium_profile_has_pm() {' '  local ext_root="$1/Extensions" id ext_dir names' '  [[ -d "$ext_root" ]] || return 1' '' '  for id in "${chrome_ids[@]}"; do' '    if [[ -d "$ext_root/$id" ]]; then' '      return 0' '    fi' '  done' '' '  # Name fallback: other stores, self-hosted or policy-deployed builds with unknown IDs' '  for ext_dir in "$ext_root"/*/*/; do' '    [[ -f "$ext_dir/manifest.json" ]] || continue' '    names="$(chromium_ext_names "${ext_dir%/}")"' '    if grep -Eiq "^${pm_name_re}\$" <<< "$names"; then' '      return 0' '    fi' '  done' '  return 1' '}' '' '# Known IDs tested by exact path in the standard profile folders. Since macOS 27, privacy' '# protection stops processes without Full Disk Access from listing a browser'"'"'s data folder' '# (so the glob below finds nothing), but testing a known path still works.' 'chromium_profiles=("Default")' 'for n in $(seq 1 30); do chromium_profiles+=("Profile $n"); done' '' 'chromium_known_id_by_path() {' '  local base="$1" name dir id' '  for name in "" "${chromium_profiles[@]}"; do' '    dir="$base${name:+/$name}"' '    [[ -d "$dir/Extensions" ]] || continue' '    for id in "${chrome_ids[@]}"; do' '      if [[ -d "$dir/Extensions/$id" ]]; then' '        return 0' '      fi' '    done' '  done' '  return 1' '}' '' 'if [[ $found_pm -eq 0 ]]; then' '  for base in "${chromium_bases[@]}"; do' '    [[ -d "$base" ]] || continue' '    if chromium_known_id_by_path "$base"; then' '      found_pm=1; break' '    fi' '    for profile in "$base" "$base"/*; do' '      if [[ -d "$profile" ]] && chromium_profile_has_pm "$profile"; then' '        found_pm=1; break 2' '      fi' '    done' '  done' 'fi' '' '# --- Firefox extensions (look for known names in extensions.json) ---' 'if [[ $found_pm -eq 0 ]]; then' '  ff_root="$user_home/Library/Application Support/Firefox/Profiles"' '  if [[ -d "$ff_root" ]]; then' '    for prof in "$ff_root"/*; do' '      ej="$prof/extensions.json"' '      if [[ -f "$ej" ]] && \' '         grep -Eiq "\"name\"[[:space:]]*:[[:space:]]*\"${pm_name_re}\"" "$ej"; then' '        found_pm=1; break' '      fi' '    done' '  fi' 'fi' '' '# --- Result ---' 'if [[ $found_pm -eq 0 ]]; then' '  echo "No password manager installed"' 'fi' | /bin/bash
```
  

## Remédiation


```sh
https://fr.wikipedia.org/wiki/Gestionnaire_de_mots_de_passe
```
## Retour en arrière


```sh
https://fr.wikipedia.org/wiki/Gestionnaire_de_mots_de_passe
```
# Protection d'intégrité système désactivée

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Ensure System Integrity Protection is enabled*

La Protection de l'Intégrité du Système est une capacité clé de macOS qui empêche tous logiciels de modifier les fichiers et les composants du système. Dans une certaine mesure, c'est un antivirus 'assez bon' pour votre Mac. Le désactiver est... inhabituel et dangereux. Il devrait être activé par défaut sur votre Mac. Ce contenu vous expliquera comment l'activer à nouveau. Soyez courageux... c'est un peu difficile à réaliser !
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'csrutil status | grep disabled' | /bin/bash
```
  

## Remédiation


```sh
https://support.apple.com/fr-fr/HT204899
```
## Retour en arrière


```sh
https://support.apple.com/fr-fr/HT204899
```
# Compte invité activé

## Menace


**Dimension : system services / Sévérité : 2**

*Tags : CIS Benchmark Level 1,Disable Guest account*

Le compte invité est activé. C'est généralement bien, mais il n'est pas si facile de limiter l'accès à vos données. Vous devriez le désactiver.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'sysadminctl -guestAccount status 2>&1 | grep enabled' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'sysadminctl -guestAccount off' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'sysadminctl -guestAccount on' | /bin/bash
```
  

# Utilisateur root activé

## Menace


**Dimension : system integrity / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Disable root account*

Un utilisateur système spécial a été configuré sur votre ordinateur. Ceci est inhabituel et doit être désactivé immédiatement.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'dscl . -read /Users/root Password | grep '"'"'\*\*'"'"'' | /bin/bash
```
  

## Remédiation


```sh
https://support.apple.com/fr-fr/HT204012
```
## Retour en arrière


```sh
https://support.apple.com/fr-fr/HT204012
```
# Changement de paramètres système non protégés

## Menace


**Dimension : system integrity / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Enable system wide preferences*

Les paramètres de votre système informatique peuvent être modifiés par tous les utilisateurs. Vous devriez le restreindre.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'security authorizationdb read system.preferences 2> /dev/null | grep -A1 shared | grep true' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'security authorizationdb read system.preferences > /tmp/system.preferences.plist;' '/usr/libexec/PlistBuddy -c "Set :shared false" /tmp/system.preferences.plist;' 'security authorizationdb write system.preferences < /tmp/system.preferences.plist' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'security authorizationdb read system.preferences > /tmp/system.preferences.plist;' '/usr/libexec/PlistBuddy -c "Set :shared true" /tmp/system.preferences.plist;' 'security authorizationdb write system.preferences < /tmp/system.preferences.plist' | /bin/bash
```
  

# Adresse e-mail potentiellement compromise

## Menace


**Dimension : credentials / Sévérité : 1**

*Tags : Personal Posture*

Vérifiez si votre adresse e-mail est peut-être apparue récemment dans une fuite de données.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
pwned -i 365
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
lanscan
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
network_manager
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
lanscan_host
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
network_manager
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
egresscan
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
session_manager
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
vulnerabilities
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
security_agent
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
divergence
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
divergence_manager
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
escalated
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
security_agent
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
security_agent
```
  

# Votre OS n'est pas à jour

## Menace


**Dimension : system integrity / Sévérité : 2**

*Tags : CIS Benchmark Level 1,Enable Software Update*

Votre système d'exploitation n'est pas à jour, veuillez procéder à sa mise à niveau afin d'obtenir les derniers correctifs de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|globalpreferences|
  


**Script**
```sh
printf '%s
' 'defaults read /Library/Preferences/com.apple.SoftwareUpdate.plist | grep macOS' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
x-apple.systempreferences:com.apple.preferences.softwareupdate
```
  

## Retour en arrière


```sh
https://www.agnosys.com/reinstaller-une-ancienne-version-de-macos
```
# Navigateur Chrome non à jour

## Menace


**Dimension : applications / Sévérité : 3**

Votre navigateur Google Chrome n'est pas à jour. Exécuter la dernière version garantit que vous disposez des dernières fonctionnalités de sécurité et des améliorations de performance.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'defaults read /Applications/Google\ Chrome.app/Contents/Info.plist CFBundleShortVersionString &>/dev/null &&' '{ local_version=$(defaults read /Applications/Google\ Chrome.app/Contents/Info.plist CFBundleShortVersionString);' 'latest_version=$(curl -s "https://formulae.brew.sh/api/cask/google-chrome.json" | sed -n '"'"'s/.*\"version\": \"\([^\"]*\)\".*/\1/p'"'"');' 'if [ "$(printf '"'"'%s
%s
'"'"' "$local_version" "$latest_version" | sort -V | tail -n1)" = "$latest_version" ] &&' '[ "$local_version" != "$latest_version" ];' 'then echo "Chrome is not up to date (Installed: $local_version, Latest: $latest_version)";' 'fi;' '}' | /bin/bash
```
  

## Remédiation


```sh
https://support.google.com/chrome/answer/95414?hl=fr
```
## Retour en arrière


```sh
https://support.google.com/chrome/a/answer/6350036?hl=fr
```
# Règle métier non respectée

## Menace


**Dimension : applications / Sévérité : 1**

Une ou plusieurs règles métier ne sont pas respectées. Veuillez consulter la sortie de la commande pour plus de détails. Pour activer les règles métier, définissez la variable d'environnement EDAMAME_BUSINESS_RULES_CMD. Voir : https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|
  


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
# CLI non restreint pour les utilisateurs standard

## Menace


**Dimension : system integrity / Sévérité : 3**

*Tags : Personal Posture*

L'accès à l'interface de ligne de commande (CLI) n'est pas restreint pour les utilisateurs standard. Les utilisateurs non-administrateurs peuvent accéder aux environnements shell interactifs, ce qui peut permettre des modifications système non autorisées ou le contournement des politiques de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'grep -q "BEGIN RESTRICT_ZSH_NONADMINS" /etc/zshrc ||' 'echo CLI not restricted' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'grep -q "BEGIN RESTRICT_ZSH_NONADMINS" /etc/zshrc ||' 'cat <<'"'"'EOF'"'"' >> /etc/zshrc' '# BEGIN RESTRICT_ZSH_NONADMINS' '## Prevent non-admin users from using interactive zsh shells' 'if [[ -t 1 ]];' 'then' '  if ! id -Gn | grep -qw admin;' 'then' '    echo ""' '    echo "Command-line access is restricted by your administrator."' '    osascript -e "display alert \"Access Restricted\" message \"Command-line tools are blocked for standard users.\" buttons {\"OK\"}" 2>/dev/null ||' 'true' '    exit 1' '  fi' 'fi' '# END RESTRICT_ZSH_NONADMINS' 'EOF' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' 'python3 - <<'"'"'PY'"'"'' 'skip = False' 'lines = []' 'with open("/etc/zshrc") as src:' '    for line in src:' '        if "BEGIN RESTRICT_ZSH_NONADMINS" in line:' '            skip = True' '            continue' '        if "END RESTRICT_ZSH_NONADMINS" in line:' '            skip = False' '            continue' '        if not skip:' '            lines.append(line)' 'with open("/etc/zshrc", "w") as dst:' '    dst.writelines(lines)' 'print("[OK] zsh block removed")' 'PY' | /bin/bash
```
  

# Agent Cursor non sécurisé

## Menace


**Dimension : applications / Sévérité : 2**

*Tags : AI Agent Posture, Agentic Trust Controls,GOV-02-Agent-specific incident response, Agentic Trust Controls,GOV-04-Acceptable use and shadow-agent policy, Agentic Trust Controls,RBM-01-Behavioral telemetry generation, Agentic Trust Controls,RBM-02-Behavioral drift detection, Agentic Trust Controls,RBM-05-Runtime monitoring and anomaly handling, Agentic Trust Controls,RBM-06-Runtime enforcement and containment capability, Agentic Trust Controls,RBM-07-Telemetry review and SOC integration, Agentic Trust Controls,RII-04-Goal-integrity verification, Agentic Trust Controls,TUE-05-Circuit-breaker and kill-switch, ISO 27001:2022,A.5.10-Acceptable use of information and other associated assets, ISO 27001:2022,A.5.24-Information security incident management planning and preparation, ISO 27001:2022,A.8.16-Monitoring activities, ISO/IEC 42001:2023,A.6.2.6-AI system operation and monitoring, OWASP GenAI Agentic Top 10,ASI10-Rogue Agents*

Cursor est installé mais EDAMAME ne le protège pas complètement : la détection des schémas d'attaque ou la détection de divergence d'intention est désactivée, aucun modèle d'IA n'arbitre, ou son observateur de transcripts est en pause. L'intention de l'agent n'est pas corrélée avec la télémétrie système et l'agent est moins protégé.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
unsecured_cursor
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
unsecured_claude_code
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
unsecured_claude_desktop
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
unsecured_openclaw
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
agents_with_blast_radius
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agents_exposure
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
agents_without_harness
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agents_exposure
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
harness_divergence
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agents_exposure
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
mcp_risk
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agents_exposure
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
unsecured_codex
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
unsecured_hermes
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
unsecured_cline
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
unsecured_paseo
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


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
|macOS 12|Ligne de commande|user|
  


**Script**
```sh
unsecured_pi
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|macOS 12|Ligne de commande||
  


**Script**
```sh
agentic_ai_settings
```
  
