---
layout: default
lang: fr_FR
title: Plugin Omlet2 (beta)
description: Documentation de la version beta du plugin Omlet2
---

Ce plugin permet de suivre et piloter vos équipements connectés [Omlet](https://www.omlet.fr) : porte automatique de poulailler Smart Autodoor, lumière du poulailler, mangeoire...

Il passe par l'API cloud officielle d'Omlet (comme l'application Omlet) : Jeedom doit avoir accès à internet, mais il n'a pas besoin d'être sur le même réseau que vos équipements.

> Version beta : la mangeoire est prise en charge d'après le SDK officiel d'Omlet (la documentation de l'API n'en parle pas), sans avoir encore été testée sur un vrai équipement. Vos retours sont les bienvenus.

Configuration du plugin
=======================

Après installation du plugin, il vous suffit de l'activer et de renseigner votre clé API Omlet. Le plugin n'a ni dépendances ni démon : une tâche planifiée du plugin (**omlet2::pull**, visible dans le Moteur de tâches de Jeedom) tourne chaque minute et ne contacte le cloud Omlet que lorsqu'un relevé est dû.

Le plugin fonctionne avec Debian 11 (Bullseye) ou plus récent. La page **Santé** de Jeedom indique l'état du cloud Omlet et l'heure du prochain relevé.

Clé API Omlet
-------------

Deux façons de l'obtenir :

1. **Depuis la Developer Console Omlet (méthode officielle, conseillée)** : allez sur [smart.omlet.fr/developers](https://smart.omlet.fr/developers/login), connectez-vous avec votre compte Omlet, ouvrez **API Keys** puis **Generate Key**. Copiez la clé, collez-la dans le champ **Clé API Omlet** de la configuration du plugin et cliquez sur **Vérifier** : le plugin l'essaie et l'enregistre.

2. **En se connectant avec votre compte Omlet** : renseignez votre adresse e-mail, votre mot de passe et choisissez le pays de votre compte dans la liste (France par défaut), puis cliquez sur **Obtenir la clé**. Le plugin se connecte une seule fois, comme l'application mobile Omlet, et enregistre la clé obtenue. **Votre mot de passe n'est jamais enregistré.** Cette méthode n'est pas documentée par Omlet : la clé obtenue n'apparaît pas dans la Developer Console et ne peut pas y être révoquée. Si un jour elle cesse de fonctionner, refaites simplement la connexion.

La clé est enregistrée chiffrée dans Jeedom. Après un changement de clé, le relevé reprend dans la minute.

Si la clé est refusée par Omlet (révoquée, expirée), un message apparaît dans le centre de messages de Jeedom et le plugin réessaie toutes les 30 minutes.

Périodicité
-----------

La périodicité est l'intervalle, **en minutes**, entre deux relevés du cloud Omlet. **Laissez le champ vide** (valeur par défaut, conseillée) : le plugin choisit pour chaque équipement, selon son alimentation et le mode choisi dans l'application Omlet (**Paramètres d'alimentation**, commande **Vérification des commandes**).

| Équipement | Sans webhook, champ vide | Sans webhook, champ rempli | Avec webhooks |
|---|---|---|---|
| Sur secteur | 5 minutes | votre valeur | votre valeur, ou 5 minutes si le champ est vide |
| Porte sur piles, **Notifications et contrôle** (réveil toutes les 10 minutes) | 10 minutes | votre valeur | 30 minutes |
| Porte sur piles, **Notifications uniquement** (quelques contacts par jour) | 30 minutes, et peu après chaque contact prévu | votre valeur, et peu après chaque contact prévu | peu après chaque contact prévu, 6 heures au plus |
| Équipement sur piles qui se réveille toutes les heures (mangeoire) | environ 1 heure, peu après son réveil | votre valeur, et peu après chaque contact prévu | peu après chaque contact prévu, 6 heures au plus |

Les **contacts prévus** sont :

-   l'ouverture et la fermeture automatiques : relevé 15 minutes après l'heure programmée ou, en mode lumière, après l'heure de la dernière fois (elle ne bouge que de quelques minutes par jour) ;
-   le prochain réveil annoncé par le cloud : relevé 5 minutes après.

A savoir :

-   Le minimum est de **5 minutes**. Un relevé chaque minute finit par faire bloquer l'adresse IP de Jeedom par Omlet pendant plusieurs heures.
-   Un seul appel relève tout le compte : avec plusieurs équipements, le relevé le plus proche l'emporte.
-   Interroger plus souvent un équipement sur piles n'apporte rien : le cloud ne connaît que ce que l'équipement lui a dit à son dernier réveil. Cela ne vide pas non plus ses piles.
-   Pendant le sommeil nocturne réglé dans l'application Omlet, le réglage automatique espace les relevés jusqu'au réveil.
-   Les webhooks sont considérés comme actifs si au moins un a été reçu dans les dernières 24 heures. Si un relevé découvre une ouverture ou une fermeture qu'aucun webhook n'a annoncée, le log l'indique et le relevé sans webhook reprend jusqu'au webhook suivant.
-   Une périodicité modifiée s'applique tout de suite, à partir du dernier relevé.

**Après une action** (ouvrir la porte, allumer la lumière...), un équipement connecté est relu 1, 2 et 3 minutes après. Sur piles, il est relu juste après son prochain réveil. Les relectures s'arrêtent dès que le résultat est visible. Un équipement vu en mouvement est aussi relu 3 minutes après.

**Quand le cloud Omlet ne répond plus**, le plugin espace ses essais : 5 minutes, 15 minutes, 1 heure, 3 heures, puis toutes les 6 heures. S'il demande de ralentir (erreur 429), le premier essai attend 15 minutes. Cet espacement est gardé quand Jeedom redémarre. Pendant ce temps, les commandes sont refusées et les webhooks n'appellent pas le cloud, pour ne pas prolonger le blocage. Une découverte manuelle reste possible toutes les 5 minutes.

**Après une panne** du cloud ou un arrêt de Jeedom de plus de 30 minutes, le plugin demande une seule fois au cloud la liste des événements récents. Les mouvements de la porte manqués sont écrits dans le log **omlet2** et ajoutés à l'historique de **Porte ouverte** (si elle est historisée), à leur vraie date. Ils ne déclenchent pas de scénario.

Le log **omlet2** indique chaque heure le nombre d'appels envoyés au cloud, aussi visible sur la page **Santé** avec le dernier webhook reçu et le dernier contact de chaque équipement.

Alertes de la porte
-------------------

Le plugin prévient dans cinq cas :

-   le soir, la porte n'a **pas été vue fermée** après la fermeture prévue ;
-   le matin, la porte n'a **pas été vue ouverte** après l'ouverture prévue ;
-   la porte n'a donné **aucune nouvelle depuis X heures** et son dernier état connu est ouvert. X se règle dans **Sans nouvelles depuis** (12 par défaut, 0 pour désactiver). En **Notifications uniquement**, la porte reste silencieuse entre l'ouverture et la fermeture : en été, prévoyez 18 heures ;
-   la porte signale un **défaut** : bloquée (`blocked`), sécurité anti-écrasement (`crush`) ou câblage (`wiring`). L'alerte part dès que le plugin lit le défaut : tout de suite avec les webhooks, sinon au relevé suivant. Selon Omlet, c'est le défaut de la dernière fermeture : il peut rester affiché jusqu'à la suivante. Une seule alerte est envoyée tant qu'il ne change pas ;
-   l'**horloge du boîtier** est fausse de plus de 10 minutes, ce qui décale les ouvertures et fermetures en mode Heure. Il faut deux lectures fausses de suite. Un petit retard peut passer inaperçu quand la porte contacte rarement le cloud.

L'heure prévue est l'heure programmée ou, en mode lumière, celle de la dernière fois (ou l'heure limite de la porte, si elle vient dans les deux heures qui suivent). Le **Délai avant l'alerte** se règle en minutes (30 par défaut, 5 minimum). Il ne dépend pas des nouveaux essais du plugin : la porte est relue une dernière fois juste avant l'alerte, et l'alerte part même si cette relecture échoue. Gardez au moins 15 minutes pour éviter les fausses alertes. La vérification a lieu toutes les 5 minutes. Il n'y a pas d'alerte si la porte a été rouverte (ou refermée) après l'heure prévue, ni pour un mouvement en mode manuel.

L'alerte part aussi quand le cloud Omlet ne répond plus : elle veut dire « pas vue fermée » (ou ouverte), pas forcément que la porte est restée dans l'autre position. Elle apparaît dans le centre de messages de Jeedom, et est envoyée à la **Commande de notification** choisie (application Jeedom, e-mail, Telegram...). Sauvegardez puis cliquez sur **Tester** pour l'essayer. Une seule alerte est envoyée par mouvement manqué.

Découverte automatique
----------------------

Activée par défaut : les équipements du compte Omlet sont créés au premier relevé, et ceux ajoutés ensuite au compte le sont au relevé suivant. Un équipement supprimé de Jeedom n'est pas recréé automatiquement ; le bouton **Découverte** le recrée.

Webhooks (optionnel)
--------------------

Avec les webhooks, Omlet prévient Jeedom dès qu'un état change (porte, lumière...) et les commandes sont mises à jour sans attendre le relevé suivant. Le relevé périodique reste actif en secours, espacé automatiquement pour les équipements sur piles (voir **Périodicité**).

Jeedom doit être **joignable depuis internet** (accès externe configuré dans **Réglages > Système > Configuration > Réseaux**, DNS Jeedom par exemple). Une adresse locale ne fonctionne pas : c'est le cloud Omlet qui appelle Jeedom.

1. Cochez **Activer les webhooks** dans la configuration du plugin et sauvegardez.
2. Copiez l'**URL à donner à Omlet** et le **Jeton** affichés.
3. Sur la [Developer Console Omlet](https://smart.omlet.fr/developers/login), ouvrez **Manage Webhooks**, cliquez sur **Create**, collez l'URL dans le champ **URL** et le jeton dans le champ **Token**, et cochez tous les événements : le plugin relit l'équipement à chaque événement reçu.
4. À la création, Omlet fait un appel d'essai : le log **omlet2** affiche « Webhook d'essai reçu, jeton valide ». Si rien n'apparaît, Omlet n'arrive pas à joindre Jeedom (accès externe). Si le log indique que les webhooks ne sont pas activés, cochez la case et sauvegardez.

Si Omlet n'arrive pas à joindre Jeedom plusieurs fois, il désactive le webhook et vous prévient par e-mail : corrigez le problème puis cliquez sur **Enable** dans **Manage Webhooks**.

Le bouton **Renouveler** change le jeton : il faut alors modifier le webhook sur la Developer Console.

Configuration des équipements
=============================

La page du plugin est accessible par le menu **Plugins > Objets connectés > Omlet2**. Vous y trouvez :

-   le bouton **Découverte**, qui relit le compte Omlet et crée les équipements absents

-   le bouton **Configuration** du plugin

-   la liste de vos équipements Omlet

Les équipements sont créés activés et visibles, dans la catégorie qui leur correspond (ouvrant pour la porte).

**Onglet Equipement**
---------------------

-   **Nom de l'équipement**, **Objet parent**, **Activer**, **Visible**, **Catégorie** : comme pour tout équipement Jeedom

-   **Type** (lecture seule) : le type donné par l'API Omlet (porte automatique `autodoor`, mangeoire `feeder`)

-   **Couleur** (lecture seule) : la couleur de la porte choisie dans l'application Omlet (`green` ou `grey`)

-   **Alimentation** (lecture seule) : batterie ou secteur

-   **Firmware**, **Numéro de série**, **Nom dans Omlet**, **Identifiant** (lecture seule)

Le nom, la couleur et le firmware sont remis à jour quand ils changent dans l'application Omlet (le nom de l'équipement Jeedom, lui, n'est jamais modifié).

**Horaires selon le soleil** (porte)
------------------------------------

Dans l'onglet **Equipement** de la porte, cochez **Suivre le soleil** : le plugin règle chaque jour les heures d'ouverture et de fermeture d'après le lever et le coucher du soleil.

-   **Ouverture** : minutes par rapport au lever, vide par défaut (automatique) : -10 (10 minutes avant) en mode **Heure**, 15 (15 minutes après) en mode **Luminosité**
-   **Jamais avant** : heure minimum d'ouverture, vide par défaut (pas de limite). Utile en été pour éviter une ouverture vers 5 h. En mode **Luminosité**, le capteur peut ouvrir la porte plus tôt
-   **Fermeture** : minutes par rapport au coucher, vide = 45 (45 minutes après)
-   **Jamais après** : heure maximum de fermeture, vide par défaut (conseillé). Une limite trop basse en été laisserait des poules dehors

À prévoir :

-   en mode **Heure** (`time`), la porte bouge à l'heure envoyée
-   en mode **Luminosité** (`light`), la porte suit d'abord son capteur. L'heure envoyée est une limite : la porte bouge à cette heure même si le seuil de luminosité n'est pas atteint. L'ouverture automatique est donc plus tardive, pour laisser agir le capteur
-   en mode **Manuel** (`manual`), le mouvement n'est pas réglé, et une alerte s'affiche sous la case. L'ouverture et la fermeture peuvent être dans des modes différents
-   **Délai ouverture** et **Délai fermeture** ne servent qu'au mode Luminosité (attente une fois le seuil atteint) et ne sont pas modifiés
-   la latitude et la longitude doivent être renseignées dans la configuration de Jeedom. Sans elles, rien n'est envoyé, la porte garde ses heures et l'option est remplacée par un message qui le rappelle. Les heures sont calculées par Jeedom, sans service internet

**Quand les heures changent-elles ?** Chaque jour à partir de midi, le plugin calcule les heures du lendemain et les envoie au cloud Omlet. La porte les lit à son prochain contact, au plus tard à la fermeture du soir, puis les applique même si Jeedom ou le cloud est en panne. Si l'envoi échoue, il est retenté toutes les 30 minutes jusqu'à minuit (après la pause en cours si le cloud ne répond plus), et la porte garde ses heures actuelles, à quelques minutes près. Un réglage modifié l'après-midi est envoyé dans la minute ; le matin, il attend midi. Une heure changée à la main est remplacée au prochain envoi.

**Changements d'heure** : les heures du lendemain sont calculées dans la nouvelle heure. Le dimanche du passage à l'heure d'hiver, la porte peut fermer une heure plus tard que prévu : l'inverse risquerait de la fermer trop tôt le samedi, avec des poules dehors.

**Piles** (équipement sur piles)
--------------------------------

Le bloc **Piles** de l'onglet **Equipement** n'apparaît que si l'équipement est sur piles.

-   **Changement prévu** : date estimée, refaite à chaque relevé d'après la baisse des 7 derniers jours (30 jours si elle est trop faible pour être mesurée). Le plugin retient le niveau le plus haut de chaque jour, car la lampe et le moteur font chuter la mesure pendant qu'ils marchent. Il faut au moins 3 jours de relevés ; les niveaux déjà dans l'historique de la commande **Batterie** sont repris
-   **Piles en place depuis le** : remplie toute seule quand un changement est détecté. **Piles changées à cette date** indique un changement que le plugin n'a pas vu, **Corriger la date** rectifie seulement la date de pose des piles en place
-   **Durée des précédentes** : connue au premier changement qui suit une date de pose connue
-   **Changer les piles à** : niveau auquel il faut changer les piles, 20 % par défaut. Omlet n'indique pas le niveau auquel l'équipement s'arrête : gardez une marge
-   **Alerte** : nombre de jours avant la date estimée, 7 par défaut, 0 pour ne pas être prévenu. Un message est créé dans Jeedom, et envoyé à la commande de notification choisie dans la configuration du plugin

**Comment un changement est-il détecté ?** Le niveau doit remonter d'au moins 30 points par rapport aux derniers jours. Si l'équipement a aussi redémarré (on a enlevé ses piles), le changement est noté aussitôt ; sinon, il l'est le lendemain si le niveau s'est maintenu. Des piles changées alors qu'elles étaient encore bien chargées, ou remplacées par des piles déjà entamées, peuvent passer inaperçues : indiquez-le dans ce bloc, ou avec le bouton de remplacement des piles de la **Configuration avancée** de Jeedom.

**Juste après un changement**, la baisse n'est pas encore mesurable. L'estimation reprend alors la durée des piles précédentes, si elles étaient neuves à leur pose (80 % ou plus). Sinon, elle arrive dès que la baisse se voit.

L'estimation reste approximative : le froid, la lampe et l'âge des piles changent leur rythme, et la date peut bouger de plusieurs jours. Ce suivi est lié à l'identifiant Omlet : il est conservé si vous supprimez l'équipement de Jeedom puis le découvrez à nouveau.

**Onglet Commandes**
--------------------

Les commandes sont créées selon ce que l'API donne pour chaque équipement.

Pour tous les équipements :

-   **En ligne** : 1 si l'équipement est connecté au cloud en ce moment. Sur piles, il dort presque tout le temps : 0 est normal. Ne lui donnez pas le type générique En Ligne : Homebridge afficherait « Sans réponse »
-   **Dernier contact** : date du dernier signe de vie de l'équipement
-   **Prochain contact** (masquée) : prochain contact probable d'un équipement sur piles : son réveil annoncé par Omlet, ou sa prochaine ouverture ou fermeture programmée si elle arrive avant (l'équipement contacte aussi le cloud quand il bouge). En mode Luminosité, l'heure est estimée d'après le mouvement de la veille
-   **Contact manqué** (masquée) : 1 si l'équipement n'a pas contacté le cloud au moment attendu (30 minutes sans connexion sur secteur, 1 heure après le réveil attendu sur piles). C'est la commande à utiliser pour détecter une panne ; le widget est grisé dans ce cas
-   **Action en attente** (masquée) : action envoyée que l'équipement n'a pas encore exécutée (`open`, `close`, `on`, `off`...), vide sinon. Le widget affiche alors « Fermeture demandée, prochain contact vers 17:35 »
-   **Vérification des commandes** (minutes, masquée) : intervalle entre deux réveils de l'équipement sur piles, selon son mode d'alimentation dans l'application Omlet : 10 en **Notifications et contrôle**, 1440 (une fois par jour) en **Notifications uniquement**
-   **Rafraichir** : relit l'équipement. Un relevé de moins de 5 minutes est repris tel quel, sauf après une action
-   **Batterie** (%) : niveau de batterie. Il n'alimente l'état de batterie de Jeedom que si l'équipement est sur batterie
-   **Jours restants des piles** (historisée), **Changement de piles prévu le** (`AAAA-MM-JJ`), **Piles changées le** et **Durée des dernières piles** (jours) : masquées, seulement sur piles, voir **Piles** plus haut. **Jours restants des piles** vaut 365 quand aucun changement n'est en vue ou que l'estimation n'est pas encore possible après un changement : un scénario du type « inférieur à 7 » ne se déclenche donc pas à tort
-   **Alimentation** (`Batterie` ou `Secteur`) et **Sur secteur** (binaire)
-   **Signal wifi** (dBm), **Réseau wifi**, **Temps de fonctionnement** (secondes depuis le dernier redémarrage du boîtier) (masquées par défaut)
-   Les actions de maintenance proposées par l'API (**Redémarrer**, calibration, recherche de mise à jour, réinitialisation...) sont créées masquées, avec le nom donné par Omlet

Porte automatique :

-   **Etat porte** (masquée) : le détail, `open`, `closed`, `opening`, `closing`, `openpending`, `closepending`, `calibrating`...
-   **Porte ouverte** (binaire, type générique portail) : garde la dernière position pendant un mouvement. Vaut 1 quand la porte est ouverte ; seul l'affichage est inversé (option Inverser), pour que les widgets de Jeedom montrent la porte fermée en vert. Avec le plugin Homebridge, gardez le type générique Portail (Etat) pour piloter la porte depuis Maison ; avec le type Porte, vous n'aurez que son état
-   **Porte en défaut** (binaire) et **Défaut porte** (masquée, le type de défaut : `none`, `blocked`, `crush`, `wiring`)
-   **Luminosité** (0 à 100, mesurée par le capteur de la porte)
-   **Dernière ouverture**, **Dernière fermeture**
-   **Ouvrir porte**, **Fermer porte**, **Arrêter porte** (arrête la porte pendant qu'elle bouge)
-   **Ecran ligne 1** et **Ecran ligne 2** : le texte affiché sur le boîtier (masquées par défaut)
-   Réglages (masqués par défaut) : **Mode ouverture** / **Mode fermeture** (`light` luminosité, `time` heure, `manual`), **Heure ouverture** / **Heure fermeture**, avec les commandes **Choisir mode ouverture**, **Choisir mode fermeture** (liste) et **Choisir heure ouverture**, **Choisir heure fermeture** (heure au format HH:MM dans le message, le titre n'est pas utilisé), utilisables en scénario
-   Réglages du mode lumière (masqués par défaut) : **Luminosité ouverture** / **fermeture** (seuils) et **Délai ouverture** / **fermeture** (minutes d'attente une fois le seuil atteint), avec les commandes **Choisir** correspondantes

Un réglage modifié est transmis à la porte à son prochain contact avec le cloud.

Lumière du poulailler :

-   **Etat lumière** (binaire), **Allumer lumière**, **Eteindre lumière**
-   **Mode lumière** et **Choisir mode lumière** (`auto` ou `manual`)
-   **Allumage avant fermeture** (minutes, mode `auto`) et **Durée maximum lumière** (minutes), avec les commandes **Choisir** correspondantes (masquées)


Mangeoire : **Etat mangeoire**, **Mangeoire ouverte**, **Niveau nourriture**, **Luminosité**, **Défaut mangeoire**, **Mode mangeoire**, **Ouvrir mangeoire**, **Fermer mangeoire**, **Mangeoire en défaut** et **Nourriture basse** (binaires, niveau sous 25 %). Réglages masqués : mode, seuils de luminosité et les 4 heures d'ouverture et de fermeture, avec les commandes **Choisir** correspondantes.

**Widget** : sur piles, il affiche le prochain contact probable (« Prochain contact vers 17:30 »), le détail des piles au survol du niveau de batterie, et « Piles à changer dans environ 5 jours » dans les 14 derniers jours. Il affiche aussi les heures de lever et de coucher du soleil (tags `#sunrise#` et `#sunset#` de Jeedom), pratiques pour choisir les heures d'ouverture et de fermeture. Si elles n'apparaissent pas, renseignez la latitude et la longitude dans la configuration de Jeedom.

Une action proposée par l'API mais pas encore connue du plugin est aussi créée (masquée), avec le nom donné par Omlet.

FAQ
===

**Les commandes mettent du temps à changer après une action ?**

L'action est mise en file par le cloud Omlet et exécutée quand l'équipement s'y connecte. Sur batterie, l'équipement se réveille selon son mode d'alimentation (commande **Vérification des commandes**) : jusqu'à 10 minutes de délai en **Notifications et contrôle**, et jusqu'au réveil quotidien en **Notifications uniquement**. Pour piloter la porte depuis Jeedom, choisissez **Notifications et contrôle** dans **Paramètres d'alimentation** de l'application Omlet, ou branchez-la sur secteur.

**Mon équipement supprimé ne revient pas ?**

C'est voulu : cliquez sur **Découverte** pour le recréer.
