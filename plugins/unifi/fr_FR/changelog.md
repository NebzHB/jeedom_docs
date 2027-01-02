---
layout: default
lang: fr_FR
title: Plugin UniFi - Changelog
description: Changelog du plugin UniFi
---
Si rien n'est indiqué, il s'agit probablement d'une petite mise à jour d'orthographe, de librairie ou pour la compatibilité Jeedom V4.x

# Changelog

## 02-01-2027

* **Coupures du contrôleur** : correction des déconnexions fréquentes (plusieurs par heure) constatées sur les consoles UniFi OS. **Les dépendances du plugin doivent être réinstallées** : Jeedom le signale après la mise à jour. S'il reste une coupure, son code est maintenant indiqué dans le log du démon.
* **Moins de charge sur Jeedom** : le démon n'envoie plus que les mises à jour des clients activés dans Jeedom (auparavant tous les clients du réseau, ignorés ensuite par le plugin). Il ignore aussi des valeurs que le plugin n'utilise pas et qui changent sans arrêt (compteur `wan_usage_bytes` des dernières versions d'UniFi, adresses IPv6 des clients Wi-Fi et filaires). Les évènements du site restent envoyés pour tous les clients.
* **Automatisations du Site** : l'évènement « Client Activé dans Jeedom : Mis à jour » ne se déclenche plus que pour les clients activés dans Jeedom, comme son nom l'indique (il se déclenchait pour tous). Si une automatisation vise un client désactivé ou absent de Jeedom, utilisez « Client : Mis à jour (! CHARGE !) ».
* **Image des clients** : les icônes téléchargées disparaissaient à chaque mise à jour du plugin (le core Jeedom efface les fichiers ajoutés depuis plus de 7 jours). Elles sont maintenant rangées à part et déplacées à la mise à jour ; celles déjà effacées sont retéléchargées au scan suivant, même pour un client qui n'est pas connecté.
* **Clients Thread** : nouvelle partie **Mes Clients Thread** pour les appareils Matter sur Thread (capteurs, prises...), qui n'ont pas d'adresse MAC et n'apparaissaient pas dans les Clients. Ils ont un widget : disponibilité, batterie (aussi dans la page Batteries de Jeedom), signal, routeur de bordure et parent. Il faut UniFi Network 11 sur une Cloud Gateway.
* **Présence des clients** : nouveau réglage **Délai avant absence (min)** sur un client. Avec un délai, il ne passe Absent que s'il n'est pas revenu au bout de ce temps, ce qui évite les fausses absences des téléphones qui coupent leur Wi-Fi en veille. 0 par défaut : rien ne change si vous ne le réglez pas.

## 28-12-2026

* **Sécurité** : le démon n'accepte plus que les demandes de Jeedom, depuis la même machine (127.0.0.1) et avec la clé API du plugin. La clé API était déjà exigée depuis la version du 04-12-2026 ; le démon n'est maintenant plus du tout joignable depuis le réseau. 
* Si la clé API du plugin est régénérée dans Jeedom, redémarrez le démon (un message l'indique dans le log).
* Augmentation de la priorité du démon

## 04-12-2026

**Nécessite Debian 12 (Bookworm) minimum** et Jeedom 4.6 minimum.

* **Widgets** : chaque équipement a maintenant son widget sur le dashboard et en mobile, différent selon son type (site, client, WLAN, point d'accès, switch, passerelle), avec les valeurs mises à jour en direct. Voir la [documentation](index#widgets).
  * Switchs et passerelles : une case par port (connecté, libre, désactivé, PoE), un clic sur un port affiche son détail et ses actions (PoE, PowerCycle).
  * Les commandes visibles qui ne sont pas dans le widget se consultent par l'icône liste en bas à droite du widget (**Autres valeurs**).
  * Un clic sur une valeur historisée (y compris un état comme Présent ou Connecté, et dans les popups) ouvre son historique, aussi en mobile.
  * Une confirmation est demandée avant de redémarrer, mettre à jour, couper le PoE, faire un PowerCycle, désactiver un WLAN, bloquer ou reconnecter un client. En mobile, elle s'affiche dans une petite carte sous le bouton (Annuler / Confirmer), car la fenêtre de confirmation de Jeedom n'y apparaissait pas.
  * Pour revenir à l'affichage standard de Jeedom : décochez **Template de widget** dans la configuration avancée de l'équipement.
  * La hauteur du widget suit son contenu (option **Hauteur du widget : Fixe** sur l'équipement pour garder celle du mode édition). La largeur réglée pour l'ancien affichage est conservée : redimensionnez une fois si besoin.
* **Confirmation des actions** : les actions qui coupent quelque chose (redémarrer, mettre à jour, couper le PoE, PowerCycle, désactiver un WLAN, bloquer ou reconnecter un client) ont maintenant la case **Confirmer l'action** de Jeedom cochée, y compris sur les équipements existants (une seule fois, à la mise à jour du plugin). La confirmation est donc aussi demandée avec l'affichage standard de Jeedom. Vous pouvez décocher ou cocher cette case commande par commande : le widget suit ce réglage, avec sa question propre à chaque action.
* **Image des clients** : chaque client prend l'icône qu'il a dans le contrôleur : image personnalisée envoyée dans UniFi, icône choisie dans UniFi, ou à défaut celle détectée par UniFi. Elle est reprise lors d'un scan, y compris celui de chaque nuit : après avoir changé une icône dans UniFi, relancez un scan des Clients. Accès internet nécessaire, sinon l'image générique est gardée.
* **IP fixe des Clients** : l'adresse réservée dans UniFi est reprise à chaque scan et affichée sur la page de l'équipement, dans son widget et dans la fenêtre Santé.
* **Présence des Clients plus fiable** : à chaque relevé régulier, le plugin vérifie la liste des clients connectés au contrôleur et corrige la présence si un évènement de connexion ou de déconnexion a été perdu (démon arrêté, connexion au contrôleur coupée...).
* **Téléphones** : une nouvelle question dans la FAQ explique comment éviter que la présence d'un téléphone ne fonctionne plus à cause de son adresse Wi-Fi privée.
* **Clients ignorés** : le bouton de la configuration ouvre maintenant la liste des clients ignorés (MAC, nom, IP en indiquant si elle est fixe, dernière connexion, quand le contrôleur les connaît encore). Vous pouvez ne plus en ignorer un, plusieurs ou tous, au lieu de tout réinitialiser.
* **Site renommable** : le nom du site n'est repris du contrôleur qu'à sa création. Vous pouvez ensuite le renommer dans Jeedom, un scan ne l'écrase plus (utile quand il s'appelle « Default » et qu'un site seul ne se renomme pas dans UniFi).
* **Sécurité** : le démon refuse maintenant toute demande qui ne vient pas de Jeedom (clé API du plugin demandée à chaque fois). Avant, un autre appareil du réseau local qui trouvait son port pouvait piloter le réseau UniFi par le démon. Merci à mortyre de l'avoir signalé ! Si vous régénérez la clé API du plugin dans Jeedom, redémarrez le démon (un message le rappelle dans le log).
* **Noms en double** : deux équipements dont les noms ne diffèrent que par les accents ou les majuscules (« Clim veranda » et « Clim Véranda ») sont maintenant vus comme un doublon, comme le fait la base de Jeedom. Le scan ne s'arrête plus sur une erreur « Duplicate entry ».
* **Divers** : mise à jour de la librairie axios du démon.

## 10-11-2026

**Nécessite Jeedom 4.6 minimum.**

* **Compatibilité UniFi Network 11** :
  * Les équipements WLAN sont automatiquement migrés vers les nouveaux identifiants du contrôleur (dans le log : « WLAN migré vers son nouvel identifiant »). Sans cela, leur état n'était plus mis à jour et Activer/Désactiver ne fonctionnait plus. L'historique et les scénarios ne sont pas touchés.
  * L'info « mise à jour du contrôleur disponible » fonctionne à nouveau.
  * Les réglages du site, dont l'état des LED, sont à nouveau relus régulièrement. Plus d'erreur 404 dans le log du démon.
* **Coupures du contrôleur** : les actions lancées pendant une coupure ou un redémarrage du contrôleur sont mises en attente puis exécutées dès qu'il revient (jusqu'à 50 secondes), au lieu d'échouer. Les lectures abandonnent après 10 secondes.
* **Reconnexion** : quand le contrôleur ne répond plus (redémarrage, mise à jour, coupure) ou que la session a expiré, le démon réessaie de se reconnecter pendant 5 minutes : toutes les 5 secondes la première minute, puis toutes les 10 secondes jusqu'à 3 minutes, puis toutes les 15 secondes jusqu'à 5 minutes. Un redémarrage de la gateway passe ainsi sans arrêt du démon. Au-delà, le démon s'arrête (Jeedom le relance ensuite). Plus de reconnexions en boucle ni de connexions fantômes au contrôleur.
* **Démarrage** : si le contrôleur n'est pas encore joignable au démarrage du démon (par exemple après une coupure de courant, quand Jeedom redémarre plus vite que la gateway), le démon réessaie de la même façon au lieu de s'arrêter tout de suite.
* **Identifiants refusés** : si le contrôleur refuse l'utilisateur ou le mot de passe, le démon s'arrête immédiatement avec un message clair dans le log, au lieu de réessayer (ce qui pouvait faire bloquer le compte par le contrôleur).
* **Arrêt du démon** plus rapide et plus propre, même quand le contrôleur est injoignable.
* **Envoi des informations vers Jeedom** (après réinstallation des dépendances) : plus de blocage définitif des mises à jour après une coupure ou un redémarrage de Jeedom. Pendant une coupure, les informations sont conservées jusqu'à 2 minutes puis envoyées dans l'ordre dès que Jeedom revient. Une erreur du plugin ne fait plus rejouer plusieurs fois le même évènement (et donc les automatisations).
* **Sécurité des logs** : le mot de passe du contrôleur, la clé API de Jeedom et les mots de passe Wi-Fi (et autres secrets du contrôleur) n'apparaissent plus dans les logs du plugin et du démon. Pensez quand même à relire un log avant de le partager.
* **Sécurité** : les actions et la page de configuration du plugin sont réservées aux administrateurs, et le démon n'accepte plus que les commandes du contrôleur.
* **Synchronisation (Scan)** : affiche une erreur si le démon est arrêté ou si le contrôleur est injoignable, au lieu de « Synchronisation réussie ». Les noms d'équipements contenant une apostrophe ou un caractère spécial (ex. « iPhone d'Antoine ») ne sont plus renommés à chaque mise à jour et ne bloquent plus la synchronisation. Un équipement renommé automatiquement (nom en double) ne génère plus d'avertissement à chaque mise à jour.
* **Sites autres que « default »** : les noms et images des modèles sont maintenant récupérés sur le bon site.
* **PoE** : correction des actions PoE quand la configuration du switch ne peut pas être lue, l'état « PoE activé » ne change plus deux fois à chaque mise à jour (ce qui pouvait déclencher des scénarios à tort), et un port en PoE passif 24V est bien affiché comme alimenté.
* **WLAN et LED** : l'état n'est plus modifié quand l'action a échoué (contrôleur injoignable). Les boutons Activer/Désactiver des WLAN et PowerCycle des ports d'UDM sont maintenant reliés à leur état, après la prochaine sauvegarde de l'équipement.
* **Clients** : les infos Wi-Fi (SSID, signal, canal) sont vidées quand un client passe en filaire, et les noms de clients ne peuvent plus contenir de code HTML.
* **Vouchers** : correction de la création avec un nom contenant des caractères spéciaux, des options multiUse/multiUtilisation qui n'étaient pas reconnues, et de l'évènement envoyé après la création.
* **Automatisations sur évènements** : les tags sont correctement remplacés dans les options des actions, la liste des évènements est mieux regroupée dans toutes les langues, et l'onglet n'apparaît que sur l'équipement Site.
* **Fenêtre Santé** : colonnes alignées, appareils hors ligne affichés, « Inconnu » quand aucune valeur n'a encore été reçue, chaque équipement n'est plus listé qu'une fois, et le tableau peut être trié.
* **Interface** :
  * Fenêtres et messages au format Jeedom 4.4+.
  * Les erreurs du serveur s'affichent à nouveau correctement.
  * Tous les champs de recherche fonctionnent.
  * La correction automatique de l'URL du site gère toutes les formes d'adresse.
  * Les lignes inutiles sont masquées sur un équipement Site.
* **Page de configuration** : correction de la page qui ne fonctionnait plus du tout en anglais, et le panneau des dépendances se rafraîchit après une réparation de NodeJS.
* **Traductions** : correction de nombreuses traductions fausses (allemand, espagnol, italien, portugais) et de fautes de français.
* **Divers** :
  * Le temps de polling et le délai de limitation des messages sont plafonnés à 24h.
  * Le téléchargement des images est limité à 5 secondes.
  * Moins de commandes sudo à chaque synchronisation.
  * Nouveaux états d'appareil reconnus (Firmware incompatible, Suppression, Adoption échouée).
  * Les dépendances de développement ne sont plus installées.
  * Corrections de nombreux warnings PHP et mise à jour des librairies.

## 28-09-2026

* Ajout du dossier resources/node_modules aux exclusions de backup

## 06-07-2026

* Modification de la méthode de reconnexion au controlleur pour être plus robuste et compatible avec la version 5.1.15+ (qui perdait la connexion après 24h).
* Meilleur arret du démon.
* Suppression d'une erreur si on recevait un evenement du controleur qui ne contient pas d'adresse MAC (source probable VPN) et affichage d'un message en debug.
* Mise à jour des librairies.
* Optimisation du cache des clients.
* Optimisation du log brut et décharge de jeedom en cas de log niveau info ou inférieur.
* Nettoyage périodique (toutes les 24h) du cache des clients afin d'empècher un éventuel memory leak sur les très grosses installations.

## 19-01-2026

* Compatible uniquement avec controleur >9.2 : lors du scan (chaque nuit ou manuellement) : récupération des images des périphériques directement sur le site unifi si jeedom a accès à internet. (sinon on utilise celles du plugin qui peuvent être anciennes ou génériques)
* Ajout la possibilité de limiter le nombre de messages pour les périphériques (voir doc ou (i) dans le plugin) dans la configuration du plugin afin de décharger le démon.
* Mise à jour des dépendances

## 22-04-2025

* Retiré les "Historiser" sur les chaines de caractères.

## 07-04-2025

* Floutage de la mac adresse
* Correction d'un problème de ExpressJS 5. (Breaking change, changing "query parser" to "extended")

## 21-02-2025

* Suppression de la limite de 45 caractères (historique du core) pour les noms des commandes, le core gère maintenant correctement sa limite et tronque lui-même à la valeur qu'il supporte dans la db. (Ce n'était pas le cas à l'époque)
* Correction de warnings dans certains cas

## 30-01-2025

* Ajout des informations de WAN pour les UDM UXG UCG UGW (Up, Uptime, Downtime, Availability et Latency_average)
* Ajout pour les switchs et UDM qui le supportent de la puissance active des ports POE et de la puissance totale.
* Ajout de la gestion de la LED sur les Points d'Accès. (Allumé, Éteint, valeur du site)
* Ajout : Configuration de l'historique sur les nouvelles commandes créées.
* Modification : On ne réapplique plus les Types Génériques à chaque synchronisation. (On peut donc maintenant les modifier longuement, il ne sont plus remis par le plugin)
* Modification : Retiré les portconf_id qui ont disparu du controleur
* Modification : Simplification des fonctions de recherche d'équipement sur la page des équipements
* Modification : Renommage de certaines actions qui commencent par "Bouton" retiré le mot Bouton. (Nécessite la suppression/resynchronisation de l'équipement pour être appliqué).
* Correction d'erreurs de la commande port_poe
* Correction d'un warning php


## 19-12-2024

* Correction ip pour UDM qui affichait l'ip publique plutot que la privée
* Support et image pour les Dream Wall, Cloud Gateway Max, Cloud Gateway Ultra et UniFi Express
* Renommé Unifi en UniFi partout
* Obfuscation des mots de passes des devices avant d'envoyer à jeedom (x_authkey,guest_token,x_adopt_password,x_adopt_username)
* Mise à jour Axios

## 27-11-2024 (Merci à @tomitomas)

* Correction présence dans page santé si pas de données de présence.
* Correction d'un warning si on a pas renommé un routeur.
* Commande de création des vouchers dans le site.
* Gestion des automatisations évènements pour l'evenement de création des vouchers via Jeedom.
* Correction pour le champ msg des evenements de connexion wifi pour qu'il passe sur le tag #msg#.
* Ajout de la source Unifi sur les actions à lancer dans les automatisations d'évènements.
* Possibilité d'activer/désactiver une action d'automatisation d'évènements.

## 08-11-2024

* Correction warning uxg et warning name
* Indentation des Objets pour la pièce par défaut dans la configuration du plugin

## 27-10-2024

* Ajout de l'évènement : evt_gw_wantransition (Gateway Transition WAN) qui permet de savoir si on est passé sur le WAN secondaire.

## 07-10-2024

* Ajout Bouton Communauté pour obtenir une aide plus façilement

## 12-09-2024

* Migration vers NodeJS 20

## 10/11-09-2024

* Mise à jour pour autoriser les mises à jour en debian > 12.0
* Mise à jour des images
* Mise à jour traductions

## 29-08-2024

* Jeedom 4.4 Obligatoire
* Debian 11 Obligatoire

## 12-08-2024

* Correction d'un niveau de log par défaut qui passait pas dans le démon
* Traductions et mise à jour des traductions en Anglais, Allemand, Espagnol, Italien, Portugais

## 04-07-2024

* Correction d'un warning sur debian 12 php8

## 03-07-2024

* Aucune modification, juste une mise à jour pour indiquer dans le market que Debian 10 Buster n'est plus supporté.

## 12-06-2024

* Ignorer les messages "last_radio" sur le controleur 8.2
* Si vous êtes toujours en Debian 10 Buster, à partir du 1er juillet 2024, votre système ne sera plus supporté. Vous ne pourrez donc plus faire appel au support pour ce plugin. Mettez à jour en Debian 11.

## 28-05-2024

* Ne plus forcer à installer les dépendances sur buster après le 30 juin 2024 (fin du support de buster). Cela permet que le démon continue de tourner comme il est sans forcer les dépendances s'il y a des mises à jour de libraires. A partir de cette date, buster ne sera plus supporté par le plugin, mais il devrait continuer à fonctionner tel quel grace à cette modification. Sauf pour les nouvelles installations sous buster, mais ça ne devrait pas arriver.
* Réencodage du démon en async/await plutot que promise (aucun changement pour les utilisateurs mais plus simple à maintenir).
* On ignore les modifications de clients quand is_allowed_in_visual_programming est modifié (quand on est dans l'interface du controleur 8.1.127)
* Mise à jour Axios.

## 09-05-2024

* Meilleure vérification des dépendances.
* Meilleur arret du démon.
* Ignorer led_enabled sur les controleurs qui ne le mettent pas à jour + message en debug dans le log + désactiver les autres appels à getSiteSettings qui ne sont plus nécessaires.
* Passage des commandes en POST plutot qu'en GET pour être certain que tout passe sur les switchs avec beaucoup de ports (POE Enable etc)
* Optimisations diverses

## 18-03-2024

* Ajout d'un ignore sur les mises à jour d'une nouvelle valeur apparue en unifi 8.1.113 (wifi_tx_retries_percentage) sur les clients .

## 20-02-2024

* Fix d'un problème de détection des équipements du même nom dans la même pièce : permet d'éviter les doublons et erreurs de sql quand plusieurs équipements ont le même nom dans le controleur Unifi

## 22-01-2024

* FIN DU SUPPORT POUR JEEDOM < 4.2 ! LA MISE A JOUR NE VOUS SERA PAS PRESENTÉE PAR JEEDOM SI VOUS AVEZ UNE ANCIENNE VERSION
* On envoi plus toutes les configurations du démon en ligne de commande mais via un évènement de type configuration quand le démon a dit qu'il était prêt.
* Notification pour les configurations qui sont envoyées directement au démon quand il est allumé ou s'il faut le relancer (info contrôleur)
* Utilisation de axios dans le démon plutot que request qui est déprécié
* Optimisation de la file d'attente des évènements à envoyer à Jeedom
* Ajout du timing d'installation dans les dépendances

## 17-12-2023

* Correction de la couleur des notifications d'ajout de devices et client en vert plutot que orange
* Aide à l'encodage du site dans la config, si on encode toute l'url (ce qu'il ne faut pas faire !!! voir doc !!!), on essaie de capturer le nom du site dans cette url.

## 15-12-2023

* Correction pour les UDM qui ne répondent pas au PING mais qui renvoient bien des évènements (plus de coupure du démon dans ce cas précis)
* Correction sur la réparation de NodeJS qui pouvait ne pas se lancer
* Obfuscation (on cache) du mot de passe d'adoption des devices dans les logs (et authentication key + guest token)
* Les configurations pour ignorer certaines commandes, pour la durée du cycle des relevés Site et WLAN et le log des évènements bruts n'ont plus besoin de relancer le démon pour être appliquées, elles sont directement envoyées au démon s'il est lancé !
* Il n'est plus nécessaire de relancer le démon lorsqu'on change le niveau de log ! merci @Bad  
* **Nouveauté !** Ajout de la gestion des évènements bruts dans l'équipement site > onglet "Automatisations Evènements" (voir doc : https://nebzhb.github.io/jeedom_docs/plugins/unifi/fr_FR/#tocAnchor-1-3-2)

## 13-12-2023

* On force la mise à jour des dépendances si on a une vieille version de la librairie unifi.

## 03-12-2023

* Affichage de tous les évenements reçus dans les logs en debug, même ceux qu'on gère pas. (pour aider au debug dans certains cas)
* Commande Powersave_Enabled est maintenant ignorable si on le désire
* Changement d'affichage des commandes clients ignorables dans la config du plugin (pour en afficher plus)
* On ignore certaines raisons de mises à jour des clients non utilisées de toute façon pour réduire la charge

## 02-12-2023

* Ajout commande Signal et mise à jour du signal optionnelle dans la configuration du plugin
* Gestion des nouveaux évènements clients (controleur 8+)

## 27-11-2023

* Prise en charge UXG-Lite
* Gestion des évenements de présence compatible avec controleur 8.0.7 (tout en restant compatible avec la v7)
* Mise à jour des images des équipements sur base du controleur 8.0.7.

## 30-09-2023

* Fix pour les infos poe des ports de switchs, ils ont retiré un identifiant sur les ports, il faut donc les supprimer à la main tous (ou le switch) et refaire une découverte pour qu'il prenne les nouveaux identifiants.
* ignore les modifs de tx_retry_burst_count
* NodeJS 18

## 10-05-2023

* Mise à jour pour gérer les connexions/déconnexions aux réseaux Invités

## 03-04-2023

* Petit fix pour ajax en Jeedom 4.4.

## 01-12-2022

* Reconnexion automatique du démon en cas de coupure du websocket par le controleur (sans redémarrer). Pour palier au plantage du websocket par le controleur sur UDM. (et pas sur le controleur software)
* Encryption login et pass dans la DB jeedom
* En cas de renommage d'équipement ou de client coté controleur, si le nom existe déjà dans la pièce, on affiche un warning dans le plugin.
* Update de la librairie mais qui ne change pas grand chose à part des mises à jour de ses propres librairies
* Optimisation pour Jeedom 4.4

## 26-08-2022

* Floutage du numéro de série sur la fiche équipement, sauf quand la souris passe dessus.

## 22-08-2022

* Correctif pour cmdNameExist en utilisant directement cmd::byEqLogicIdCmdName
* Ajout d'une ligne sur le hardware au début de l'install des dépendances pour aider au diagnostique
* Mémorisation de la version précédente à chaque mise à jour pour éviter les "depuis la dernière mise à jour" sans avoir d'où on vient.

## 08-08-2022

* Réduction de la mémoire nécessaire pour créer un équipement avec bcp de commande en utilisant getCmd(null,logicalId) à la place de getCmd(null)
* Utilisation d'un port libre aléatoire pour le démon
* Installation des dépendances plus rapide
* Ajout Gestion POE sur les UDM qui le supportent (le mieux est de supprimer l'équipement et le redécouvrir, les commandes seront mieux ordonnées)
* Retiré la commande powercycle sur les ports de switchs qui ne supportent pas le POE (supprimer et redécouvrir l'équipement ou supprimer à la main la commande)
* Arret de l'install des dépendances si erreur de sources apt

## 14-06-2022

* Message d'erreur plus explicite dans le log "unifi" si le démon n'est pas lancé au moment d'une commande

## 01-06-2022

* Sécurisation API
* Cacher satisfaction_real satisfaction_now et satisfaction_reason qui ne sont pas utilisés (arrivés probablement en 7.0.21)
* Forcer l'écoute du démon en IPv4 seulement.
* Correction pour le renommage automatique des équipements dans jeedom lorsqu'on renomme coté controleur.
* Correction fenetre santé : bloqué était inversé.
* Si EADDRINUSE on réessaie dans 1 seconde.
* Update des images venant du controleur
* Contournement problème Unifi sur cloudkey (erreur 403) on va chercher la liste des noms des périphériques la nuit sans bloquer (il y aura quand meme une erreur dans le log mais elle n'est plus bloquante)
* Utilise NodeJS 16

## 11-02-2022

* Messages d'erreurs plus explicites.
* Traductions anglaises
* Dernières images venant du controleur en 7.0.21
* Ajout Up Down sur les clients (pour voir si communique toujours)
* Ajout Powersave sur les clients

## 29-10-2021

* Fix pour les commandes UDM

## 15-10-2021

* Fix pour ne pas autoriser les reconnect sur un client bloqué (comme sur l'interface unifi)
* Fix pour ne pas autoriser les reconnect sur un client cablé (comme sur l'interface unifi)
* Fix pour gérer les blocages des clients LAN
* Fix image pour 4.2

## 22-09-2021

* Fix pour les nouvelles alertes dans le controleur 6.4.54 : gestion présence

## 21-09-2021

* Fix si un équipement est déjà existant dans la meme pièce que le client et désactivé

## 20-08-2021

* Quitte le démon en cas d'erreur lors du startListening (si le controleur n'est pas dispo). Le mécanisme de jeedom le relancera dans les 5 min.

## 18-08-2021

* Compatibilité Debian 11 (utilisation de node à la place de nodejs)

## 05-08-2021

* Changement du port du démon qui est déjà pris par le plugin siapro
* Fix Désactivation WLAN

## 24-07-2021

* Gestion des présences pour les clients cablés
* Ajout commandes température et stockage pour les UDM si elles existent

## 20-07-2021

* Fix problème de mot de passe contenant $ suivit d'un chiffre
* Fix commande controllerHasUpdate sur le site

## 17-07-2021

* Fix de message d'erreurs []- (debug)
* Fix de notices php

## 15-07-2021

* Retrait du démon PHP qui mangeait trop de ressources.
* Nouveau démon NodeJS en temps réel (websocket) avec le controleur. (Nécessite de ne pas avoir été désactivé dans l'interface Unifi (activé par défaut))
* Nécessite Debian Stretch et plus récent, plus compatible avec Debian Jessie, Jeedom Mini+, Raspberry Pi 1 & 2, Raspberry Zéro (armv6) et i386 32bit.
* Bouton de réinstallation de NodeJS en cas de problème.
* Wlan et Site sont mis à jour régulièrement car ils ne font malheureusement pas partie des messages en temps réel que le controleur envoi (60sec par def).
* Nouvelle installation des dépendances (pour NodeJS + plus claire).
* Présence en temps réel (comme les alertes dans le controleur !) beaucoup plus responsive !!!
* Possibilité d'ignorer les mises à jour de la Satisfaction, Last_seen et Uptime sur les clients wifi (pour avoir moins de messages/mises à jour/charge).
* Plus d'informations et d'aides lors de la configuration du plugin (cherchez les (?) et les tooltips quand vous survollez certains éléments).
* Petites corrections à gauche et à droite.
* En cas de déconnexion du controleur (mise à jour ou problème), le démon s'arrette, on se base sur le mecanisme de jeedom pour le relancer (5min après par défaut).
* Création des commandes des clients + site + point d'access + passerelles (ugw et udm) en temps réel, il n'y a plus que les switchs qui sont en décallés 90sec (car grand nombre de commandes).
* Mises à jour d'icones pour FontAwesome.
* Affichage des valeurs en temps réel directement dans la liste des commandes. (si l'équipement est activé !)
* Page Santé complètement revue et complêtée.
* Description Market plus précise et complète.
* Nom des équipements non modifiable dans jeedom (car mis à jour par le controleur), il faut donc renommer dans l'interface controleur pour le changer.

Modifications coté Dev :
* Mécanisme de vérification du code source automatique dans github (erreurs, optimisations)
* Refactoring complet
* Réécriture d'une grosse partie du code + optimisations

## 14-04-2021

* Si le controleur ne réponds pas (par exemple pendant une sauvegarde) le message n'est plus une erreur mais juste un warning
* Correction d'un warning si un equipement a été supprimé et que le démon n'a pas été relancé pour en prendre compte
* Correction si certaines commandes n'existent pas
* Correction ne pas mettre à jour un client si pas d'adresse mac

## 13-02-2021

* Mise à jour de la lib Unifi.
* Nom du modèle (court et long) téléchargé du controleur afin d'avoir toujours la liste la plus à jour.
* Controleur en tant que variable de class pour limiter les reconnexion
* Retiré toHtml pour réactiver les onglets "Affichage" et "Disposition" dans les config avancées.
* Création des commandes en différé dans un cron +90s afin d'éviter les bugs de mémoire php
* Les switchs non POE n'auront plus les commandes poe sur les ports ne le supportant pas
* Résolution des problèmes de perte de cookie pour les CloudKey.

## 10-01-2021

* Correction couleur entête du widget

## 05-01-2021

* Nouvelles images pour nouveau switchs et UAP wifi6

## 23-12-2020

* Fix php notice
* Nouvelle liste des pièces compat 4.1

## 17-12-2020

* Meilleur support et affichage des DreamMachines (pour l'instant comme une USG)
* Couper/activer le POE sur un port d'un switch
* Ajout des commandes info "MAC Point Accès", "MAC Switch" et "MAC Passerelle" sur les clients.
* Ajout des commandes info "Niveau Ventil", "Temp Générale" sur les switchs qui ont des ventilateurs et des capteurs température
* Ajout de la commande info binaire "Désactivé" sur un point d'accès.
* Fix sur des doublons de nom de périphérique.
* Fix de l'uptime et de la mémoire sur les flex.
* Nouvelle commande info binaire sur le site pour indiquer s'il y a une mise à jour du controleur.
* Meilleure information sur le site dans la config.
* Mise à jour de la lib Unifi. (relancez les dépendances !)

## 04-07-2020

* Fix détection dans certains cas qui ne remontait rien
* Fix mise à jour de certains périphérique qui pouvait ne pas se faire

## 09-03-2020

* Non réécriture du schédule du cron à la mise à jour, si vous l'avez modifié, il restera.

## 19-01-2020

* contournement si deux commandes ont le même nom, renommage _1 _2 etc
* contournement du problème du controller 5.12 : lorsqu'un wifi est absent, quelques minutes après, il réapparait comme présent et étant cablé (on ignore maintenant le changement de présence s'il revient dans un autre état (était wifi -> cablé ou était cablé -> wifi)) + on ne met pas à jour le last_seen pour essayer d'avoir une valeur cohérente dans cette commande
* changement du format du last_seen pour etre utilisable avec time_diff dans un scénario

## 19-12-2019

* contournement si deux périphérique ont le même nom, renommage _mac
* correction orthographe

## 29-11-2019

* fix version_incompatible (+ autres) dans cron_execution 
* syncro selectif par type de device
* nouvelles images fournies avec le controleur (rescan nécessaire + relancer dépendances pour supprimer les anciennes)
* images différentes pour clients wifi et cablés
* commandes rxWAN et txWAN sur la gateway pour les débits en bps

## 15-10-2019

* compatibilité V4 (design)

## 09-09-2019

* version jeedom minimale : 3.3.24 (pour compatibilité V4)

## 24/07/2018

- Initialisation

