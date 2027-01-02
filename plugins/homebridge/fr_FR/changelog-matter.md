---
layout: default
lang: fr_FR
title: Plugin Homebridge - Changelog Matter
description: Changelog de la partie Matter du plugin Homebridge
---

Changelog Matter
================

En Beta
----------

**Nouveau : Matter**

- Vos équipements Jeedom se pilotent maintenant aussi depuis **Google Home**, **Amazon Alexa**, **Samsung SmartThings** et toute application compatible **Matter**, en plus de HomeKit. Rien à reconfigurer : ce sont les mêmes équipements, les mêmes types génériques et les mêmes réglages. Tout est expliqué dans la documentation (chapitre *Ajout de Jeedom dans Matter*).
- HomeKit ne change pas. Dans l'application Maison, gardez le pont HomeKit et n'ajoutez pas le pont Matter en plus : chaque équipement y serait en double.
- Matter demande IPv6 sur votre réseau local, et un concentrateur compatible (HomePod, Apple TV, Google Nest, Echo, hub SmartThings…).

**Équipements disponibles en Matter :**

- **Lumières** : allumage, variateur, température de couleur et couleur.
- **Prises, interrupteurs et scénarios.**
- **Volets** : position, arrêt et inclinaison des lames. Les volets sans état ont un bouton par action.
- **Serrures** : verrouiller et déverrouiller.
- **Thermostats** : la consigne, et les modes Chauffer, Refroidir et Éteint. Les thermostats HC ont leurs deux consignes et le mode Auto en plus.
- **Ventilateurs** : marche, arrêt et vitesse.
- **Garages, portails et fenêtres motorisées** : ouvrir et fermer.
- **Robinets, irrigation et valves** : ouvrir et fermer, avec la durée.
- **Capteurs** : température, humidité, luminosité, porte et fenêtre, mouvement, présence, fumée, CO, fuite d'eau, qualité d'air, CO2, PM2.5, température et humidité de la météo.
- **Interrupteurs programmables et sonnettes** : appuis simple, double et long, utilisables dans les automatisations. Une télécommande est un seul accessoire avec tous ses boutons.
- **Boutons poussoirs et modes** : sous forme de prises.
- **Haut-parleurs** : volume et son coupé.
- **Puissance, consommation et production électrique**, sur tous les équipements. La production n'existe qu'en Matter.
- **Batterie** : niveau et charge, sur chaque accessoire de l'équipement.
- Chaque application affiche les types qu'elle connaît : par exemple, Maison n'affiche pas encore les garages, les valves ni les haut-parleurs en Matter. Un tableau dans la documentation fait le point.

**Page de configuration du plugin :**

- Nouveau bloc **Matter** à côté de HomeKit : QR code, code d'appairage manuel, et la liste des applications qui ont ajouté le pont. Une fois le pont ajouté, il rappelle comment ajouter une autre application.
- Le bandeau d'état vérifie ce dont Matter a besoin : IPv6, réseau du container Docker, concentrateurs joignables, heure du système et démarrage du pont. Il indique quoi faire, avec une commande à copier quand IPv6 a été coupé à l'installation.
- Nouveau bouton *Réparer Matter* dans *Dépannage* : recrée le pont Matter sans toucher à HomeKit. *Réparer* recrée les deux.
- Nouvelle option *Afficher les logs internes Matter*, décochée par défaut pour garder un log lisible.
- Identifier un accessoire depuis une application Matter affiche son nom dans la page de configuration, comme pour HomeKit.

**À savoir :**

- Homebridge n'est pas certifié Matter : les applications affichent un avertissement à l'ajout du pont, c'est normal.
- **Google Home** demande en plus de déclarer le pont dans un projet à votre nom chez Google, une seule fois : la marche à suivre est dans la documentation.
- Le QR code du plugin sert pour la première application. Pour les suivantes, partagez le pont depuis la première.
- Si vous ajoutez une puissance, une consommation ou une batterie à un équipement déjà en Matter, il faut le décocher puis le recocher pour qu'elle apparaisse (le log l'indique).

Historique du développement
===========================

Détail par date, pour mémoire. Les numéros sont ceux des PR (**HJ** : homebridge-jeedom, **PL** : plugin Jeedom).

25-12-2026
----------

