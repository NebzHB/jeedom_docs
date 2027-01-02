---
layout: default
lang: fr_FR
title: Plugin Homebridge
description: Documentation du plugin Homebridge
---

>**Si vous cherchez à intégrer les périphériques Homekit en réseau dans Jeedom, ce n’est pas le bon plugin, dans ce cas, il faut utiliser [#plugin-hkControl](https://nebzhb.github.io/jeedom_docs/plugins/hkControl/fr_FR/){:target="_blank" rel="noopener"} !!**

Présentation Homebridge
=======================

*Le plugin Homebridge* est un démon qui permet d’interagir avec un système domotique via l’assistant vocal Siri sous iOS. Le HomeKit a été introduit depuis iOS 8, mais est véritablement opérationnel depuis iOS 10 via l’application Maison. 

![homekit-logo](../images/homekit-logo.jpg)

Le plugin Homebridge de Jeedom permet donc d’exposer des équipements Jeedom qui seront vus comme des accessoires compatibles au protocole *HomeKit*.

Il peut aussi les exposer en *Matter*, le standard commun à Apple, Google, Amazon et Samsung : vos équipements Jeedom se pilotent alors aussi depuis **Google Home**, **Amazon Alexa**, **Samsung SmartThings** ou toute autre application compatible. Voir [Ajout de Jeedom dans Matter](#ajout-de-jeedom-dans-matter).

>Homebridge n'est pas officiellement supporté par Apple. A tout moment, Apple peut bloquer ce protocole.

Que peut-on faire avec Homebridge ?
---------------------------------

![schemaHomebrdige](https://market.jeedom.com/filestore/market/plugin/images/homebridge_screenshot1.png)

Homebridge peut s'utiliser avec une application compatible HomeKit (Maison ou Eve) ou avec l'assistant vocal Siri.

Depuis iOS 10, l'application Maison (inclue par défaut avec iOS) permet le pilotage d'équipements compatibles HomeKit. Il existe aussi l'application Eve qui permet d'afficher beaucoup plus de types génériques et des graphiques pour certains (si l'option est cochée dans la configuration du plugin)

![cuisine-homekit](../images/cuisine-01.png) ![cuisine-homekit](../images/salon-01.png) ![cuisine-homekit](../images/salle-de-bain-01.png)

Les équipements peuvent être classés par pièce. Il est également possible de mettre des accessoires en favoris sur la page d'accueil. Une page spécifique indique l'ensemble des états des accessoires.

![piece-homekit](../images/piece-homekit.jpg) ![piece-homekit](../images/accueil-01.png) ![etat](../images/etat.png)

Beaucoup d'accessoires sont pris en charge.

![garage-homekit](../images/acchb.png)

Siri peut aussi interagir. Il répond aux questions et fait des actions.  

![siri-01](../images/siri-01.jpg) ![siri-02](../images/siri-02.jpg)

Le plugin prend en charge les scénarios. Il est possible de les exécuter directement depuis l'app Maison d'Apple.

HomeKit a l'avantage d'être utilisable à l'extérieur du domicile. Seule condition: il faut disposer d'un concentrateur. 
L'AppleTV et le HomePod peuvent servir de concentrateur (Plus l'iPad depuis la nouvelle infrastructure homekit de 16.2). Pour cela, ils doivent être connectés au même compte iCloud.
>Pour un fonctionnement optimal, il est recommandé d'utiliser une AppleTV ou un Homepod en tant que concentrateur. Ces équipements étant alimentés sur secteur, ils sont beaucoup plus fiables. 

>HomeKit est le nom officiel du protocole développé par Apple. Homebridge est son équivalent Open Source développé par nfarina. Ce dernier a étendu le projet HAP-NodeJS qui est le moteur d'Homebridge.

Installation et activation du plugin Homebridge
==============================================

Le plugin Homebridge doit être installé via le market Jeedom.

![pluginHB](../images/pluginHB.png) ![pluginHB](../images/pluginHB2.png)

Une fois le plugin installé, il suffit de l'activer en cliquant sur "Activer".

![activationHB](../images/activationHB.png)

Installation des dépendances
----------------------------

Les dépendances sont installées automatiquement par Jeedom dans les 5 min. Elles seront également réinstallées lors d'une mise à jour du plugin si besoin.

![installationDep](../images/installationDep.png)

*Le temps d'installation des dépendances peut varier en fonction du matériel utilisé.*

Une fois les dépendances installées, le démon se lance (dans les 5 min). Si le statut n'est pas sur "OK", il faut cliquer sur "(Re)Démarrer".

>**Jeedom en container Docker** : le container doit être en réseau *host*, sinon l'application Maison ne trouve pas le pont (pour Matter, un réseau *macvlan* avec IPv6 activé convient aussi). Si le container ne fait pas tourner systemd, le plugin lance et surveille Homebridge lui-même (ainsi que D-Bus et avahi) : il n'y a rien à configurer.

![demon-homebridge](../images/demon-homebridge.png)

Mise à jour manuelle des dépendances
------------------------------------

Pour mettre à jour manuellement les dépendances, il faut cliquer sur "Relancer".

![dependances-homebridge](../images/dependances-homebridge.png)

Fichiers LOG
------------

Les fichiers log permettent d'analyser pas à pas l'activité interne du processus et ses interactions avec son environnement.

Ces fichiers peuvent être nécessaires en cas de dysfonctionnement du plugin.

![log](../images/log.png)

* Homebridge : Historise toutes les communications avec le démon Homebridge.

* Homebridge_daemon : Historise les actions effectuées par Homebridge (par exemple si un accessoire est envoyé à Homebridge mais n'apparaît pas dans l'application Maison, c'est ici qu'il faut aller voir).

* Homebridge_dep : Historise toutes les étapes de l'installation des dépendances. Si le démon refuse de démarrer par exemple, un coup d'oeil peut aider).

* Homebridge_start : Contient le log de création des équipements dans homekit, il peut vous indiquer la raison pour laquelle un équipement n'apparait pas ou pas bien dans homekit

* Homebridge_historique : Garde, d'un démarrage du démon à l'autre, la date de ce qui a changé et qui peut agir sur Homebridge. Il aide à comprendre pourquoi un accessoire a quitté sa pièce ou ne fonctionne plus comme avant. Il est aussi affiché dans le DebugInfo, le plus récent en premier.
  * Accessoires ajoutés, retirés ou recréés dans Maison, avec la raison (décoché, désactivé, nom changé…).
  * Types génériques, réglages des commandes (inversion, minimum, maximum…) et réglages de la fenêtre de la pièce (garage, qualité d'air, boutons, modes…).
  * Configuration du plugin (sans les codes ni les mots de passe) et versions installées.
  * Il est seulement indicatif : les pièces et les automatisations sont enregistrées par Apple, le plugin ne peut pas les remettre. Les valeurs des commandes n'y sont pas, elles sont dans l'historique de Jeedom.

* DebugInfo : Il ne s'agit pas vraiment d'un Log mais plutôt d'informations de debuggage qui peuvent aider à diagnostiquer votre problème.  Pour avoir ces informations, il faut passer les logs du démon en "Debug" ou en "Info" puis actualiser la fenêtre (F5). A côté de "Configuration" dans le plugin Homebridge, vous avez l'icône DebugInfo qui est apparue. Il vous suffit de cliquer dessus.
  * En haut, un résumé reprend l'état du bandeau de la page de configuration (problèmes, versions, nombre d'accessoires).
  * Chaque catégorie se déplie d'un clic et a son propre bouton de copie ; les plus lentes (Avahi, cache Homebridge…) se remplissent quelques secondes après l'ouverture.
  * Le champ *Filtrer les équipements* (nom ou id) ne garde que l'équipement concerné, ses commandes, sa pièce et son accessoire dans le cache Homebridge.
  * Le *Cache Homebridge* est résumé (une ligne par accessoire) ; filtrez pour voir un accessoire en entier, ou *Télécharger* pour le fichier complet.
  * *Copier pour le forum* prépare un message à coller tel quel sur le forum, une catégorie par bloc dépliable ; avec un filtre, seules les données de l'équipement filtré sont copiées.
  * Les mots de passe, jetons, clés et le PIN sont masqués, et les codes d'appairage (dernière section) ne sont jamais copiés pour le forum.

![ExempleDebugInfo](../images/debugInfo.png)

Configuration du plugin Homebridge
=================================

Création du pont Homebridge
--------------------------

Pour créer le pont Homebridge, il faut aller dans la rubrique "Gestion", et cliquer sur "Configuration".

![gestion](../images/gestion.png)

La page de configuration est organisée en sections : le bandeau d'état en haut, puis **Appairage**, **Options**, **Outils** et **Dépannage** (repliée, cliquez sur son titre pour l'ouvrir).

![page-configuration](../images/hb2-matter-page-configuration.png)

### Bandeau d'état

En haut de la page, le bandeau indique si Homebridge peut fonctionner. Sa couleur suit le problème le plus grave :

* vert, *Tout est en ordre* ;
* orange, *À vérifier* ;
* rouge, *Problème* (ou *Problèmes* s'il y en a plusieurs).

Tous les problèmes trouvés sont listés en dessous, du plus grave au moins grave, avec une icône rouge ou orange. Quand c'est possible, un bouton permet de corriger directement (*Redémarrer le démon*, *Relancer avahi*). Si le démon est arrêté, démarrez-le avec le bouton du cadre **Démon** de Jeedom, juste au-dessus. Le bandeau vérifie notamment :

* l'adresse interne de Jeedom (invalide ou en https) et que Jeedom répond à Homebridge (IP blanches) ;
* que le démon tourne, qu'il ne redémarre pas en boucle et que Homebridge ne plante pas ;
* que homebridge-jeedom répond, et en combien de temps ;
* le **nombre d'accessoires** du pont : HomeKit en accepte 149 au maximum, au-delà le pont est refusé ;
* les **modifications pas encore prises en compte** (options, plateformes, équipements, types génériques, pièces, équipements envoyés ou non à Homebridge…) : redémarrez le démon pour les appliquer ;
* qu'avahi et D-Bus tournent : sans eux, le pont n'est pas annoncé sur le réseau et l'application Maison ne le trouve pas ;
* les erreurs de la dernière heure dans les logs homebridge et homebridge_daemon, et l'échec éventuel de la dernière installation des dépendances (log homebridge_dep) ;
* que Config-UI-X répond ;
* pour **Matter** : IPv6 actif sur l'interface réseau de Jeedom, réseau du container Docker, concentrateurs (HomePod, Apple TV) joignables en IPv6, heure du système synchronisée et pont Matter démarré (voir [Le réseau](#le-réseau)) ;
* les nouvelles dépendances disponibles, GMP, la mémoire ;
* pour information : le debug intégré de Homebridge, le terminal de Config-UI-X ou le log du plugin en debug laissés actifs.

Sous les messages, des pastilles résument l'état (survolez-les pour le détail) :

* l'adresse par laquelle Homebridge joint Jeedom (127.0.0.1, sur la même machine), le temps de réponse de homebridge-jeedom et le nombre d'accessoires du pont avec une jauge (verte, orange à l'approche de 149, rouge au-delà) ;
* les versions de Homebridge, Config-UI-X, Node.js (celui intégré à Homebridge) et homebridge-jeedom, cette dernière en orange quand une nouvelle version est disponible.

Les simples informations (log en debug, terminal Config-UI-X actif…) apparaissent en pastilles bleues à droite du titre.

Le bandeau et l'état d'appairage se mettent à jour tout seuls toutes les 5 secondes (les contrôles les plus lourds, toutes les minutes) : après une correction ou un appairage depuis l'iPhone, inutile de rafraîchir la page.

Ces contrôles sont aussi repris dans la page **Santé** de Jeedom (lignes *Accès interne de Jeedom*, *Accessoires sur le pont HomeKit* et *Contrôle Homebridge*, sans les simples informations) et dans les informations de debug (page d'infos du plugin et message préparé par le bouton *Communauté*).

### Appairage

Pour créer le pont, il suffit de lui donner un nom et un code "PIN". Le pont Matter est créé en même temps, avec ses propres codes.

![homekit-non-appaire](../images/hb2-homekit-non-appaire.png)

* *Nom Homebridge* : Permet de nommer le pont Homebridge (HomeKit et Matter). Il doit être unique sur le réseau.


>Le changement de nom Homebridge peut obliger à retirer puis rajouter le pont dans l'application Maison (pièces, scènes et automatisations à refaire), et de même dans vos applications Matter : si le pont est déjà appairé, une confirmation le rappelle quand vous modifiez le nom.

* Le bloc **HomeKit** affiche le *PIN Homebridge* et le *QR code* du pont : l'un ou l'autre se scanne avec l'iPhone depuis l'application Maison (+ > Ajouter un accessoire).

* *PIN Homebridge* : Permet de personnaliser le code PIN Homebridge (format XXX-XX-XXX). Il n'est pas nécessaire de le modifier, cela n'ajoute aucune sécurité.

* À côté du titre HomeKit, une étiquette indique si le pont est déjà ajouté dans l'application Maison : verte *Appairé* ou grise *Pas encore appairé*. Une fois appairé, un rappel s'affiche sous le PIN et le QR code : les caméras, plateformes et accessoires supplémentaires s'ajoutent avec le PIN, pas avec le QR code.

![homekit-appaire](../images/hb2-homekit-appaire.png)

* Le bloc **Matter**, à côté, affiche le *Code d'appairage manuel* et le *QR code* du pont Matter, à utiliser dans Google Home, Amazon Alexa, Samsung SmartThings… Ces codes sont créés par Homebridge et ne se modifient pas. L'étiquette indique si le pont est déjà appairé et avec combien de contrôleurs, et des pastilles sous les codes montrent lesquels. Voir [Ajout de Jeedom dans Matter](#ajout-de-jeedom-dans-matter).

![matter-appaire](../images/hb2-matter-appaire.png)


>Pour HomeKit, les PIN suivants ne sont pas acceptés par Apple : 000-00-000, 111-11-111 -> 999-99-999, 123-45-678, 876-54-321. Son changement obligera la reconfiguration des applications HomeKit.

### Options

* *Interface(s) Homebridge* : Affiché si Jeedom a plusieurs interfaces réseau (ou si une interface a déjà été cochée), une par ligne avec son adresse IP : interface(s) sur lesquelles Homebridge écoute. Si vous n'en sélectionnez pas, Homebridge décide pour vous. Si vous en sélectionnez plusieurs, attention aux boucles. Une interface cochée qui n'existe plus est affichée en rouge (*absente*) pour pouvoir la décocher.

* *Envoyer les nouveaux équipements Jeedom dans Homebridge par défaut* : en décochant cette case, tout nouvel équipement ajouté à Jeedom ne sera pas ajouté à Homebridge au prochain redémarrage du démon. Il faudra cocher manuellement la case devant le nom de l'équipement (voir chapitre suivant). Coché par défaut pour coller au précédent comportement.

* *Activer les graphiques dans Eve* : Permet de relever les données pour être utilisées dans Eve en tant que graphiques. (Aucun support) Fonctionne pour : température, humidité, pression, luminosité, qualité de l'air, mouvement, porte/fenêtre, lumière, interrupteur, scénario, puissance et thermostat. Un équipement avec plusieurs capteurs affiche tous ses graphiques.  Les graphiques ont été développés par ingénierie inversée des composants Elgato Eve et il peut y avoir des incohérences. Les données des graphiques sont les données collectées lorsque le démon Homebridge est démarré, il peut donc manquer certaines informations. Les graphiques sont uniquement à titre informatif.

* *Activer le debug intégré de Homebridge et de ses plugins* : très verbeux, à n'activer que pour un diagnostic. Active le mode de debug complet de Homebridge et des autres plugins (mode DEBUG=* de Homebridge, un redémarrage du démon est nécessaire). Il est séparé du niveau de log du plugin pour garder le log lisible, même en debug.

* *Afficher les logs internes Matter* : ajoute dans le log homebridge_daemon les messages internes du moteur Matter de Homebridge (lignes `[Matter/...]`). Très verbeux, à n'activer que pour un diagnostic. Décoché, seules ses erreurs restent affichées. Un redémarrage du démon est nécessaire.

* *Activer Terminal dans Config-UI-X* : Donne accès à un terminal (shell) depuis l'interface Config-UI-X. Risque de sécurité : à ne cocher qu'en cas de besoin.

### Outils

* *Ouvrir Config-UI-X* : lance l'interface homebridge-config-ui-x (pré-installée et configurée) dans un nouvel onglet, après un message qui rappelle ce qui est repris ou non. Les modifications faites dans cette interface sont reprises au prochain redémarrage de Homebridge, sauf :
  * le pont Homebridge (nom, PIN, Matter…) : à modifier dans la page de configuration du plugin ;
  * le plugin homebridge-jeedom, géré par le plugin Jeedom ;
  * le plugin Config-UI-X lui-même ;
  * la mise à jour de Homebridge, plus que déconseillée (elle installe un second Homebridge sur votre système) : relancez plutôt les dépendances du plugin, elles remettront tout en ordre si vous l'avez fait ;
  * si vous utilisez le plugin hkControl, les ponts des équipements exposés via Homebridge (plateforme HkControl) : ils sont recréés à chaque redémarrage, modifiez-les dans hkControl (*Exposer via Homebridge*).

  Config-UI-X n'est accessible que depuis votre réseau local (port 33221). Si vous ne voyez pas l'interface, tentez avec http://votreIP:33221/

> **IMPORTANT** : l'interface Config-UI-X demande toujours de se connecter (l'option pour désactiver l'authentification a été retirée : cette interface est accessible depuis tout votre réseau et permet de modifier Homebridge). Si vous ne vous êtes jamais connecté, c'est par défaut : Utilisateur : admin et mot de passe : admin. **Changez ce mot de passe** dans Config-UI-X, le menu trois points en haut à droite > Comptes Utilisateurs. Si vous vous êtes déjà connecté avant, votre cookie reste valide tant que vous ne vous êtes pas déconnecté.

* *Plugins pour Homebridge* : Permet d'installer et gérer d'autres plugins Homebridge (modules npm homebridge-xxx). Lisez la documentation de chaque plugin avant de l'ajouter. La fenêtre affiche les versions de Node.js et de Homebridge utilisées, puis :
  * *Installer un plugin* : tapez son nom (`xxx`, `homebridge-xxx` ou `@auteur/homebridge-xxx`) puis *Rechercher*. Une fiche indique sa dernière version, sa description, des liens vers sa page npm et son GitHub, et s'il annonce être compatible avec votre Node.js et votre Homebridge. Cliquez ensuite sur *Installer* ;
  * *Plugins installés* : une carte par plugin, avec sa version, ses liens npm / GitHub, sa description et le bouton *Désinstaller*. Les mises à jour sont vérifiées automatiquement à l'ouverture (« vérification… » à côté de la version, npm est lent) : le liseré de la carte passe au vert si le plugin est à jour, à l'orange si une nouvelle version existe, et le bouton *Mettre à jour* n'apparaît que dans ce cas. *Vérifier les mises à jour* relance la vérification ;
  * *Configurer* (sur les plugins qui proposent un formulaire, la plupart) : ouvre la page Plugins de Config-UI-X, où le plugin se configure avec un formulaire, plus simple que de coller du JSON (réseau local seulement). Après l'installation d'un tel plugin, la fenêtre propose directement d'ouvrir Config-UI-X ; une fois le plugin configuré, redémarrez le démon. Coller sa configuration dans *Plateformes et accessoires* reste possible ;
  * pendant une installation, une mise à jour ou une désinstallation, un encadré « Installation de … » l'indique : ne fermez pas la fenêtre, cela peut prendre plusieurs minutes ;
  * à la désinstallation, si une plateforme ou un accessoire supplémentaire utilise ce plugin, la confirmation le signale et propose de supprimer aussi sa configuration (sans son plugin, Homebridge l'ignore ou refuse de démarrer) ;
  * en bas, en petit : les plugins gérés par le plugin Jeedom (homebridge-jeedom, Config-UI-X…), mis à jour avec les dépendances.

  Après une installation ou une désinstallation, la fenêtre propose de redémarrer le démon.

* *Plateformes et accessoires* : ouvre une fenêtre à deux onglets, *Plateformes* et *Accessoires*. Chaque configuration (fournie par la documentation de son plugin : homebridge-camera-ffmpeg ou homebridge-nest pour une plateforme, homebridge-freemote pour un accessoire par exemple) est dans son propre bloc :
  * le titre du bloc reprend son nom, avec le plugin qui la gère quand il est reconnu (« probable » s'il est seulement deviné d'après le nom) ;
  * chaque bloc est vérifié pendant la saisie : JSON invalide, tableau `"platforms"` collé en entier au lieu de l'objet qu'il contient, plateforme collée dans l'onglet Accessoires (ou l'inverse)… ;
  * *Mettre en forme* réindente le JSON, la flèche replie ou déplie le bloc, la corbeille le supprime ;
  * *Ajouter une plateforme* (ou *un accessoire*) crée un nouveau bloc vide ;
  * si le plugin propose un formulaire, le bouton *Configurer dans Config-UI-X* du bloc l'ouvre : c'est souvent plus simple. Ce qui est enregistré dans Config-UI-X est repris ici au redémarrage du démon.

  *Sauvegarder* enregistre les deux onglets (impossible tant qu'un bloc est en erreur), puis propose de redémarrer le démon.

>Ces deux outils sont des fonctions avancées, sans support : une confirmation est demandée avant de les ouvrir.

* *Importer des caméras* (affiché seulement si l'un de ces plugins est installé) : importe automatiquement les caméras dans les plateformes supplémentaires (BETA, à vérifier) :
  * *Du plugin Camera* : la caméra doit avoir le champ "URL de flux" rempli ;
  * *Du plugin Hikvision* ;
  * *De Synology Surveillance Station*.

>L'importation risque de vous faire un doublon si vous avez déjà inclu votre caméra précédemment, une fois importée, une caméra ne sera plus modifiée par cet import. (grace au "serialNumber").

>Réservé à un public averti. Il n'y aura aucun support pour ces configurations de plugins supplémentaires et imports.

### Dépannage

Les boutons de réparation ne sont pas visibles d'emblée : la section est repliée en bas de la page, **cliquez sur *Dépannage* pour la déplier** et faire apparaître les boutons (voir le bas de la capture de la page de configuration, au début de ce chapitre).

* *Réparer* : Recrée le pont HomeKit : nouvel identifiant, nouveau nom (« Jeedom Repaired xx »), cache des accessoires effacé. Le PIN ne change pas. Le pont Matter est recréé lui aussi, avec un nouveau QR code. Une confirmation explique ce qui va se passer.


>Retirez d'abord le pont de l'application Maison (Réglages de la maison > Ponts), et le pont Matter de chaque application où il est ajouté. Après la réparation, ajoutez-le à nouveau (QR code ou PIN) et replacez vos accessoires dans leurs pièces : les scènes et automatisations HomeKit qui les utilisaient sont à refaire.

>**Gardez le nouveau nom du pont** donné par la réparation, ne remettez pas l'ancien nom dans *Nom Homebridge*. Sur le réseau, le pont s'annonce par son nom (Bonjour/mDNS) et l'iPhone garde un moment cette annonce en mémoire. Si le nouveau pont reprend l'ancien nom, l'application Maison peut le confondre avec l'ancien : l'ajout échoue ou le pont reste introuvable. Un nom nouveau oblige tous les appareils à prendre la nouvelle annonce. Vous pouvez ensuite renommer le pont dans l'application Maison sans risque : ça ne change rien sur le réseau.

* *Réparer & réinstaller* : Répare comme *Réparer* (nouvel identifiant, nouveau nom à garder, cache supprimé), puis réinstalle complètement Homebridge et ses dépendances.

>A n'effectuer que sur conseil d'un membre du forum et il faut retirer le pont de l'application "Maison".

* *Réinstaller* : Réinstalle complètement Homebridge SANS toucher au pont (identifiants et cache conservés).

>A n'effectuer que sur conseil d'un membre du forum

* *Réparer Matter* : Recrée seulement le pont Matter (cache Matter effacé, nouveau QR code). Le pont HomeKit n'est pas touché. Le démon redémarre dans les 5 minutes, ou relancez-le à la main.

>Retirez d'abord le pont Matter de chaque application où il est ajouté (Google Home, Alexa, Maison…) et, sur iPhone, dans Réglages > Général > Accessoires Matter. Ajoutez-le ensuite à nouveau avec le nouveau QR code.


Une fois les champs *Nom Homebridge* et *PIN Homebridge* correctement renseignés, la configuration se finalise en cliquant sur **Sauvegarder**. Le démon redémarre.


>Un QR code est généré automatiquement. Cela améliore l'intégration du pont jeedom dans Homekit. Voir la partie "Ajout de Jeedom dans HomeKit".

Ajout des accessoires et scénarios dans Homebridge
------------------------------------

Les équipements seront à ajouter manuellement : cliquez sur une pièce dans la page du plugin.

Sur chaque pièce, la page indique le nombre d'équipements et de scénarios **envoyés** à Homebridge, pas le nombre total dans la pièce. Ce qui est désactivé dans Jeedom n'est pas envoyé, donc pas compté. Une pièce désactivée est en gris et n'envoie rien, ni équipement ni scénario. Les filtres au-dessus des pièces affichent seulement celles à vérifier, activées ou désactivées.

Les pastilles d'une pièce indiquent combien d'équipements sont concernés au dernier démarrage du démon : en **rouge** ceux en erreur, en **orange** ceux à vérifier. Le détail est dans la pièce. Pendant un démarrage du démon, la mention « Démarrage du démon en cours… » s'affiche à côté du titre et les pastilles apparaissent à la fin.

Le bouton à droite de la recherche passe à l'affichage en liste : une ligne par pièce, avec les mêmes informations en colonnes.

En haut de la fenêtre, l'interrupteur **Pièce envoyée à Homebridge** doit être activé. À côté, un résumé indique le nombre d'équipements, ceux envoyés à Homebridge, ceux avec des avertissements et ceux sans type générique. Le champ de recherche (nom d'équipement, pseudo ou nom de commande) et le filtre (*Tous*, *Envoyés*, *Non envoyés*, *Avec avertissements*, *Sans type générique*) aident à s'y retrouver dans une grande pièce.

Chaque équipement a sa carte. Pliée, elle montre l'essentiel :

* l'interrupteur **Envoyer à Homebridge** (vaut pour HomeKit et pour Matter) ;
* les familles des types génériques choisis (Lumière, Volet, Prise…) et le nombre de commandes qui ont un type générique ;
* les avertissements de Homebridge au dernier démarrage du démon, par exemple « Pas de type générique "Info/Lumière Etat" » : la carte passe alors en orange (en rouge s'il y a une erreur). Le survol de la pastille d'avertissements indique la date de ce démarrage. Si vous avez modifié l'équipement depuis, redémarrez le démon pour vérifier que l'avertissement a disparu.

Le liseré de la carte est vert si l'équipement est envoyé, orange s'il a des avertissements, rouge s'il a une erreur, gris s'il n'a aucun type générique, et bleu s'il est géré par hkControl ou provient de reverseHomebridge. Tant qu'une carte a des modifications non sauvegardées, tout son cadre est orange. Les familles, le nombre de commandes typées et la mention *Non envoyé* suivent vos choix sans attendre la sauvegarde.

Le menu **⋮** de la carte permet de **renommer l'équipement dans Maison** (pseudo : le nom devient modifiable directement dans l'en-tête de la carte, Entrée pour valider, Échap pour annuler ; on peut aussi cliquer sur le pseudo affiché à côté du nom), d'ouvrir l'équipement dans Jeedom ou de copier ses informations de debug. Si l'équipement est déjà dans Maison sous l'ancien nom, il y est supprimé et recréé : il apparaîtra dans la pièce où se trouve le pont. C'est pareil si l'équipement est renommé dans Jeedom alors qu'il n'a pas de pseudo. Dans ce cas, le bandeau en haut de la configuration du plugin le signale avant le redémarrage du démon (il suffit de mettre l'ancien nom en pseudo pour garder l'accessoire tel quel), et le log de création l'indique au démarrage.

Les scénarios sont en bas de la fenêtre, chacun avec son interrupteur. Ils deviennent des interrupteurs dans Maison : en l'activant, vous lancez le scénario ; en le désactivant, vous l'arrêtez (s'il tournait toujours). L'interrupteur reste activé tant que le scénario tourne. Chaque scénario compte pour un accessoire (149 au maximum par pont). En Matter, ils apparaissent comme des prises.

Le bouton **Sauvegarder** est toujours visible en bas de la fenêtre, avec le nombre de modifications en attente. Si vous fermez la fenêtre avec des modifications non sauvegardées, une confirmation vous le rappelle. Après une sauvegarde, le bouton **Redémarrer le démon** applique vos modifications : la fenêtre se recharge toute seule une fois Homebridge démarré, avec les avertissements de ce nouveau démarrage.

>Si des modifications ont été faites, comme le changement du type générique, la modification d'un paramètre, l'ajout d'un accessoire, il faut impérativement redémarrer le Démon pour la prise en compte dans Homebridge.

Configuration des types génériques
=================================

Généralités
----------

En cliquant sur la carte d'un équipement, ses commandes apparaissent avec leur valeur actuelle et leur type générique, utilisé pour la communication entre votre Jeedom et Homebridge. Pour une commande action liée à un état (champ *Valeur* de l'action dans Jeedom), la colonne de la valeur affiche le nom de cet état, précédé d'une petite chaîne.

Le menu des types génériques propose en **Suggérés** ceux qui correspondent à la commande (info ou action, binaire, numérique…) dans les familles déjà choisies sur l'équipement, avec leur famille en étiquette. Viennent ensuite tous les types classés par famille, celles de l'équipement en premier ; dans chaque famille, ceux qui correspondent à la commande sont en tête et les autres sont grisés (mais restent choisissables). Tapez quelques lettres pour chercher un type. Les types propres à Homebridge portent l'étiquette *Homebridge*.

Si une commande action est liée à son état (champ *Valeur* de l'action dans Jeedom) et que leurs types génériques ne sont pas de la même famille (une action *Interrupteur* sur un état *Prise*, par exemple), un conseil s'affiche sous le tableau. Seule chaque action est comparée à son propre état : un relais multiple avec une lumière et une prise reste cohérent.

Si un équipement a plusieurs *Interrupteur Etat*, chaque action *Interrupteur Bouton On/Off* doit avoir son état dans son champ *Valeur* : c'est ainsi que Homebridge sait quel interrupteur elle commande (l'ordre des commandes ne compte pas). Une action sans état lié affiche « Aucun état lié » en orange et un conseil le rappelle sous le tableau.

Certains types génériques ont des réglages en plus (modes d'alarme ou de thermostat, états d'un portail ou d'un garage, seuils de qualité d'air, boutons d'un interrupteur programmable, éclairage adaptatif) : ils apparaissent sous le tableau dès que le type concerné est choisi.

La majorité des types génériques est déjà renseignée. Dans certains cas, une configuration manuelle sera nécessaire (pour le plugin Virtuel ou si le développeur du plugin ne les a pas renseignés).

Voici les types génériques disponibles : 

Lumière
----------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:---------:|-------------|
|Info/Lumière Etat|`OUI`|Binaire<br/>0 = Eteint<br/>1 = Allumé<br/>ou, si une seule commande donne l'état et la luminosité, la luminosité :<br/>0-100 Ou 0-99 ou 0-255<br/>(en fonction du max de Action/Lumière Slider)<br/>0 = Eteint<br/>autre que 0 = Allumé| 
|Info/Lumière Luminosité|`NON`|Luminosité<br/>0-100 Ou 0-99 ou 0-255<br/>(en fonction du max de Action/Lumière Slider)<br/>Avec Info/Lumière Etat sur la commande binaire|
|Action/Lumière Slider|`Si Luminosité variable`|Réf. vers Lumière Luminosité<br/>(ou Lumière Etat si une seule commande donne l'état et la luminosité)|
|Action/Lumière Bouton On|`OUI`|Réf. vers Lumière Etat|
|Action/Lumière Bouton Off|`OUI`|Réf. vers Lumière Etat|
|Info/Lumière Couleur|`NON`|Format #RRGGBB|
|Action/Lumière Couleur|`Si Info/Lumière Couleur `|Réf. vers Info/Lumière Couleur|
|Info/Lumière Température Couleur|`NON`|Format Mired (<=500) ou Kelvin (>500)|
|Action/Lumière Température Couleur|`Si Info/Lumière Température Couleur`|Réf. vers<br/>- Info/Lumière Température Couleur<br/>Min&Max Obligatoire|
|Action/Lumière Toggle|`NON Utilisé`|N/A|
|Action/Lumière Mode|`NON Utilisé`|N/A|

`(Voir Exemples en 9.1 pour explications)`

Prises
----------

|Type générique  | Obligatoire | Valeurs possibles |
|----------------|:-----------:|------------|
|Info/Prise<br/>Etat|`OUI`|0 = Eteint<br/>1 = Allumé|
|Action/Prise<br/>Bouton On|`OUI`|Réf. vers Info/Prise Etat| 
|Action/Prise<br/>Bouton Off|`OUI`|Réf. vers Info/Prise Etat|
|Info/Prise<br/>En Utilisation|`NON`|0 = Non utilisée<br/>1 = Utilisée<br/>Si absente : déduite de Info/Puissance Electrique (> 1 W)|
|Action/Prise<br/>Slider|`NON Utilisé`|N/A|

Ventilateur
----------

|Type générique  | Obligatoire | Valeurs possibles |
|----------------|:-----------:|------------|
|Info/Ventilateur<br/>Etat|`OUI`|0 = Eteint<br/>1 = Allumé<br/>ou pourcentage si vitesse|
|Action/Ventilateur<br/>Bouton On|`OUI`|Réf. vers Info/Ventilateur Etat| 
|Action/Ventilateur<br/>Bouton Off|`OUI`|Réf. vers Info/Ventilateur Etat|
|Action/Ventilateur<br/>Vitesse<br/>Rotation|`NON`|0-100<br/>Réf. vers Info/Ventilateur Etat|

Valves
----------

|Type générique  | Obligatoire | Valeurs possibles |
|----------------|:-----------:|------------|
|Info/Robinet<br/>Etat|`OUI`|0 = Eteint<br/>1 = Allumé|
|Action/Robinet<br/>Bouton On|`OUI`|Réf. vers Info/Robinet Etat| 
|Action/Robinet<br/>Bouton Off|`OUI`|Réf. vers Info/Robinet Etat|

|Type générique  | Obligatoire | Valeurs possibles |
|----------------|:-----------:|------------|
|Info/Irrigation<br/>Etat|`OUI`|0 = Eteint<br/>1 = Allumé|
|Action/Irrigation<br/>Bouton On|`OUI`|Réf. vers Info/Irrigation Etat| 
|Action/Irrigation<br/>Bouton Off|`OUI`|Réf. vers Info/Irrigation Etat|

|Type générique  | Obligatoire | Valeurs possibles |
|----------------|:-----------:|------------|
|Info/Valve<br/>Générique<br/>Etat|`OUI`|0 = Eteint<br/>1 = Allumé|
|Action/Valve<br/>Générique<br/>Bouton On|`OUI`|Réf. vers Info/Valve Générique Etat| 
|Action/Valve<br/>Générique<br/>Bouton Off|`OUI`|Réf. vers Info/Valve Générique Etat|
|Action/Valve<br/>générique<br/>Durée|`NON`|0-3600 Secondes|
|Info/Valve<br/>générique<br/>Durée Restante|`NON`|0-3600 Secondes|

Interrupteurs
----------

|Type générique  | Obligatoire | Valeurs possibles |
|----------------|:-----------:|------------|
|Info/Interrupteur<br/>Etat|`OUI`|0 = Eteint<br/>1 = Allumé|
|Action/Interrupteur<br/>Bouton On|`OUI`|Réf. vers Info/Interrupteur Etat| 
|Action/Interrupteur<br/>Bouton Off|`OUI`|Réf. vers Info/Interrupteur Etat|

Bouton poussoir
----------

|Type générique  | Obligatoire | Valeurs possibles |
|----------------|:-----------:|------------|
|Action/Bouton<br/>poussoir|`NON`|type = "Défaut" dans jeedom|

Volets
--------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Volet Etat|`NON mais état unique`|Si Binaire :<br/>0 = Fermé<br/>1 = Ouvert<br/>Si Binaire Inversé :<br/>1 = Fermé<br/>0 = Ouvert<br/>Si Numérique :<br/>min du Bouton Slider(sinon 0) = Fermé <br/>max du Bouton Slider(sinon 100) = Ouvert|
|Info/Volet Etat Fermeture|`NON mais état unique`|Si Binaire :<br/>1 = Fermé<br/>0 = Ouvert<br/>Si Binaire Inversé :<br/>0 = Fermé<br/>1 = Ouvert<br/>Si Numérique :<br/>min du Bouton Slider(sinon 0) = Ouvert<br/>max du Bouton Slider(sinon 100) = Fermé|
|Action/Volet Bouton Monter|`Si Descendre`|Si pas d'état -> Interrupteur<br/>Si Etat: Réf. vers Info/Volet Etat| 
|Action/Volet Bouton Descendre|`Si Monter`|Si pas d'état -> Interrupteur<br/>Si Etat: Réf. vers Info/Volet Etat|
|Action/Volet Bouton Stop|`NON`|Si pas d'état -> Interrupteur<br/>Si Etat: bouton d'arrêt, utilisé seulement en Matter|
|Action/Volet Bouton Slider|`Si seul`|Réf. vers Info/Volet Etat|
|Info/Volet Etat Inclinaison Horizontale|`NON`|Angle 0->90°|
|Action/Volet Slider Inclinaison Horizontale|`Si Etat Inclinaison H`|Angle 0->90°<br/>modifiable via min-max du slider|
|Info/Volet Etat Inclinaison Verticale|`NON`|Angle 0->90°|
|Action/Volet Slider Inclinaison Verticale|`Si Etat Inclinaison V`|Angle 0->90°<br/>modifiable via min-max du slider|

Volets BSO
----------

Pas encore supportés (mais possible via Volets normaux et les inclinaisons)

Fenêtres Motorisées
-------------------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Fenêtre Motorisée Etat|`OUI`|0 = Fermé<br/>100 = Ouvert|
|Action/Fenêtre Motorisée Monter|`Si Descendre`|Réf. vers Info/Fenêtre Motorisée Etat| 
|Action/Fenêtre Motorisée Descendre|`Si Monter`|Réf. vers Info/Fenêtre Motorisée Etat|
|Action/Fenêtre Motorisée Slider|`Si seul`|Réf. vers Info/Fenêtre Motorisée Etat|

Chauffage fil pilote
---------------------

Utiliser le plugin Thermostat.

Serrures
--------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Serrure Etat|`OUI`|0 = Non Sécurisée (Non Verrouillée)<br/>1 = Sécurisée (Verrouillée)|
|Action/Serrure Bouton Ouvrir|`OUI`|Réf. vers Info/Serrure Etat| 
|Action/Serrure Bouton Fermer|`NON`|Réf. vers Info/Serrure Etat| 

Alarme
------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Alarme état|`OUI`|1 = Déclenchée<br/>(prioritaire sur activée et modes)|
|Info/Alarme état activée|`OUI`|0 = Désarmée<br/>(prioritaire sur modes)|
|Info/Alarme mode|`OUI si associé mode homekit`<br/>`NON sinon`|Exactement le nom d'une Action/Alarme Mode<br/> à associer à Nuit ou Present ou Absent|
|Action/Alarme armée|`OUI`|Arme l'alarme|
|Action/Alarme libérée|`OUI`|Désarme l'alarme|
|Action/Alarme Mode|`NON`|Mode à associer à un mode homekit (max 3)|

Sirènes
-------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Sirène Etat|`OUI`|Pas 1 = Sonne pas<br/>1 = Sonne|

Sonnette
-------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Sonnette Etat|`OUI`|Pas 1 = Sonne pas<br/>1 = Sonne|

> La sonnette apparrait comme "Non géré" dans Maison, c'est normal. Si vous avez des HomePods, ceux-ci sonneront quand elle sera déclenchée. Si vous en avez plusieurs, vous pouvez choisir ceux qui vont sonner ou pas dans l'app maison, sur le HomePod : "Carillon de la sonnette" ou dans "Réglages du domicile" > "Caméras et sonnettes" > "Sonnette" > "Carillon de la sonnette".

> En Matter, la sonnette est un bouton à appui simple, utilisable dans les automatisations.

Thermostats
-------------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Thermostat Etat (BINAIRE)|`NON`|0 = Eteint<br/>1 = En marche (chauffe ou refroidit selon le mode)<br/>Utilisé seulement sans Etat (HUMAIN)|
|Info/Thermostat Etat (HUMAIN)|`NON`|'heat' ou 'chauffage'<br/>'cool' ou 'climatisation'<br/>autre valeur ('off', 'arrêté'…) = éteint<br/>Sans Etat (HUMAIN) ni Etat (BINAIRE), l'état affiché est déduit du mode| 
|Info/Thermostat Mode|`OUI si associé mode homekit`|'Off' ou 'Arret' = OFF<br/>'Aucun' ou 'Thermostat' = AUTO<br/>Exactement le nom d'une Action/Thermostat Mode<br/> à associer à HEAT ou COOL|
|Action/Thermostat Mode|`NON`|Mode à associer à un mode HomeKit : Chauffer, Refroidir, Éteint et Auto (voir la personnalisation des modes dans la configuration de l'équipement)|
|Info/Thermostat Température Extérieur|`NON utilisé`|N/A|
|Info/Thermostat Température ambiante|`NON`|-50 → 100| 
|Info/Thermostat Consigne|`OUI`|10 → 38| 
|Action/Thermostat Consigne|`OUI`|10 → 38<br/>(ou le min/max de la commande action s'ils sont renseignés)| 
|Info/Thermostat Verrouillage|`NON`|0 = Non Verrouillé<br/>1 = Verrouillé| 
|Action/Thermostat Verrouillage|`OUI si Info/Verrouillage`|N/A| 
|Action/Thermostat Déverrouillage|`OUI si Info/Verrouillage`|N/A| 

Thermostats HC
-------------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Thermostat HC Etat (BINAIRE)|`NON`|0 = Eteint<br/>1 = Allumé<br/>Sans elle, l'état Allumé / Éteint est déduit du mode (Éteint ou non)|
|Info/Thermostat HC Etat (HUMAIN)|`NON`|'heat' ou 'chauffage'<br/>'cool' ou 'climatisation'<br/>autre valeur = au repos<br/>Sans elle, l'état affiché (chauffe / refroidit) est déduit du mode|
|Info/Thermostat HC Mode|`OUI si associé mode homekit`|'Aucun' ou 'Thermostat' = AUTO<br/>Exactement le nom d'une Action/Thermostat HC Mode<br/> à associer à HEAT ou COOL|
|Action/Thermostat HC Mode|`NON`|Mode à associer à un mode HomeKit : Chauffer, Refroidir, Éteint et Auto (voir la personnalisation des modes dans la configuration de l'équipement)|
|Info/Thermostat HC Température ambiante|`NON`|-50 → 100| 
|Info/Thermostat HC Consigne Chaude|`OUI`|10 → 38| 
|Info/Thermostat HC Consigne Froide|`OUI`|10 → 38| 
|Action/Thermostat HC Consigne Chaude|`OUI`|10 → 38<br/>(ou le min/max de la commande action s'ils sont renseignés)| 
|Action/Thermostat HC Consigne Froide|`OUI`|10 → 38<br/>(ou le min/max de la commande action s'ils sont renseignés)| 
|Info/Thermostat HC Verrouillage|`NON`|0 = Non Verrouillé<br/>1 = Verrouillé| 
|Action/Thermostat HC Verrouillage|`OUI si Info/Verrouillage`|N/A| 
|Action/Thermostat HC Déverrouillage|`OUI si Info/Verrouillage`|N/A| 

Portails ou Garages
--------------------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Portail état ouvrant<br/>Info/Garage état ouvrant<br/>(même traitement)|`OUI`|0 = Fermé<br/>252 = Fermeture en cours<br/>253 = Stoppé<br/>254 = Ouverture en cours<br/>255 = Ouvert<br/>(Configurable numérique ou chaîne)|
|Action/Portail ou garage bouton toggle|`Si seul`|Réf. vers Info/Portail état ouvrant<br/>ou<br/>Réf. vers Info/Garage état ouvrant| 
|Action/Portail ou garage bouton d’ouverture|`Si pas Toggle`|Réf. vers Info/Portail état ouvrant<br/>ou<br/>Réf. vers Info/Garage état ouvrant|
|Action/Portail ou garage bouton de fermeture|`Si pas Toggle`|Réf. vers Info/Portail état ouvrant<br/>ou<br/>Réf. vers Info/Garage état ouvrant|

Avec le bouton toggle, l'impulsion n'est pas envoyée si l'ouvrant est déjà dans l'état demandé (ouvert ou en ouverture pour « Ouvrir », fermé ou en fermeture pour « Fermer »), d'après Info/Portail état ouvrant ou Info/Garage état ouvrant. C'est utile pour les commandes groupées comme « Dis Siri, ferme tous les portails » : un portail déjà fermé ne s'ouvre plus. S'il est arrêté ou dans un état inconnu, l'impulsion est envoyée comme avant.

Haut-Parleurs (Eve et Matter)
-----------------------------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Haut-Parleur Mute|`NON`|1 = Pas de son<br/>0 = Son|
|Action/Haut-Parleur Mute|`Si pas Toggle`|Réf. vers Info/Haut-Parleur Mute| 
|Action/Haut-Parleur UnMute|`Si pas Toggle`|Réf. vers Info/Haut-Parleur Mute| 
|Action/Haut-Parleur Toggle Mute|`Si seul`|Réf. vers Info/Haut-Parleur Mute|
|Info/Haut-Parleur Volume|`OUI`|%| 
|Action/Haut-Parleur Volume|`OUI`|Réf. vers Info/Haut-Parleur Volume| 

Multimedia (Eve et Matter)
-----------------------------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Volume|`OUI`|Même chose que Info/Haut-Parleur Volume| 
|Action/Volume|`OUI`|Réf. vers Info/Volume<br/>Même chose que Action/Haut-Parleur Volume| 

Interrupteur programmable Multi-Valeurs
--------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Interrupteur programmable<br/>(multi-valeur)|`NON`|Valeurs correspondantes<br/>(une colonne par bouton)<br/>Séparer par ;|

Interrupteur programmable Binaires
--------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Interrupteur programmable "binaire"<br/>(Double Click)|`NON`|Numéro du bouton<br/>pour groupage|
|Info/Interrupteur programmable "binaire"<br/>(Long Click)|`NON`|Numéro du bouton<br/>pour groupage|
|Info/Interrupteur programmable "binaire"<br/>(Simple Click)|`NON`|Numéro du bouton<br/>pour groupage|

Generic/Environnement/Météo
-------------

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Présence Occupation|`NON`|0 = Personne<br/>1 = Quelqu'un|
|Info/Qualité d'air (Indice AQI)|`NON`|indice AQI|
|Info/Qualité d'air (Indice Personnalisable)|`NON`|ppb ou µg/m3<br/>Les seuils (Excellent, Bon, Moyen, Inférieur, Faible) se règlent sous les commandes de l'équipement. La commande peut être numérique ou du texte qui contient un nombre (comme le crée parfois MQTTDiscovery)|
|Info/Qualité d'air (PM2.5)|`NON`|µg/m3 (0 → 1000)<br/>Avec Info/Qualité d'air (Indice AQI) sur l'équipement : affiché avec l'indice<br/>Sans indice : la qualité d'air est calculée à partir du PM2.5 selon l'indice européen (EAQI), seuils fixes 5, 15, 50 et 90 µg/m3 (d'Excellente à Mauvaise)|
|Info/CO Alarme|`NON`|0 = CO normal<br/>1 = CO anormal<br/>(les commandes binaires qui avaient le type CO sont passées en CO Alarme à la mise à jour du plugin)|
|Info/CO (ppm)|`NON`|Niveau de CO en ppm (0 → 100 dans HomeKit)<br/>Sans Info/CO Alarme sur l'équipement : alarme à partir de 50 ppm|
|Info/Luminosité|`NON`|0 → 100000 lux| 
|Info/Présence|`NON`|0 = Pas de mouvement<br/>1 = Mouvement|
|Info/Humidité|`NON`|%|
|Info/CO2 (ppm)|`NON`|PPM|
|Info/Météo Index UV|`NON`|Générique (Eve Seulement)|
|Info/UV|`NON`|Indice UV (Eve Seulement)|
|Info/Météo Pluie|`NON`|0 = Pas de Pluie<br/>1 = Pluie<br/>(Eve Seulement)|
|Info/Météo Neige|`NON`|0 = Pas de Neige<br/>1 = Neige<br/>(Eve Seulement)|
|Info/Météo Visibilité|`NON`|Générique (Eve Seulement)|
|Info/Puissance Electrique|`NON`|Watts (Eve et Matter), valeur négative acceptée (injection solaire)<br/><br/>*à ajouter à un équipement existant*<br/>*Pas seule commande d'un équipement*| 
|Info/Consommation Electrique|`NON`|KWh (Eve et Matter)<br/><br/>*à ajouter à un équipement existant*<br/>*Pas seule commande d'un équipement*| 
|Info/Production Electrique|`NON`|KWh (Matter Seulement)<br/><br/>*à ajouter à un équipement existant*<br/>*Pas seule commande d'un équipement*| 
|Info/Température|`NON`|-270 → 100 °C (limites HomeKit)| 
|Info/Batterie|`NON`|%| 
|Info/Batterie en charge|`NON`|0 = NON<br/>Pas 0 = OUI<br/>Non présent = Non Rechargable| 
|Info/Détection de fumée|`NON`|0 = Pas de fumée<br/>1 = Fumée détectée| 
|Info/Inondation<br/>Info/Fuite d'eau|`NON`|0 = Pas de fuite détectée<br/>1 = Fuite détectée| 
|Info/Porte<br/>Info/Fenêtre<br/>(même traitement)|`NON`|**Si pas inversé :**<br/>0 = Pas de contact (ouvert)<br/>1 = Contact (fermé)<br/>**Si inversé :**<br/>0 = Contact (fermé)<br/>1 = Pas de contact (ouvert)| 
|Info/Sabotage|`NON`|**Si pas inversé :**<br/>1 = Pas de sabotage<br/>0 = Sabotage<br/>**Si inversé :**<br/>0 = Pas de sabotage<br/>1 = Sabotage<br/><br/>*à ajouter à un équipement existant*<br/>*Pas seule commande d'un équipement*| 
|Info/Choc|`NON`|Générique (Eve Seulement)|
|Info/Pression|`NON`|Générique (Eve Seulement)|
|Info/Son (dB)|`NON`|Générique (Eve Seulement)|
|Info/Pluie (mm/h)|`NON`|Générique (Eve Seulement)|
|Info/Pluie (accumulation)|`NON`|Générique (Eve Seulement)|
|Info/Vent (direction)|`NON`|Générique (Eve Seulement)|
|Info/Vent (vitesse)|`NON`|Générique (Eve Seulement)|
|Info/Générique|`NON`|Valeur <64 charactères<br/>avec Unité indiquée ou pas<br/>(Eve Seulement)| 
|Action/Générique|`NON`|Type "Défaut"<br/>uniquement<br/><br/>Comme un Bouton poussoir|

Statuts d'équipements
----------
Ces types génériques s'ajoutent à un équipement, ils ne peuvent pas être seuls dans un équipement.

|Type générique  | Obligatoire | Valeurs possibles |
|---------------|:----------------:|----------------|
|Info/Statut Actif|`NON`|0 = inactif<br/>1 = actif|
|Info/Connectivité En Ligne|`NON`|0 = hors ligne<br/>1 = en ligne|
|Info/Statut Défectueux|`NON`|0 = non<br/>1 = oui|

*Des exemples de configurations sont disponibles à la fin de la documentation*

Pour valider, il faut aller dans la configuration du plugin et relancer le démon Homebridge en cliquant sur "(Re)Démarrer".

![demon-homebridge](../images/demon-homebridge.png)

Ajout de Jeedom dans HomeKit
===========================

Il existe plusieurs applications sur l'appstore compatibles HomeKit. L'application "Maison" d'Apple sera utilisée pour la rédaction de la documentation.

![app-domicile](../images/app-domicile.jpg)

Le pont peut être inclus manuellement en entrant ou scannant le code PIN et en sélectionnant le pont ou automatiquement en scannant le QR code.

Ajout du pont par QR code
-------------------------

Pour ajouter le pont dans Homekit, il suffit de scanner le QR code du bloc **HomeKit** avec l'application "Appareil photo".  Une notification est affichée en haut de l'écran. Il suffit de cliquer dessus et le pont est inclus automatiquement dans Homekit. 

![qr-code](../images/qr-code.png)
![qr-code1](../images/qr-code1.png)
![qr-code21](../images/qr-code21.png)

>Comme expliqué plus haut dans la doc, Homebridge n'est pas reconnu officiellement par Apple. Un message indique que l'accessoire n'est pas certifié, il faut valider l'inclusion en cliquant sur "Poursuivre l'ajout".

Le pont est maintenant intégré dans Homekit.

Ajout manuel du pont
-------------------

L'inclusion de Jeedom dans HomeKit, se fait en ouvrant l'application "Maison" et en cliquant sur "Ajouter un accessoire". 

![home-1](../images/home-1.jpg)


>Dans l'exemple, le domicile s'appelle "Test". Son nom peut être modifié en allant dans les réglages de l'application.

Il faut scanner le code PIN et sélectionner le pont à inclure. Le pont Jeedom sera intégré à Homekit

![home-2](../images/home-2.jpg)
![home-3](../images/home-3.jpg)
![home-4](../images/home-4.png)


>Le code PIN peut être également rentré manuellement en cliquant sur "Code absent ou impossible à scanner ?"

>Les plateformes et accessoires supplémentaires doivent être inclus manuellement (pas via le QRcode)

>Il n'est pas possible d'inclure le pont Jeedom sur plusieurs appareils IOS. Pour utiliser Homebridge sur plusieurs appareils IOS, il suffit de partager le domicile en suivant la procédure suivante :

![partage](../images/partage.png)

Rangement des accessoires dans HomeKit
====================================

Les accessoires doivent être rangés correctement dans HomeKit. Il faudra créer des pièces pour y intégrer les accessoires.


>Les pièces dans Jeedom ne sont pas importées dans Homebridge. Ceci n'est pas dû à Jeedom mais à la gestion des pièces par Apple.

Le premier accessoire à "ranger" est le pont Jeedom. Il faut sélectionner la pièce où il sera installé. Si elle n'existe pas, il faudra la créer en cliquant sur "Créer". Ensuite, il faut définir le nom de la nouvelle pièce. Il est également possible de lui attribuer un fond d'écran dédié. Pour finaliser la création de la pièce, il faut cliquer sur "Enregistrer".

![home-5](../images/home-5.jpg)
![home-05](../images/home-05.jpg)
![home-051](../images/home-051.jpg)

Maintenant, il ne reste plus qu'à ranger tous les accessoires dans les différentes pièces.

![home-052](../images/home-052.jpg)


>La fonction "Inclure dans les favoris" permet d'afficher l'accessoire dans la page principale de l'application

![home-053](../images/home-053.jpg)

**Les accessoires doivent être "rangés" un par un. Si il y en a beaucoup, cette partie prendra du temps**.

La documentation complète de l'application "Maison" d'Apple est disponible à cette adresse : [https://support.apple.com/fr-fr/HT204893](https://support.apple.com/fr-fr/HT204893){:target="_blank" rel="noopener"}.

Ajout de Jeedom dans Matter
===========================

Matter est un standard de maison connectée commun à Apple, Google, Amazon, Samsung et d'autres. En plus du pont HomeKit, le plugin crée un **pont Matter** qui contient vos équipements Jeedom : vous pouvez les piloter depuis Google Home, Amazon Alexa, Samsung SmartThings, Home Assistant ou toute autre application compatible Matter. Tout passe par votre réseau local.

>Homebridge n'est pas certifié Matter. À l'ajout du pont, les applications avertissent que l'accessoire n'est pas certifié : c'est normal.

HomeKit ou Matter ?
-------------------

* **Dans l'application Maison (iPhone, iPad, Mac), gardez HomeKit** : il affiche plus de types d'équipements (alarme, garages, portails, vannes, caméras…).
* **Pour Google Home, Amazon Alexa, Samsung SmartThings et les autres, utilisez Matter.**

Les deux ponts fonctionnent en même temps, avec les mêmes équipements.

>N'ajoutez pas les deux ponts dans l'application Maison : chaque équipement y apparaîtrait deux fois.

Ce qu'il faut
-------------

* **Des dépendances à jour** : Homebridge 2.5.1 ou plus récent. La version est affichée dans le bandeau d'état.
* **IPv6 sur votre réseau local** : voir *Le réseau*, juste après.
* **Un concentrateur Matter**, de la même marque que l'application :

|Application|Concentrateur|
|---------------|----------------|
|Apple Home (Maison)|HomePod, HomePod mini ou Apple TV 4K<br/>Depuis iOS 18, le pont peut s'ajouter sans concentrateur, mais il en faut un pour piloter hors de chez vous|
|Google Home|Appareil Google qui sert de hub Matter : enceinte ou écran Nest, Google TV Streamer…|
|Amazon Alexa|Echo compatible Matter|
|Samsung SmartThings|Hub SmartThings compatible Matter|

>Thread n'est pas nécessaire : il ne concerne que des petits appareils sans fil, pas le pont de Jeedom.

Le réseau
---------

Matter fonctionne uniquement en **IPv6**, sur votre réseau local. Pas besoin d'une connexion Internet en IPv6 : l'adresse locale que chaque appareil se donne lui-même (elle commence par `fe80::`) suffit.

* Jeedom, les concentrateurs et le téléphone doivent être sur le **même réseau**. Les VLAN, les réseaux invités et le routage entre réseaux ne sont **pas pris en charge**.
* Sur votre box ou votre routeur : IPv6 activé sur le réseau local, isolation Wi-Fi désactivée, multicast (mDNS) non filtré.
* Si un pare-feu tourne sur Jeedom, laissez passer le mDNS (port UDP 5353) et Matter (port UDP 5540 ; s'il était déjà pris, le log *homebridge* indique le port utilisé).
* **Jeedom en container Docker** : réseau *host*, ou *macvlan* avec IPv6 activé. En réseau *bridge*, Matter ne peut pas fonctionner.

Le bandeau d'état de la page de configuration vérifie ces points et indique quoi faire :

|Message du bandeau|Que faire|
|---------------|----------------|
|IPv6 désactivé ou sans adresse fe80::|Activez IPv6 sur l'interface réseau indiquée. S'il a été coupé à l'installation de Jeedom (option de certains scripts pour Proxmox), le bandeau donne la commande à copier et à lancer|
|Docker en réseau « bridge »|Passez le conteneur en réseau *host* (ou *macvlan*, avec IPv6 activé)|
|Vos concentrateurs répondent en IPv4 mais pas en IPv6|Vos HomePod ou Apple TV sont bien là, mais votre réseau bloque IPv6 entre eux et Jeedom : vérifiez le routeur (IPv6 local, isolation Wi-Fi, multicast), le pare-feu de Jeedom, et que tout est sur le même réseau|
|L'heure du système n'est pas synchronisée|Réglez l'heure de Jeedom (NTP) : avec une mauvaise heure, l'appairage peut échouer|
|Le pont Matter n'a pas démarré|Regardez les erreurs du log *homebridge_daemon*, puis redémarrez le démon|

Ajouter le pont
---------------

Les codes se trouvent dans la configuration du plugin, section *Appairage*, bloc **Matter**. Scannez le *QR code* ou tapez le *code d'appairage manuel* : le résultat est le même.

![matter-non-appaire](../images/hb2-matter-non-appaire.png)

>Le QR code de HomeKit et celui de Matter sont différents : prenez bien celui du bloc **Matter**.

>Le pont accepte son premier appairage pendant 48 heures après le démarrage du démon. Passé ce délai, redémarrez le démon.

### Google Home

Google n'accepte un pont non certifié que s'il est déclaré dans un projet à votre nom. C'est à faire une seule fois, **avec le même compte Google que l'application Google Home** :

1. Ouvrez la [Google Home Developer Console](https://console.home.google.com/projects){:target="_blank" rel="noopener"} et créez un projet.
2. Ajoutez-y une intégration *Matter* et choisissez un type d'appareil (*Bridge* s'il est proposé).
3. Dans *Vendor ID*, choisissez *Test VID* puis `0xFFF1`. Dans *Product ID*, mettez `0x8001`.
4. Enregistrez. Il n'y a rien à publier.

Ensuite, dans l'application Google Home : *Appareils* > *Ajouter* > *Appareil compatible Matter*, puis scannez le QR code.

### Amazon Alexa

Dans l'application Alexa : *Appareils* > *+* > *Ajouter un appareil* > *Matter*, puis scannez le QR code.

### Samsung SmartThings

Dans l'application SmartThings : *+* > *Ajouter un appareil*, puis scannez le QR code.

### Apple Home (Maison)

À faire seulement si vous n'utilisez pas le pont HomeKit dans Maison (sinon tout y sera en double) :

1. *+* > *Ajouter un accessoire*, puis scannez le QR code du bloc **Matter**.
2. Confirmez l'ajout de l'accessoire non certifié.
3. Rangez les accessoires dans leurs pièces.

>Dans Maison, le pont s'appelle « Matter Accessory » et non du nom donné dans le plugin : l'application ne reprend pas ce nom. Les accessoires, eux, gardent bien le leur.

Ajouter une deuxième application
--------------------------------

Un même pont Matter peut être dans plusieurs applications à la fois. Mais **le QR code et le code du plugin ne servent que pour la première**. Pour les suivantes, c'est une application déjà appairée qui donne un nouveau code :

* **Maison** : dans les réglages du pont, activez le mode de jumelage ;
* **Alexa** : dans les paramètres de l'appareil, *Autres assistants et applications* > *Ajouter un autre* ;
* **Google Home, SmartThings** : dans les paramètres de l'appareil, l'option de partage Matter.

Entrez ce code dans la nouvelle application sans attendre, il n'est valable que quelques minutes.

>Dans Maison, un pont déjà ajouté par une autre application de l'iPhone se trouve dans *Ajouter un accessoire* > *Plus d'options*.

Sous les codes, le bloc **Matter** affiche les applications qui ont ajouté le pont, avec le nom qu'elles ont donné :

![matter-appaire](../images/hb2-matter-appaire.png)

>*iOS (partage)* est ajouté automatiquement par l'iPhone ou l'iPad lors de l'appairage, pour pouvoir partager le pont avec d'autres applications. Il compte dans le nombre de contrôleurs, mais ce n'est pas un appareil de plus. *Contrôleur non certifié* correspond à un logiciel domotique (Gladys, un plugin…).

Équipements envoyés en Matter
-----------------------------

Il n'y a rien de plus à configurer : un équipement *envoyé à Homebridge* va dans HomeKit **et** dans Matter, avec les mêmes types génériques et les mêmes réglages.

Chaque application affiche les types qu'elle connaît :

|Dans Jeedom|Apple Home (Maison)|Google Home|Amazon Alexa|Samsung SmartThings|
|---------------|:------:|:------:|:------:|:------:|
|Lumières|✔|✔|✔|✔|
|Prises, interrupteurs, scénarios|✔|✔|✔|✔|
|Modes, boutons poussoirs, volets sans état|✔|✔|✔|✔|
|Volets|✔|✔|✔ (4)|✔|
|Serrures|✔|Partiel (1)|✔|✔|
|Thermostats|✔|✔|✔|✔|
|Ventilateurs|✔|✔|✔|Partiel|
|Température, humidité, luminosité, météo|✔|✔|✔|✔|
|Porte, fenêtre, mouvement, présence|✔|✔|✔|✔|
|Fumée, CO|✔|✔|✔|✔|
|Fuite d'eau, inondation|✔|✖|✔|✔|
|Qualité d'air, CO2, PM2.5|✔|✔|✔ (4)|✔|
|Interrupteurs programmables, sonnettes|✔|✖|✔|✔|
|Garages, portails, fenêtres motorisées|✖|Partiel (2)|✖|✔|
|Haut-parleurs|✖|✔|✖|✔|
|Robinets, irrigation, valves|✖|✖|✖|✔|
|Puissance, consommation, production|Partiel (3)|Non vérifié|✖|Non vérifié|

(1) Google Home ne permet pas de déverrouiller une serrure Matter sans code PIN.<br/>
(2) Seulement dans l'application Android.<br/>
(3) À partir d'iOS 27, et la puissance seulement sur les prises. Dans la section Énergie, les équipements d'un pont ne comptent que dans le total.<br/>
(4) Amazon n'annonce ni l'inclinaison des volets, ni le CO2.

>Situation en décembre 2026, d'après la documentation des applications ([Google](https://developers.home.google.com/matter/supported-devices){:target="_blank" rel="noopener"}, [Amazon](https://developer.amazon.com/docs/alexaplus/smarthome/supported-matter-device-categories.html){:target="_blank" rel="noopener"}) et les retours de la communauté. Ces listes évoluent avec les mises à jour des applications : un équipement absent aujourd'hui peut apparaître plus tard, sans rien changer dans Jeedom.

**Ce qui n'est pas envoyé en Matter** : l'alarme, les sirènes, l'image des caméras, la pression, le bruit, les UV, le vent, la pluie, les chocs, le sabotage et les types génériques « Info/Générique ». Ils restent disponibles en HomeKit.

Détail par type d'équipement
----------------------------

* **Lumières** : allumage simple sans *Action/Lumière Slider*, variateur avec. La couleur et la température de couleur s'ajoutent si l'équipement a l'info **et** l'action. Une lumière couleur sans action de température de couleur propose quand même les blancs : ils sont envoyés sous forme de couleur.
* **Scénarios** : une prise par scénario, comme les interrupteurs de HomeKit.
* **Volets** : position, sens du mouvement, et inclinaison des lames (une seule en Matter : l'horizontale si l'équipement a les deux). Le bouton d'arrêt utilise *Action/Volet Bouton Stop* ; sans cette commande, il ne fait rien.
* **Volets sans état** : une prise par bouton (Monter, Descendre, Stop) qui s'éteint toute seule.
* **Serrures** : verrouiller et déverrouiller. Sans *Action/Serrure Bouton Fermer*, le verrouillage est refusé par l'application et rien n'est envoyé.
* **Ventilateurs** : arrêt, bas (33 %), moyen (66 %), haut (100 %), et la vitesse en % avec *Action/Ventilateur Vitesse Rotation*.
* **Garages, portails, fenêtres motorisées** : ouvrir et fermer. L'arrêt est refusé (Jeedom n'a pas de type générique pour cela), et une fenêtre ne peut pas être envoyée à un pourcentage. Avec un bouton toggle, l'impulsion n'est pas envoyée si l'ouvrant est déjà dans l'état demandé.
* **Robinets, irrigation, valves** : ouvrir et fermer. La durée demandée par l'application est envoyée à *Action/Valve générique Durée* si elle existe.
* **Thermostats** : la consigne, et les modes Chauffer et Éteint, plus Refroidir s'il est configuré dans la personnalisation des modes du plugin. Il n'y a pas de mode Auto, car Matter lui demande deux consignes : le mode Auto ou manuel de Jeedom s'affiche Chauffer (ou Refroidir, si le thermostat est en train de refroidir). Chauffer lance le mode Chauffer configuré ou, à défaut, le mode Auto. Un mode sans commande est refusé.
* **Thermostats HC** : les deux consignes, et les modes choisis dans la personnalisation des modes du plugin. Un mode sans commande est refusé, et Auto n'est pas proposé s'il est masqué. Matter impose une consigne de climatisation au moins égale à celle du chauffage.
* **CO** : l'alarme, et le niveau en ppm si l'équipement l'a. Un détecteur de fumée et de CO donne deux accessoires.
* **Qualité d'air** : la qualité, avec les mêmes seuils qu'en HomeKit, plus le niveau de CO2 (ppm) ou de PM2.5 (µg/m³) si l'équipement l'a.
* **Interrupteurs programmables et sonnettes** : un seul accessoire par équipement, avec un bouton par numéro. Seuls les appuis configurés (simple, double, long) sont proposés dans les automatisations. Une sonnette est un bouton à appui simple.
* **Boutons poussoirs et Action/Générique** : une prise qui s'éteint toute seule.
* **Modes** : une prise par mode, allumée quand c'est le mode actuel. L'éteindre revient au mode précédent.
* **Haut-parleurs** : volume, et couper ou remettre le son.
* **Puissance, consommation et production** : ajoutées à l'accessoire quand l'équipement n'a qu'une seule chose à commander (prise, lumière, volet…). Sinon (compteur, triphasé…), elles ont leur propre accessoire. *Info/Production Electrique* n'existe qu'en Matter. Une consommation sans puissance n'est pas suivie en Matter.
* **Batterie** : le niveau et la charge sont ajoutés à chaque accessoire de l'équipement.
* **Météo** : température et humidité.

>Après une commande, l'application affiche tout de suite l'état demandé. Si l'équipement n'a pas suivi, son vrai état revient quelques secondes plus tard (20 secondes pour une serrure).

Nom, pièce et modifications
---------------------------

* **Nom** : celui de l'équipement, ou son pseudo. Matter le limite à 32 caractères, et une lettre accentuée compte double : un nom trop long est coupé.
* **Pièce** : les pièces de Jeedom ne sont pas transmises, il faut ranger les accessoires dans chaque application. Pour s'y retrouver, la pièce et le nom Jeedom sont indiqués dans le *fabricant* de l'accessoire.
* **Identifier** : si l'application propose d'identifier un accessoire, son nom est écrit dans le log *homebridge_daemon* et s'affiche dans la page de configuration du plugin si elle est ouverte.
* **Redémarrage du démon** : les accessoires reprennent l'état actuel de Jeedom.
* **Équipement retiré, désactivé ou décoché** : il disparaît aussi de Matter au redémarrage suivant.
* **Puissance, consommation ou batterie ajoutée à un équipement déjà en Matter** : elle n'apparaît pas toute seule, et le log l'indique. Décochez l'équipement, redémarrez le démon, recochez-le et redémarrez à nouveau. Il faudra le remettre dans sa pièce.
* **Nombre d'accessoires** : la limite de 149 du pont HomeKit reste la même, car les deux ponts partagent les mêmes équipements.

Retirer ou recréer le pont Matter
---------------------------------

Pour ne plus utiliser une application, supprimez-y simplement le pont. S'il n'est plus dans aucune application, redémarrez le démon : le QR code du plugin peut servir à nouveau. Avec Maison, il peut rester une trace : supprimez-la aussi dans les Réglages de l'iPhone > Général > Accessoires Matter (ou *Matter* > *Accessoires* selon la version d'iOS).

Pour repartir de zéro, utilisez le bouton *Réparer Matter* de la section *Dépannage* : un nouveau pont est créé, avec un nouveau QR code. Le pont HomeKit n'est pas touché. Retirez d'abord l'ancien pont de **toutes** les applications.

Installer des Plugins Pour Homebridge
=====================================

>Attention : réservé aux utilisateurs avancés et qui comprennent l'anglais.

Il arrive parfois que les types génériques ne suffisent pas pour intégrer votre équipement car celui-ci n'a pas un comportement **générique** mais vraiment **spécifique** ou bien encore qu'il n'existe pas de plugin dans jeedom pour l'intégrer, dans ces cas là, vous pouvez passer par un "*Plugin pour homebridge*".

>**Attention vocabulaire** : vous l'aurez compris, on risque vite de s'emmêler les pinceaux dans les termes plugins... de quel plugin parle-t-on ? Pour jeedom ? Pour homebridge ? Donc la dénomination suivante a été choisie :

* ***Plugin pour homebridge*** : module s'ajoutant à homebridge pour se connecter à votre équipement.
* ***Plugin homebridge*** : le plugin jeedom qui s'appelle homebridge installé sur jeedom via le Market.
* ***Plugin Jeedom xxx*** : un plugin xxx installé sur jeedom via le Market (ou autre)

En effet, le logiciel homebridge a été conçu de manière modulaire et vous pouvez ajouter à celui-ci des modules (plugins) qui se connectent directement à vos équipements (un exemple est le *plugin pour homebridge* nommé homebridge-caméra-ffmpeg qui est déjà intégré par les dépendances et permet d'importer vos camera du *plugin jeedom caméra*). Un autre exemple sont les plugins 
et homebridge-alexa (pré-installés également) qui sont un peu différents des autres, vous pouvez consulter le [Tutoriel pour homebridge-gsh sur Communauté](https://community.jeedom.com/t/tuto-homebridge-et-google-smart-home/13855){:target="_blank" rel="noopener"} et le [Tutoriel pour homebridge-alexa sur Communauté](https://community.jeedom.com/t/homebridge-et-homebridge-alexa-question-sur-les-noms/66104/15){:target="_blank" rel="noopener"}.

![schema partiel](../images/partialSchema.png)

>Certains *plugins pour homebridge* proposent aussi Matter : c'est indiqué dans leur documentation. Leurs équipements peuvent alors avoir leur propre QR code Matter.

Première Méthode (Via la config du plugin)
----------------

>Cette méthode peut être effectuée aussi bien quand vous êtes chez vous (en local) que à distance car elle utilise l'interface habituelle Jeedom.

Pour ajouter un *plugin pour homebridge*, il faut d'abord trouver le plugin qui vous convient... pour ce faire il faut faire une recherche dans cette liste : [http://www.homebridge.io](http://www.homebridge.io){:target="_blank" rel="noopener"} puis dans "Find a plugin" ( il y en a des centaines !!). Vous en trouverez peut être plusieurs, comparez les et regardez ceux qui ont été mis à jour récemment, ceux qui sont toujours actifs, ceux qui ont les fonctionnalités que vous désirez. 
![findAPlugin.png](../images/findAPlugin.png)

Une fois que vous avez trouvé celui qui vous convient, il faut aller dans la configuration du *plugin homebridge* et cliquer sur le bouton "*Plugins pour Homebridge*". ![bouton-plugins](../images/hb2-bouton-plugins.png) 

Tapez le nom du plugin (avec ou sans le début homebridge-, ou @auteur/homebridge-xxx pour un plugin publié sous le nom de son auteur), cliquez sur "Rechercher", vérifiez sur la fiche qu'il annonce être compatible avec votre installation, puis cliquez sur "Installer".

![fenetre-plugins](../images/hb2-fenetre-plugins.png)

Première étape effectuée ;-) sur la page github du *plugin pour homebridge* que vous avez trouvé, il indique probablement une commande de type npm install ... **ne la faite pas !**, cette première étape l'a faite pour vous :-) (certains indiquent aussi comment installer homebridge, vous vous doutez que c'est déjà fait aussi...)

![noNPM](../images/noNPM.png)

Seconde étape on va devoir donner la configuration du *plugin pour homebridge*... sur leur github, la plupart des plugins indiquent une structure json de configuration, si le plugin propose un formulaire dans Config-UI-X (bouton *Configurer* dans *Plugins pour Homebridge*), c'est le plus simple, à faire depuis votre réseau local. Sinon, il faut la recopier dans un nouveau bloc de l'onglet **Plateformes** ou **Accessoires** (bouton *Plateformes et accessoires* de la configuration du plugin homebridge, puis *Ajouter une plateforme* ou *Ajouter un accessoire*).

![bouton-plateformes](../images/hb2-bouton-plateformes.png)

![fenetre-plateformes](../images/hb2-fenetre-plateformes.png)

Il est possible que le *plugin pour homebridge* ne soit pas une plateforme mais un accessoire

![thisIsAccessory](../images/thisIsAccessory.png)![thisIsPlatform](../images/thisIsPlatform.png)

Dans ce cas là, il faut l'ajouter dans les **Accessoires supplémentaires**

>Attention, il faut recopier uniquement l'objet platform (un objet commence par { et terminé par }), pas tout le tableau platforms (avec s !!). (Idem avec accessories et accessory)

![onlyPlatform](../images/onlyPlatform.png)![onlyAccessory](../images/onlyAccessory.png)

>Chaque plateforme (ou accessoire) a son propre bloc : pour en ajouter une autre, cliquez sur *Ajouter une plateforme*, il n'y a plus de séparateur à mettre.

>Attention, le format json est assez difficile à écrire, recopiez bien les " et les , à la fin des lignes etc !!! Chaque bloc est vérifié pendant la saisie et indique l'erreur.

![bloc-erreur](../images/hb2-bloc-erreur.png)

Une fois copié, il faut l'adapter à votre système... modifier des logins/pass ou des clés ou des ip's etc... (je ne peux pas vous aider pour cette partie... chaque *plugin pour homebridge* a sa propre spécificité... il faut bien lire la marche à suivre sur le github du plugin en question...). 

Quand c'est fait vous pouvez sauvegarder et relancer le démon... et prier ;-) non, en fait il faut regarder dans le log homebridge_daemon qui vous indiquera s'il y a des erreurs (normalement les lignes commenceront avec le nom du plugin entre crochets...). 

![logEx](../images/logEx.png)

Si vous avez des erreurs, c'est généralement un problème de mot de passe ou de clé ou d'ip... vérifiez vos données et le github pour voir comment les obtenir. Si vous ne résolvez toujours pas vous pouvez faire un post dans communauté avec le tag **#plugin-homebridge** pour que je regarde si tout me semble cohérent ... si c'est cohérent il est fort probable que je vous redirige vers le github du *plugin pour homebridge* en question afin de leur poser des questions (en anglais...). **(Vous comprendrez que je ne peux pas faire le support pour des centaines de plugins développés par plein de gens dans le monde...)**

Si tout se passe bien, voilà vous avez configuré votre *plugin pour homebridge* ! Enjoy ;-)

Seconde Méthode (Via l'interface Config-UI-X)
--------------------------------------------------------

>Cette méthode ne peut être effectuée que à partir de chez vous (en local) car cette interface utilise un port différent de jeedom (33221) et ne sera donc par défaut pas accessible (via DNS Jeedom par ex) sans redirection de port (déconseillé !) ou reverse proxy (mieux déjà :))

Depuis peu, l'interface **Config-UI-X** a été ajoutée au *plugin homebridge*, celle-ci est accessible via le bouton suivant :

![bouton-configuix](../images/hb2-bouton-configuix.png)

Le plugin peut aussi s'installer via l'onglet "Plugins" de cette interface, vous recherchez dans la barre supérieure :

![cuixPlugins](../images/cuix-plugins.png)

Et cliquez sur "installer".

![pluginEx](../images/pluginEx.png)

Une fois le *plugin pour homebridge* installé, soit il ne le prévoit pas de Réglages (dans ce cas, cliquez sur "Ouvrir L'éditeur de config" et référez-vous à la première méthode sur les rêgles d'écriture dans le fichier configuration JSON (sauf le \| évidemment))

![manualPlugin](../images/manualPlugin.png)

soit celui-ci prévoit un bouton "Réglages" pour vous aider à le configurer (malheureusement en anglais pas encore traduisible) :

![pluginExOK](../images/pluginExOK.png)

Une fois que vous avez terminé la configuration cliquez sur Enregistrer en bas de cette fenêtre.

![enregistrer](../images/enregistrer.png)

Il vous suffit maintenant de relancer le démon afin que la nouvelle configuration soit prise en compte, vous pouvez le faire soit dans jeedom soit dans l'interface via le bouton power en haut à droite

![image](https://user-images.githubusercontent.com/28622481/211325734-f348d49f-da65-4e16-a79d-2898fa191ba0.png)



Troubleshooting
=================

Support
-------
**Merci de passer par le forum, de créer *un* sujet par demande et de lire les autres sujets s'ils ressemblent au votre (ceux créés après la sortie de ce plugin, c'est logique :-))**

Point important si multi-prise/multi-relay
------------------------------------------

>Les références vers l'état dans les actions sont primordiales dans le cas où vous avez un équipement avec des états semblables multiples (multi-prise, multi-relay) !! Sinon pas de lien entre l'état et ses actions liées possible.

Pour un "virtuel" : 

![RefEtat](../images/reference-etat.png)

Pour un accessoire physique (Dimmer 2 de Fibaro par exemple) : 

![Dimmer](../images/ref2.png)

FAQ
----

**-> Le pont Homebridge n'apparaît pas dans l'application Maison !**

>Vérifiez que le statut du démon Homebridge est sur OK.

![demon-homebridge.png](../images/demon-homebridge.png)

>Pour inclure votre Jeedom dans HomeKit, via une application compatible (par exemple Maison ou Eve), vérifiez que votre appareil iOS est connecté au même réseau que votre Jeedom. (Il ne peut y avoir **aucun routage** entre jeedom et votre appareil iOS)

![page-configuration](../images/hb2-matter-page-configuration.png)

**-> Le démon Homebridge ne veut pas démarrer !**

>Vérifiez que vous disposez de la dernière version des dépendances. En cas de doute, il est possible de les réinstaller en cliquant sur "Relancer". Si la réinstallation des dépendances ne fonctionne pas ou indique une erreur dans le log des dépendances, dépliez la section *Dépannage* en bas de la page de configuration du plugin et cliquez sur *Réparer & réinstaller*.

![dependances-homebridge](../images/dependances-homebridge.png)

**-> Mon équipement n'apparaît pas dans Homebridge !**

>Vérifiez que la case "Envoyer à Homebridge" est cochée dans la configuration de la pièce du plugin Homebridge.

**-> La case "Envoyer à Homebridge" est bien cochée mais mon équipement n'apparaît toujours pas !**

>Vérifiez dans la configuration de votre équipement que celui-ci est activé, et dans une pièce.

<br/>

>Vérifiez que les types génériques sont bien configurés. Chaque équipement envoyé à Homebridge doit avoir au moins un type générique "Etat".

![ypegelumi](../images/ypegelumi.png)

>Regardez l'équipement dans la fenêtre de sa pièce. S'il est en rouge, une erreur a empêché de le créer au démarrage du démon : elle est indiquée sur sa carte. S'il était déjà dans Maison, il y reste « Sans réponse », avec sa pièce et ses automatisations, jusqu'à la correction. Les autres équipements ne sont pas touchés.

**-> J'ai mon Homebridge qui n'exécute pas les commandes !**

>Il faut bien mettre à jour le plugin. Vérifiez le type générique de la commande.

**-> J'ai bien le retour d'état d'un équipement mais impossible de le piloter !**

>Vérifiez que les types génériques sont bien configurés. Il doit y avoir une cohérence entre les types. Si vous avez le type "Info Lumière Etat", vérifiez que les actions sont de types "Action / Lumière Bouton On" etc... Voir aussi la référence à l'état (le point important ci-dessus)

**-> Le message "sans réponse" apparaît dans l'application Maison ou Eve sur plusieurs équipements**

![sans-reponse](../images/sans-reponse.png)

1. Redémarrez votre iPhone,iPad, Mac (celui qui vous indique "sans réponse"). Si ce n'est pas réglé, passez au point suivant.
2. Si vous avez des concentrateurs HomeKit (iPad(si ancienne infra homekit)/AppleTV/HomePod), redémarrez-les tous !
3. Si vous n'avez pas de concentrateur HomeKit (iPad(si ancienne infra homekit)/AppleTV/HomePod), vérifiez que vous êtes connecté au même réseau que votre Jeedom. (Pas de routage supporté par le protocol HomeKit)
4. Si ce n'est pas réglé, relancez votre box/routeur.
5. Si ce n'est pas réglé, vérifiez que le démon est activé. Si ce n'est pas le cas, redémarrez le. Vérifiez qu'il n'y a aucune erreur dans le log.
6. Si ce n'est pas réglé, lancez une réparation : bouton *Réparer* de la section *Dépannage* (à déplier) en bas de la configuration du plugin (il faut retirer le pont dans Maison).
7. Si ce n'est pas réglé, vous avez un problème réseau, veillez à activer le multicast/multicast DNS/mDNS sur tout le trajet entre Jeedom et votre iPhone/iPad/... et votre concentrateur HomeKit (iPad(si ancienne infra homekit)/AppleTV/HomePod). Aucun routage entre ces trois périphériques n'est supporté. Testez aussi le paramètre IGMP Snooping, s'il est activé, désactivez-le et inversément (mais gardez une cohérence entre vos périphériques). 

**-> L'ajout du pont Matter échoue ou le pont n'est pas trouvé**

1. Regardez le bandeau d'état du plugin : IPv6, Docker, heure du système et démarrage du pont y sont vérifiés.
2. Vérifiez que le téléphone, le concentrateur et Jeedom sont sur le même réseau (pas de VLAN, pas de réseau invité, pas de VPN actif sur le téléphone).
3. Vérifiez que vous scannez le QR code du bloc **Matter**, pas celui de HomeKit.
4. Le pont est déjà dans une autre application ? Le code du plugin ne sert que pour la première : voir *Ajouter une deuxième application*.
5. Le démon tourne depuis plus de deux jours sans que le pont ait été ajouté ? Redémarrez-le : le pont n'accepte un premier appairage que pendant 48 heures après son démarrage.
6. Avec Google Home, vérifiez le projet dans la Google Home Developer Console : même compte Google, *Vendor ID* `0xFFF1` et *Product ID* `0x8001`.
7. En dernier recours, *Réparer Matter* dans la section *Dépannage*, puis ajoutez le pont avec le nouveau QR code.

**-> Un équipement est dans HomeKit mais pas dans mon application Matter**

>L'application ne connaît peut-être pas ce type d'équipement : voir le tableau du chapitre *Équipements envoyés en Matter*. Si le type est pris en charge, vérifiez dans le log homebridge_daemon qu'il n'y a pas d'erreur à la création de l'accessoire.

**-> Mes équipements apparaissent deux fois dans Maison**

>Les ponts HomeKit et Matter ont tous les deux été ajoutés dans Maison. Retirez l'un des deux (gardez de préférence HomeKit).

**-> Une commande échoue ou l'état revient en arrière**

>Regardez le log homebridge_daemon : si la commande n'existe pas dans Jeedom, il indique « rien n'est envoyé » et le type générique qui manque.

>Beaucoup d'informations se trouvent dans les logs, le prochain chapitre vous expliquera comment les analyser.

Interprétation des LOGS Homebridge
-----------------------------------

<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 1 (111)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ Accessoire visible, pas coché pour Homebridge
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ KO : Accessoire Ignoré
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>L'Accessoire 1 est visible mais la case "Envoyer vers Homebridge" n'est pas cochée. L'accessoire ne sera donc pas ajouté dans Homebridge.

<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 2 (222)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ Nouvel accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ OK : Ajout de l'accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>
ou
<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 2 (222)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ OK :  Mise à jour de l'accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>L'Accessoire 2 est visible et la case "Envoyer vers Homebridge" est cochée. L'accessoire sera donc ajouté dans Homebridge.

<pre><code>----
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 3 (333)
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Info/Prise Etat"
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] │ Accessoire sans Type Générique
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] │ KO : Accessoire Ignoré
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>L'Accessoire 3 est visible et la case "Envoyer vers Homebridge" est cochée. Mais il n'y a pas de type générique "Etat" (ou celui-ci n'est pas visible). L'accessoire ne sera donc pas intégré dans Homebridge. Pour corriger ce problème, ajoutez le type générique "Info / Prise Etat" à l'accessoire (ou cochez la case "visible").

<pre><code>----

[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 4 (444)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Info/Lumière Etat" ou "Info/Lumière Couleur"
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Action/Prise Bouton On" ou reférence à l'état non définie sur la commande On
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] │ Nouvel accessoire (Accessoire 4)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] │ OK : Ajout de l'accessoire (Accessoire 4)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>Il y a une incohérence entre les types génériques. Les types "actions" ne correpondent pas au type "info". Pour corriger le problème, modifiez les types génériques de l'accessoire en gardant une cohérence entre les types actions et info.

<pre><code>----
HAP Warning: Characteristic E863F129-079E-48FF-8F27-9C2605A29F52 not in required or optional characteristics for service 00000080-0000-1000-8000-0026BB765291. Adding anyway.
----</code></pre>

>Cet avertissement peut être ignoré.

<pre><code>----
sh: 1: homebridge: not found
----</code></pre>

>Les dépendances Homebridge ne sont pas installées ou certains fichiers sont manquants. Cliquez sur "Relancer"

![dependances-homebridge](../images/dependances-homebridge.png)

<pre><code>----
[12/25/2026, 4:10:00 AM] [Jeedom] [INFO] [Commande de Matter] Nom:Volet salon(d1383075-0a3a-4bd7-bc78-4d8510e04a62):40%
[12/25/2026, 4:10:01 AM] [Jeedom] [INFO] [Commande envoyée à Matter] Cause de modif: "Etat" (1796) Envoi position:40% dans Volet salon
----</code></pre>

>La première ligne est une demande venue d'une application Matter. La seconde est un état de Jeedom envoyé à Matter, avec la commande Jeedom qui l'a provoqué et son id.

<pre><code>----
[12/25/2026, 4:10:00 AM] [Jeedom] [INFO] [Matter] Lampe bureau : état remis à jour (onOff, levelControl)
----</code></pre>

>L'état de la lampe avait changé pendant que le démon était arrêté : il a été corrigé au démarrage.


Exemple de configuration
=========================

Lumière
-------

Type d'accessoire : Dimmer 2 de Fibaro (Z-Wave)

![lumiere](../images/lumiere.png)

Type d'accessoire : Double contact de Nodon (EnOcean)

![lumiere-2](../images/lumiere-2.png)

Si les deux contacts sont utilisés, copier-coller les types génériques On-1 sur On-2, Off-1 sur Off-2 et Etat-1 sur Etat-2.

**Exemple Lumière simple 3 commandes : info d'état binaire (0 ou 1)/bouton allumer/bouton fermer :**

|Type générique|Sur quelle commande appliquer|
|--------------|-----------------------------|
|Info/Lumière Etat|Sur la commande info indiquant l'état binaire de la lumière<br/>0 = Eteint<br/> 1 = Allumé|  
|Action/Lumière Bouton On|Sur la commande qui permet d'allumer la lumière|
|Action/Lumière Bouton Off|Sur la commande qui permet d'éteindre la lumière|

<br/>
**Exemple Lumière avec variateur de luminosité (état et luminosité séparés) :**

|Type générique|Sur quelle commande appliquer|
|--------------|-----------------------------|
|Info/Lumière Etat|Sur la commande info indiquant l'état binaire de la lumière<br/>0 = Eteint<br/> 1 = Allumé<br/>**Ce type générique DOIT être utilisé, sinon votre équipement ne sera pas considéré comme une lumière !**|
|Info/Lumière Luminosité|Sur la commande info indiquant la valeur de la luminosité|
|Action/Lumière Slider|Sur la commande action de variation de la luminosité|
|Action/Lumière Bouton On|Sur la commande qui permet d'allumer la lumière|
|Action/Lumière Bouton Off|Sur la commande qui permet d'éteindre la lumière|

<br/>
**Exemple Lumière avec variateur, une seule commande donnant l'état et la luminosité :**

|Type générique|Sur quelle commande appliquer|
|--------------|-----------------------------|
|Info/Lumière Etat|Sur la commande info indiquant la valeur de la luminosité, qui indique aussi l'état d'allumage :<br/>0 = Eteint<br/> autre que 0 = Allumé<br/>**Ce type générique DOIT être utilisé, sinon votre équipement ne sera pas considéré comme une lumière !**|
|Action/Lumière Slider|Sur la commande action de variation de la luminosité|
|Action/Lumière Bouton On|Sur la commande qui permet d'allumer la lumière|
|Action/Lumière Bouton Off|Sur la commande qui permet d'éteindre la lumière|

Température et hydrométrie
---------------------------

Type d'accessoire : Sonde Oregon (RfxCom) et Xiaomi Aqara

![temperature](../images/temperature.png)

Détecteur d'ouverture
----------------------

Type d'accessoire : Détecteur Fibaro (Z-Wave)

### Fenêtre #

![fenetre](../images/fenetre.png)

Si un capteur de température est utilisé, mettre "Info / Température" sur le nom de la commande Température.

### Porte #

![porte](../images/porte.png)

Si un capteur de température est utilisé, mettre "Info / Température" sur le nom de la commande Température.

Détecteur de fuite
------------------

Type d'accessoire : Détecteur Fibaro (Z-Wave)

![fuite](../images/fuite.png)

Détecteur de fumées
--------------------

Type d'accessoire : Détecteur Fibaro (Z-Wave)

![fumee](../images/fumee.png)

Volets roulants
----------------- 

Type d'accessoire : Détecteur Fibaro FGR-222 (Z-Wave)

![volet](../images/volet.png)

Porte de garage
-----------------

Type d'accessoire : Aeotec - Contrôleur de porte de garage (GEN5) (Z-Wave)

![garage](../images/garage.png)

Interrupteur programmable
-----------------------

### Interrupteur programmable multi-valeur #

Type d'accessoire : NODON Interrupteur mural Z-Wave Plus

![bouton](../images/bouton.png)

La tableau ci dessus indique les valeurs renvoyées par l'interrupteur pour chaque type d'appuie. Il faudra reporter les valeurs dans les paramètres du plugin.

![tg-inter](../images/tg-inter.png)

Voici le résultat dans l'app maison : 

![inter01](../images/inter01.png)
![inter02](../images/inter02.png)

Type d'accessoire : Bouton simple Click XIAOMI Aquara

![bouton-xiaomi](../images/bouton-xiaomi.png)

### Interrupteur programmable binaire #

Ce type générique possède 3 options (Simple click, long click et double click). Il faut que l'accessoire possède une info par type générique. Cette action doit être binaire.

Type d'accessoire : NODON Interrupteur mural ENOCEAN

L'interrupteur enocean de NODON, possède 4 informations (bt1, bt2, bt3 et bt4). Chaque information est de type binaire : 

![enocean](../images/enocean.png)

Voici les paramètres pour cet accessoire : 

![tg-bouton02](../images/tg-bouton02.png)

Homebridge va créer 1 accessoires mais avec 4 boutons :

![bt01](../images/bt01.png)

Type d'accessoire : EDISIO interrupteur 4 boutons : 

Cet accessoire possède 2 actions par bouton mais avec 2 ID binaires différents (1 ID par action).

![edisio](../images/edisio.png)

Voici les paramètres pour cet accessoire : 

![edisio02](../images/edisio02.png)

Homebridge va créer 1 accessoires, avec 4 boutons et 2 actions par boutons :

![edisio03](../images/edisio03.png)

Bouton poussoir 
------------------------------------------------

Ce type générique est utilisé par des accessoires qui ne nécessitent pas de retour d'état. Le bouton poussoir est le parfait exemple. 
Dans cet exemple, un simple appui sur le bouton poussoir permet de lancer un script (avec le plugin script).

Le Bouton poussoir sera crée à l'aide du plugin virtuel.

![BP](../images/bp.png)

Voici les paramètres pour cet accessoire : 

![TGBP](../images/tgbp.png)

Dans l'application Maison, le Bouton poussoir sera représenté comme un interrupteur. Un appui dessus permet le lancement du script et l'interrupteur repasse à OFF (0) tout seul.

>Les commandes de camera (Zoom, Dézoom, Haut, Bas, Gauche, Droite, Présets) et les Action/Générique (de type "Défaut") sont automatiquement créées comme des boutons poussoir.

Virtuel
--------

Type d'accessoire : Interrupteur bistable avec le plugin virtuel

![virtuel](../images/virtuel.png)

![virtuel-tg](../images/virtuel-tg.png)

Caméra
------

Homebrige prend en charge les caméras.

![camera2.](../images/camera2.png)

En touchant la capture de la caméra souhaitée, elle s'affiche en plein écran et en live !

![camera3](../images/camera3.png)

Suivant les configurations matérielles, la qualité de la transmission peut varier. Par exemple, sur un NUC gen7 core i7, c'est quasiment du live ! La latence est très faible.

### Notification Photo # 
Celles-ci peuvent afficher une notification lorsqu'un mouvement est détecté par un capteur de présence. 

![notif](../images/notif.jpg)

**Avant iOS 13** : Il fallait que la caméra et le capteur soient configurés dans la même pièce et que les notifications du capteur soient activées.

**Depuis iOS 13** : Le capteur de mouvement doit faire partie du même équipement. Pour contourner ce problème, il faut :
1. Ajouter *"motion":true,* dans le **json de votre camera** comme dans l'exemple (Cela va créer un détecteur de mouvement et un interrupteur "virtuels" dans votre caméra. En actionnant l'interrupteur, le détecteur intégré à la caméra s'active.).
2. Créer une **Automation** dans Maison pour activer l'interrupteur de la camera si votre détecteur de mouvement Jeedom est activé.
3. **Activer les notifications** dans la Caméra (roue crantée > Notification).
4. Faire déclencher votre détecteur de mouvement Jeedom, vous avez une notification

<pre><code>
{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Salon",
	 "motion":true,
         "videoConfig":{
            [...]
         }
      }
   ]
}
</code></pre>

> Plus d'informations (en anglais) ici : [Wiki Homebridge-Camera-FFMPEG](https://sunoo.github.io/homebridge-camera-ffmpeg/automation/switch.html)

### Exemples de configuration # 

Les caméras décrites ci-dessous ont été testées. Elles sont donc fonctionnelles dans Homebridge.

L'intégration des caméras se fait via la bouton rouge "Plateforme Homebridge supplémentaire".

![plateforme-hb](../images/plateforme-hb.png)

Il suffira ensuite d'ajouter les caméras configurées depuis le menu "Maison" de l'application "Maison" : sélectionner le bouton "+", puis "Ajouter un accessoire". Il faut alors scanner le code PIN Homebridge du plugin et sélectionner la caméra à ajouter (Attention, il ne faut pas scanner le QR Code sinon le message "Accessoire déjà ajouté" apparaîtra et l'ajout ne sera donc pas possible).

>Depuis homebridge-camera-ffmpeg > 2.0.0 les cameras sont ajoutées automatiquement, plus besoin de faire l'ajout manuel !!!

### Foscam C1 #

>Cette caméra pose problème à cause d'une taille de pixel non conforme, il est donc quasi impossible de la faire fonctionner correctement, elles est déconseillée !

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Salon",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:554/videoMain",
            "stillImageSource":"-i http://192.168.1.121:88/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30,
            "vcodec": "h264"
         }
      }
   ]
}</code></pre>

Remplacer les valeurs xxx.xxx.xxx.xxx par l'adresse IP de la caméra, login par le login de connexion à la caméra et password par le mot de passe de connexion à la caméra.

### Foscam C1 V2 # 

>Cette caméra pose problème à cause d'une taille de pixel non conforme, il est donc quasi impossible de la faire fonctionner correctement, elles est déconseillée !

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Son nom",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:Portrtsp/videoMain",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:Port/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30
         }
      }
   ]
}</code></pre>

Remplacer les valeurs xxx.xxx.xxx.xxx par l'adresse IP de la caméra, login par le login de connexion à la caméra et password par le mot de passe de connexion à la caméra.

### Foscam FI9821P #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"son nom",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:Port/videoMain",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:Port/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30
         }
      }
   ]
}</code></pre>

