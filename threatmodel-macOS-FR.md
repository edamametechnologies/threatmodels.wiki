
macOS Threat Model (FR)
=======================

Contents
========

* [Edamame Helper inactif](#edamame-helper-inactif)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Profils MDM installés](#profils-mdm-installs)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Administration à distance JAMF installée](#administration--distance-jamf-installe)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Wake On LAN activé](#wake-on-lan-activ)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Mises à jour Appstore manuelles](#mises--jour-appstore-manuelles)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Pare-feu local désactivé](#pare-feu-local-dsactiv)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Login automatique activé](#login-automatique-activ)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Accès à distance activé](#accs--distance-activ)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Bureau à distance activé](#bureau--distance-activ)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Partage de fichiers activé](#partage-de-fichiers-activ)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Événements à distance activés](#vnements--distance-activs)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Clé d'entreprise de récupération de disque](#cl-dentreprise-de-rcupration-de-disque)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Encryption du disque désactivée](#encryption-du-disque-dsactive)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Applications non signées autorisées](#applications-non-signes-autorises)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Mises à jour système manuelles](#mises--jour-systme-manuelles)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Réponse au ping activée](#rponse-au-ping-active)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Ecran protégé désactivé](#ecran-protg-dsactiv)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Pas d'antivirus installé](#pas-dantivirus-install)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Protection d'intégrité système désactivée](#protection-dintgrit-systme-dsactive)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Compte invité activé](#compte-invit-activ)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Utilisateur root activé](#utilisateur-root-activ)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Changement de paramètres système non protégés](#changement-de-paramtres-systme-non-protgs)
	* [Menace](#menace)
	* [Implementation](#implementation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)

# Edamame Helper inactif

## Menace


Le logiciel d'assistance d'Edamame n'est pas en cours d'exécution ou a besoin d'être mis à jour. Il est requis pour une analyse complète du score de sécurité.

**Dimension : system services**
## Implementation


Ligne de commande ( elevation admin ) : ps -ef | grep edamame_helper | grep -v grep > /dev/null || echo nohelper
## Remédiation


Ligne de commande ( elevation user ) : https://edamametechnologies.sharepoint.com/:u:/s/Edamame/EeIiEYDymUtGty6lzLalsq0Bjq2Xkf0SFA5peD7ijrSfww?e=L2hn5R
## Retour en arrière


Ligne de commande ( elevation system ) : /Library/Application\ Support/Edamame/Edamame-Helper/uninstall.sh
# Profils MDM installés

## Menace


Un ou plusieurs profils de gestion des appareils mobiles (MDM) sont installés sur votre ordinateur. Cela signifie que votre ordinateur est, ou peut être, administré à distance par un tiers. S'il s'agit de votre ordinateur personnel, il s'agit d'une grave menace et les profils doivent être supprimés.

**Dimension : system integrity**
## Implementation


Ligne de commande ( elevation system ) : profiles list | grep profileIdentifier
## Remédiation


Ligne de commande ( elevation system ) : profiles remove -all
## Retour en arrière


https://fr.wikipedia.org/wiki/Mobile_device_management
# Administration à distance JAMF installée

## Menace


Votre ordinateur est, ou peut être, administré à distance par un tiers à l'aide du framework JAMF MDM. S'il s'agit de votre ordinateur personnel, il s'agit d'une grave menace et JAMF doit être supprimé.

**Dimension : system integrity**
## Implementation


Ligne de commande ( elevation admin ) : pgrep jamf
## Remédiation


Ligne de commande ( elevation system ) : jamf removeFramework
## Retour en arrière


https://www.jamf.com/fr
# Wake On LAN activé

## Menace


Wake on LAN est une fonctionnalité qui peut réveiller automatiquement votre ordinateur lorsque quelque chose tente de s'y connecter. Ce n'est pas quelque chose dont vous avez besoin dans la plupart des cas et cela peut permettre à un malfrat de se connecter à votre ordinateur à tout moment.

**Dimension : network**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_wake_network_access_disable*
## Implementation


Ligne de commande ( elevation system ) : systemsetup getwakeonnetworkaccess | grep -v Off
## Remédiation


Ligne de commande ( elevation system ) : systemsetup -setwakeonnetworkaccess off
## Retour en arrière


Ligne de commande ( elevation system ) : systemsetup -setwakeonnetworkaccess on
# Mises à jour Appstore manuelles

## Menace


Les applications sont constamment mises à jour pour résoudre les problèmes de sécurité potentiels. Il est dans votre intérêt d'obtenir les mises à jour dès que possible grâce aux mises à jour automatiques.

**Dimension : applications**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_software_update_app_update_enforce*
## Implementation


Ligne de commande ( elevation admin ) : defaults read /Library/Preferences/com.apple.commerce.plist AutoUpdate 2>&1 | grep -v 1
## Remédiation


Ligne de commande ( elevation system ) : defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool true
## Retour en arrière


Ligne de commande ( elevation system ) : defaults write /Library/Preferences/com.apple.commerce.plist AutoUpdate -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallAppUpdates -bool false
# Pare-feu local désactivé

## Menace


Votre pare-feu local est désactivé. C'est bien dans un environnement de confiance mais dangereux si vous vous connectez à des réseaux publics. Vous devriez l'activer par défaut.

**Dimension : network**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_firewall_enable*
## Implementation


Ligne de commande ( elevation admin ) : defaults read /Library/Preferences/com.apple.alf globalstate | grep 0
## Remédiation


Ligne de commande ( elevation system ) : defaults write /Library/Preferences/com.apple.alf globalstate -int 2
## Retour en arrière


Ligne de commande ( elevation system ) : defaults write /Library/Preferences/com.apple.alf globalstate -int 0
# Login automatique activé

## Menace


La connexion automatique peut sembler très pratique mais en fait c'est une menace majeure pour la sécurité : elle permet à n'importe qui d'accéder à vos données sans connaître votre mot de passe.

**Dimension : credentials**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_automatic_login_disable*
## Implementation


Ligne de commande ( elevation user ) : defaults read /Library/Preferences/com.apple.loginwindow | grep autoLoginUser
## Remédiation


Ligne de commande ( elevation system ) : defaults delete /Library/Preferences/com.apple.loginwindow autoLoginUser
## Retour en arrière

# Accès à distance activé

## Menace


L'accès à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.

**Dimension : system integrity**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_ssh_disable*
## Implementation


Ligne de commande ( elevation system ) : systemsetup -getremotelogin | grep On
## Remédiation


Ligne de commande ( elevation fulldisk ) : echo yes | systemsetup -setremotelogin off
## Retour en arrière


Ligne de commande ( elevation fulldisk ) : systemsetup -setremotelogin on
# Bureau à distance activé

## Menace


La connexion au bureau à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.

**Dimension : system integrity**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_remote_management_disable*
## Implementation


Ligne de commande ( elevation admin ) : pgrep ARDAgent
## Remédiation


Ligne de commande ( elevation system ) : /System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -deactivate -configure -access -off
## Retour en arrière


Ligne de commande ( elevation system ) : /System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Resources/kickstart -restart -agent
# Partage de fichiers activé

## Menace


Le partage de fichiers est activé. Bien que cela puisse être intentionnel, nous vous recommandons fortement de le désactiver. Ce n'est pas si facile à configurer et cela peut exposer vos données à des personnes indésirables.

**Dimension : system services**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_smbd_disable*
## Implementation


Ligne de commande ( elevation admin ) : pgrep smbd
## Remédiation


Ligne de commande ( elevation system ) : launchctl unload -w /System/Library/LaunchDaemons/com.apple.smbd.plist
## Retour en arrière


Ligne de commande ( elevation system ) : launchctl load -w /System/Library/LaunchDaemons/com.apple.smbd.plist; defaults write /Library/Preferences/SystemConfiguration/com.apple.smb.server.plist EnabledServices -array disk
# Événements à distance activés

## Menace


Les événements à distance sont activés. Bien que cela puisse être intentionnel, nous vous recommandons fortement de les désactiver. C'est inutile pour la plupart des utilisateurs et cela a été une cible d'attaques dans un passé récent.

**Dimension : system integrity**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_rae_disable*
## Implementation


Ligne de commande ( elevation system ) : launchctl print-disabled system | grep com.apple.AEServer | grep false
## Remédiation


Ligne de commande ( elevation fulldisk ) : systemsetup -setremoteappleevents off
## Retour en arrière


Ligne de commande ( elevation fulldisk ) : systemsetup -setremoteappleevents on
# Clé d'entreprise de récupération de disque

## Menace


Il semble que le disque dur de votre ordinateur ait été crypté par votre employeur. Cela signifie qu'ils pourraient potentiellement le déchiffrer si vous leur rendez l'ordinateur. Vous devriez supprimer cette possibilité.

**Dimension : system integrity**
## Implementation


Ligne de commande ( elevation system ) : fdesetup hasinstitutionalrecoverykey | grep true
## Remédiation


https://derflounder-wordpress-com.translate.goog/2019/07/03/managing-macos-mojaves-filevault-2-with-fdesetup/?_x_tr_sl=auto&_x_tr_tl=fr&_x_tr_hl=en&_x_tr_pto=wapp
## Retour en arrière


https://derflounder-wordpress-com.translate.goog/2019/07/03/managing-macos-mojaves-filevault-2-with-fdesetup/?_x_tr_sl=auto&_x_tr_tl=fr&_x_tr_hl=en&_x_tr_pto=wapp
# Encryption du disque désactivée

## Menace


Votre stockage principal n'est pas crypté. Bien qu'il y ait un petit impact sur les performances en l'activant, nous vous invitons vraiment à le configurer. Sans cela, toute personne accédant physiquement à votre ordinateur peut accéder à vos données.

**Dimension : system services**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_filevault_enforce*
## Implementation


Ligne de commande ( elevation admin ) : fdesetup isactive | grep false
## Remédiation


https://www.youtube.com/watch?v=Ovr9nyIagTY
## Retour en arrière


https://www.youtube.com/watch?v=Ovr9nyIagTY
# Applications non signées autorisées

## Menace


Votre ordinateur a été configuré pour autoriser l'exécution d'applications non signées. C'est inhabituel et dangereux. Vous devriez désactiver cette option.

**Dimension : applications**

*Tags : CIS Benchmark Level 1, macos_security/os_gatekeeper_enable*
## Implementation


Ligne de commande ( elevation admin ) : spctl --status | grep disabled
## Remédiation


Ligne de commande ( elevation system ) : spctl --global-enable
## Retour en arrière


Ligne de commande ( elevation system ) : spctl --global-disable
# Mises à jour système manuelles

## Menace


Les mises à jour du système sont manuelles. Vous devriez vraiment activer les mises à jour automatiques du système pour obtenir les derniers correctifs de sécurité pour votre ordinateur.

**Dimension : system integrity**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_install_macos_updates_enforce, macos_security/sysprefs_software_update_download_enforce*
## Implementation


Ligne de commande ( elevation admin ) : defaults read /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates 2>&1 | grep -v 1
## Remédiation


Ligne de commande ( elevation system ) : defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool true; defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool true; softwareupdate --schedule on
## Retour en arrière


Ligne de commande ( elevation system ) : defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckEnabled -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate CriticalUpdateInstall -bool false; defaults write /Library/Preferences/com.apple.SoftwareUpdate ConfigDataInstall -bool false; softwareupdate --schedule off
# Réponse au ping activée

## Menace


Votre ordinateur répondra si quelque chose essaie de vérifier sa présence. Cela peut être très mauvais et permettre à quiconque de vérifier votre présence sur un réseau et éventuellement d'attaquer votre ordinateur....

**Dimension : network**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_firewall_stealth_mode_enable*
## Implementation


Ligne de commande ( elevation admin ) : /usr/libexec/ApplicationFirewall/socketfilterfw --getstealthmode | grep disabled
## Remédiation


Ligne de commande ( elevation system ) : /usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode on
## Retour en arrière


Ligne de commande ( elevation system ) : /usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode off
# Ecran protégé désactivé

## Menace


Votre ordinateur n'a pas d'économiseur d'écran activé avec un mot de passe. Il le laisse ouvert à l'accès physique par n'importe qui. C'est très dangereux !

**Dimension : credentials**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_screensaver_ask_for_password_delay_enforce*
## Implementation


Ligne de commande ( elevation user ) : sysadminctl -screenLock status 2>&1 | grep off
## Remédiation


https://www.youtube.com/watch?v=C6of13nZTpM
## Retour en arrière


https://www.youtube.com/watch?v=C6of13nZTpM
# Pas d'antivirus installé

## Menace


Vous n'avez pas d'antivirus installé. Nous vous recommandons d'en installer un.

**Dimension : applications**
## Implementation


Ligne de commande ( elevation admin ) : pgrep RTProtectionDaemon >/dev/null || echo noepp
## Remédiation


https://www.malwarebytes.com/
## Retour en arrière


https://support.malwarebytes.com/hc/en-us/articles/360039023473-Uninstall-and-reinstall-Malwarebytes-using-the-Malwarebytes-Support-Tool
# Protection d'intégrité système désactivée

## Menace


La Protection de l'Intégrité du Système est une capacité clé de macOS qui empêche tous logiciels de modifier les fichiers et les composants du système. Dans une certaine mesure, c'est un antivirus "assez bon" pour votre Mac. Le désactiver est... inhabituel et dangereux. Il devrait être activé par défaut sur votre Mac. Ce contenu vous expliquera comment l'activer à nouveau. Soyez courageux... c'est un peu difficile à réaliser !

**Dimension : system integrity**

*Tags : CIS Benchmark Level 1, macos_security/os_sip_enable*
## Implementation


Ligne de commande ( elevation user ) : csrutil status | grep disabled
## Remédiation


https://www.remosoftware.com/info/fr/comment-activer-ou-desactiver-la-protection-de-lintegrite-du-systeme-mac/
## Retour en arrière

# Compte invité activé

## Menace


Le compte invité est activé. C'est généralement bien, mais il n'est pas si facile de limiter l'accès à vos données. Vous devriez le désactiver.

**Dimension : system services**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_guest_account_disable*
## Implementation


Ligne de commande ( elevation user ) : sysadminctl -guestAccount status 2>&1 | grep enabled
## Remédiation


Ligne de commande ( elevation system ) : sysadminctl -guestAccount off
## Retour en arrière


Ligne de commande ( elevation system ) : sysadminctl -guestAccount on
# Utilisateur root activé

## Menace


Un utilisateur système spécial a été configuré sur votre ordinateur. Ceci est inhabituel et doit être désactivé immédiatement.

**Dimension : system integrity**
## Implementation


Ligne de commande ( elevation user ) : dscl . -read /Users/root Password | grep "\*\*"
## Remédiation


https://www.youtube.com/watch?v=Bw05ksrrD4g
## Retour en arrière


https://www.youtube.com/watch?v=Bw05ksrrD4g
# Changement de paramètres système non protégés

## Menace


Les paramètres de votre système informatique peuvent être modifiés par tous les utilisateurs. Vous devriez le restreindre.

**Dimension : system integrity**

*Tags : CIS Benchmark Level 1, macos_security/sysprefs_system_wide_preferences_configure, CCE-91079-4*
## Implementation


Ligne de commande ( elevation user ) : security authorizationdb read system.preferences 2> /dev/null | grep -A1 shared | grep true
## Remédiation


Ligne de commande ( elevation system ) : security authorizationdb read system.preferences > /tmp/system.preferences.plist; /usr/libexec/PlistBuddy -c "Set :shared false" /tmp/system.preferences.plist; security authorizationdb write system.preferences < /tmp/system.preferences.plist
## Retour en arrière


Ligne de commande ( elevation system ) : security authorizationdb read system.preferences > /tmp/system.preferences.plist; /usr/libexec/PlistBuddy -c "Set :shared true" /tmp/system.preferences.plist; security authorizationdb write system.preferences < /tmp/system.preferences.plist