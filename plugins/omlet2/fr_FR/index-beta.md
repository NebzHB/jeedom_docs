---
layout: default
lang: fr_FR
title: Plugin Omlet2 (beta)
description: Documentation de la version beta du plugin Omlet2
---

Ce plugin permet de suivre et piloter vos équipements connectés [Omlet](https://www.omlet.fr) : porte automatique de poulailler Smart Autodoor, lumière du poulailler, mangeoire...

Il passe par l'API cloud officielle d'Omlet (comme l'application Omlet) : Jeedom doit avoir accès à internet, mais il n'a pas besoin d'être sur le même réseau que vos équipements.

> Version beta : la mangeoire est prise en charge d'après la documentation de l'API, sans avoir encore été testée sur un vrai équipement. Vos retours sont les bienvenus.

Configuration du plugin
=======================

Après installation du plugin, il vous suffit de l'activer. Les dépendances (NodeJS) s'installent ensuite, puis le démon démarre dans les 5 minutes (ou vous pouvez le lancer à la main).

Le plugin demande Debian 12 (Bookworm) ou plus récent, et NodeJS 22.19 ou plus récent : si votre version est plus ancienne, les dépendances la mettent à jour.

Le démon ne démarre que lorsqu'une clé API Omlet est renseignée.

Clé API Omlet
-------------

Deux façons de l'obtenir :

1. **Depuis la Developer Console Omlet (méthode officielle, conseillée)** : allez sur [smart.omlet.fr/developers](https://smart.omlet.fr/developers/login), connectez-vous avec votre compte Omlet, ouvrez **API Keys** puis **Generate Key**. Copiez la clé, collez-la dans le champ **Clé API Omlet** de la configuration du plugin et cliquez sur **Vérifier** : le plugin l'essaie et l'enregistre.

2. **En se connectant avec votre compte Omlet** : renseignez votre adresse e-mail, votre mot de passe et choisissez le pays de votre compte dans la liste (France par défaut), puis cliquez sur **Obtenir la clé**. Le plugin se connecte une seule fois, comme l'application mobile Omlet, et enregistre la clé obtenue. **Votre mot de passe n'est jamais enregistré.** Cette méthode n'est pas documentée par Omlet : la clé obtenue n'apparaît pas dans la Developer Console et ne peut pas y être révoquée. Si un jour elle cesse de fonctionner, refaites simplement la connexion.

La clé est enregistrée chiffrée dans Jeedom. Redémarrez le démon après l'avoir changée.

Si la clé est refusée par Omlet (révoquée, expirée), un message apparaît dans le centre de messages de Jeedom et le plugin réessaie toutes les 30 minutes.

Périodicité
-----------

Le démon relève le cloud Omlet toutes les **300 secondes** par défaut (c'est aussi le minimum), avec un léger aléa pour ne pas interroger à heure fixe. Quand les webhooks fonctionnent (au moins un reçu dans les dernières 24 heures), ce relevé ne sert plus que de secours et passe automatiquement à 30 minutes ; il revient à la périodicité configurée après 24 heures sans webhook. Un seul appel donne tous les équipements du compte, la charge ne dépend donc pas du nombre d'équipements.

Omlet ne publie pas de limite de requêtes. Les équipements sur batterie ne se connectent au cloud qu'à leur réveil (toutes les quelques minutes selon leur réglage dans l'application Omlet) : interroger plus souvent n'apporte pas de valeurs plus fraîches et ne vide pas leur batterie, puisque c'est le cloud qui est interrogé et pas l'équipement.

Un relevé plus fréquent (toutes les 60 secondes par exemple) finit par faire bloquer l'adresse IP de Jeedom par le cloud Omlet pendant plusieurs heures : le log du démon affiche alors « Pas de réponse du cloud Omlet : UND_ERR_CONNECT_TIMEOUT ». Pendant un blocage, le plugin espace ses essais (1, 2, 5 et 15 minutes, puis 1 heure, puis 3 heures) et garde cet espacement quand le démon redémarre, pour laisser le blocage se lever. Une découverte manuelle reste possible toutes les 5 minutes. Le log du démon indique chaque heure le nombre d'appels envoyés au cloud.

Juste après une action (ouvrir la porte, allumer la lumière...), le plugin relit l'équipement toutes les 10 secondes pendant 90 secondes au plus, pour voir le résultat rapidement. Quand le cloud ne répond pas, le plugin n'insiste pas : il réessaie avec un délai croissant (1, 2, 5 puis 15 minutes) et la découverte manuelle est limitée à un essai par minute. Une action envoyée à un équipement en veille est exécutée à son réveil.

En cas d'erreur du cloud, les essais sont espacés (1, 2, 5 puis 15 minutes).

Découverte automatique
----------------------

Activée par défaut : les équipements du compte Omlet sont créés au démarrage du démon, et ceux ajoutés ensuite au compte le sont au relevé suivant. Un équipement supprimé de Jeedom n'est pas recréé automatiquement ; le bouton **Découverte** le recrée.

Webhooks (optionnel)
--------------------

Avec les webhooks, Omlet prévient Jeedom dès qu'un état change (porte, lumière...) et les commandes sont mises à jour sans attendre le relevé suivant. Le relevé périodique reste actif en secours : vous pouvez l'espacer (300 secondes par exemple).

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

**Onglet Commandes**
--------------------

Les commandes sont créées selon ce que l'API donne pour chaque équipement.

Pour tous les équipements :

-   **En ligne** : 1 si l'équipement a donné signe de vie au cloud Omlet récemment. Un équipement sur batterie dort entre deux contacts avec le cloud, ce n'est pas une panne : il passe hors ligne seulement après deux synchronisations complètes manquées (environ 12 h par défaut), s'il disparaît du compte, ou quand le démon est arrêté
-   **Connecté au cloud** (masquée) : 1 pendant que l'équipement est réveillé et connecté au cloud, 0 quand il dort
-   **Rafraichir** : relit l'équipement tout de suite
-   **Batterie** (%) : niveau de batterie. Il n'alimente l'état de batterie de Jeedom que si l'équipement est sur batterie
-   **Alimentation** (`Batterie` ou `Secteur`) et **Sur secteur** (binaire)
-   **Signal wifi** (dBm), **Réseau wifi**, **Temps de fonctionnement** (secondes depuis le dernier redémarrage du boîtier) (masquées par défaut)
-   Les actions de maintenance proposées par l'API (**Redémarrer**, calibration, recherche de mise à jour, réinitialisation...) sont créées masquées, avec le nom donné par Omlet

Porte automatique :

-   **Etat porte** (masquée) : le détail, `open`, `closed`, `opening`, `closing`, `openpending`, `closepending`, `calibrating`...
-   **Porte ouverte** (binaire, type générique portail) : garde la dernière position pendant un mouvement
-   **Porte en défaut** (binaire) et **Défaut porte** (masquée, le type de défaut : `none`, `blocked`, `crush`, `wiring`)
-   **Luminosité** (0 à 100, mesurée par le capteur de la porte)
-   **Dernière ouverture**, **Dernière fermeture**
-   **Ouvrir porte**, **Fermer porte**, **Arrêter porte** (arrête la porte pendant qu'elle bouge)
-   **Ecran ligne 1** et **Ecran ligne 2** : le texte affiché sur le boîtier (masquées par défaut)
-   Réglages (masqués par défaut) : **Mode ouverture** / **Mode fermeture** (`light` luminosité, `time` heure, `manual`), **Heure ouverture** / **Heure fermeture**, avec les commandes **Choisir mode ouverture**, **Choisir mode fermeture** (liste) et **Choisir heure ouverture**, **Choisir heure fermeture** (heure au format HH:MM dans le message, le titre n'est pas utilisé), utilisables en scénario

Lumière du poulailler :

-   **Etat lumière** (binaire), **Allumer lumière**, **Eteindre lumière**
-   **Mode lumière** et **Choisir mode lumière** (`auto` ou `manual`)


Mangeoire : **Etat mangeoire**, **Mangeoire ouverte**, **Niveau nourriture**, **Luminosité**, **Défaut mangeoire**, **Mode mangeoire**, **Ouvrir mangeoire**, **Fermer mangeoire**.

Une action proposée par l'API mais pas encore connue du plugin est aussi créée (masquée), avec le nom donné par Omlet.

FAQ
===

**Les commandes mettent du temps à changer après une action ?**

L'action est mise en file par le cloud Omlet et exécutée quand l'équipement s'y connecte. Sur batterie, l'équipement se réveille régulièrement (réglage de l'application Omlet) : il peut y avoir quelques minutes de délai.

**Mon équipement supprimé ne revient pas ?**

C'est voulu : cliquez sur **Découverte** pour le recréer.