Remplacer les valeurs xxx.xxx.xxx.xxx par l'adresse IP de la caméra, login par le login de connexion à la caméra et password par le mot de passe de connexion à la caméra.

### Foscam FI9803 V3 #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Son nom",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:Portrtsp/videoMain",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:Port/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30
         }
      }
   ]
}</code></pre>

### wanscam rtsp HW0043 #

<pre><code>{
 "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Arrière",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:554/1",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx/web/tmpfs/snap.jpg",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30,
            "vcodec": "h264"
         }
      }
   ]
}</code></pre>

Remplacer les valeurs xxx.xxx.xxx.xxx par l'adresse IP de la caméra, login par le login de connexion à la caméra et password par le mot de passe de connexion à la caméra.

### Dlink DCS-5020L #

<pre><code>{
  "platform": "Camera-ffmpeg",
  "cameras": [
	{
	  "name": "Camera Cellier",
	  "videoConfig": {
		"source": "-f mjpeg -i http://login:password@xxx.xxx.xxx.xxx/mjpeg.cgi",
		"stillImageSource": "-f mjpeg -i http://login:password@xxx.xxx.xxx.xxx/image/jpeg.cgi",
		"maxStreams": 2,
		"maxWidth": 640,
		"maxHeight": 480,
		"maxFPS": 30,
		"vcodec": "h264"
	  }
	}
  ]
}
</code></pre>

