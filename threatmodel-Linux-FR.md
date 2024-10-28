
Linux Modèle de Menace (FR)
===========================

Contents
========

* [EDAMAME Helper inactif](#edamame-helper-inactif)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Pas d'antivirus activé](#pas-dantivirus-activ)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Dossier privé désactivé](#dossier-priv-dsactiv)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Cryptage du disque désactivé](#cryptage-du-disque-dsactiv)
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
* [Permissions du fichier /etc/passwd](#permissions-du-fichier-etcpasswd)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Permissions du fichier /etc/shadow](#permissions-du-fichier-etcshadow)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Permissions du fichier /etc/fstab](#permissions-du-fichier-etcfstab)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Permissions du fichier /etc/group](#permissions-du-fichier-etcgroup)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Appartenance au groupe de /etc/group](#appartenance-au-groupe-de-etcgroup)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Appartenance au groupe de /etc/shadow](#appartenance-au-groupe-de-etcshadow)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Votre OS n'est pas à jour](#votre-os-nest-pas--jour)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Pare-feu local désactivé](#pare-feu-local-dsactiv)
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
* [Économiseur d'écran nécessite un mot de passe désactivé](#conomiseur-dcran-ncessite-un-mot-de-passe-dsactiv)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Secure Boot désactivé](#secure-boot-dsactiv)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Politique de mot de passe faible](#politique-de-mot-de-passe-faible)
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
|Linux 5|Ligne de commande|user|```helper_check```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```https://github.com/edamametechnologies/edamame_helper/releases/download```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo apt remove edamame_helper```|

# Pas d'antivirus activé

## Menace


**Dimension : applications / Sévérité : 4**

*Tags : ISO 27001/2,Malware Protection, PCI-DSS,Requirement-5, SOC 2,CC-Malware Protection*

Vous n'avez pas d'antivirus activé (Sentinel One...). Nous vous recommandons d'en activer un.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sentinelctl version 2>/dev/null \| grep -q 'Agent version' \|\| echo epp_disabled```|

## Remédiation


```https://doc.ubuntu-fr.org/antivirus```
## Retour en arrière


```https://doc.ubuntu-fr.org/antivirus```
# Dossier privé désactivé

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 1,ubuntu_security/home_encryption_enforce, ISO 27001/2,Information Security Incident Management, PCI-DSS,Requirement-3.4, SOC 2,CC-Data Protection*

Le dossier privé de votre dossier personnel n'est pas crypté. Activer le cryptage du dossier personnel aide à protéger vos données personnelles contre tout accès non autorisé.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Ubuntu 20|Ligne de commande|user|```ecryptfs-setup-private 2>&1 \| grep -q 'wrapped-passphrase file already exists' \|\| echo encryption_inactive```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Ubuntu 20|Ligne de commande||```https://help.ubuntu.com/community/EncryptedHome```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Ubuntu 20|Ligne de commande||```https://help.ubuntu.com/community/EncryptedHome```|

# Cryptage du disque désactivé

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 1,ubuntu_security/disk_encryption_enforce, ISO 27001/2,Information Security Incident Management, PCI-DSS,Requirement-3.4, SOC 2,CC-Data Protection*

Votre disque principal et votre swap ne sont pas crypté. Activer le cryptage du disque aide à protéger vos données contre tout accès non autorisé.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Ubuntu 20|Ligne de commande|admin|```sudo apt install virt-what -y > /dev/null 2>&1 && output=$(sudo virt-what) && [ -z "$output" ] && { lsblk -o MOUNTPOINT,FSTYPE \| grep "/ " \| grep -q 'crypt' \|\| echo encryption_disabled; lsblk -o MOUNTPOINT,FSTYPE \| grep '/swap' \| grep -q 'crypt' \|\| echo encryption_disabled; }```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Ubuntu 20|Ligne de commande||```https://help.ubuntu.com/community/FullDiskEncryptionHowto```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Ubuntu 20|Ligne de commande||```https://help.ubuntu.com/community/FullDiskEncryptionHowto```|

# Adresse e-mail potentiellement compromise

## Menace


**Dimension : credentials / Sévérité : 1**

*Tags : ISO 27001/2,Information Security Incident Management, PCI-DSS,Requirement-12.10, SOC 2,CC-Incident Response, Personal Posture*

Vérifiez si votre adresse e-mail est peut-être apparue récemment dans une fuite de données.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```pwned -i 365```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande||```digitalidentity_manager```|

## Retour en arrière


```https://www.futura-sciences.com/tech/actualites/internet-voici-savoir-si-vos-donnees-personnelles-internet-ont-ete-piratees-103095/```
# Environement réseau non vérifié ou non sécurisé

## Menace


**Dimension : network / Sévérité : 1**

*Tags : ISO 27001/2,Information Security Incident Management, PCI-DSS,Requirement-12.10, SOC 2,CC-Incident Response, Personal Posture*

Le réseau auquel vous êtes connecté n'est pas connu ou contient des appareils non sécurisés. Si vous êtes autorisé à scanner ce réseau, allez dans l'onglet réseau et vérifiez la présence de périphériques potentiellement dangereux.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```lanscan```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande||```network_manager```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande||```network_manager```|

# Permissions du fichier /etc/passwd

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,File Permissions, ISO 27001/2,Communications Security, PCI-DSS,Requirement-1, SOC 2,CC-System Operations*

Le fichier `/etc/passwd` dans les systèmes Unix et Linux contient des informations sur les comptes utilisateurs. Les permissions recommandées pour ce fichier sont `644`. Cela signifie que :
- Le propriétaire (généralement `root`) a les permissions de lecture et d'écriture (6).
- Le groupe et les autres utilisateurs ont les permissions de lecture seule (4).
Cette configuration garantit que seul le superutilisateur peut modifier le fichier, préservant ainsi la sécurité du système. Pendant ce temps, les autres utilisateurs et processus peuvent toujours lire les informations dont ils ont besoin à partir du fichier. Cet équilibre entre fonctionnalité et sécurité est la raison pour laquelle les permissions `644` sont considérées comme une bonne pratique pour le fichier `/etc/passwd`.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```stat /etc/passwd \| grep '(0644/-rw-r--r--)' \| grep -v grep > /dev/null \|\| echo bad_permissions```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo chmod 644 /etc/passwd```|

## Retour en arrière

# Permissions du fichier /etc/shadow

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,File Permissions, ISO 27001/2,Access Control, PCI-DSS,Requirement-7, SOC 2,CC-System Operations*

Le fichier `/etc/shadow` dans les systèmes Unix et Linux stocke les données de mot de passe cryptées pour chaque utilisateur et a des permissions plus strictes que `/etc/passwd`. Cela est dû au fait que `/etc/shadow` contient des données sensibles.
Les permissions recommandées pour le fichier `/etc/shadow` sont `600` :
- `6` (lecture et écriture) pour le propriétaire, qui devrait être l'utilisateur root ou superutilisateur. Cela permet au système de modifier le fichier lorsque les mots de passe sont changés.
- `0` pour le groupe et les autres. Cela signifie qu'aucune permission n'est donnée au groupe ou aux autres, ce qui signifie qu'ils ne peuvent pas lire, écrire ou exécuter le fichier.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```stat /etc/shadow \| grep '(0600/-rw-------)' \| grep -v grep > /dev/null \|\| echo bad_permissions```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo chmod 600 /etc/shadow```|

## Retour en arrière

# Permissions du fichier /etc/fstab

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Filesystem Configuration, ISO 27001/2,System Acquisition, Development and Maintenance, PCI-DSS,Requirement-2, SOC 2,CC-Configuration Management*

Le fichier `/etc/fstab` dans les systèmes Unix et Linux fournit une table des systèmes de fichiers qui doivent être montés automatiquement au démarrage du système. Ce fichier contient des informations importantes telles que les systèmes de fichiers à monter, où les monter et quelles options utiliser.
Compte tenu de son importance, les permissions recommandées pour le fichier `/etc/fstab` sont `644` :
- `6` (lecture et écriture) pour le propriétaire, qui devrait être l'utilisateur root ou superutilisateur. Cela permet au système de modifier le fichier lorsque des systèmes de fichiers sont ajoutés ou supprimés.
- `4` (lecture seule) pour le groupe et les autres. Cela permet aux utilisateurs et aux processus de lire le fichier et de comprendre les systèmes de fichiers du système, mais les empêche d'apporter des modifications potentiellement nuisibles.
Cette configuration garantit que seul l'utilisateur root peut modifier le fichier, protégeant ainsi la configuration du système de fichiers du système. En même temps, elle permet aux autres utilisateurs et processus de lire le fichier, fournissant l'accès nécessaire aux informations sur le système de fichiers.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```stat /etc/fstab \| grep '(0644/-rw-r--r--)' \| grep -v grep > /dev/null \|\| echo bad_permissions```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo chmod 644 /etc/fstab```|

## Retour en arrière

# Permissions du fichier /etc/group

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,User and Group Settings, ISO 27001/2,Access Control, PCI-DSS,Requirement-7, SOC 2,CC-Access Control*

Le fichier `/etc/group` dans les systèmes Unix et Linux stocke les informations ou les données des groupes. Il contient une liste de tous les groupes sur le système, ainsi que les utilisateurs associés à chaque groupe.
Compte tenu de son importance, les permissions recommandées pour le fichier `/etc/group` sont `644` :
- `6` (lecture et écriture) pour le propriétaire, qui devrait être l'utilisateur root ou superutilisateur. Cela permet au système d'ajouter ou de supprimer des groupes ou de modifier l'appartenance à un groupe.
- `4` (lecture seule) pour le groupe et les autres. Cela permet aux utilisateurs et aux processus de lire le fichier et de comprendre l'appartenance aux groupes du système, mais les empêche de faire des modifications non autorisées.
Cette configuration garantit que seul l'utilisateur root peut modifier le fichier, protégeant ainsi la configuration des groupes du système. En même temps, elle permet aux autres utilisateurs et processus de lire le fichier, fournissant l'accès nécessaire aux informations sur les groupes.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```stat /etc/group \| grep '(0644/-rw-r--r--)' \| grep -v grep > /dev/null \|\| echo bad_permissions```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo chmod 644 /etc/group```|

## Retour en arrière

# Appartenance au groupe de /etc/group

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,File Ownership and Permissions, ISO 27001/2,Information Security Policies, PCI-DSS,Requirement-2, SOC 2,CC-System Operations*

Le fichier `/etc/group` doit être possédé par le groupe root pour maintenir l'intégrité et la confidentialité des informations du groupe stockées à l'intérieur. Une appartenance au groupe incorrecte pourrait conduire à un accès ou une modification non autorisés de ce fichier sensible, compromettant la sécurité du système.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```ls -l /etc/group \| grep 'root root' \| grep -v grep > /dev/null \|\| echo bad_group```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo chown root:root /etc/group```|

## Retour en arrière

# Appartenance au groupe de /etc/shadow

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,File Ownership and Permissions, ISO 27001/2,Access Control, PCI-DSS,Requirement-7, SOC 2,CC-System Operations*

Le fichier `/etc/shadow` doit être possédé par le groupe root ou un groupe spécifique de sécurité ou système. Ce fichier contient des informations sensibles sur l'utilisateur, telles que des mots de passe cryptés. Une appartenance au groupe incorrecte pourrait conduire à un accès non autorisé ou une manipulation potentielle de ce fichier critique, compromettant la sécurité du système et la confidentialité de l'utilisateur.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```ls -l /etc/shadow \| grep 'root shadow' \| grep -v grep > /dev/null \|\| echo bad_group```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo chown root:shadow /etc/shadow```|

## Retour en arrière

# Votre OS n'est pas à jour

## Menace


**Dimension : system integrity / Sévérité : 2**

*Tags : ISO 27001/2,System Acquisition, Development and Maintenance, PCI-DSS,Requirement-6.2, SOC 2,CC-System Maintenance*

Votre système d'exploitation n'est pas à jour, veuillez procéder à sa mise à niveau afin d'obtenir les derniers correctifs de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo apt list --upgradeable 2>/dev/null \| grep 'upgradable'```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo apt update && sudo apt upgrade -y```|

## Retour en arrière

# Pare-feu local désactivé

## Menace


**Dimension : network / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Firewall Configuration, ISO 27001/2,Network Security, PCI-DSS,Requirement-1, SOC 2,CC-Network Security*

Votre pare-feu local est désactivé. C'est bien dans un environnement de confiance mais dangereux si vous vous connectez à des réseaux publics. Vous devriez l'activer par défaut.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo ufw status \| grep -q 'Status: active' \|\| echo firewall_disabled```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo apt install ufw -y > /dev/null 2>&1 && sudo ufw enable```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo ufw disable```|

# Accès à distance activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,linux_security/sysprefs_ssh_disable, ISO 27001/2,Access Control, PCI-DSS,Requirement-8, SOC 2,CC-System Integrity*

L'accès à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```systemctl is-active ssh \| grep -q 'inactive' \|\| echo remote_login_enabled```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo systemctl stop ssh && sudo systemctl disable ssh```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo systemctl enable ssh && sudo systemctl start ssh```|

# Bureau à distance activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,linux_security/sysprefs_remote_management_disable, ISO 27001/2,Access Control, PCI-DSS,Requirement-8, SOC 2,CC-System Integrity*

La connexion au bureau à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```systemctl is-active xrdp 2>/dev/null \| grep -q 'inactive' \|\| echo rdp_enabled```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo systemctl stop xrdp && sudo systemctl disable xrdp```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo apt install xrdp -y > /dev/null 2>&1 && sudo systemctl start xrdp && sudo systemctl enable xrdp```|

# Partage de fichiers activé

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 1,linux_security/sysprefs_smbd_disable, ISO 27001/2,Information Security Policies, PCI-DSS,Requirement-9, SOC 2,CC-System Services*

Le partage de fichiers est activé. Bien que cela puisse être intentionnel, nous vous recommandons fortement de le désactiver. Ce n'est pas si facile à configurer et cela peut exposer vos données à des personnes indésirables.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```systemctl is-active nfs-kernel-server 2>/dev/null \| grep -q 'inactive' \|\| echo nfs_enabled;  systemctl is-active smbd 2>/dev/null \| grep -q 'inactive' \|\| echo smb_enabled```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo systemctl stop smbd && sudo systemctl disable smbd; sudo systemctl stop nfs-kernel-server && sudo systemctl disable nfs-kernel-server```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|admin|```sudo apt install samba -y > /dev/null 2>&1 && sudo systemctl start smbd && sudo systemctl enable smbd; sudo apt install nfs-kernel-server -y > /dev/null 2>&1 && sudo systemctl start nfs-kernel-server && sudo systemctl enable nfs-kernel-server```|

# Économiseur d'écran nécessite un mot de passe désactivé

## Menace


**Dimension : credentials / Sévérité : 3**

*Tags : CIS Benchmark Level 1,linux_security/sysprefs_screensaver_password_enable, ISO 27001/2,Access Control, PCI-DSS,Requirement-8, SOC 2,CC-Logical Access*

Lorsque l'économiseur d'écran est actif, nous recommandons qu'un mot de passe soit requis pour en sortir. Sinon, n'importe qui pourrait accéder à votre ordinateur pendant votre absence.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```gsettings get org.gnome.desktop.screensaver lock-enabled```|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```gsettings set org.gnome.desktop.screensaver lock-enabled true```|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```gsettings set org.gnome.desktop.screensaver lock-enabled false```|

# Secure Boot désactivé

## Menace


**Dimension : system services / Sévérité : 5**

*Tags : CIS Benchmark Level 1,linux_security/secure_boot_enable, ISO 27001/2,System and Information Integrity, PCI-DSS,Requirement-10, SOC 2,CC-System Operations*

Le Secure Boot est une norme de sécurité développée pour garantir qu'un appareil démarre uniquement avec des logiciels de confiance par le fabricant d'équipements d'origine (OEM). Activer Secure Boot aide à protéger contre les attaques de démarrage.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```mokutil --sb-state \| grep 'SecureBoot enabled' \|\| echo secure_boot_disabled```|

## Remédiation


```https://wiki.debian.org/SecureBoot```
## Retour en arrière


```https://wiki.debian.org/SecureBoot```
# Politique de mot de passe faible

## Menace


**Dimension : credentials / Sévérité : 4**

*Tags : CIS Benchmark Level 1,linux_security/password_policy, ISO 27001/2,Access Control, PCI-DSS,Requirement-8, SOC 2,CC-Access Control*

L'application d'une politique de mot de passe robuste est essentielle pour se protéger contre les accès non autorisés. Assurez-vous que le système dispose d'une politique de mot de passe solide.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 5|Ligne de commande|user|```[ -f /etc/security/pwquality.conf ] && grep -E 'minlen\|dcredit\|ucredit\|ocredit\|lcredit' /etc/security/pwquality.conf \|\| echo weak_password_policy```|

## Remédiation


```https://manpages.ubuntu.com/manpages/oracular/en/man3/pwquality.3.html```
## Retour en arrière


```https://manpages.ubuntu.com/manpages/oracular/en/man3/pwquality.3.html```