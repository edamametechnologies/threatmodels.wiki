
iOS Modèle de Menace (FR)
=========================

Contents
========

* [Profils MDM installés](#profils-mdm-installs)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Ecran protégé désactivé](#ecran-protg-dsactiv)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Votre appareil est jailbreaké](#votre-appareil-est-jailbreak)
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
* [Application pas à jour](#application-pas--jour)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)
* [Votre OS n'est pas à jour](#votre-os-nest-pas--jour)
	* [Menace](#menace)
	* [Implémentation](#implmentation)
	* [Remédiation](#remdiation)
	* [Retour en arrière](#retour-en-arrire)

# Profils MDM installés

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : Personal Posture*

Un ou plusieurs profils de gestion des appareils mobiles (MDM) sont installés sur votre appareil. Cela signifie que votre appareil est, ou peut être, administré à distance par un tiers. S'il s'agit de votre appareil personnel, il s'agit d'une grave menace et les profils doivent être supprimés.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|iOS 15|Ligne de commande|user|<pre><code>mdm_check</code></pre>|

## Remédiation


<pre><code>https://support.apple.com/fr-fr/guide/deployment/depc0aadd3fe/web</code></pre>
## Retour en arrière


<pre><code>https://support.apple.com/fr-fr/guide/deployment/depc0aadd3fe/web</code></pre>
# Ecran protégé désactivé

## Menace


**Dimension : credentials / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Set Auto-Lock to 2 Minutes or Less, ISO 27001/2,A.11.2.8-Unattended User Equipment, SOC 2,CC6.1-Access Control*

Votre appareil n'a pas d'économiseur d'écran activé avec un mot de passe. Il le laisse ouvert à l'accès physique par n'importe qui. C'est très dangereux !
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|iOS 15|Ligne de commande|user|<pre><code>screenlock_check</code></pre>|

## Remédiation


<pre><code>https://support.apple.com/fr-fr/guide/iphone/iph9a2a69136/ios</code></pre>
## Retour en arrière


<pre><code>https://support.apple.com/fr-fr/guide/iphone/iph9a2a69136/ios</code></pre>
# Votre appareil est jailbreaké

## Menace


**Dimension : system integrity / Sévérité : 5**

*Tags : CIS Benchmark Level 1,Ensure device is not jailbroken*

Votre appareil est jailbreaké. Soit vous l'avez fait vous-même, soit un acteur malveillant l'a fait pour accéder à vos données personnel. C'est très dangereux ! Vous devez restaurer votre appareil aux paramètres d'usine.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|iOS 15|Ligne de commande|user|<pre><code>jailbreak_check</code></pre>|

## Remédiation


<pre><code>https://support.apple.com/fr-fr/HT201252</code></pre>
## Retour en arrière


<pre><code>https://support.apple.com/fr-fr/HT201252</code></pre>
# Adresse e-mail potentiellement compromise

## Menace


**Dimension : credentials / Sévérité : 4**

*Tags : Personal Posture*

Vérifiez si votre adresse e-mail est peut-être apparue récemment dans une fuite de données.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|iOS 15|Ligne de commande|user|<pre><code>pwned -i 365</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|iOS 15|Ligne de commande||<pre><code>digitalidentity_manager</code></pre>|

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
|iOS 15|Ligne de commande|user|<pre><code>lanscan</code></pre>|

## Remédiation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|iOS 15|Ligne de commande||<pre><code>network_manager</code></pre>|

## Retour en arrière
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|iOS 15|Ligne de commande||<pre><code>network_manager</code></pre>|

# Application pas à jour

## Menace


**Dimension : applications / Sévérité : 3**

Cette application n'est pas à jour. Les applications sont constamment mises à jour pour résoudre les problèmes de sécurité potentiels. Il est dans votre intérêt d'obtenir les mises à jour dès que possible grâce aux mises à jour automatiques.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|iOS 15|Ligne de commande|user|<pre><code>latestapp_check</code></pre>|

## Remédiation


<pre><code>https://support.apple.com/fr-fr/HT202180</code></pre>
## Retour en arrière


<pre><code>https://support.apple.com/fr-fr/HT202180</code></pre>
# Votre OS n'est pas à jour

## Menace


**Dimension : system integrity / Sévérité : 3**

*Tags : CIS Benchmark Level 1,Keep iOS Auto-Update Enabled*

Votre système d'exploitation n'est pas à jour, veuillez procéder à sa mise à niveau afin d'obtenir les derniers correctifs de sécurité.
## Implémentation
  

|Testé pour|Action|Elevation|Script|
| :--- | :--- | :--- | :--- |
|iOS 15|Ligne de commande|user|<pre><code>latestos_check</code></pre>|

## Remédiation


<pre><code>https://support.apple.com/fr-fr/HT204204</code></pre>
## Retour en arrière


<pre><code>https://support.apple.com/fr-fr/HT204204</code></pre>