Remplacer les valeurs xxx.xxx.xxx.xxx par l'adresse IP de la caméra, login par le login de connexion à la caméra et password par le mot de passe de connexion à la caméra.

### DCS-932L #

<pre><code> {
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera Garage1",
         "videoConfig":{
            "source":"-i http://login:password@xxx.xxx.xxx.xxx:port/video.cgi",
 "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:port/image.jpg",
           "maxStreams":5,
     "maxWidth": 1280,
      	"maxHeight": 720,
"vcodec": "h264_omx",
      "maxFPS":30
         }
      }
   ] 
} 
</code></pre>

Remplacer les valeurs xxx.xxx.xxx.xxx par l'adresse IP de la caméra, login par le login de connexion à la caméra et password par le mot de passe de connexion à la caméra. Merci à gui59169 pour l'intégration de cette caméra.

###  Synology Surveillance Station #

<pre><code> {
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Salon",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:554/Sms=CAMID.unicast",
            "stillImageSource":"-rtsp_transport tcp -i rtsp://login:password@IP:554/Sms=CAMID.unicast -updatefirst",
            "maxStreams":2,
            "maxWidth":2688,
            "maxHeight":1520,
            "maxFPS":20,
            "vcodec": "h264"
         }
      }
   ]
}
</code></pre>