- Volets : position, arrêt, inclinaison (HJ #377).
- Serrures (HJ #379).
- Ventilateurs (HJ #380).
- Garages, portails et fenêtres motorisées (HJ #381).
- Robinets, irrigation et valves (HJ #382).
- Monoxyde de carbone. Les détecteurs de fumée indiquent aussi pourquoi l'alarme sonne (HJ #383).
- Qualité d'air, CO2 et PM2.5 (HJ #384).
- Interrupteurs programmables et sonnettes (HJ #386).
- Boutons poussoirs et volets sans état (HJ #387).
- Modes (HJ #388).
- Puissance, consommation et production sur tous les équipements, et plus seulement les prises (HJ #389).
- Thermostats HC (HJ #390).
- Thermostats à une seule consigne (HJ #394).
- Température et humidité de la météo (HJ #391).
- Haut-parleurs (HJ #392).
- Bandeau d'état : contrôle du réseau Docker et des concentrateurs en IPv6, commande à copier pour réactiver IPv6 (PL #400).
- Bloc Matter : rappel, une fois le pont ajouté, que les applications suivantes s'ajoutent depuis la première (PL #403).

20-12-2026
----------

- Identifier un accessoire ne déclenche plus deux notifications quand l'identification s'arrête plus tôt (HJ #375).

15-12-2026
----------

- DebugInfo : les codes d'appairage Matter sont dans une section à part, jamais copiée pour le forum (PL #338, #341).

14-12-2026
----------

- Liste des applications qui ont ajouté le pont, avec leur nom (PL #331, #333).

13-12-2026
----------

- Page de configuration : bloc Matter à côté de HomeKit, avec le code d'appairage manuel et l'état d'appairage mis à jour tout seul (PL #297, #299, #301, #307).
- Bandeau d'état : contrôle d'IPv6, de l'heure du système et du démarrage du pont Matter (PL #318).
- Boutons de dépannage : la confirmation explique ce qui se passe pour le pont Matter (PL #309).
- Changer le nom du pont demande une confirmation s'il est déjà appairé en Matter (PL #318).

08-12-2026
----------

- Correction d'erreurs au démarrage avec les noms longs qui contiennent des accents (HJ #364).

29-11-2026
----------

- Compatibilité avec Homebridge 2.5.1 : la commande « basculer » (Google, Alexa, SmartThings…) arrive bien à Jeedom, et un variateur maintenu aussi (HJ #360).
- Une mesure ajoutée après la création d'un accessoire ne remplit plus le log d'erreurs : un seul message explique comment l'obtenir (HJ #361).

03-11-2026
----------

- Après un redémarrage du démon, les accessoires reprennent l'état actuel de Jeedom au lieu de celui du démarrage précédent (HJ #344).

01-11-2026
----------

- Passage à Homebridge 2.5.0, nécessaire pour les couleurs et les thermostats (PL #272, HJ #343).

30-10-2026
----------

- Lumières : allumage, variateur, température de couleur et couleur (HJ #329, #330, #331).
- Lumières : la bonne couleur est affichée quand une ampoule renvoie à la fois sa couleur et sa température de couleur (HJ #332, #333).
- Prises : basculer n'envoie plus deux commandes (HJ #328).
- Identifier un accessoire écrit son nom dans le log et l'affiche dans la page de configuration (HJ #337, #338, PL #267).
- Option pour afficher ou non les logs internes Matter (PL #265).

22-10-2026
----------

- Code d'appairage affiché au survol du QR code Matter (PL #249).

21-10-2026
----------

- Batterie : niveau, alerte de niveau bas et charge (HJ #309).
- Production électrique (HJ #316).
- Multi-prises : puissance et consommation rattachées à la bonne prise (PL #247).
- Un équipement retiré, désactivé ou décoché disparaît aussi de Matter (HJ #312, #314).
- Luminosité : les valeurs très basses ou très hautes sont acceptées (HJ #310).

Début octobre 2026
----------

- 05-10 : QR code Matter et bouton *Réparer Matter* dans la page de configuration du plugin.
- 02-10 : capteurs de température, humidité, luminosité, porte et fenêtre, mouvement, présence, fumée et fuite d'eau.
- 01-10 : scénarios.

30-09-2026
----------

- Première version : prises et interrupteurs (HJ #303).
