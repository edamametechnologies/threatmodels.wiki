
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
* [Mises à jour App Store manuelles](#mises--jour-app-store-manuelles)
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
* [Événements Apple à distance activés](#vnements-apple--distance-activs)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Clé d'entreprise de récupération de disque](#cl-dentreprise-de-rcupration-de-disque)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Chiffrement du disque désactivé](#chiffrement-du-disque-dsactiv)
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
* [Écran protégé désactivé](#cran-protg-dsactiv)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Pas d'antivirus activé](#pas-dantivirus-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Protection de l'intégrité du système désactivée](#protection-de-lintgrit-du-systme-dsactive)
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
* [Environnement réseau non vérifié ou non sécurisé](#environnement-rseau-non-vrifi-ou-non-scuris)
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

# EDAMAME Helper inactif

## Menace


**Dimension : system services / Sévérité : 5**

Le logiciel d'assistance d'EDAMAME n'est pas en cours d'exécution ou a besoin d'être mis à jour. Il est requis pour une analyse complète du score de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|```helper_check```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|```https://github.com/edamametechnologies/edamame_helper/releases/download```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|```/Library/Application\ Support/Edamame/Edamame-Helper/uninstall.sh```|

# Réponse au ping activée

## Menace


**Dimension : network / Sévérité : 3**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_firewall_stealth_mode_enable, ISO 27001/2,Communications Security, PCI-DSS,Requirement-1, SOC 2,CC-System Operations*

Votre ordinateur répondra si quelque chose essaie de vérifier sa présence. Cela peut être très mauvais et permettre à quiconque de vérifier votre présence sur un réseau et éventuellement d'attaquer votre ordinateur.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|```/usr/libexec/ApplicationFirewall/socketfilterfw --getstealthmode \| grep disabled```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|```/usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode on```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|```/usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode off```|

# Profils MDM installés

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : Personal Posture*

Un ou plusieurs profils de gestion des appareils mobiles (MDM) sont installés sur votre appareil. Cela signifie que votre appareil est, ou peut être, administré à distance par un tiers. S'il s'agit de votre ordinateur personnel, il s'agit d'une grave menace et les profils doivent être supprimés.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|```profiles -P \| grep profileIdentifier```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preferences.configurationprofiles```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preferences.configurationprofiles```|

# Administration à distance JAMF installée

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : Personal Posture*

Votre ordinateur est, ou peut être, administré à distance par un tiers à l'aide du framework JAMF MDM. S'il s'agit de votre ordinateur personnel, il s'agit d'une grave menace et JAMF doit être supprimé.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|```pgrep jamf```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|```jamf removeFramework```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```https://www.jamf.com```|

# Wake On LAN activé

## Menace


**Dimension : network / Sévérité : 1**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_wake_network_access_disable, ISO 27001/2,Communications Security, PCI-DSS,Requirement-1, SOC 2,CC-System Operations*

Wake on LAN est une fonctionnalité qui peut réveiller automatiquement votre ordinateur lorsque quelque chose tente de s'y connecter. Ce n'est pas quelque chose dont vous avez besoin dans la plupart des cas et cela peut permettre à un malfrat de se connecter à votre ordinateur à tout moment.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|```systemsetup getwakeonnetworkaccess \| grep -v Off```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preference.energy```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preference.energy```|

# Mises à jour App Store manuelles

## Menace


**Dimension : applications / Sévérité : 3**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_software_update_app_update_enforce, ISO 27001/2,Information Systems Acquisition, Development, and Maintenance, PCI-DSS,Requirement-6, SOC 2,CC-System Development and Maintenance*

Les applications sont constamment mises à jour pour résoudre les problèmes de sécurité potentiels. Il est dans votre intérêt d'obtenir les mises à jour dès que possible grâce aux mises à jour automatiques.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|globalpreferences|```defaults read /Library/Preferences/com.apple.commerce.plist AutoUpdate 2>&1 \| grep -v 1```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preferences.softwareupdate```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preferences.softwareupdate```|

# Pare-feu local désactivé

## Menace


**Dimension : network / Sévérité : 2**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_firewall_enable, ISO 27001/2,Communications Security, PCI-DSS,Requirement-1, SOC 2,CC-Network Protection*

Votre pare-feu local est désactivé. C'est bien dans un environnement de confiance mais dangereux si vous vous connectez à des réseaux publics. Vous devriez l'activer par défaut.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|```/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate \| grep disabled```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preference.security?Firewall```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preference.security?Firewall```|

# Login automatique activé

## Menace


**Dimension : credentials / Sévérité : 4**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_automatic_login_disable, ISO 27001/2,Access Control, PCI-DSS,Requirement-8, SOC 2,CC-Logical Access*

La connexion automatique peut sembler très pratique mais en fait c'est une menace majeure pour la sécurité : elle permet à n'importe qui d'accéder à vos données sans connaître votre mot de passe.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|globalpreferences|```defaults read /Library/Preferences/com.apple.loginwindow \| grep autoLoginUser```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preferences.users```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preferences.users```|

# Accès à distance activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_ssh_disable, ISO 27001/2,Access Control, PCI-DSS,Requirement-8, SOC 2,CC-System Integrity*

L'accès à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|```systemsetup -getremotelogin \| grep On```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.sharing?Services_Root=SSH```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.sharing?Services_Root=SSH```|

# Bureau à distance activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_remote_management_disable, ISO 27001/2,Access Control, PCI-DSS,Requirement-8, SOC 2,CC-System Integrity*

La connexion au bureau à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|```pgrep ARDAgent```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.sharing?Services_Root=ARDService```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.sharing?Services_Root=ARDService```|

# Partage de fichiers activé

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_smbd_disable, ISO 27001/2,Information Security Policies, PCI-DSS,Requirement-9, SOC 2,CC-System Services*

Le partage de fichiers est activé. Bien que cela puisse être intentionnel, nous vous recommandons fortement de le désactiver. Ce n'est pas si facile à configurer et cela peut exposer vos données à des personnes indésirables.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|```launchctl list \| grep smbd```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.sharing?Services_Root=PersonalFileSharing```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.sharing?Services_Root=PersonalFileSharing```|

# Événements Apple à distance activés

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_rae_disable, ISO 27001/2,Access Control, PCI-DSS,Requirement-6.5, SOC 2,CC-System Integrity*

Les événements Apple à distance sont activés. Bien que cela puisse être intentionnel, nous vous recommandons fortement de les désactiver. C'est inutile pour la plupart des utilisateurs et cela a été une cible d'attaques dans un passé récent.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|```launchctl print-disabled system \| grep com.apple.AEServer \| grep -E 'enabled\|false'```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.sharing?Services_Root=RemoteAppleEvent```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.sharing?Services_Root=RemoteAppleEvent```|

# Clé d'entreprise de récupération de disque

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : Personal Posture*

Il semble que le disque dur de votre ordinateur ait été crypté par votre employeur. Cela signifie qu'ils pourraient potentiellement le déchiffrer si vous leur rendez l'ordinateur. Vous devriez supprimer cette possibilité.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|```fdesetup hasinstitutionalrecoverykey \| grep true```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|```fdesetup removerecovery -institutional```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|```fdesetup add -institutional```|

# Chiffrement du disque désactivé

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_filevault_enforce, ISO 27001/2,Information Security Incident Management, PCI-DSS,Requirement-3.4, SOC 2,CC-Data Protection*

Votre stockage principal n'est pas chiffré. Bien qu'il y ait un petit impact sur les performances en l'activant, nous vous invitons vraiment à le configurer. Sans cela, toute personne accédant physiquement à votre ordinateur peut accéder à vos données.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|```system_profiler SPHardwareDataType \| grep -q 'Virtual' \|\| fdesetup isactive \| grep false```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preference.security?FileVault```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preference.security?FileVault```|

# Applications non signées autorisées

## Menace


**Dimension : applications / Sévérité : 4**

*Tags : CIS Benchmark Level 1,macos_security/os_gatekeeper_enable, ISO 27001/2,Information Systems Acquisition, Development, and Maintenance, PCI-DSS,Requirement-6.6, SOC 2,CC-Application Security*

Votre ordinateur a été configuré pour autoriser l'exécution d'applications non signées. C'est inhabituel et dangereux. Vous devriez désactiver cette option.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|```spctl --status \| grep disabled```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preference.security?General```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|system|```spctl --global-disable```|

# Mises à jour système manuelles

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_install_macos_updates_enforce, CIS Benchmark Level 1,macos_security/sysprefs_software_update_download_enforce, ISO 27001/2,Information Systems Acquisition, Development, and Maintenance, PCI-DSS,Requirement-6.1, SOC 2,CC-System Maintenance*

Les mises à jour du système sont manuelles. Vous devriez vraiment activer les mises à jour automatiques du système pour obtenir les derniers correctifs de sécurité pour votre ordinateur.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|globalpreferences|```defaults read /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates 2>/dev/null \| grep -q 1 \|\| echo macosupdate_disabled```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preferences.softwareupdate```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preferences.softwareupdate```|

# Écran protégé désactivé

## Menace


**Dimension : credentials / Sévérité : 3**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_screensaver_ask_for_password_delay_enforce, ISO 27001/2,Access Control, PCI-DSS,Requirement-8.1.8, SOC 2,CC-Access Control*

Votre ordinateur n'a pas d'économiseur d'écran activé avec un mot de passe. Il le laisse ouvert à l'accès physique par n'importe qui. C'est très dangereux !
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|```defaults read com.apple.screensaver askForPasswordDelay \| grep -v 0```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preference.security?General```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preference.security?General```|

# Pas d'antivirus activé

## Menace


**Dimension : applications / Sévérité : 4**

*Tags : ISO 27001/2,Malware Protection, PCI-DSS,Requirement-5, SOC 2,CC-Malware Protection*

Vous n'avez pas d'antivirus installé (MalwareBytes, Sentinel One, BitDefender...). Nous vous recommandons d'en activer un.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|admin|```if ! { pgrep BDLDaemon >/dev/null \|\| pgrep RTProtectionDaemon >/dev/null \|\| sentinelctl version 2>/dev/null \| grep -q "Agent version"; }; then echo epp_disabled; fi```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```https://www.apple.com/fr/macos/security/```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```https://www.apple.com/fr/macos/security/```|

# Protection de l'intégrité du système désactivée

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,macos_security/os_sip_enable, ISO 27001/2,System Acquisition, Development and Maintenance, PCI-DSS,Requirement-6.1, SOC 2,CC-System Integrity*

La Protection de l'Intégrité du Système est une capacité clé de macOS qui empêche tous logiciels de modifier les fichiers et les composants du système. Dans une certaine mesure, c'est un antivirus 'assez bon' pour votre Mac. Le désactiver est inhabituel et dangereux. Il devrait être activé par défaut sur votre Mac. Ce contenu vous expliquera comment l'activer à nouveau. Soyez courageux, c'est un peu difficile à réaliser !
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|```csrutil status \| grep disabled```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```<p>To enable System Integrity Protection (SIP), follow these steps:</p><ol><li>Restart your Mac.</li><li>Immediately hold down <strong>Command (⌘)</strong> + <strong>R</strong> keys to boot into Recovery Mode.</li><li>Once in Recovery Mode, click on <strong>Utilities</strong> in the menu bar and select <strong>Terminal</strong>.</li><li>In the Terminal window, type <code>csrutil enable</code> and press <strong>Enter</strong>.</li><li>Restart your Mac.</li></ol><p>SIP should now be enabled.</p>```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```<p>To disable System Integrity Protection (SIP), follow these steps:</p><ol><li>Restart your Mac.</li><li>Immediately hold down <strong>Command (⌘)</strong> + <strong>R</strong> keys to boot into Recovery Mode.</li><li>Once in Recovery Mode, click on <strong>Utilities</strong> in the menu bar and select <strong>Terminal</strong>.</li><li>In the Terminal window, type <code>csrutil disable</code> and press <strong>Enter</strong>.</li><li>Restart your Mac.</li></ol><p>SIP should now be disabled.</p>```|

# Compte invité activé

## Menace


**Dimension : system services / Sévérité : 2**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_guest_account_disable, ISO 27001/2,Access Control, PCI-DSS,Requirement-8.1.6, SOC 2,CC-Access Control*

Le compte invité est activé. C'est généralement bien, mais il n'est pas si facile de limiter l'accès à vos données. Vous devriez le désactiver.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|```sysadminctl -guestAccount status 2>&1 \| grep enabled```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preferences.users```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preferences.users```|

# Utilisateur root activé

## Menace


**Dimension : system integrity / Sévérité : 3**

*Tags : ISO 27001/2,Access Control, PCI-DSS,Requirement-2.3, SOC 2,CC-Access Control*

Un utilisateur système spécial a été configuré sur votre ordinateur. Ceci est inhabituel et doit être désactivé immédiatement.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|```dscl . -read /Users/root Password \| grep '\*\*'```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```<p>To disable the root user on macOS, follow these steps:</p><ol><li>Click on the Apple menu and select <strong>System Preferences</strong>.</li><li>Click on <strong>Users & Groups</strong>.</li><li>Click the lock icon and enter your administrator name and password.</li><li>Click <strong>Login Options</strong>.</li><li>Click <strong>Join</strong> (or <strong>Edit</strong>).</li><li>Click <strong>Open Directory Utility</strong>.</li><li>Click the lock icon in the Directory Utility window and enter your administrator credentials.</li><li>From the menu bar, select <strong>Edit</strong> &gt; <strong>Disable Root User</strong>.</li></ol>```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```<p>To enable the root user on macOS, follow these steps:</p><ol><li>Click on the Apple menu and select <strong>System Preferences</strong>.</li><li>Click on <strong>Users & Groups</strong>.</li><li>Click the lock icon and enter your administrator name and password.</li><li>Click <strong>Login Options</strong>.</li><li>Click <strong>Join</strong> (or <strong>Edit</strong>).</li><li>Click <strong>Open Directory Utility</strong>.</li><li>Click the lock icon in the Directory Utility window and enter your administrator credentials.</li><li>From the menu bar, select <strong>Edit</strong> &gt; <strong>Enable Root User</strong>.</li></ol>```|

# Changement de paramètres système non protégés

## Menace


**Dimension : system integrity / Sévérité : 3**

*Tags : CIS Benchmark Level 1,macos_security/sysprefs_system_wide_preferences_configure, ISO 27001/2,Access Control, PCI-DSS,Requirement-2.2, SOC 2,CC-Access Control*

Les paramètres de votre système informatique peuvent être modifiés par tous les utilisateurs. Vous devriez le restreindre.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|```security authorizationdb read system.preferences 2> /dev/null \| grep -A1 shared \| grep true```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```<p>To restrict system-wide changes, follow these steps:</p><ol><li>Open <strong>Terminal</strong>.</li><li>Run the following command:<br><code>sudo security authorizationdb write system.preferences authenticate-session-owner-or-admin</code></li><li>Enter your administrator password when prompted.</li></ol><p>This will require authentication for system-wide preference changes.</p>```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```<p>To allow system-wide changes without authentication, follow these steps:</p><ol><li>Open <strong>Terminal</strong>.</li><li>Run the following command:<br><code>sudo security authorizationdb write system.preferences allow</code></li><li>Enter your administrator password when prompted.</li></ol><p>This will remove the authentication requirement for system-wide preference changes.</p>```|

# Adresse e-mail potentiellement compromise

## Menace


**Dimension : credentials / Sévérité : 1**

*Tags : ISO 27001/2,Information Security Incident Management, PCI-DSS,Requirement-12.10, SOC 2,CC-Incident Response, Personal Posture*

Vérifiez si votre adresse e-mail est peut-être apparue récemment dans une fuite de données.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|```pwned -i 365```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```digitalidentity_manager```|

## Retour en arrière


```https://www.futura-sciences.com/tech/actualites/internet-voici-savoir-si-vos-donnees-personnelles-internet-ont-ete-piratees-103095/```
# Environnement réseau non vérifié ou non sécurisé

## Menace


**Dimension : network / Sévérité : 1**

*Tags : ISO 27001/2,Information Security Incident Management, PCI-DSS,Requirement-12.10, SOC 2,CC-Incident Response, Personal Posture*

Le réseau auquel vous êtes connecté n'est pas connu ou contient des appareils non sécurisés. Si vous êtes autorisé à scanner ce réseau, allez dans l'onglet réseau et vérifiez la présence de périphériques potentiellement dangereux.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|```lanscan```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```network_manager```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```network_manager```|

# Votre OS n'est pas à jour

## Menace


**Dimension : system integrity / Sévérité : 2**

*Tags : ISO 27001/2,System Acquisition, Development and Maintenance, PCI-DSS,Requirement-6.2, SOC 2,CC-System Maintenance*

Votre système d'exploitation n'est pas à jour, veuillez procéder à sa mise à niveau afin d'obtenir les derniers correctifs de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|globalpreferences|```defaults read /Library/Preferences/com.apple.SoftwareUpdate.plist \| grep macOS```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande||```x-apple.systempreferences:com.apple.preferences.softwareupdate```|

## Retour en arrière


```https://www.techadvisor.com/article/1490855/comment-installer-ancienne-version-macos.html```
# Navigateur Chrome non à jour

## Menace


**Dimension : applications / Sévérité : 3**

*Tags : ISO 27001/2,Application Security, PCI-DSS,Requirement-6, SOC 2,CC-System Operations*

Votre navigateur Google Chrome n'est pas à jour. Exécuter la dernière version garantit que vous disposez des dernières fonctionnalités de sécurité et des améliorations de performance.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|macOS 12|Ligne de commande|user|```if defaults read /Applications/Google\ Chrome.app/Contents/Info.plist CFBundleShortVersionString &>/dev/null; then latest_version=$(curl -s "https://formulae.brew.sh/api/cask/google-chrome.json" \| awk -F'["]' '{for(i=1;i<=NF;i++) if ($i=="version") {print $(i+2); exit}}'); local_version=$(defaults read /Applications/Google\ Chrome.app/Contents/Info.plist CFBundleShortVersionString); if [ "$latest_version" = "$local_version" ]; then echo ""; else echo "Chrome is not up to date (Installed: $local_version, Latest: $latest_version)"; fi; else echo ""; fi```|

## Remédiation


```https://support.google.com/chrome/answer/95414?hl=fr```
## Retour en arrière


```https://support.google.com/chrome/answer/95414?hl=fr```