Remplacer les valeurs xxx.xxx.xxx.xxx par l'adresse IP de la caméra, login par le login de connexion à la caméra et password par le mot de passe de connexion à la caméra. Merci à mguyard pour l'intégration de cette caméra.

Dans Surveillance Station, clic droit sur la caméra et puis choisir "Share streaming Path"

### Netatmo Welcome #

Cette caméra deviendra officielement compatible HomeKit courant 2018. 
Son intégration dans Homebridge est néanmoins possible.

<pre><code>{
	"platform": "Camera-ffmpeg",
	"cameras": [
		{
		"name": "Camera Name",
		"videoConfig": {
			"source": "-i http://xxx.xxx.xxx.xxx/Local_Access_Key/live/files/high/index.m3u8",
			"stillImageSource": "-i http://xxx.xxx.xxx.xxx/Local_Access_Key/live/snapshot_720.jpg",
			"maxStreams": 2,
			"maxWidth": 1280,
			"maxHeight": 720,
			"maxFPS": 30
			}
		}
	]
}</code></pre>


Remplacer les valeurs xxx.xxx.xxx.xxx par l'adresse IP la caméra et Local_Access_Key -> voir dans le plugin Caméra l'URL de capture /Local_Access_Key/live/snapshot_720.jpg.

![camera](../images/camera.png)

