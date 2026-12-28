---
layout: default
lang: fr_FR
title: Plugin aTVRemote (beta)
description: Documentation de la version beta du plugin aTVRemote
---

Ce plugin permet de suivre et de piloter depuis Jeedom vos **Apple TV** et vos **HomePod** : ce qui est en cours de lecture (titre, artiste, pochette, progression), lecture / pause / précédent / suivant, volume, aléatoire, répétition, des **webradios** sur les HomePod, et pour l'Apple TV la télécommande, la mise en veille et le lancement d'applications.

Il s'appuie sur la bibliothèque [pyatv](https://pyatv.dev/) (protocoles AirPlay et Companion).

Appareils pris en charge
========================

| Appareil | Modèles |
|---|---|
| Apple TV | Apple TV 3 (fonctions limitées), Apple TV HD, Apple TV 4K (1re à 4e génération, y compris celle de 2026) |
| HomePod | HomePod (1re et 2e génération), HomePod mini, HomePod mini 2 (toutes les couleurs) |

Les modèles trop récents pour pyatv (qui ne donne alors que l'identifiant Apple, par exemple `AppleTV18,1`) sont reconnus quand même.

Prérequis
=========

- **Jeedom 4.4** minimum et **Debian 12** minimum.
- Pas pris en charge : Debian 11 et plus ancien, Docker, Jeedom Mini+, Raspberry Pi 1 et 2, Raspberry Zero (armv6), systèmes 32 bits (i386).
- L'appareil doit être **dans le même réseau que Jeedom** (sans routage : il est découvert par Bonjour / mDNS).
- Une **adresse IP fixe** pour vos Apple TV et HomePod reste conseillée (réservation DHCP). Si elle change, le plugin la suit tout seul et se reconnecte à la nouvelle adresse.
- Un appareil éteint ou qui redémarre (mise à jour…) est reconnecté tout seul dès qu'il revient sur le réseau, sans redémarrer le démon.
- Un appareil pris en charge (Apple TV 3 et plus, HomePod) vu sur le réseau mais pas encore ajouté est signalé une fois dans le centre de messages : ajoutez-le avec la recherche d'équipements du plugin.
- Sur l'Apple TV : **Réglages > AirPlay et HomeKit > AirPlay : Oui**, et **Autoriser l'accès : « Tout le monde » ou « Toute personne sur le même réseau »**.

Ce qui n'est pas possible
-------------------------

- Le bouton « Micro » (Siri) de la télécommande.
- Sur Apple TV 3 : la mise en veille, les appuis longs, savoir si elle est en veille. Les infos de lecture ne sont relues que si la lecture a été lancée depuis Jeedom (sinon l'interroger la sortirait de veille). Conseil : activez sa mise en veille automatique.
- L'aléatoire et la répétition ne sont utilisables que si la source les accepte (voir la partie « Aléatoire et répétition »).

Configuration du plugin
=======================

Après installation, activez le plugin puis lancez les **dépendances**. Jeedom les relance de lui-même s'il en manque une ; relancez-les aussi après une mise à jour quand le changelog l'indique (nouvelle version de pyatv, par exemple).

Démon
-----

Le plugin utilise un démon Python, qui garde une connexion avec chaque appareil :
- l'état (lecture, volume, veille, fonctions disponibles) est reçu **en temps réel**, sans que Jeedom ait besoin d'interroger les appareils ;
- la **pochette** est récupérée dès le changement de morceau. Quand l'appareil ne la donne pas, elle est cherchée ailleurs : chez Spotify pour un morceau Spotify, chez Apple pour un morceau Apple Music envoyé en AirPlay depuis l'app Musique d'un iPhone, d'un iPad ou d'un Mac. Un fichier personnel envoyé en AirPlay garde l'image par défaut ;
- chaque commande renvoie son **vrai résultat** (voir la partie « Notifications ») ;
- peu de ressources : un seul processus, environ 72 Mo pour un appareil et quelques Mo de plus par appareil (environ 100 Mo pour 13 appareils), et moins d'un demi pour cent de processeur. Il tourne avec une priorité un peu réduite : il laisse passer Jeedom en premier, tout en restant réactif quand la machine est chargée.

Son log est **aTVremote_deamon**. Au démarrage, il indique la date de son fichier et la version de pyatv, puis « Connecté avec succès ! » pour chaque appareil.

Personnalisation du widget
--------------------------

**Mode de défilement des champs Titre, Artiste et Album** : *Alterné* (le texte va et vient) ou *Défilement* (le texte défile en boucle) quand il est trop long pour le widget. Fonctionne aussi sous Safari (iPhone, iPad, Mac).

**Pays de la boutique Apple Music** : pays de la boutique ouverte par le lien Apple Music des widgets (France par défaut).

Radios
------

Vous composez votre liste de radios, proposées dans la commande **Radio** et le panneau **Radios** des widgets HomePod, en les choisissant dans l'annuaire libre [Radio Browser](https://www.radio-browser.info/) :

- **Mes radios** : vos radios, dans l'ordre où elles sont proposées. Changez l'ordre en glissant une radio (poignée à gauche) ou avec les flèches, et retirez-en avec la croix. La liste est **enregistrée tout de suite**, sans le bouton Sauvegarder.
- **Ajouter des radios** : choisissez un pays (le vôtre est proposé d'abord, puis les pays francophones, hispanophones, anglophones, germanophones, italophones, lusophones et tous les autres, ou « Tous les pays ») et tapez le nom d'une radio si besoin. Toutes les radios du pays sont proposées, les plus écoutées d'abord : la suite se charge en faisant défiler la liste. La recherche ne tient compte ni des majuscules, ni des accents, ni des espaces ou tirets (« franceinter », « France-Inter » ou « FRANCE INTER » trouvent France Inter) ; elle cherche dans le nom, puis dans le style et la région de la radio (« rock », « bruxelles »). Une radio disponible dans un format lisible n'affiche pas ses autres flux en AAC. Une radio dans un format que le plugin ne lit pas (AAC…) est grisée.
- **+** ajoute la radio après l'avoir **testée sans la jouer** : Jeedom lit quelques secondes du flux et vérifie qu'il répond, que c'est bien du **MP3, de l'OGG ou du FLAC** (certaines radios annoncées en MP3 dans l'annuaire diffusent en réalité de l'AAC), et que les données arrivent. Le test prend 2 à 4 secondes. S'il échoue, la raison s'affiche (flux en AAC, erreur, page web au lieu d'un flux, flux bloqué…) et le bouton devient **Ajouter quand même**.

Chaque nuit, le plugin relit dans l'annuaire l'adresse, le nom et le logo de vos radios (une station qui change d'adresse continue de marcher). Une radio qui n'est plus dans l'annuaire, ou signalée en panne, garde ses informations.

Ajout des équipements
=====================

Lancez une **détection** depuis la page du plugin (Plugins > Multimédia > aTV Remote). Chaque appareil trouvé est ajouté **désactivé et invisible** : ouvrez-le, activez-le, rendez-le visible, placez-le dans une pièce et sauvegardez. Une Apple TV est activée et rendue visible automatiquement une fois son appairage terminé (voir ci-dessous). Une nouvelle détection met à jour les équipements existants (IP, modèle, version de l'OS).

Les HomePod sont nommés « … (Airplay) ».

Onglet Équipement
-----------------

- **Nom**, **Objet parent**, **Activer**, **Visible** : comme pour tout équipement Jeedom.
- **Périphérique, Version, OS, Version de l'OS** : détectés automatiquement.
- **IP**, **MAC** : adresse de l'appareil (en lecture seule).
- **Couleur** (HomePod 1re génération, HomePod mini et mini 2) : couleur du HomePod sur le widget. HomePod : noir, blanc ; HomePod mini : noir, blanc, rouge, jaune, bleu ; HomePod mini 2 : noir, blanc, vert, rose, bleu.
- **Volume + / Volume -** (Apple TV) : commandes Jeedom à utiliser pour régler le volume de la télé (via un équipement infrarouge, Harmony…), quand l'Apple TV ne peut pas le faire elle-même.
- **Appairage** (Apple TV) : voir ci-dessous.

**HomePod liés à une Apple TV** : rien à régler dans Jeedom, le plugin les reconnaît tout seul et suit en direct les changements faits dans l'app Maison.

- **Home Cinéma** (Apple TV 4K 4e génération) : les HomePod réglés en Home Cinéma de l'Apple TV.
- **Sortie audio par défaut** : les HomePod (ou la paire stéréo) choisis comme haut-parleurs par défaut d'une Apple TV sans Home Cinéma. Ils sont reconnus quand l'Apple TV se met en veille (un envoi AirPlay ponctuel depuis l'Apple TV ne les lie donc pas).

Dans les deux cas, leurs widgets sont masqués (celui de l'Apple TV les remplace), ils prennent le volume de l'Apple TV et affichent « Lecture via » quand ils jouent son son. Retirés de l'Apple TV dans l'app Maison, ou l'Apple TV supprimée de Jeedom, ils retrouvent leur visibilité d'avant.

Sur un HomePod du Home Cinéma, la case **Visible** est verrouillée :

![Case Visible verrouillée sur un HomePod du Home Cinéma](../images/homepod-home-cinema-visible.png)

Appairage des Apple TV
======================

Les Apple TV demandent un appairage, une seule fois, pour autoriser Jeedom :

- **AirPlay** : télécommande, lecture, état, pochette ;
- **Companion** (Apple TV 4 et plus) : lancement des apps, allumer / éteindre, clavier.

Les HomePod n'ont pas besoin d'appairage.

La ligne **Appairage** de l'équipement indique l'état global : **Appairée** seulement si tous les protocoles demandés par l'Apple TV sont appairés, sinon **À appairer**, avec le détail (par exemple « AirPlay ✓ · Companion ✗ »).

1. Allumez la télé et l'Apple TV (pas en veille) et restez devant l'écran.
2. Cliquez sur **Appairer** : l'assistant explique les étapes et liste les protocoles à appairer.
3. Pour chaque protocole, l'Apple TV affiche un **code à 4 chiffres** : saisissez-le dans Jeedom (sur téléphone, le clavier numérique s'ouvre et le code est validé au 4e chiffre).
4. Les clés sont enregistrées et la connexion est relancée automatiquement, sans redémarrer le démon. Si l'Apple TV était encore désactivée (juste après la détection), elle est activée et rendue visible.

![Assistant d'appairage, étape AirPlay](../images/appairage-airplay.png)
![Assistant d'appairage, étape Companion](../images/appairage-companion.png)

Si le code ne s'affiche pas : vérifiez que la télé affiche bien l'Apple TV, et les réglages AirPlay de l'Apple TV (voir la partie « Prérequis »). Le code reste valable environ 3 minutes ; le bouton **Nouveau code** en redemande un. Quand tout est appairé, le bouton devient **Refaire l'appairage**.

**Désappairer** : supprimez l'équipement dans Jeedom (ses clés d'appairage sont supprimées avec lui), puis sur l'Apple TV, dans **Réglages > Télécommandes et appareils > App Remote et appareils**, sélectionnez « Jeedom AirPlay » puis **Oublier cet appareil**, et faites de même pour « Jeedom Companion » (« Jeedom » pour un appairage fait avant cette version).

Le widget HomePod
=================

![Widget HomePod en lecture](../images/homepod-widget.png)
![Panneau Info du widget HomePod, avec « Lecture via »](../images/homepod-info.png)

- **Pochette** du morceau sur un fond flouté. Elle est gardée quand la lecture s'arrête (Lecture relance ce morceau).
- **Barre de progression** sous la pochette ; au survol : position, durée, pourcentage et temps restant.
- **Indicateur** à côté de la pochette : égaliseur en lecture, animation de chargement après précédent / suivant ou quand l'appareil charge (20 s maximum), et indication quand le démon est arrêté.
- **Précédent / suivant** restent grisés jusqu'à ce que le morceau change.
- **Volume** : curseur circulaire et boutons + / -.
- **Panneau Info** (bouton *i*, en bas à gauche de la pochette) : grande pochette, titre, artiste et album (défilement si trop long), progression, un lien **Ouvrir dans Apple Music** quand le morceau vient d'Apple Music, ou **Ouvrir dans Spotify** quand il vient de Spotify (rien pour une radio ou un autre flux AirPlay), et « Lecture via … » quand le HomePod reçoit le son d'une Apple TV ou d'un autre HomePod. Se ferme avec la croix ou Échap (les textes restent sélectionnables pour les copier).
- **Panneau Sorties** (bouton en haut à gauche de la pochette) : voir « Sorties audio (multiroom) » ci-dessous.
- **Panneau Radios** (bouton radio en haut à droite de la pochette) : voir « Webradios » ci-dessous.
- Utilisable **au clavier et avec un lecteur d'écran** ; textes traduits en anglais, allemand, espagnol, italien et portugais.
- Même widget sur le Dashboard et sur mobile ; sur écran tactile, les boutons ne restent plus « appuyés ».

Le widget Apple TV
==================

![Widget Apple TV en lecture](../images/atv-widget.png)
![Panneau Apps de l'Apple TV](../images/atv-apps.png)

- De la hauteur de **deux widgets HomePod** l'un sur l'autre, pour s'aligner avec eux sur le Dashboard.
- **Pochette** du morceau sur un fond flouté, avec la **télécommande** par-dessus (flèches au survol, sélection au centre). En bas à droite de la pochette, l'**icône Apple** ouvre le morceau dans Apple Music (seulement pour un morceau d'Apple Music, pas pour un film ou une série), et l'**icône Spotify** l'ouvre dans Spotify pour un morceau de Spotify.
- Sous la pochette : une **jauge d'avancement** qui avance pendant la lecture (au survol ou au toucher : position, durée et temps restant), puis titre, artiste et album (défilement si trop long), et le type de média.
- **Indicateur** : égaliseur en lecture, animation de chargement après précédent / suivant ou quand l'appareil charge (20 s maximum), et indication quand le démon est arrêté.
- Boutons Menu, Accueil, lecture, précédent / suivant (grisés jusqu'au changement de morceau sur écran tactile), chaîne + / -, volume + / -.
- Quand l'Apple TV envoie son son à des **HomePod** (sortie audio par défaut, ou AirPlay depuis le Centre de contrôle ou l'app Musique), son volume est celui de ces HomePod : + / - montent ou baissent chaque HomePod du même pas, le **Variateur Volume** les met tous au même niveau, et le volume affiché est leur moyenne. En **Home Cinéma** (Apple TV 4K 4e génération, réglé dans l'app Maison), le volume de l'Apple TV est celui de ses HomePod ; si un autre HomePod est ajouté, le Home Cinéma compte comme une enceinte de plus dans la moyenne. Voir aussi le réglage **Home Cinéma** de l'Apple TV.
- En haut à gauche de la pochette : bouton du panneau **Sorties**, voir « Sorties audio (multiroom) » ci-dessous.
- En haut : allumer / mettre en veille, l'application en cours, et le bouton du panneau **Apps** : application en cours, liste pour lancer une application, bouton **Actualiser la liste** (appairage Companion nécessaire). Le panneau descend sur la partie haute du widget (tous les boutons restent visibles) et se ferme après le lancement d'une app ou avec Échap.
- Utilisable **au clavier** et avec un lecteur d'écran ; textes traduits.
- Sur Apple TV 3 : pas de veille, de chaînes, de lancement d'apps, de lien Apple Music ni de grisage aléatoire / répétition, mais un bouton Rafraîchir.

Webradios
=========

Les HomePod peuvent jouer une webradio, envoyée par le démon en AirPlay audio. Les radios ne sont pas proposées sur les Apple TV : envoyée à une Apple TV qui sort sur des HomePod, la radio s'y met en pause (le son AirPlay relayé par l'Apple TV ne suit pas).

- **Panneau Radios** du widget HomePod (bouton radio en haut à droite de la pochette) : vos radios, choisies dans la configuration du plugin, dans votre ordre, avec leur logo, et un champ de recherche quand la liste est longue. Un toucher lance la radio. La radio en cours est mise en avant, avec un bouton pour l'arrêter. Le panneau se ferme avec la croix ou Échap.
- Pendant la lecture, le **logo de la radio** devient la pochette du widget, et son nom s'affiche sur le widget comme sur le HomePod. Quand la radio s'arrête, la pochette d'avant revient et le widget reprend ce que joue le HomePod.
- La radio ne joue **que sur le HomePod où on l'envoie** : ni sur les autres HomePod d'un groupe multiroom, ni sur l'autre HomePod d'une paire stéréo (les HomePod ne relaient pas ce son aux autres enceintes). Pendant la radio, le panneau **Sorties** est figé et les commandes de sorties sont refusées, pour ne pas afficher des enceintes qui auraient l'air de jouer sans rien diffuser.
- Pendant une radio de vos radios, **Suivant** et **Précédent** passent à la radio suivante ou précédente de la liste (après la dernière, on revient à la première), depuis le widget comme depuis un scénario.
- La radio joue **sans limite de durée**. Elle s'arrête avec **Pause** ou **Bouton Stop**, le bouton du panneau Radios, une autre radio, ou quand l'appareil joue autre chose (AirPlay depuis l'iPhone, Siri…). **Lecture** envoie ensuite une simple commande Lecture à l'appareil, qui décide quoi rejouer.
- Dans un scénario : commande **Radio**, en choisissant la station dans la liste. On peut aussi lui donner le **nom** d'une station.
- Une adresse de flux qui n'est pas dans la liste se lance avec la **Commande Personnalisée** : `stream_file=https://icecast.radiofrance.fr/franceinter-midfi.mp3`. Si l'adresse est celle d'une radio de la liste, son logo s'affiche aussi.

Les logos sont téléchargés une fois par Jeedom et servis depuis Jeedom (pas d'appel à des sites tiers à chaque affichage). Une radio sans logo affiche une icône de radio.

Annonces avec homepTalk
=======================

Avec le plugin **homepTalk**, ses annonces sur les HomePod (commande **Parle**, sons) passent automatiquement par aTVremote quand il est installé et que son démon tourne. Rien à régler.

- **Plus rapides** : l'annonce part en 1 à 3 secondes après l'action.
- Pendant l'annonce, le widget affiche **Annonce** comme type de média, le texte annoncé en titre et l'**icône de homepTalk** en pochette.
- Après l'annonce, le volume revient et **ce qui jouait reprend** : musique, radio, son envoyé par une Apple TV, film du Home Cinéma. Un HomePod qui faisait partie d'un groupe multiroom y est remis.
- **Paire stéréo** : l'annonce sort du HomePod qui mène la paire. **Home Cinéma** : elle sort d'un HomePod de l'avant, et son volume s'applique à tout le Home Cinéma le temps de l'annonce ; le film se met en pause puis reprend.
- **Plusieurs annonces à la suite** sont jouées l'une après l'autre, et ce qui jouait avant la première reprend après la dernière (une musique en pause reste en pause).
- **Plusieurs Jeedom sur les mêmes HomePod** : une annonce coupée par un autre Jeedom (ou par un iPhone, un Mac…) est rejouée depuis le début dès que le HomePod est libre, pendant 30 secondes au plus. Quand c'est un autre Jeedom qui joue, son nom s'affiche dans le widget : donnez un nom différent à chacun (**Réglages → Système → Configuration**, « Nom de votre Jeedom »).
- **Pause** ou **Bouton Stop** arrêtent l'annonce.
- Annonce sur le seul HomePod qui mène un groupe multiroom pendant de la musique Apple Music : la musique peut reprendre sur une autre chanson.

Aléatoire et répétition
=======================

Ils ne sont utilisables que si la source les accepte. Par exemple, Apple Music lu directement sur un HomePod ne les accepte pas : le HomePod répond « ok » mais ne change rien. Le plugin relit les fonctions disponibles après chaque changement de morceau ou d'application, et **grise** les boutons quand ils sont indisponibles (ils restent cliquables : un clic revérifie).

Notifications
=============

- Une commande indisponible pour la source en cours (bouton grisé) affiche une **notification** sur le Dashboard, sans erreur dans le log ; une vraie erreur (appareil qui refuse, pas de réponse, paramètre invalide) est une erreur de la commande, visible aussi dans le centre de messages et le log des scénarios.
- Une commande lancée alors que le démon est **arrêté** affiche « démon aTVremote arrêté, commande non envoyée ».

Onglet Commandes
================

Toutes les commandes ne sont pas affichées par défaut : vous pouvez les renommer, les afficher ou non, les réorganiser.

Infos
-----

- **Statut** : état en clair : Lecture en cours, En pause, Stoppé, Chargement en cours, Avance / Recul rapide, Inactif, Aucun Media.
- **Lecture en cours** : binaire, 1 si l'appareil joue.
- **Hors Veille** (Apple TV 4 et plus) : binaire, 1 si l'Apple TV est allumée.
- **Titre**, **Artiste**, **Album**, **Genre**, **Type Media** : informations sur la lecture en cours, si disponibles. **Type Media** vaut « Musique », « Vidéo », « TV » ou « Annonce ».
- **Position** : position et durée, par exemple `5s/03:50 (2%)`.
- **URL Artwork** : chemin de la pochette.
- **Répétition** / **Répétition Humain**, **Aléatoire** / **Aléatoire Humain** : état des modes.
- **App Active** : identifiant de l'application qui joue (par exemple `com.apple.Music`).
- **Info Volume** : volume de 0 à 100.
- **Hash** (masquée) : identifiant du morceau.
- Masquées, utilisées par le widget et utilisables en scénario :
  - **Aléatoire disponible**, **Répétition disponible** (HomePod, Apple TV 4 et plus) : 1 si la source en cours les accepte ;
  - **Identifiant iTunes** (HomePod, Apple TV 4 et plus) : identifiant iTunes Store du morceau (`-` pour les autres sources) ;
  - **Sorties audio** (HomePod, Apple TV 4 et plus) : appareils qui diffusent le son de cet appareil, séparés par des virgules, avec leur nom dans Jeedom (par exemple `Salon TV, Salon (Airplay), Salon (2) (Airplay)`) ;
  - **Lecture via** (HomePod) : nom de l'Apple TV ou du HomePod qui envoie son son à ce HomePod, vide sinon ;
  - **Sorties audio (détail)** (HomePod, Apple TV 4 et plus) : état du panneau Sorties en JSON (appareil piloté, sorties possibles, sorties actuelles avec leur volume).

Ces deux infos sont créées à la sauvegarde de l'équipement (la mise à jour du plugin le fait pour tous). Le lien entre une sortie audio et un équipement Jeedom se fait par l'identifiant de sortie de l'appareil, enregistré à sa connexion : un appareil pas encore connecté apparaît sous le nom donné par l'Apple TV.

Sorties audio (multiroom)
-------------------------

Le panneau **Sorties** des widgets Apple TV (4 et plus) et HomePod choisit les HomePod qui diffusent le son de l'appareil, comme le sélecteur AirPlay de l'iPhone :

- une ligne pour l'appareil lui-même (**Télévision (HDMI)** pour une Apple TV, **Home Cinéma** ou **Sortie par défaut** pour une Apple TV avec des HomePod liés, ou le nom du HomePod), puis une ligne par HomePod connu de Jeedom ;
- la case ajoute ou retire l'enceinte de la sortie, le curseur règle son volume quand elle en fait partie ;
- un HomePod reste toujours dans sa propre sortie (sa ligne est toujours cochée, seul son volume se règle) ; pour une Apple TV, la dernière sortie ne peut pas être retirée ;
- le panneau suit les changements faits ailleurs (iPhone, télécommande, scénario) ;
- **paire stéréo** de HomePod : elle joue comme une seule enceinte ; ses deux HomePod sont cochés ou décochés ensemble, et ajouter ou retirer l'un ajoute ou retire la paire. Une paire refuse souvent le premier ajout : le plugin réessaie une fois. Le widget d'un HomePod en paire affiche une **chaîne** en bas à droite, avec l'autre HomePod de la paire en infobulle, et les deux widgets affichent le même morceau. Une paire créée ou défaite dans l'app Maison est vue tout de suite ;
- un HomePod qui reçoit le son d'un autre appareil (« Lecture via … ») ne peut pas créer son propre groupe : son panneau affiche et règle la sortie de cet appareil (par exemple « AppleTV test · Télévision (HDMI) » en tête), comme sur l'iPhone. Ses commandes de sorties aussi.

![Panneau Sorties d'une Apple TV : deux HomePod cochés avec leur volume](../images/atv-sorties.png)
![Panneau Sorties d'une Apple TV avec Home Cinéma : ligne Home Cinéma toujours cochée](../images/atv-sorties-home-cinema.png)

Les HomePod liés à une Apple TV (Home Cinéma, sortie audio par défaut) ne sont pas proposés séparément : ils forment la ligne **Home Cinéma** ou **Sortie par défaut**, toujours cochée. Ils ne peuvent pas non plus être retirés par les commandes de scénario. Ils sont réservés à leur Apple TV : le Home Cinéma ne joue que comme une seule destination, ses HomePod n'apparaissent pas dans les panneaux Sorties ni les commandes des autres appareils. Un HomePod apparaît dans les listes dès que le plugin s'y est connecté une première fois. Les mêmes actions existent en commandes pour les scénarios (voir « Multiroom dans les scénarios » ci-dessous).

Actions
-------

- **Rafraichir** : relit l'état de l'appareil.
- **Bouton Lecture**, **Bouton Pause**, **Bouton Stop**, **Bouton Précédent**, **Bouton Suivant**.
- **Bouton Aléatoire ON / OFF**, **Bouton Répétition Tout / Piste / OFF**.
- **Bouton Volume + / -**, **Variateur Volume** (HomePod).
- Apple TV 4 et plus :
  - **Bouton On / Off** : sortie de veille, mise en veille ;
  - **Bouton Haut / Bas / Gauche / Droit / Sélection**, **Bouton Menu**, **Bouton Home** : télécommande ;
  - **Bouton Chaîne Haut / Bas** ;
  - **MàJ Liste App** et **Lancer App** : liste des applications installées et lancement de l'une d'elles (appairage Companion nécessaire).
- **Radio** (HomePod, masquée) : lance une radio de la liste, voir « Webradios ».
- Sorties audio (HomePod, Apple TV 4 et plus), masquées, pour les scénarios :
  - **Ajouter une sortie** / **Retirer une sortie** : HomePod à choisir dans la liste ;
  - **Définir les sorties** : noms des équipements séparés par des virgules (par exemple `Salon TV, Cuisine (Airplay)`), le nom de l'appareil lui-même compris s'il doit continuer à jouer ;
  - **Volume d'une sortie** : `équipement:volume` (par exemple `Cuisine (Airplay):30`).
- **Commande Personnalisée** (masquée) : envoie une ou plusieurs commandes pyatv brutes, séparées par `|` (par exemple `features`, `set_volume=30|volume`, ou `stream_file=<adresse d'un flux>` pour une webradio).

Multiroom dans les scénarios
----------------------------

Les commandes de sorties sont masquées sur le widget mais disponibles dans les scénarios, comme toutes les commandes masquées. Elles se lancent sur l'appareil qui envoie le son (l'Apple TV, ou le HomePod qui joue) ; lancées sur un HomePod qui reçoit le son d'un autre appareil (« Lecture via … »), elles agissent sur la sortie de cet appareil, comme son panneau Sorties.

Une enceinte se désigne par le **nom de son équipement** dans Jeedom (sans l'objet : `Cuisine (Airplay)`, pas `[Cuisine][Cuisine (Airplay)]`, majuscules indifférentes) ou par son identifiant d'équipement. Le nom de l'appareil lui-même désigne sa propre sortie : la télévision (HDMI) pour une Apple TV, son Home Cinéma s'il en a un.

Exemples, avec une Apple TV `Salon TV` et des HomePod `Cuisine (Airplay)`, `Chambre (Airplay)`, `Bureau (Airplay)` :

- **Envoyer aussi la musique dans la cuisine** : action `#[Salon][Salon TV][Ajouter une sortie]#`, choisir `Cuisine (Airplay)` dans la liste.
- **L'enlever** : action `#[Salon][Salon TV][Retirer une sortie]#`, choisir `Cuisine (Airplay)`.
- **Fixer tout le groupe d'un coup** : action `#[Salon][Salon TV][Définir les sorties]#` avec le message `Salon TV, Cuisine (Airplay), Chambre (Airplay)` (la télé et deux HomePod). Sans `Salon TV`, la télé ne joue plus et seuls les HomePod indiqués jouent : `Cuisine (Airplay), Chambre (Airplay)`. Les enceintes absentes de la liste sont retirées, sauf celles qui restent toujours dans la sortie (le HomePod qui joue, le Home Cinéma d'une Apple TV).
- **Régler le volume d'une seule enceinte du groupe** : action `#[Salon][Salon TV][Volume d'une sortie]#` avec le message `Cuisine (Airplay):25`. Le **Variateur Volume** de l'Apple TV, lui, met toutes ses enceintes au même niveau, et **Volume + / -** les monte ou les baisse toutes du même pas.
- **Grouper deux HomePod sans Apple TV** : la musique part du HomePod qui joue ; action `#[Bureau][Bureau (Airplay)][Ajouter une sortie]#`, choisir `Chambre (Airplay)`. Le HomePod qui joue reste toujours dans sa propre sortie.

Pour savoir où part le son, dans une condition :

- `#[Salon][Salon TV][Sorties audio]# matches "/Cuisine/"` : la cuisine fait partie de la sortie de l'Apple TV ;
- `#[Cuisine][Cuisine (Airplay)][Lecture via]# == "Salon TV"` : le HomePod de la cuisine joue le son de l'Apple TV (vide quand il joue son propre son).

Ces deux infos sont aussi des déclencheurs : un scénario lancé sur **Sorties audio** réagit aux changements faits depuis Jeedom, l'iPhone ou la télécommande.

En cas de problème, la commande s'arrête avec un message dans le scénario : enceinte inconnue (nom mal écrit, ou HomePod jamais connecté par le démon), HomePod du Home Cinéma d'une Apple TV (il ne joue qu'avec elle), ou sortie qui ne peut pas être retirée (le HomePod lui-même, le Home Cinéma).

FAQ
===

**Le démon ne démarre pas ou rien ne remonte.**
Relancez les dépendances, redémarrez le démon en mode debug et regardez le log **aTVremote_deamon**. La ligne de démarrage indique la date de son fichier et la version de pyatv, puis chaque appareil doit afficher « Connecté avec succès ! ».

**Aléatoire / répétition ne font rien.**
La source ne les accepte pas (par exemple Apple Music joué directement sur le HomePod) : les boutons sont grisés. Voir la partie « Aléatoire et répétition ».

**Mon Apple TV récente apparaît avec un OS inconnu ou sans commandes.**
Relancez une détection après la mise à jour du plugin : les modèles trop récents pour pyatv sont maintenant reconnus.

**Une radio n'est pas dans la liste.**
Cherchez-la par son nom dans **Ajouter des radios**, dans son pays (la recherche y porte sur toutes les radios) ou avec « Tous les pays ». Si elle est grisée ou si le test indique de l'AAC, elle ne diffuse que dans ce format, que le plugin ne lit pas. Si vous connaissez l'adresse d'un flux MP3, lancez-la avec la **Commande Personnalisée** (`stream_file=…`).

**La radio s'arrête toute seule.**
Un autre son a pris la place sur le HomePod (AirPlay depuis un iPhone, Siri, Apple Music, ou une Apple TV qui a ce HomePod comme sortie audio et qui le reprend), ou le flux de la radio s'est coupé : le log **aTVremote_deamon** indique « Flux interrompu » avec la raison.

**« Lancer App » ne fait rien ou affiche une erreur.**
Le lancement demande l'appairage Companion. Si l'app est **déchargée** (réglage tvOS « Décharger les apps inutilisées ») ou pas installée, l'Apple TV refuse de l'ouvrir : la commande affiche alors une erreur. Réinstallez l'app depuis l'Apple TV, puis réessayez.
