---
layout: default
lang: fr_FR
title: Plugin reverseHomebridge
description: Documentation du plugin Homebridge Inversé (reverseHomebridge)
---

>**Ce plugin est un complément du [plugin Homebridge](https://nebzhb.github.io/jeedom_docs/plugins/homebridge/fr_FR/){:target="_blank" rel="noopener"}, qui est OBLIGATOIRE.** Il n'installe pas et ne configure pas Homebridge ni ses plugins.

>**Si vous cherchez à envoyer les équipements Jeedom dans HomeKit (Siri, Maison...), ce n'est pas le bon plugin** : utilisez le [plugin Homebridge](https://nebzhb.github.io/jeedom_docs/plugins/homebridge/fr_FR/){:target="_blank" rel="noopener"}.

>**Si vous cherchez à importer des équipements HomeKit réseau dans Jeedom, ce n’est pas le bon plugin** : utilisez le [plugin hkControl](https://nebzhb.github.io/jeedom_docs/plugins/hkControl/fr_FR/){:target="_blank" rel="noopener"}.

Présentation Homebridge Inversé (reverseHomebridge)
===================================================

Le plugin Homebridge envoie les équipements de Jeedom dans HomeKit. Homebridge Inversé fait le chemin inverse : il ajoute dans Jeedom les accessoires des **plugins pour Homebridge** (homebridge-ring, homebridge-hue, homebridge-netatmo...) installés dans le Homebridge de votre box Jeedom. N'importe quel plugin pour Homebridge qui fonctionne devient ainsi utilisable dans Jeedom, avec des commandes info et action mises à jour en temps réel.

![Les plugins pour Homebridge envoient leurs accessoires dans Jeedom par reverseHomebridge](../images/reverseHomebridge_screenshot1.png)

>**Important : ce qui est supporté**
>
>Le support concerne **l'import dans Jeedom d'accessoires qui fonctionnent déjà dans Homebridge**, c'est-à-dire visibles et pilotables dans l'app Maison ou dans l'interface de Homebridge.
>
>Il n'y a **pas de support** pour choisir, installer ou configurer un plugin pour Homebridge : adressez-vous à son auteur (page GitHub ou npm du plugin).

Les accessoires importés sont des équipements Jeedom comme les autres : historique, scénarios, widgets, types génériques, virtuels...

Prérequis
=========

-   Le **plugin Homebridge** installé, à jour, actif, avec son démon démarré. reverseHomebridge le vérifie : si ce n'est pas le cas, son démon ne démarre pas et la raison est affichée sur la page du plugin (cadre Démon).
-   Les **plugins pour Homebridge** voulus installés et configurés dans le Homebridge du plugin Homebridge (interface Homebridge, onglet Plugins), en plateforme du pont principal ou en « child bridge ».
-   Debian 12 ou plus, Jeedom 4.4 ou plus.

Homebridge Inversé lit Homebridge avec le mode « insecure » de Homebridge. Ce mode est activé tout seul par le plugin Homebridge quand reverseHomebridge est installé et actif : rien à faire de votre côté. Si un message vous demande de redémarrer le démon homebridge, faites-le pour qu'il réactive ce mode.

>Seul le Homebridge **de cette box Jeedom** est lu. Un Homebridge d'une autre machine du réseau (autre box Jeedom, Raspberry à part...) est ignoré.

Configuration du plugin
=======================

Après installation, activez le plugin et laissez les dépendances s'installer. Le démon démarre ensuite tout seul (ou lancez-le à la main). Il n'y a rien d'autre à configurer.

Le démon trouve automatiquement le pont principal de Homebridge et ses « child bridges », relit leurs accessoires toutes les 5 minutes et se reconnecte tout seul après un redémarrage de Homebridge.

Importer des accessoires
========================

Sur la page du plugin (menu *Plugins* puis *Protocole domotique*), le bouton **Importer** ouvre la fenêtre *Importer des accessoires venant des plugins pour Homebridge* :

-   les accessoires sont regroupés par pont Homebridge (pont principal, child bridges, accessoires publiés hors du pont comme les téléviseurs) ;
-   cochez ceux à ajouter dans Jeedom (ou **Tous les accessoires de ce pont**), puis **Importer la sélection** ;
-   chaque accessoire devient un équipement Jeedom, avec ses commandes. Ses valeurs actuelles sont lues dans Homebridge juste après l'import.

Vous venez d'ajouter un accessoire ou un plugin dans Homebridge ? Cliquez sur **Rechercher maintenant** dans la même fenêtre pour qu'il apparaisse tout de suite (sinon, il apparaît dans les 5 minutes). Pas besoin de relancer le démon.

Ne sont jamais proposés :
-   les équipements qui viennent de Jeedom (homebridge-jeedom) et ceux de hkControl (homebridge-hkcontrol), pour éviter les boucles ;
-   les caméras ;
-   les accessoires sans service utilisable.

Les équipements importés ne sont jamais renvoyés dans Homebridge par le plugin Homebridge.

Configuration des équipements
=============================

La page du plugin propose :

-   **Importer** : la fenêtre ci-dessus ;
-   **Santé** : la vue d'ensemble des accessoires importés ;
-   **Community** : ouvre une demande d'aide sur le forum, avec les informations utiles déjà remplies (versions, état de Homebridge, ponts trouvés et plugins pour Homebridge utilisés) ;
-   la liste de vos équipements, groupés par pont Homebridge.

**Onglet Equipement**
---------------------

-   **Nom de l'équipement**, **Objet parent**, **Catégorie**, **Activer**, **Visible** : comme pour tout équipement Jeedom.
-   **Relire la description** (bouton **Rafraîchir**) : relit l'accessoire dans Homebridge, met à jour ses commandes et lit ses valeurs actuelles.
-   **Homebridge** (pont et plugin pour Homebridge), **Type**, **Constructeur**, **Modèle**, **Numéro de série**, **Révision Firmware** : informations venues de Homebridge, en lecture seule.

Si l'accessoire a disparu de Homebridge (supprimé, plugin désinstallé...), la fiche l'indique (*N'est plus dans Homebridge*) : vous pouvez supprimer l'équipement. Il n'est jamais supprimé automatiquement.

**Onglet Commandes**
--------------------

Les commandes sont créées d'après les caractéristiques HomeKit de l'accessoire. Vous pouvez les renommer, les afficher ou non, les historiser et leur attribuer un widget. Tout est standard.

-   Les noms viennent de HomeKit, traduits dans la langue de Jeedom (*État*, *Luminosité*, *Température*...). Quand plusieurs services d'un accessoire ont la même caractéristique (téléviseur et son haut-parleur, multiprise...), le nom du service est ajouté pour les distinguer (*Haut-parleur Actif*).
-   Une caractéristique qui se lit et se modifie donne une commande info et une ou plusieurs commandes action : *État (Info)*, *État (Allumé)*, *État (Éteint)* ; *Luminosité (Info)*, *Luminosité (Action)*...
-   La colonne **Valeurs possibles** traduit les valeurs connues (par exemple *0 = En fermeture, 1 = En ouverture, 2 = Arrêté*).
-   Les caractéristiques propres à un plugin pour Homebridge (non standard HomeKit) gardent le nom donné par ce plugin, souvent en anglais.
-   **Rafraichir** relit l'accessoire et ses valeurs, **Identifier** demande à l'accessoire de se signaler (s'il le gère).

Les valeurs sont mises à jour en temps réel quand Homebridge les envoie. Les caractéristiques qui n'envoient pas d'événement sont relues toutes les 5 minutes environ.

La commande **En Ligne** indique si l'accessoire est joignable :
-   0 si Homebridge est arrêté ou injoignable (tous ses accessoires) ;
-   0 si le plugin pour Homebridge ne joint plus l'appareil (cloud indisponible, appareil éteint...), même si Homebridge tourne.

**Santé**
---------

En haut : l'état de Homebridge, du démon, le nombre de ponts trouvés et d'accessoires importés. En dessous, pour chaque accessoire importé : son pont Homebridge (et le plugin pour Homebridge), s'il est toujours dans Homebridge, **En Ligne**, la dernière communication, la batterie si l'accessoire la donne, le nombre de commandes et la date de création.

**Avant de demander de l'aide**
===============================

1.  Vérifiez l'accessoire dans l'**app Maison** ou dans l'**interface de Homebridge**. S'il n'y apparaît pas, ou si la valeur y est fausse ou absente (température à 0, état qui ne change pas...), le problème vient du plugin pour Homebridge : voyez avec son auteur. reverseHomebridge ne fait que reprendre ce que Homebridge donne.
2.  Vérifiez sur la page du plugin que le démon reverseHomebridge est **OK**, et que la page **Santé** indique Homebridge **OK**.
3.  Passez le log du plugin en **debug**, reproduisez le problème, puis utilisez le bouton **Community** de la page du plugin. Indiquez le **nom du plugin pour Homebridge** concerné et joignez le log.

**FAQ**
=======

**-> Le démon reverseHomebridge ne démarre pas**

>La raison est affichée dans le cadre Démon de la page du plugin : plugin Homebridge absent, inactif ou trop ancien, démon homebridge arrêté, ou Homebridge pas en mode insecure (redémarrez alors le démon homebridge). Corrigez ce point, puis relancez le démon reverseHomebridge.

**-> Je ne vois pas mon accessoire dans la fenêtre « Importer »**

>Vérifiez d'abord qu'il apparaît dans l'app Maison ou dans l'interface de Homebridge. Si oui, cliquez sur **Rechercher maintenant**. Les accessoires déjà importés, les caméras et les équipements venant de Jeedom ou de hkControl ne sont pas proposés. Un Homebridge installé sur une autre machine n'est pas lu.

**-> Une valeur est fausse ou reste à 0**

>Regardez la même valeur dans l'app Maison ou l'interface de Homebridge : si elle est fausse là aussi, c'est le plugin pour Homebridge qui la donne ainsi. Sinon, cliquez sur **Rafraîchir** dans l'onglet Equipement et regardez dans le log (en debug) les lignes « Valeur lue sur ... ».

**-> J'ai ajouté un accessoire dans Homebridge, dois-je relancer le démon ?**

>Non : **Rechercher maintenant** dans la fenêtre « Importer », ou attendez 5 minutes.

**-> Mon équipement est « hors ligne »**

>Homebridge est arrêté, ou le plugin pour Homebridge ne joint plus l'appareil. Vérifiez dans l'interface de Homebridge (et son log) : l'équipement repasse en ligne tout seul dès que Homebridge le joint de nouveau.

**-> Il me manque une commande**

>Toutes les caractéristiques que le plugin pour Homebridge publie sont importées. Si une commande manque, c'est que le plugin pour Homebridge ne la publie pas dans HomeKit (elle n'apparaît pas non plus dans l'app Maison).

**-> Je veux renvoyer un équipement importé dans HomeKit**

>Inutile : il y est déjà, par Homebridge. Le plugin Homebridge ne renvoie d'ailleurs jamais les équipements de reverseHomebridge, pour éviter un doublon.

**-> J'ai supprimé un accessoire dans Homebridge**

>L'équipement Jeedom reste, marqué *N'est plus dans Homebridge* (fiche et page Santé). Supprimez-le vous-même s'il ne sert plus.