### Configurer plusieurs caméras (ou plateformes) #

Pour configurer plusieurs plateformes, il suffit de mettre chaque configuration dans son propre bloc (*Ajouter une plateforme*).
Pour configurer plusieurs caméras, il faut les placer toutes les deux dans le tableau "**cameras**" séparées par une virgule (ou par simplicité, dans une nouvelle platform: "Camera-ffmpeg", elles seront fusionnées automatiquement.

<pre><code>{
  "platform": "Camera-ffmpeg",
  "cameras": [
	{
	  "name": "Cellier 1",
	  "videoConfig": {
		"source": "-f mjpeg -i http://login:password@adresseIP/mjpeg.cgi",
		"stillImageSource": "-f mjpeg -i http://login:password@adresseIP/image/jpeg.cgi",
		"maxStreams": 2,
		"maxWidth": 640,
		"maxHeight": 480,
		"maxFPS": 30,
		"vcodec": "h264"
	  }
	},{
	  "name": "Salon 1",
	  "videoConfig": {
		"source": "-i http://adresseip/xxxxxxx/live/files/high/index.m3u8",
		"stillImageSource": "-i http://adresseIP/xxxxxx/live/snapshot_720.jpg",
		"maxStreams": 2,
		"maxWidth": 1280,
		"maxHeight": 720,
		"maxFPS": 30
	  }
	}
  ]
}</code></pre>

Et, dans un autre bloc :

<pre><code>{
    "platform": "Alexa",
    "name": "Alexa",
    "username": "....",
    "password": "...."
}</code></pre>

**Cela est également valable pour toute autre plateforme comme le thermostat NEST, alexa ou google smarthome par exemple.**

### Migration des caméras dans homebridge-camera-ffmpeg > 2.0.0 #

Depuis la dernière version du plugin homebridge-camera-ffmpeg, les caméras s'affichent automatiquement dans maison sans besoin de les ajouter manuellement dans maison.  Néanmoins, si vous les aviez déjà ajoutées manuellement, vous allez avoir des doublons.  Voici la procédure pour détecter l'ancienne caméra et la supprimer de Maison :

![ProcedureMigrationCameras](../images/migrationCameras.png)

(cette procédure s'affichera également dans la configuration de homebridge si le démon est démarré et que vous n'avez pas encore cliqué sur "J'ai fait ces modifications, merci!")


Station météo NETATMO
---------------------

Type d'accessoires : Module intérieur, module extérieur et module intérieur additionnel. 

### Module intérieur #

![netatmo-1](../images/netatmo-1.png)

### Module extérieur #

![netatmo-2](../images/netatmo-2.png)

### Module intérieur additionnel #

![netatmo-3](../images/netatmo-3.png)

Représentation graphique dans Maison : 

![netatmo-4](../images/netatmo-4.png)

Représentation graphique dans Eve avec les courbes : 

![netatmo-5](../images/netatmo-5.png)

Type Générique Info/Générique
---------------------

Le type générique "Info/Générique" permet de faire remonter n'importe quelle valeur "info" de tout type dans Homebridge. **Quelques exemples sont décrits dans ce chapitre.**

**L'information à remonter dans Homebridge ne doit pas dépasser 64 caractères.**

>**Seule l'application d'Elgato Eve est compatible avec ce type générique. Les équipements utilisant ce type générique n'apparaitront pas dans l'application Maison d'Apple.**

>**Les interactions avec Siri ainsi que les automations ne sont pas possibles avec ce type générique**

>**Il est n'est pas possible de renommer l'accessoire**


![custom-2](../images/custom-2.png)


### Utilisation avec le plugin vigilance méteo #

![custom-7](../images/custom-7.png)

![custom-6](../images/custom-6.png)

Plugins spécifiques
===================

Plugin "Thermostat"
---------------------

>Pour configurer le plugin "Thermostat", il faut se référer à la documentation du plugin à cette adresse : (https://doc.jeedom.com/fr_FR/plugins/wellness/thermostat/).

### Configuration #

Les modes "Chauffer", "Refroidir", "Éteint" et "Auto" sont à configurer : il faut attribuer un mode du plugin "Thermostat" à chaque mode de HomeKit.

Pour "Éteint", la commande dont le nom veut dire arrêt (Off, Arrêt, Éteint, Stop…) est proposée automatiquement, on peut en choisir une autre. Sans commande pour "Éteint", "Éteint" dans Maison ne fait rien (un avertissement est écrit dans le log).

>Ces réglages valent aussi pour Matter : seuls les modes configurés sont acceptés. En Matter, le mode Auto n'existe que pour les thermostats HC.

La ligne "Auto" propose trois choix :
* **Renvoyer la consigne** (par défaut) : "Auto" dans Maison renvoie la consigne actuelle, ce qui remet le plugin Thermostat en mode Aucun (voir **E** ci-dessous).
* **Masquer** : "Auto" n'est plus proposé dans Maison (utile pour une climatisation qui n'a pas de mode automatique).
* **Une commande de mode** : "Auto" dans Maison exécute cette commande (par exemple le mode Auto d'une climatisation). Une commande nommée Auto, Automatique… est proposée automatiquement.

![thermostat](../images/thermostat.png)


### Présentation #

![thermostat1](../images/thermostat1.png)

* **A** : Température Cible ou Consigne : Température envoyée au plugin Thermostat (Passe en mode Auto sur Maison et Eve / Mode Aucun sur widget Thermostat)
* **B** : Température Ambiante : Température de référence pour le plugin Thermostat.
* **C** : Commande de modification de la Consigne A : Augmenter ou diminuer la température à l’aide du curseur. Cela aura pour action de modifier également le mode du chauffage E qui passera à AUCUN dans le dashboard Jeedom.
* **D** : Statut du thermostat retourné par le plugin Thermostat : Arrêté (ou Désactivé ou Eteint) (Rond vert dans Maison) / Chauffage (Rond Orange dans Maison) / Climatisation (Rond Bleu dans Maison).

* **E** : Mode Auto (dans Maison ou Eve) : par défaut, correspond au mode Aucun dans Jeedom où le Plugin Thermostat décide de ce qu'il doit faire en fonction de la température qu'on lui envoie. Ce mode permet de régler une température cible via le curseur C. Il peut aussi exécuter une commande ou être masqué (ligne "Auto" de la configuration du Thermostat dans le Plugin Homebridge)

* **F** : Mode Clim / Refroidir : Mode customisé associé manuellement dans la configuration du Thermostat dans le Plugin Homebridge. Permet de lancer le mode associé dans le plugin Thermostat. (Repasse en mode AUTO, si une température cible est donnée)

* **G** : Mode Chauf / Chauffer : Mode customisé associé manuellement dans la configuration du Thermostat dans le Plugin Homebridge. Permet de lancer le mode associé dans le plugin Thermostat. (Repasse en mode AUTO, si une température cible est donnée)

* **H** : Eteint / Off : permet d'éteindre le thermostat (commande choisie sur la ligne "Éteint" de la configuration du Thermostat dans le Plugin Homebridge).
* **I** : Verrouillage/Protection Enfants (uniquement dans Eve) : permet de verrouiller le thermostat. (modifié)

### Utilisation #

En cliquant sur "CHAUF" ou "Chauffer", on active le mode du thermostat associé. Idem pour "CLIM" ou "Refroidir".

Plugin "Alarme"
---------------

>La fonctionnalité de l'alarme dans Homebridge est compatible uniquement (pour l'instant) avec le plugin Jeedom "Alarme". Pour configurer le plugin "Alarme", il faut se référer à la documentation du plugin disponible à cette adresse : https://jeedom.github.io/plugin-alarm/fr_FR/.

**Ce mode fonctionne avec l'application d'Apple Maison et celle d'Elgato Eve.**

### Configuration #

Dans HomeKit, la fonction alarme est gérée suivant 4 modes : "Désactivée", "Nuit", "A distance" et "Domicile".

![alarme](../images/alarme.png)
![alarmeeve](../images/alarmeeve.png)

Le mode "Désactivé", inhibe l'ensemble des modes d'alarme du plugin "Alarme". Les actions de l'onglet "Désactivation OK" sont lancées (en fonction du mode de sortie).

![inhibe](../images/inhibe.png)

Les 3 autres modes, sont à définir dans la configuration du plugin Homebridge.


![configalarme](../images/configalarme.png)


>Le "mode Jeedom" correspond aux modes du plugin "Alarme".

![modealarme](../images/modealarme.png)

Il suffit d'affecter le "mode Jeedom" au mode Homebridge choisi.

### Utilisation #

Il suffit de cliquer sur l'icone "Alarme" dans l'application Maison.

![iconealarme](../images/iconealarme.png)

Et de sélectionner le mode.

![selmodealarme](../images/selmodealarme.png)

L'alarme est activée.

Sur le dashboard : 

![alarmeactive](../images/alarmeactive.png)

Sur l'application Maison : 

![alarmeactive2](../images/alarmeactive2.png)

Pour la désactiver, il suffit de sélectionner "Désactivée". Les actions définies dans la partie "Désactivation OK" du plugin "Alarme" vont s'exécuter.

![desactivationok](../images/desactivationok.png)

En cas de déclenchement de l'alarme, une notification apparaît sur le téléphone.

![alarmedeclanchee](../images/alarmedeclanchee.png)
![reinitialiseralarme](../images/reinitialiseralarme.png)

Pour la désarmer, il faut cliquer sur l'icône "Alarme" et sélectionner "Désactivée".


Les actions définies dans la partie "Réinitialisation" du plugin "Alarme" vont s'éxécuter.

![reinitialisation](../images/reinitialisation.png)


Plugin "Méteo"
---------------

Le plugin météo est compatible avec les applications Maison et Eve. Cependant, dans Maison (et en Matter), seules la température et l'humidité sont remontées. Dans Eve, l'ensemble des informations sont disponibles.

![config-meteo](../images/config-meteo.png)

Pour activer le plugin météo, il suffit de cocher la case "Envoyer à Homebridge". Le configuration se fait tout seule.

![meteo-eve](../images/meteo-eve.png)
![meteo-home](../images/meteo-home.png)

Plugin "Mode"
---------------------

le plugin mode est auto configuré par le plugin. 
![mode](../images/mode.png)

Dans l'app Maison, les modes sont représentés avec des interrupteurs (des prises en Matter). 

![modehk](../images/modehk.png)

Pour activer un mode, il suffit de basculer l'interrupteur sur ON sur le mode souhaité. L'interrupteur du mode précédent, passe automatiquement sur OFF. En basculant un mode actif sur OFF, le mode précédent repasse sur ON.

Les modes fonctionnent avec Siri. Dans l'exemple ci dessus, les noms des modes sont les suivants : 

* **1** : Je suis présent.
* **2** : Je suis absent.
* **3** : Nuit.

Le plugin, ajoute automatiquement le terme "mode" avant. Ce qui donne au niveau des interrupteurs : 
* **1** : Mode je suis présent.
* **2** : Mode je suis absent.
* **3** : Mode nuit.

Si dans le nom du mode d'origine contient déjà le terme "mode" (ou "modo" en espagnol), il n'est pas ajouté.

Pour activer le mode "je suis absent" il faut demander à Siri:  "Dis Siri, Active le mode je suis absent".

![modesiri](../images/modesiri.png)

>Certains modes ne fonctionneront pas avec Siri, le mode Nuit et le mode Jour par exemple. Si vous demandez à Siri d'activer le mode nuit, il activera Night Shift. Vous pouvez contourner ceci en demandant explicitement : "Dis Siri, active l'interrupteur Mode Nuit" ou en associant l'interrupteur à la Scène "Bonne nuit".


Changelog
=========
[Voir ici](changelog)
