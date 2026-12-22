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

Le plugin relève le cloud Omlet toutes les **300 secondes** par défaut (c'est aussi le minimum), avec un léger aléa pour ne pas interroger à heure fixe. Sans webhook, cette périodicité s'applique à tous les équipements. Quand les webhooks fonctionnent (au moins un reçu dans les dernières 24 heures), le relevé ne sert plus que de secours : la périodicité configurée ne s'applique plus qu'aux équipements sur secteur, et le plugin choisit lui-même pour ceux sur piles (voir ci-dessous). Après 24 heures sans webhook, la périodicité configurée s'applique de nouveau à tous ; c'est immédiat si vous décochez les webhooks ou renouvelez le jeton. Une périodicité modifiée s'applique tout de suite, à partir du dernier relevé (avec les webhooks, le planning des équipements sur piles est conservé). Un seul appel donne tous les équipements du compte, la charge ne dépend donc pas du nombre d'équipements.

Avec les webhooks, le relevé de secours dépend de l'alimentation de chaque équipement et, sur piles, du mode choisi dans l'application Omlet (**Paramètres d'alimentation**, commande **Vérification des commandes**) :

-   **Sur secteur** : la périodicité configurée.
-   **Sur piles, Notifications et contrôle** (vérification toutes les 10 minutes) : toutes les 30 minutes.
-   **Sur piles, Notifications uniquement** (l'équipement ne contacte le cloud qu'à l'ouverture, à la fermeture et à son réveil quotidien) : 15 minutes après la prochaine ouverture et la prochaine fermeture prévues, 5 minutes après le prochain réveil annoncé par le cloud, et au plus tard toutes les 6 heures. En mode horaire, ce sont les heures programmées (jusqu'à 4 ouvertures et 4 fermetures pour la mangeoire) ; en mode lumière, l'heure de la dernière ouverture ou fermeture (elle ne bouge que de quelques minutes d'un jour à l'autre).

Un seul appel relève tout le compte : avec plusieurs équipements (une porte sur secteur et une mangeoire sur piles par exemple), le relevé le plus proche l'emporte.

Omlet ne publie pas de limite de requêtes. Les équipements sur batterie ne se connectent au cloud qu'à leur réveil (toutes les 10 minutes ou une fois par jour selon leur mode d'alimentation) : interroger plus souvent n'apporte pas de valeurs plus fraîches et ne vide pas leur batterie, puisque c'est le cloud qui est interrogé et pas l'équipement.

Un relevé plus fréquent (toutes les 60 secondes par exemple) finit par faire bloquer l'adresse IP de Jeedom par le cloud Omlet pendant plusieurs heures : le log **omlet2** affiche alors « Pas de réponse du cloud Omlet » avec un délai de connexion dépassé. Pendant un blocage, le plugin espace ses essais (1, 2, 5 et 15 minutes, puis 1 heure, puis 3 heures) et garde cet espacement quand Jeedom redémarre, pour laisser le blocage se lever. Les commandes et les webhooks n'appellent pas le cloud pendant ce temps. Une découverte manuelle reste possible toutes les 5 minutes. Le log **omlet2** indique chaque heure le nombre d'appels envoyés au cloud.

Juste après une action (ouvrir la porte, allumer la lumière...), le plugin relit l'équipement 1, 2 et 3 minutes après (il s'arrête dès que le résultat est visible). Une action envoyée à un équipement en veille est exécutée à son réveil : jusqu'à 10 minutes en **Notifications et contrôle**, et seulement au réveil quotidien (ou à la prochaine ouverture ou fermeture) en **Notifications uniquement**.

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

**Onglet Commandes**
--------------------

Les commandes sont créées selon ce que l'API donne pour chaque équipement.

Pour tous les équipements :

-   **En ligne** : 1 si l'équipement a donné signe de vie au cloud Omlet récemment. Un équipement sur batterie dort entre deux contacts avec le cloud, ce n'est pas une panne : il passe hors ligne seulement après deux synchronisations complètes manquées (environ 12 h par défaut) ou s'il disparaît du compte
-   **Connecté au cloud** (masquée) : 1 pendant que l'équipement est réveillé et connecté au cloud, 0 quand il dort
-   **Vérification des commandes** (minutes, masquée) : intervalle entre deux réveils de l'équipement sur piles, selon son mode d'alimentation dans l'application Omlet : 10 en **Notifications et contrôle**, 1440 (une fois par jour) en **Notifications uniquement**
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

L'action est mise en file par le cloud Omlet et exécutée quand l'équipement s'y connecte. Sur batterie, l'équipement se réveille selon son mode d'alimentation (commande **Vérification des commandes**) : jusqu'à 10 minutes de délai en **Notifications et contrôle**, et jusqu'au réveil quotidien en **Notifications uniquement**. Pour piloter la porte depuis Jeedom, choisissez **Notifications et contrôle** dans **Paramètres d'alimentation** de l'application Omlet, ou branchez-la sur secteur.

**Mon équipement supprimé ne revient pas ?**

C'est voulu : cliquez sur **Découverte** pour le recréer.
