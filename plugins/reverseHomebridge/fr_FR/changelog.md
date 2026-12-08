---
layout: default
lang: fr_FR
title: Plugin reverseHomebridge - Changelog
description: Changelog du plugin Homebridge Inversé (reverseHomebridge)
---
Si rien n'est indiqué, il s'agit probablement d'une petite mise à jour d'orthographe ou pour la compatibilité Jeedom V4.x

Changelog
=========

Beta
--------
* Sécurité : le démon n'accepte plus que les demandes de Jeedom, sur la même machine (127.0.0.1) et avec la clé API du plugin. Avant, n'importe quel appareil du réseau pouvait le piloter (commander les accessoires importés, relire ou relancer la recherche des ponts...).
* Si la clé API du plugin est régénérée dans Jeedom, redémarrez le démon (un message l'indique dans le log).

29-11-2026 (beta)
--------
**Première version (beta)**
* Import dans Jeedom des accessoires des plugins pour Homebridge (pont principal, child bridges, accessoires publiés hors du pont), depuis la fenêtre **Importer**. Nécessite le plugin Homebridge à jour.
* Pas de boucle : les équipements de Jeedom et de hkControl présents dans Homebridge ne sont pas proposés, et les équipements importés ne sont pas renvoyés dans Homebridge. Seul le Homebridge de cette box est lu ; caméras non importées.
* Commandes nommées d'après HomeKit dans la langue de Jeedom, avec le nom du service quand deux services ont la même commande ; valeurs possibles traduites.
* Valeurs en temps réel ; valeurs actuelles lues à l'import et au **Rafraîchir** ; caractéristiques sans événement relues toutes les 5 minutes.
* Commande **En Ligne** par accessoire, y compris quand le plugin pour Homebridge ne joint plus l'appareil.
* **Rechercher maintenant** : un accessoire ou un plugin ajouté dans Homebridge apparaît sans relancer le démon (sinon dans les 5 minutes) ; reconnexion automatique après un redémarrage de Homebridge.
* Page **Santé**, bouton **Community** (demande d'aide préremplie).
* Accessoire retiré de Homebridge signalé (*N'est plus dans Homebridge*), jamais supprimé automatiquement.
* Noms trop longs coupés proprement ; nom d'équipement déjà pris (à la casse ou aux accents près) suffixé au lieu d'une erreur « Duplicate entry ».
