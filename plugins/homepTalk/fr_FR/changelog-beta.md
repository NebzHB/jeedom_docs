---
layout: default
lang: fr_FR
title: Plugin homepTalk - Changelog (beta)
description: Changelog de la version beta du plugin homepTalk
---
Si rien n'est indiqué, il s'agit probablement d'une petite mise à jour d'orthographe ou pour la compatibilité Jeedom V4.x

Changelog
=========

23-12-2026 - beta
-----------------
* Dépendances : correction de l'installation de PicoTTS sous Debian 13, qui finissait en erreur

05-12-2026 - beta
-----------------
* Nouveau widget pour les HomePod et les groupes (Dashboard et mobile, thèmes clair et sombre) :
  * options de la voix (système TTS, voix, langue, vitesse, reprendre la musique, lecture immédiate, cache) pré-remplies avec l'équipement, changées pour l'annonce seulement
  * Parle / Annoncer partout, Stop, et un volume commun à la voix et aux sons
  * sons joués après confirmation, pré-écoute dans le navigateur, choix du jingle de l'annonce
  * groupe : liste des enceintes au survol, avec leur passage par aTVremote
  * avec le système Jeedom, # en début de message propose les sons du plugin Sons (par leur ID)
  * hauteur qui suit le contenu (option « Hauteur du widget : Fixe » sur l'équipement)
* VoiceRSS : les voix de chaque langue proposées dans une liste (page de l'équipement et widget), plus besoin de les connaître
* Stop : arrête aussi l'annonce en cours quand elle passe par aTVremote, et remet le volume d'avant
* Six nouveaux sons : **DingDong** (sonnette), **Confirm** (« c'est fait »), **Erreur** (échec), **NotifDouce** (notification discrète), **Bienvenue** (arrivée à la maison) et **Rappel** (rappel) : commandes son, jingles, et dans le widget (grille complète de 16 sons)
* Option jingle= : les majuscules et minuscules ne comptent plus (jingle=dingdong comme jingle=DingDong) ; un nom mal écrit donnait le jingle notif

03-12-2026 - beta
-----------------
* Avec le plugin aTVremote (installé, actif, démon démarré), les annonces sur les HomePod passent automatiquement par lui, sans rien régler :
  * beaucoup plus rapides : l'annonce part 1 à 3 secondes après l'action (une dizaine de secondes avant)
  * après l'annonce, le volume revient et ce qui jouait reprend : musique, radio, son d'une Apple TV, film du Home Cinéma (sauf option norestart)
  * groupes : départ en même temps sur tous les HomePod, et chacun retrouve son volume et ce qu'il jouait (ce n'était pas le cas avant pour les groupes)
  * paire stéréo : une seule annonce, sur le HomePod qui mène la paire (ou celui de la paire qui joue une radio d'aTVremote)
  * Home Cinéma : une seule annonce, sur un HomePod de l'avant ; le film reprend après
  * HomePod en multiroom ou qui reçoit le son d'une Apple TV : remis dans son groupe ou dans la sortie de l'Apple TV après l'annonce
  * dans le widget aTVremote : « Annonce » comme type de média et l'icône de homepTalk en pochette
  * voix edge-tts jouée pendant qu'elle est générée : l'annonce démarre en une à deux secondes, même pour un long texte (option stream=non pour le désactiver)
* Sans aTVremote, avec une version d'aTVremote d'avant décembre 2026, ou pour un HomePod sans équipement aTVremote, rien ne change
* HomePod retrouvé dans aTVremote aussi par son adresse IP, quand son adresse MAC a changé (HomePod réinitialisé)
* Groupes : un membre dont le HomePod n'existe plus (supprimé, ou recréé avec une autre adresse) est ignoré, et retiré quand on enregistre le groupe
* cache=non : une même phrase relancée peu après n'est plus coupée après le jingle
* Voix Edge-TTS : une voix choisie que Microsoft ne propose plus dans sa liste reste sélectionnée dans l'équipement
* Edge-TTS devient le système de TTS conseillé (page de l'équipement, aide de la commande Parle) ; option stream= ajoutée à l'aide de la commande Parle
* Page Santé : modèle, version AirPlay, volume, langue, vitesse, jingle, système TTS et voix, membres des groupes au survol (une adresse qui ne correspond plus à aucun HomePod s'affiche en orange), passage par aTVremote (et pourquoi sinon), tri et recherche par colonne ; « Dernière annonce » au lieu de « Dernière communication », mise à jour aussi sur les HomePod d'un groupe

11-11-2026
----------
* Retrait du venv du backup pour gagner de la place
* ajax et config uniquement pour admin

30-10-2026
----------
* Ils sont sortis aujourd'hui :) et.... hop une mise à jour pour supporter les HomePods Mini 2 :)
* ils sont reconnus
* ils ont une image à eux avec le 2
* ils fonctionnent :)

28-09-2026
----------
* Augmentation de la limite de googletts à 200 caractères, d'après les tests, ça a augmenté.
* On coupe les phrases pour googletts sur les "..." aussi et les ) ] } -
* Une fois remis ensemble, ces morceaux de phrase, on retire les blancs qui pourraient se faire entendre.
* On communique avec les HomePods via unicast plutot que multicast maintenant, si le multicast est mal configuré dans votre réseau, ça peut réduire le temps de réaction.
* Ajout de logs en debug pour la commande "Parle" on sait maintenant à partir de combien de seconde le HomePod a commencé à jouer le son.
* Correction installation picotts sur debian 11 et 12.
* Nouveau TTS : Edge-TTS nommé dans les commandes tts=edgetts qui supporte pas mal de langues et de voix, bonne qualité, sans quotas.

21-09-2026
----------
* Changement de la qualité de conversion des mp3.
* Sur AirPlay2 et sur un HomePod individuel (qui n'est pas en groupe multi-room à ce moment là) : s'il joue de la musique, on garde son volume d'avant et après avoir joué notre son, on remet le volume et on fait play.
  (malheureusement ce n'est pas possible quand un HomePod est en groupe multi-room, le play lance autre chose et casse le multi-room).
* Ajouté un paramètre "norestart" pour ne pas relancer la musique s'il était sensé la relancer (voir ligne précédente)
* Corrigé OSX 27 qui posait problème avec la commande say.
* Nouvelle fonctionnalité jingle pour passer un son juste avant une annonce parlée. Permet d'éviter que le premier son soit coupé par le second son envoyé.
* Génération du son légèrement plus rapide.
* Nouveau son CFF des trains suisses.

18-09-2026
----------
* Harmonisation, on peut/doit maintenant choisir si on utilise AirPlay 1 ou 2 pour chaque périphérique et groupe (un groupe doit donc être homogène !!), plus de paramètre global.
* Par défaut tous les HomePods et les groupes sont en Airplay 2
* Par défaut tous les autres équipements sont en Airplay 1
* Fix du son alarme qui n'était pas en mp3
* Coupure des phrases plus intelligemment pour GoogleTTS qui est limité à 99 caractères, on coupe d’abord sur la ponctuation (sauf si c’est suivit d’un chiffre comme 53,2). Ce qui permet d’avoir des phrases plus naturelles, avec des pauses au bon moment

17-09-2026
----------
* Option pour forcer libroap sur un équipement (pour les compatibles AirPlay 1 seulement)

16-09-2026
----------
* Modification massive du plugin pour utiliser la lib atvremote à la place de libroap pour que le plugin continue à fonctionner en iOS/TVOS 27.
* Les groupes fonctionnent aussi.
* Dans la configuration du plugin atvremote est coché par défaut maintenant.

21-02-2025
----------
* Ajout reconnaissance Denon Home Sound Bar 550

19-08-2024
----------
* Traductions oubliées (onglet commandes)
  
12-08-2024
----------
* Traductions et mise à jour des traductions en Anglais, Allemand, Espagnol, Italien, Portugais

04-07-2024
----------
* Ajout bouton Communauté pour jeedom 4.4
* Correction warning sur debian 12 php 8
* Le démon de aTVremote n'a pas besoin d'etre lancé pour utiliser la lib dans la configuration (alpha !! ne fonctionne probablement pas !)
* Augmentation de 100ms de la synchronisation entre plusieurs homepods quand on envoi un son à un groupe.
* Affichage de la liste des équipements en lignes si désiré.
* Modification de l'icone, on retire le nom du plugin.
* Changement de mise en page pour moderniser un peu

03-05-2023
----------
* re-fix pour raspberry 64bit (certains fonctionnent différemment... je m'adapte aux deux)
* affichage hardware dans les dep

29-04-2023
----------
* mise à jour pour raspberry 64bit (pas supporté par jeedom mais on essaie quand même...)

28-04-2023
--------
* install des dépendances bcp plus courtes et bcp plus fiables !!!
* dernière lib existante
* fix pour jeedom 4.4
* option dans la config du plugin pour utiliser la lib de atvremote s'il est installé quand on parle sur un seul homepod (fonctionne pas, c'est de l'ALPHA pour jouer)

03-02-2023
----------
* Support du Homepod 2

15-02-2021
----------
* Fix TTs jeedom avec 4.2 (possible que jeedom 3 ne soit plus compatible du coup... je ne le supporte plus de toute façon)

15-10-2021
----------
* Fix images 4.2

18-01-2021
----------
* Ajout des voix dans voiceRSS

11-01-2021
----------
* Discover pour le Yamaha WX-021
* Nouvelle liste des pièces imbriquées

21-12-2020
----------
* Discover pour les Sonos Play:1 Play:3 Play:5

17-11-2020
----------
* Détection et logo Homepod Mini

14-06-2020
-------------
* FFMPEG est installé par le core, suppression de l'install de celui-ci dans les dépendances
* tag v4 das info.json

14-06-2020
-------------
* Fix double install

26-05-2020
-------------
* Compatibilité avec le plugin jeedom Jailbreak pour générer la voix sur un iPhone/iPad jailbreaké
* Installation des dépendances plus claires

06-02-2020
-------------
* Support Airplay2 Tiers : Ajout de détection Sonos One et Yamaha RX-A880 et IKEA Symfonisk
* Gestion du port d'airplay (nécessaire pour players tiers)
* Forcer la communication sur l'IPv4
* ajout avahi-browse oublié dans les dep

19-11-2019
-------------

* Fix ffmpeg à la place de avconv

14-11-2019
-------------

* Version Initiale
