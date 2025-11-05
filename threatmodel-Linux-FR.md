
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
* [Pas de gestionnaire de mots de passe installé](#pas-de-gestionnaire-de-mots-de-passe-install)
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
* [Trafic sortant non vérifié ou non sécurisé](#trafic-sortant-non-vrifi-ou-non-scuris)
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
|Linux 3|Ligne de commande|user|<pre><code>helper_check</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>https://github.com/edamametechnologies/edamame_helper/releases/download</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|system|<pre><code>apt remove edamame-helper</code></pre>|

# Pas d'antivirus activé

## Menace


**Dimension : applications / Sévérité : 4**

*Tags : ISO 27001/2,A.12.2.1-Malware Controls, SOC 2,CC6.8-Malware Protection*

Vous n'avez pas d'antivirus activé (Sentinel One...). Nous vous recommandons d'en activer un.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>sentinel_found=0; forti_found=0; if command -v sentinelctl &gt;/dev/null 2&gt;&amp;1 &amp;&amp; LANG=C sentinelctl version 2&gt;/dev/null &#124; grep -q &quot;Agent version&quot;; then sentinel_found=1; fi; if pgrep -f FortiEDRAvScanner &gt;/dev/null 2&gt;&amp;1; then forti_found=1; fi; if [ $sentinel_found -eq 0 ] &amp;&amp; [ $forti_found -eq 0 ]; then echo &quot;epp_disabled&quot;; fi</code></pre>|

## Remédiation

## Retour en arrière


<pre><code>https://fr.wikipedia.org/wiki/Antivirus</code></pre>
# Pas de gestionnaire de mots de passe installé

## Menace


**Dimension : credentials / Sévérité : 4**

Vous n'avez pas de gestionnaire de mots de passe installé. Nous vous recommandons d'en installer un.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>(command -v pass &#124;&#124; command -v keepassxc &#124;&#124; command -v bw &#124;&#124; command -v lpass &#124;&#124; command -v gopass &#124;&#124; command -v 1password) &gt;/dev/null 2&gt;&amp;1 &#124;&#124; echo &quot;No password manager installed&quot;</code></pre>|

## Remédiation

## Retour en arrière


<pre><code>https://fr.wikipedia.org/wiki/Gestionnaire_de_mots_de_passe</code></pre>
# Cryptage du disque désactivé

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 2,Configure Disk Encryption, ISO 27001/2,A.8.3.1-Media Protection, SOC 2,CC6.7-Data Protection*

Votre disque principal et votre swap ne sont pas cryptés. Activer le cryptage du disque aide à protéger vos données contre tout accès non autorisé.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>apt install virt-what -y &gt; /dev/null 2&gt;&amp;1 &amp;&amp; [ -z &quot;$(virt-what)&quot; ] &amp;&amp; { root_dev=$(findmnt -n -o SOURCE /); swap_dev=$(swapon --show=NAME --noheadings 2&gt;/dev/null &#124; head -n1); root_parent=$(lsblk -n -o NAME,TYPE,MOUNTPOINT -p &#124; grep &quot; $(readlink -f &quot;$root_dev&quot;)$&quot; &#124; cut -d&quot; &quot; -f1); lsblk -n -o NAME,TYPE -p &#124; grep -q &quot;^$root_parent.*crypt$&quot; &#124;&#124; echo &quot;root_encryption_disabled&quot;; if [ -n &quot;$swap_dev&quot; ]; then swap_parent=$(lsblk -n -o NAME,TYPE,MOUNTPOINT -p &#124; grep &quot; $(readlink -f &quot;$swap_dev&quot;)$&quot; &#124; cut -d&quot; &quot; -f1); lsblk -n -o NAME,TYPE -p &#124; grep -q &quot;^$swap_parent.*crypt$&quot; &#124;&#124; echo &quot;swap_encryption_disabled&quot;; fi; }</code></pre>|

## Remédiation

## Retour en arrière

# Adresse e-mail potentiellement compromise

## Menace


**Dimension : credentials / Sévérité : 1**

*Tags : Personal Posture*

Vérifiez si votre adresse e-mail est peut-être apparue récemment dans une fuite de données.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>pwned -i 365</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande||<pre><code>digitalidentity_manager</code></pre>|

## Retour en arrière

# Environement réseau non vérifié ou non sécurisé

## Menace


**Dimension : network / Sévérité : 1**

*Tags : Personal Posture*

Le réseau auquel vous êtes connecté n'est pas connu ou contient des appareils non sécurisés. Si vous êtes autorisé à scanner ce réseau, allez dans l'onglet réseau et vérifiez la présence de périphériques potentiellement dangereux.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>lanscan</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande||<pre><code>network_manager</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande||<pre><code>network_manager</code></pre>|

# Trafic sortant non vérifié ou non sécurisé

## Menace


**Dimension : network / Sévérité : 1**

*Tags : Personal Posture*

Le trafic réseau sortant n'est pas vérifié ou contient du trafic anormal.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>egresscan</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande||<pre><code>session_manager</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande||<pre><code>session_manager</code></pre>|

# Permissions du fichier /etc/passwd

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Verify Password File Permissions*

Le fichier `/etc/passwd` dans les systèmes Unix et Linux contient des informations sur les comptes utilisateurs. Les permissions recommandées pour ce fichier sont `644`. Cela signifie que :
- Le propriétaire (généralement `root`) a les permissions de lecture et d'écriture (6).
- Le groupe et les autres utilisateurs ont les permissions de lecture seule (4).
Cette configuration garantit que seul le superutilisateur peut modifier le fichier, préservant ainsi la sécurité du système. Pendant ce temps, les autres utilisateurs et processus peuvent toujours lire les informations dont ils ont besoin à partir du fichier. Cet équilibre entre fonctionnalité et sécurité est la raison pour laquelle les permissions `644` sont considérées comme une bonne pratique pour le fichier `/etc/passwd`.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>stat /etc/passwd &#124; grep -q &#x27;(0644/-rw-r--r--)&#x27; &#124;&#124; echo bad_permissions</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>chmod 644 /etc/passwd</code></pre>|

## Retour en arrière

# Permissions du fichier /etc/shadow

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Verify Shadow File Permissions*

Le fichier `/etc/shadow` dans les systèmes Unix et Linux stocke les données de mot de passe cryptées pour chaque utilisateur et a des permissions plus strictes que `/etc/passwd`. Cela est dû au fait que `/etc/shadow` contient des données sensibles.
Les permissions recommandées pour le fichier `/etc/shadow` sont `640` :
- `6` (lecture et écriture) pour le propriétaire, qui devrait être l'utilisateur root ou superutilisateur. Cela permet au système de modifier le fichier lorsque les mots de passe sont changés.
- `0` pour le groupe et les autres. Cela signifie qu'aucune permission n'est donnée au groupe ou aux autres, ce qui signifie qu'ils ne peuvent pas lire, écrire ou exécuter le fichier.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>stat /etc/shadow &#124; grep -q &#x27;(0640/-rw-r-----)&#x27; &#124;&#124; echo bad_permissions</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>chmod 640 /etc/shadow</code></pre>|

## Retour en arrière

# Permissions du fichier /etc/fstab

## Menace


**Dimension : system integrity / Sévérité : 5**

Le fichier `/etc/fstab` dans les systèmes Unix et Linux fournit une table des systèmes de fichiers qui doivent être montés automatiquement au démarrage du système. Ce fichier contient des informations importantes telles que les systèmes de fichiers à monter, où les monter et quelles options utiliser.
Compte tenu de son importance, les permissions recommandées pour le fichier `/etc/fstab` sont `644` :
- `6` (lecture et écriture) pour le propriétaire, qui devrait être l'utilisateur root ou superutilisateur. Cela permet au système de modifier le fichier lorsque des systèmes de fichiers sont ajoutés ou supprimés.
- `4` (lecture seule) pour le groupe et les autres. Cela permet aux utilisateurs et aux processus de lire le fichier et de comprendre les systèmes de fichiers du système, mais les empêche d'apporter des modifications potentiellement nuisibles.
Cette configuration garantit que seul l'utilisateur root peut modifier le fichier, protégeant ainsi la configuration du système de fichiers.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>stat /etc/fstab &#124; grep -q &#x27;(0644/-rw-r--r--)&#x27; &#124;&#124; echo bad_permissions</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>chmod 644 /etc/fstab</code></pre>|

## Retour en arrière

# Permissions du fichier /etc/group

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Verify Group File Permissions*

Le fichier `/etc/group` dans les systèmes Unix et Linux stocke les informations ou les données des groupes. Il contient une liste de tous les groupes sur le système, ainsi que les utilisateurs associés à chaque groupe.
Compte tenu de son importance, les permissions recommandées pour le fichier `/etc/group` sont `644` :
- `6` (lecture et écriture) pour le propriétaire, qui devrait être l'utilisateur root ou superutilisateur. Cela permet au système d'ajouter ou de supprimer des groupes ou de modifier l'appartenance à un groupe.
- `4` (lecture seule) pour le groupe et les autres. Cela permet aux utilisateurs et aux processus de lire le fichier et de comprendre l'appartenance aux groupes du système, mais les empêche de faire des modifications non autorisées.
Cette configuration garantit que seul l'utilisateur root peut modifier le fichier, protégeant ainsi la configuration des groupes du système. En même temps, elle permet aux autres utilisateurs et processus de lire le fichier, fournissant l'accès nécessaire aux informations sur les groupes.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>stat /etc/group &#124; grep -q &#x27;(0644/-rw-r--r--)&#x27; &#124;&#124; echo bad_permissions</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>chmod 644 /etc/group</code></pre>|

## Retour en arrière

# Appartenance au groupe de /etc/group

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Verify Group File Ownership*

Le fichier `/etc/group` doit être possédé par le groupe root pour maintenir l'intégrité et la confidentialité des informations du groupe stockées à l'intérieur. Une appartenance au groupe incorrecte pourrait conduire à un accès ou une modification non autorisés de ce fichier sensible, compromettant la sécurité du système.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>ls -l /etc/group &#124; grep -q &quot;root root&quot; &#124;&#124; echo bad_group</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>chown root:root /etc/group</code></pre>|

## Retour en arrière

# Appartenance au groupe de /etc/shadow

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Verify Shadow File Group Ownership*

Le fichier `/etc/shadow` doit être possédé par le groupe root ou un groupe spécifique de sécurité ou système. Ce fichier contient des informations sensibles sur l'utilisateur, telles que des mots de passe cryptés. Une appartenance au groupe incorrecte pourrait conduire à un accès non autorisé ou une manipulation potentielle de ce fichier critique, compromettant la sécurité du système et la confidentialité de l'utilisateur.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>ls -l /etc/shadow &#124; grep -q &quot;root shadow&quot; &#124;&#124; echo bad_group</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>chown root:shadow /etc/shadow</code></pre>|

## Retour en arrière

# Votre OS n'est pas à jour

## Menace


**Dimension : system integrity / Sévérité : 2**

*Tags : CIS Benchmark Level 1,Ensure package manager repositories are configured*

Votre système d'exploitation n'est pas à jour, veuillez procéder à sa mise à niveau afin d'obtenir les derniers correctifs de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>LANG=C apt update -qq &gt; /dev/null 2&gt;&amp;1 &#124;&#124; true &amp;&amp; apt list --upgradeable 2&gt;/dev/null &#124; grep -q &quot;upgradable&quot; &amp;&amp; echo os_outdated</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>apt update -qq &gt; /dev/null 2&gt;&amp;1 &#124;&#124; true &amp;&amp; apt upgrade -y</code></pre>|

## Retour en arrière

# Pare-feu local désactivé

## Menace


**Dimension : network / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Ensure UFW is installed*

Votre pare-feu local est désactivé. C'est bien dans un environnement de confiance mais dangereux si vous vous connectez à des réseaux publics. Vous devriez l'activer par défaut.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>if command -v ufw &gt;/dev/null 2&gt;&amp;1; then output=$(LANG=C ufw status 2&gt;&amp;1); ufw_exit_code=$?; if [ $ufw_exit_code -eq 0 ]; then echo &quot;$output&quot; &#124; grep -qi &quot;Status: active&quot; &#124;&#124; echo firewall_disabled; fi; fi</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>apt install ufw -y &gt; /dev/null 2&gt;&amp;1 &amp;&amp; ufw enable</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>ufw disable</code></pre>|

# Accès à distance activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure SSH Server is configured with appropriate ciphers*

L'accès à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>LANG=C systemctl is-active ssh &#124; grep -q &quot;inactive&quot; &#124;&#124; echo remote_login_enabled</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>systemctl stop ssh &amp;&amp; systemctl disable ssh</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>systemctl enable ssh &amp;&amp; systemctl start ssh</code></pre>|

# Bureau à distance activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure remote administration tools are not installed*

La connexion au bureau à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>LANG=C systemctl is-active xrdp 2&gt;/dev/null &#124; grep -q &quot;inactive&quot; &#124;&#124; echo rdp_enabled</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>systemctl stop xrdp &amp;&amp; systemctl disable xrdp</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>apt install xrdp -y &gt; /dev/null 2&gt;&amp;1 &amp;&amp; systemctl start xrdp &amp;&amp; systemctl enable xrdp</code></pre>|

# Partage de fichiers activé

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure NFS and RPC are not enabled*

Le partage de fichiers est activé. Bien que cela puisse être intentionnel, nous vous recommandons fortement de le désactiver. Ce n'est pas si facile à configurer et cela peut exposer vos données à des personnes indésirables.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>LANG=C systemctl is-active nfs-kernel-server 2&gt;/dev/null &#124; grep -q &quot;inactive&quot; &#124;&#124; echo nfs_enabled; LANG=C systemctl is-active smbd 2&gt;/dev/null &#124; grep -q &quot;inactive&quot; &#124;&#124; echo smb_enabled</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>systemctl stop smbd &amp;&amp; systemctl disable smbd; systemctl stop nfs-kernel-server &amp;&amp; systemctl disable nfs-kernel-server</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|<pre><code>apt install samba -y &gt; /dev/null 2&gt;&amp;1 &amp;&amp; systemctl start smbd &amp;&amp; systemctl enable smbd &amp;&amp; apt install nfs-kernel-server -y &gt; /dev/null 2&gt;&amp;1 &amp;&amp; systemctl start nfs-kernel-server &amp;&amp; systemctl enable nfs-kernel-server</code></pre>|

# Économiseur d'écran nécessite un mot de passe désactivé

## Menace


**Dimension : credentials / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Lock inactive user accounts, ISO 27001/2,A.11.2.8-Unattended User Equipment, SOC 2,CC6.1-Logical Access*

Lorsque l'économiseur d'écran est actif, nous recommandons qu'un mot de passe soit requis pour en sortir. Sinon, n'importe qui pourrait accéder à votre ordinateur pendant votre absence.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>LANG=C gsettings get org.gnome.desktop.screensaver lock-enabled &#124; grep -q &quot;true&quot; &#124;&#124; echo screensaver_lock_disabled</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>gsettings set org.gnome.desktop.screensaver lock-enabled true</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>gsettings set org.gnome.desktop.screensaver lock-enabled false</code></pre>|

# Secure Boot désactivé

## Menace


**Dimension : system services / Sévérité : 5**

*Tags : CIS Benchmark Level 2,Ensure Secure Boot is enabled*

Le Secure Boot est une norme de sécurité développée pour garantir qu'un appareil démarre uniquement avec des logiciels de confiance par le fabricant d'équipements d'origine (OEM). Activer Secure Boot aide à protéger contre les attaques de démarrage.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>LANG=C mokutil --sb-state &#124; grep -q &quot;SecureBoot enabled&quot; &#124;&#124; echo secure_boot_disabled</code></pre>|

## Remédiation

## Retour en arrière

# Politique de mot de passe faible

## Menace


**Dimension : credentials / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Configure Password Policy Requirements*

L'application d'une politique de mot de passe robuste est essentielle pour se protéger contre les accès non autorisés. Assurez-vous que le système dispose d'une politique de mot de passe solide.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>[ ! -f /etc/security/pwquality.conf ] &amp;&amp; echo &quot;weak password_policy: pwquality is not in use&quot; &#124;&#124; ! grep -qvE &#x27;^\s*#&#124;^\s*$&#x27; /etc/security/pwquality.conf &amp;&amp; echo &quot;weak password policy: conf file uses defaults&quot;</code></pre>|

## Remédiation

## Retour en arrière

# Règle métier non respectée

## Menace


**Dimension : applications / Sévérité : 1**

Une ou plusieurs règles métier ne sont pas respectées. Veuillez consulter la sortie de la commande pour plus de détails. Pour activer les règles métier, définissez la variable d'environnement EDAMAME_BUSINESS_RULES_CMD. Voir : https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|<pre><code>business_rules</code></pre>|

## Remédiation


<pre><code>Consultez la documentation des règles métier pour plus de détails.</code></pre>
## Retour en arrière


<pre><code>Consultez la documentation des règles métier pour plus de détails.</code></pre>