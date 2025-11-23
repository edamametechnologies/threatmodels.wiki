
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
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
helper_check
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
https://github.com/edamametechnologies/edamame_helper/releases/download
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|system|
  


**Script**
```sh
printf '%s
' '# Metric: edamame helper disabled' '' 'apt remove edamame_helper' | /bin/bash
```
  

# Pas d'antivirus activé

## Menace


**Dimension : applications / Sévérité : 4**

*Tags : ISO 27001/2,A.12.2.1-Malware Controls, SOC 2,CC6.8-Malware Protection*

Vous n'avez pas d'antivirus activé (Sentinel One...). Nous vous recommandons d'en activer un.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'set -euo pipefail' '' 'service_active() {' '  # systemd or sysvinit' '  if command -v systemctl >/dev/null 2>&1; then' '    systemctl is-active --quiet "$1"' '  elif command -v service >/dev/null 2>&1; then' '    service "$1" status >/dev/null 2>&1' '  else' '    return 1' '  fi' '}' '' 'has_sentinelone() {' '  # SentinelOne (Linux)' '  # CLI path is typically /opt/sentinelone/bin/sentinelctl' '  /opt/sentinelone/bin/sentinelctl version 2>/dev/null | grep -q . && return 0' '  command -v sentinelctl >/dev/null 2>&1 && sentinelctl version 2>/dev/null | grep -q . && return 0' '  return 1' '}' '' 'has_crowdstrike() {' '  # CrowdStrike Falcon on Linux (service: falcon-sensor; CLI: /opt/CrowdStrike/falconctl)' '  service_active "falcon-sensor" && return 0' '  [[ -x /opt/CrowdStrike/falconctl ]] && /opt/CrowdStrike/falconctl -g --version 2>/dev/null | grep -q . && return 0' '  return 1' '}' '' 'has_ms_defender() {' '  # Microsoft Defender for Endpoint (Linux)' '  command -v mdatp >/dev/null 2>&1 || return 1' '  mdatp health --field real_time_protection_enabled 2>/dev/null | grep -qi "true" && return 0' '  # If the health field isn'"'"'t available, consider presence of the binary as a weak signal:' '  mdatp --version >/dev/null 2>&1 && return 0' '  return 1' '}' '' 'has_carbon_black() {' '  # VMware Carbon Black Cloud sensor (RepCLI present under /opt/carbonblack/psc/bin/)' '  [[ -x /opt/carbonblack/psc/bin/repcli ]] && /opt/carbonblack/psc/bin/repcli status >/dev/null 2>&1 && return 0' '  [[ -d /opt/carbonblack/psc/bin ]] && return 0' '  return 1' '}' '' 'has_cortex_xdr() {' '  # Palo Alto Networks Cortex XDR / Traps (cytool at /opt/traps/bin/cytool)' '  [[ -x /opt/traps/bin/cytool ]] && /opt/traps/bin/cytool runtime query >/dev/null 2>&1 && return 0' '  [[ -d /opt/traps/bin ]] && return 0' '  return 1' '}' '' 'has_cisco_secure_endpoint() {' '  # Cisco Secure Endpoint (AMP) CLI' '  [[ -x /opt/cisco/amp/bin/ampcli ]] && /opt/cisco/amp/bin/ampcli status >/dev/null 2>&1 && return 0' '  [[ -x /opt/cisco/amp/ampcli ]] && /opt/cisco/amp/ampcli status >/dev/null 2>&1 && return 0' '  [[ -d /opt/cisco/amp ]] && return 0' '  return 1' '}' '' 'has_sophos() {' '  # Sophos Protection for Linux (SPL) installs under /opt/sophos-spl and runs sophos-spl.service' '  service_active "sophos-spl.service" && return 0' '  [[ -d /opt/sophos-spl ]] && return 0' '  return 1' '}' '' 'has_cylance() {' '  # CylancePROTECT (Linux service: cylancesvc)' '  service_active "cylancesvc" && return 0' '  return 1' '}' '' 'has_eset() {' '  # ESET Endpoint for Linux (daemon: esets_daemon / service: esets.service)' '  pgrep -x esets_daemon >/dev/null 2>&1 && return 0' '  service_active "esets" && return 0' '  return 1' '}' '' 'if ! (' '  has_sentinelone ||      # your original vendor' '  has_crowdstrike   ||' '  has_ms_defender   ||' '  has_carbon_black  ||' '  has_cortex_xdr    ||' '  has_cisco_secure_endpoint ||' '  has_sophos        ||' '  has_cylance       ||' '  has_eset' '); then' '  echo "epp_disabled"' 'fi' | /bin/bash
```
  

## Remédiation

## Retour en arrière


```sh
https://fr.wikipedia.org/wiki/Antivirus
```
# Pas de gestionnaire de mots de passe installé

## Menace


**Dimension : credentials / Sévérité : 4**

Vous n'avez pas de gestionnaire de mots de passe installé. Nous vous recommandons d'en installer un.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'set -euo pipefail' '' 'ensure_home() {' '  if [[ -n "${HOME:-}" && -d "${HOME}" ]]; then' '    return' '  fi' '' '  local user' '  user="$(id -un)"' '' '  if HOME="$(getent passwd "${user}" | cut -d: -f6)"; then' '    if [[ -n "${HOME}" && -d "${HOME}" ]]; then' '      return' '    fi' '  fi' '' '  if HOME="$(eval echo "~${user}")" && [[ -n "${HOME}" && -d "${HOME}" ]]; then' '    return' '  fi' '' '  HOME="/root"' '}' '' 'ensure_home' '' 'found_pm=0' '' '# --- Native CLIs / desktop apps (best-effort) ---' '# Command names cover common Linux PMs (binary/CLI)' 'for bin in \' '  1password op \' '  keepassxc keepassxc-cli \' '  bitwarden bw \' '  enpass \' '  pass gopass \' '  lpass \' '  proton-pass protonpass \' '  keeper; do' '  if command -v "$bin" >/dev/null 2>&1; then' '    found_pm=1; break' '  fi' 'done' '' '# --- Chromium-family browser extensions (Chrome/Chromium/Edge/Brave/Vivaldi) ---' '# Known Chrome Web Store IDs:' '#  1Password  aeblfdkhhhdcdjpifhhbdiojplfjncoa' '#  Bitwarden  nngceckbapebfimnlniiiahkandclblb' '#  LastPass   hdokiejnpimakedhajhdlcegeplioahd' '#  Dashlane   fdjamakpfbbddfjaooikfcpapjohcfmg' '#  Keeper     bfogiafebfohielmmehodmfbbebbbpei' '#  KeePassXC  oboonakemofpalcgghocfoadofidjkkk' '#  Enpass     kmcfomidfpdkfieipokbalgegidffkal' '' 'if [[ $found_pm -eq 0 ]]; then' '  ext_ids=(' '    aeblfdkhhhdcdjpifhhbdiojplfjncoa' '    nngceckbapebfimnlniiiahkandclblb' '    hdokiejnpimakedhajhdlcegeplioahd' '    fdjamakpfbbddfjaooikfcpapjohcfmg' '    bfogiafebfohielmmehodmfbbebbbpei' '    oboonakemofpalcgghocfoadofidjkkk' '    kmcfomidfpdkfieipokbalgegidffkal' '  )' '' '  chromium_bases=(' '    "$HOME/.config/google-chrome"' '    "$HOME/.config/chromium"' '    "$HOME/.config/microsoft-edge"' '    "$HOME/.config/BraveSoftware/Brave-Browser"' '    "$HOME/.config/vivaldi"' '    # Flatpak variants:' '    "$HOME/.var/app/com.google.Chrome/config/google-chrome"' '    "$HOME/.var/app/org.chromium.Chromium/config/chromium"' '    "$HOME/.var/app/com.microsoft.Edge/config/microsoft-edge"' '    "$HOME/.var/app/com.brave.Browser/config/BraveSoftware/Brave-Browser"' '    "$HOME/.var/app/com.vivaldi.Vivaldi/config/vivaldi"' '  )' '' '  for base in "${chromium_bases[@]}"; do' '    [[ -d "$base" ]] || continue' '    # scan all profiles under the browser data root' '    while IFS= read -r -d '"'"''"'"' profile; do' '      [[ -d "$profile/Extensions" ]] || continue' '      for id in "${ext_ids[@]}"; do' '        if [[ -d "$profile/Extensions/$id" ]]; then' '          found_pm=1; break 3' '        fi' '      done' '    done < <(find "$base" -maxdepth 1 -mindepth 1 -type d -print0 2>/dev/null)' '  done' 'fi' '' '# --- Firefox extensions (search extensions.json for well-known names) ---' 'if [[ $found_pm -eq 0 ]]; then' '  ff_root="$HOME/.mozilla/firefox"' '  if [[ -d "$ff_root" ]]; then' '    while IFS= read -r -d '"'"''"'"' ej; do' '      if grep -Eiq '"'"'"name".*"(1Password|Bitwarden|LastPass|Dashlane|Keeper|KeePassXC|Enpass)"'"'"' "$ej"; then' '        found_pm=1; break' '      fi' '    done < <(find "$ff_root" -type f -name '"'"'extensions.json'"'"' -print0 2>/dev/null)' '  fi' 'fi' '' '# --- Result ---' 'if [[ $found_pm -eq 0 ]]; then' '  echo "No password manager installed"' 'fi' | /bin/bash
```
  

## Remédiation

## Retour en arrière


```sh
https://fr.wikipedia.org/wiki/Gestionnaire_de_mots_de_passe
```
# Cryptage du disque désactivé

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 2,Configure Disk Encryption, ISO 27001/2,A.8.3.1-Media Protection, SOC 2,CC6.7-Data Protection*

Votre disque principal et votre swap ne sont pas cryptés. Activer le cryptage du disque aide à protéger vos données contre tout accès non autorisé.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'apt update -qq > /dev/null 2>&1 || true && apt install virt-what -y > /dev/null 2>&1 && [ -z "$(virt-what)" ] && { root_dev=$(findmnt -n -o SOURCE /); swap_dev=$(swapon --show=NAME --noheadings 2>/dev/null | head -n1); root_parent=$(lsblk -n -o NAME,TYPE,MOUNTPOINT -p | grep " $(readlink -f "$root_dev")$" | awk '"'"'{print $1}'"'"'); lsblk -n -o NAME,TYPE -p | grep -q "^$root_parent.*crypt$" || echo "root_encryption_disabled"; if [ -n "$swap_dev" ]; then swap_parent=$(lsblk -n -o NAME,TYPE,MOUNTPOINT -p | grep " $(readlink -f "$swap_dev")$" | awk '"'"'{print $1}'"'"'); lsblk -n -o NAME,TYPE -p | grep -q "^$swap_parent.*crypt$" || echo "swap_encryption_disabled"; fi; }' | /bin/bash
```
  

## Remédiation

## Retour en arrière

# Adresse e-mail potentiellement compromise

## Menace


**Dimension : credentials / Sévérité : 1**

*Tags : Personal Posture*

Vérifiez si votre adresse e-mail est peut-être apparue récemment dans une fuite de données.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
pwned -i 365
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande||
  


**Script**
```sh
digitalidentity_manager
```
  

## Retour en arrière

# Environement réseau non vérifié ou non sécurisé

## Menace


**Dimension : network / Sévérité : 1**

*Tags : Personal Posture*

Le réseau auquel vous êtes connecté n'est pas connu ou contient des appareils non sécurisés. Si vous êtes autorisé à scanner ce réseau, allez dans l'onglet réseau et vérifiez la présence de périphériques potentiellement dangereux.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
lanscan
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande||
  


**Script**
```sh
network_manager
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande||
  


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
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
egresscan
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande||
  


**Script**
```sh
session_manager
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande||
  


**Script**
```sh
session_manager
```
  

# Permissions du fichier /etc/passwd

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Verify Password File Permissions*

Le fichier `/etc/passwd` dans les systèmes Unix et Linux contient des informations sur les comptes utilisateurs. Les permissions recommandées pour ce fichier sont `644`. Cela signifie que :
- Le propriétaire (généralement `root`) a les permissions de lecture et d'écriture (6).
- Le groupe et les autres utilisateurs ont les permissions de lecture seule (4).
Cette configuration garantit que seul le superutilisateur peut modifier le fichier, préservant ainsi la sécurité du système. Pendant ce temps, les autres utilisateurs et processus peuvent toujours lire les informations dont ils ont besoin à partir du fichier. Cet équilibre entre fonctionnalité et sécurité est la raison pour laquelle les permissions `644` sont considérées comme une bonne pratique pour le fichier `/etc/passwd`.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'stat /etc/passwd | grep -q '"'"'(0644/-rw-r--r--)'"'"' ||' 'echo bad_permissions' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'chmod 644 /etc/passwd' | /bin/bash
```
  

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
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'stat /etc/shadow | grep -q '"'"'(0640/-rw-r-----)'"'"' ||' 'echo bad_permissions' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'chmod 640 /etc/shadow' | /bin/bash
```
  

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
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'stat /etc/fstab | grep -q '"'"'(0644/-rw-r--r--)'"'"' ||' 'echo bad_permissions' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'chmod 644 /etc/fstab' | /bin/bash
```
  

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
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'stat /etc/group | grep -q '"'"'(0644/-rw-r--r--)'"'"' ||' 'echo bad_permissions' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'chmod 644 /etc/group' | /bin/bash
```
  

## Retour en arrière

# Appartenance au groupe de /etc/group

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Verify Group File Ownership*

Le fichier `/etc/group` doit être possédé par le groupe root pour maintenir l'intégrité et la confidentialité des informations du groupe stockées à l'intérieur. Une appartenance au groupe incorrecte pourrait conduire à un accès ou une modification non autorisés de ce fichier sensible, compromettant la sécurité du système.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'ls -l /etc/group | grep -q '"'"'root root'"'"' ||' 'echo bad_group' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'chown root:root /etc/group' | /bin/bash
```
  

## Retour en arrière

# Appartenance au groupe de /etc/shadow

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Verify Shadow File Group Ownership*

Le fichier `/etc/shadow` doit être possédé par le groupe root ou un groupe spécifique de sécurité ou système. Ce fichier contient des informations sensibles sur l'utilisateur, telles que des mots de passe cryptés. Une appartenance au groupe incorrecte pourrait conduire à un accès non autorisé ou une manipulation potentielle de ce fichier critique, compromettant la sécurité du système et la confidentialité de l'utilisateur.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'ls -l /etc/shadow | grep -q '"'"'root shadow'"'"' ||' 'echo bad_group' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'chown root:shadow /etc/shadow' | /bin/bash
```
  

## Retour en arrière

# Votre OS n'est pas à jour

## Menace


**Dimension : system integrity / Sévérité : 2**

*Tags : CIS Benchmark Level 1,Ensure package manager repositories are configured*

Votre système d'exploitation n'est pas à jour, veuillez procéder à sa mise à niveau afin d'obtenir les derniers correctifs de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'LANG=C apt update -qq > /dev/null 2>&1 ||' 'true &&' 'apt list --upgradeable 2>/dev/null | grep -q '"'"'upgradable'"'"' &&' 'echo os_outdated' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'apt update -qq > /dev/null 2>&1 ||' 'true &&' 'apt upgrade -y' | /bin/bash
```
  

## Retour en arrière

# Pare-feu local désactivé

## Menace


**Dimension : network / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Ensure UFW is installed*

Votre pare-feu local est désactivé. C'est bien dans un environnement de confiance mais dangereux si vous vous connectez à des réseaux publics. Vous devriez l'activer par défaut.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'LANG=C ufw status | grep -qi '"'"'Status: active'"'"' ||' 'echo firewall_disabled' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'apt update -qq > /dev/null 2>&1 ||' 'true &&' 'apt install ufw -y > /dev/null 2>&1 &&' 'ufw enable' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
ufw disable
```
  

# Accès à distance activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure SSH Server is configured with appropriate ciphers*

L'accès à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'LANG=C systemctl is-active ssh | grep -q '"'"'inactive'"'"' ||' 'echo remote_login_enabled' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'systemctl stop ssh &&' 'systemctl disable ssh' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'systemctl enable ssh &&' 'systemctl start ssh' | /bin/bash
```
  

# Bureau à distance activé

## Menace


**Dimension : system integrity / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure remote administration tools are not installed*

La connexion au bureau à distance est activée. Ce n'est pas nécessaire sauf si vous êtes un professionnel de l'informatique. Ceci est inhabituel et dangereux pour la plupart des utilisateurs.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'LANG=C systemctl is-active xrdp 2>/dev/null | grep -q '"'"'inactive'"'"' ||' 'echo rdp_enabled' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'systemctl stop xrdp &&' 'systemctl disable xrdp' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'apt update -qq > /dev/null 2>&1 ||' 'true &&' 'apt install xrdp -y > /dev/null 2>&1 &&' 'systemctl start xrdp &&' 'systemctl enable xrdp' | /bin/bash
```
  

# Partage de fichiers activé

## Menace


**Dimension : system services / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Ensure NFS and RPC are not enabled*

Le partage de fichiers est activé. Bien que cela puisse être intentionnel, nous vous recommandons fortement de le désactiver. Ce n'est pas si facile à configurer et cela peut exposer vos données à des personnes indésirables.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'LANG=C systemctl is-active nfs-kernel-server 2>/dev/null | grep -q '"'"'inactive'"'"' ||' 'echo nfs_enabled;' 'LANG=C systemctl is-active smbd 2>/dev/null | grep -q '"'"'inactive'"'"' ||' 'echo smb_enabled' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'systemctl stop smbd &&' 'systemctl disable smbd;' 'systemctl stop nfs-kernel-server &&' 'systemctl disable nfs-kernel-server' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|admin|
  


**Script**
```sh
printf '%s
' 'apt update -qq > /dev/null 2>&1 ||' 'true &&' 'apt install samba -y > /dev/null 2>&1 &&' 'systemctl start smbd &&' 'systemctl enable smbd &&' 'apt install nfs-kernel-server -y > /dev/null 2>&1 &&' 'systemctl start nfs-kernel-server &&' 'systemctl enable nfs-kernel-server' | /bin/bash
```
  

# Économiseur d'écran nécessite un mot de passe désactivé

## Menace


**Dimension : credentials / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Lock inactive user accounts, ISO 27001/2,A.11.2.8-Unattended User Equipment, SOC 2,CC6.1-Logical Access*

Lorsque l'économiseur d'écran est actif, nous recommandons qu'un mot de passe soit requis pour en sortir. Sinon, n'importe qui pourrait accéder à votre ordinateur pendant votre absence.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'LANG=C gsettings get org.gnome.desktop.screensaver lock-enabled | grep -q '"'"'true'"'"' ||' 'echo screensaver_lock_disabled' | /bin/bash
```
  

## Remédiation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'gsettings set org.gnome.desktop.screensaver lock-enabled true' | /bin/bash
```
  

## Retour en arrière
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' 'gsettings set org.gnome.desktop.screensaver lock-enabled false' | /bin/bash
```
  

# Secure Boot désactivé

## Menace


**Dimension : system services / Sévérité : 5**

*Tags : CIS Benchmark Level 2,Ensure Secure Boot is enabled*

Le Secure Boot est une norme de sécurité développée pour garantir qu'un appareil démarre uniquement avec des logiciels de confiance par le fabricant d'équipements d'origine (OEM). Activer Secure Boot aide à protéger contre les attaques de démarrage.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' ' and reports the finding using the commands below.' '' 'LANG=C mokutil --sb-state | grep -q '"'"'SecureBoot enabled'"'"' ||' 'echo secure_boot_disabled' | /bin/bash
```
  

## Remédiation

## Retour en arrière

# Politique de mot de passe faible

## Menace


**Dimension : credentials / Sévérité : 4**

*Tags : CIS Benchmark Level 1,Configure Password Policy Requirements*

L'application d'une politique de mot de passe robuste est essentielle pour se protéger contre les accès non autorisés. Assurez-vous que le système dispose d'une politique de mot de passe solide.
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
printf '%s
' '[ ! -f /etc/security/pwquality.conf ] &&' 'echo '"'"'weak password_policy: pwquality is not in use'"'"' ||' '! grep -qvE '"'"'^\s*#|^\s*$'"'"' /etc/security/pwquality.conf &&' 'echo '"'"'weak password policy: conf file uses defaults'"'"'' | /bin/bash
```
  

## Remédiation

## Retour en arrière

# Règle métier non respectée

## Menace


**Dimension : applications / Sévérité : 1**

Une ou plusieurs règles métier ne sont pas respectées. Veuillez consulter la sortie de la commande pour plus de détails. Pour activer les règles métier, définissez la variable d'environnement EDAMAME_BUSINESS_RULES_CMD. Voir : https://github.com/edamametechnologies/edamame_posture_cli?tab=readme-ov-file#business-rules
## Implémentation
  

|Testé pour|Action|Elevation|
| :--- | :--- | :--- |
|Linux 3|Ligne de commande|user|
  


**Script**
```sh
business_rules
```
  

## Remédiation


```sh
Consultez la documentation des règles métier pour plus de détails.
```
## Retour en arrière


```sh
Consultez la documentation des règles métier pour plus de détails.
```