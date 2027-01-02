---
layout: default
lang: fr_FR
title: Plugin Homebridge - Changelog
description: Changelog du plugin Homebridge
---
Si rien n'est indiqué, il s'agit probablement d'une petite mise à jour d'orthographe, de traduction, de sécurité, de paquet Homebridge, de librairie ou pour la compatibilité Jeedom V4

Changelog
=========

En Beta
----------

**Nouveautés :**

- Pièces en affichage liste : une ligne par pièce, avec le nombre d'équipements et de scénarios envoyés, les équipements en erreur ou à vérifier, et des filtres (à vérifier, activées, désactivées).
- Pièces en affichage cartes : le nombre d'équipements et de scénarios envoyés est écrit en clair, les pastilles indiquent combien d'équipements sont en erreur ou à vérifier, et les pièces désactivées sont en gris. Les filtres sont dans les deux affichages.
- Graphiques dans Eve : ils sont stabilisés, l'option n'est plus en alpha.
- Graphiques dans Eve : un équipement avec plusieurs capteurs (mouvement et luminosité, porte et température, interrupteur et puissance...) affiche tous ses graphiques, et plus seulement celui du premier capteur.
- Graphiques dans Eve : les portes et fenêtres affichent depuis combien de temps elles sont restées ouvertes et fermées au total.
- Graphiques dans Eve : les lumières, les interrupteurs et les scénarios affichent depuis combien de temps ils sont allumés ou, s'ils sont éteints, leur dernière utilisation.
- Graphiques dans Eve : les thermostats simples affichent quand ils sont en marche. Eve l'appelle « position de la vanne » : 100 % en marche, 0 % à l'arrêt.

**Corrections :**

- Pièces en affichage liste : les avertissements et les erreurs du dernier démarrage sont à nouveau visibles.
- Le nombre d'équipements et de scénarios envoyés, par pièce, ne compte plus ceux qui sont désactivés dans Jeedom.
- **Scénarios : ceux d'une pièce désactivée pour Homebridge ne sont plus envoyés**, comme les équipements. Ils disparaissent donc de Maison, avec leurs automatisations. Pour les garder, activez leur pièce avant la mise à jour.
- La batterie d'un équipement hors ligne garde son dernier niveau connu dans Maison, au lieu d'afficher 0 %.
- Graphiques dans Eve : la consommation est plus juste, et une valeur manquante, négative ou très élevée ne donne plus de fausse mesure.
- Graphiques dans Eve : la dernière ouverture et le nombre d'ouvertures d'une porte ou d'une fenêtre ne changent plus quand le capteur renvoie le même état. Une fausse date déjà enregistrée est corrigée si Jeedom connaît la bonne, mais pas le nombre d'ouvertures.
- Graphiques dans Eve : l'historique est lisible dès le démarrage de Homebridge. Il fallait parfois attendre 10 minutes.
- Graphiques dans Eve : renommer un équipement ne fait plus perdre son historique, et deux équipements du même nom ont chacun le leur. Si plusieurs de vos équipements ont le même nom, leur historique était mélangé : il repart de zéro.
- Le log n'est plus rempli d'avertissements « Configured Name » au démarrage pour les boutons, les sonnettes et les modes.
- Homebridge utilise environ 100 Mo de mémoire en moins, et les graphiques dans Eve écrivent beaucoup moins souvent sur le disque. Les dépendances doivent être réinstallées après la mise à jour du plugin.

28-12-2026
----------

**Nouveautés :**

- Un historique garde, à chaque démarrage, ce qui a changé et qui peut agir sur Homebridge : accessoires ajoutés, retirés ou recréés dans Maison, types génériques, réglages, configuration et versions. Il est dans le DebugInfo et dans le log *homebridge_historique*.
- Mise à jour de Homebridge (2.6.0) : les dépendances doivent être réinstallées après la mise à jour du plugin.

**Corrections :**

- Un équipement qui provoque une erreur au démarrage n'empêche plus les autres de fonctionner. Il est laissé de côté et son erreur s'affiche en rouge dans la fenêtre de sa pièce. S'il était déjà dans Maison, il y reste « Sans réponse » jusqu'à la correction : il garde sa pièce et ses automatisations.
- Volets avec un état binaire (ouvert / fermé) : Maison suit à nouveau la position quand le volet est bougé depuis Jeedom.
- Interrupteurs programmables : les appuis doubles et longs ne sont plus pris pour des appuis simples. Un bouton « Multi-Valeur » jamais réglé utilise les valeurs par défaut (0 simple, 1 double, 2 long).
- Sonnette : elle ne sonne plus une deuxième fois quand son état revient à 0.
- Vannes : la durée réglée dans Maison est maintenant envoyée à Jeedom (*Action/Valve générique Durée*).
- Haut-parleurs : le son coupé suit l'état de Jeedom, et couper le son n'agit plus sur le volume quand il existe une commande pour cela.
- Thermostats HC : quand une scène règle les deux consignes en même temps, Jeedom reçoit maintenant les deux.
- Lampes : quand une scène règle la luminosité et la température de couleur en même temps, Jeedom reçoit maintenant les deux. Pareil pour les deux inclinaisons d'un volet.
- Lampes : après un réglage de luminosité dans Maison, les changements faits ensuite depuis Jeedom arrivent à nouveau dans Maison. Une seule lampe avec l'éclairage adaptatif suffisait à les bloquer pour toutes.
- L'avertissement « Nom changé » n'apparaît plus par erreur quand un scénario a le même numéro qu'un équipement renommé.

**Langues :**

- La documentation et le changelog existent maintenant en anglais, allemand, espagnol, italien et portugais, et s'ouvrent dans la langue de Jeedom.
- Traductions du plugin corrigées dans ces cinq langues. En italien, la page de configuration et la fenêtre des pièces fonctionnent à nouveau.

23-12-2026
----------

- Page Santé de Jeedom : un simple avertissement (accessoires proches de la limite, modifications à prendre en compte…) ne met plus le plugin en NOK. Seuls les vrais problèmes le font (démon arrêté, plus de 149 accessoires, dépendances en échec…).
- Après la sauvegarde d'une pièce, le plugin ne demande plus de redémarrer le démon pour un équipement sans pseudo.
- Le plugin ne demande plus de redémarrer le démon quand seule la valeur d'une commande a changé (une heure de lever du soleil par exemple).
- Log du plugin en debug : les détails de la synchronisation ne se répètent plus à chaque fois que Homebridge relit un équipement.

22-12-2026
----------

**Sécurité :**

- **IMPORTANT** : l'authentification de l'interface Config-UI-X est maintenant toujours active (l'option pour la désactiver est retirée). Si vous l'aviez désactivée, l'interface vous demandera de vous connecter : par défaut admin / admin si vous n'avez jamais créé de compte. **Changez ce mot de passe** (Config-UI-X > menu trois points en haut à droite > Comptes Utilisateurs).
- Le petit serveur de Homebridge qui reçoit les réglages de Jeedom (niveau de log) n'accepte plus que les demandes de Jeedom, sur la même machine (127.0.0.1) et avec la clé API du plugin. Avant, n'importe quel appareil du réseau pouvait changer le niveau de log de Homebridge.
- La clé API utilisée par Homebridge n'apparaît plus dans le log quand Jeedom est injoignable, ni dans la page d'informations du plugin (clés des équipements hkControl).
- Le nom d'un plugin à installer est maintenant vérifié avant d'être transmis à npm.

**Connexion entre Homebridge et Jeedom :**

- Homebridge joint maintenant Jeedom par 127.0.0.1 (même machine) au lieu de son adresse réseau : plus de souci si l'adresse IP de Jeedom change. Si vous avez modifié les IP blanches de Jeedom (Réglages > Système > Configuration > Sécurité), vérifiez que 127.0.0.1 y figure toujours (c'est le cas par défaut).
- Si Homebridge n'arrive pas à joindre Jeedom par 127.0.0.1, le log explique pourquoi : 127.0.0.1 absent des IP blanches, ou accès interne de Jeedom en https (non supporté : repassez-le en http).
- Si la clé API du plugin est régénérée dans Jeedom, redémarrez le démon (un message l'indique dans le log).

**Page de configuration du plugin :**

- Page réorganisée : état de la connexion en haut, appairage, options, outils, et les actions de dépannage regroupées dans une section repliable.
- On voit si le pont est ajouté dans l'application Maison, et l'état en haut de page se met à jour tout seul (plus besoin de rafraîchir).
- Le bandeau du haut affiche tous les problèmes détectés, avec un bouton pour corriger quand c'est possible : trop d'accessoires pour HomeKit (149 au maximum), démon qui redémarre en boucle, modifications pas encore prises en compte (il faut redémarrer le démon), avahi arrêté, erreurs récentes dans les logs… Des pastilles résument l'état (temps de réponse, nombre d'accessoires avec une jauge) et les versions de Homebridge, Config-UI-X, Node.js et homebridge-jeedom.
- Ces contrôles apparaissent aussi dans la page Santé de Jeedom (avec une nouvelle ligne « Accès interne de Jeedom ») et dans DebugInfo.
- Équipement renommé : le bandeau prévient avant le redémarrage du démon que l'accessoire sera recréé dans Maison (à replacer dans sa pièce, automatisations à vérifier), et propose de mettre l'ancien nom en pseudo pour l'éviter. Le log de création le signale aussi.
- Boutons de dépannage (Réparer, Réinstaller…) : la confirmation explique ce qui va se passer et quoi faire avant et après. Après une réparation, gardez le nouveau nom du pont (« … Repaired xx ») : il évite que l'iPhone confonde le nouveau pont avec l'ancien.
- Plateformes et accessoires supplémentaires : un seul bouton *Plateformes et accessoires* et une fenêtre avec deux onglets, et chaque configuration dans son propre bloc, vérifié pendant la saisie (plus besoin de les séparer par « &#124; », et un « &#124; » dans un mot de passe ou une adresse ne pose plus de problème). Vos configurations actuelles sont reprises automatiquement.
- Plugins pour Homebridge : nouvelle fenêtre. On recherche un plugin avant de l'installer (version, description, liens npm et GitHub, compatibilité avec votre installation), les plugins installés sont présentés en cartes avec *Mettre à jour* et *Désinstaller*, et les mises à jour disponibles sont vérifiées à l'ouverture. À la désinstallation, la configuration qui utilisait le plugin peut être supprimée en même temps. Les plugins qui proposent un formulaire se configurent directement dans Config-UI-X (bouton *Configurer*).
- DebugInfo : résumé en haut, catégories dépliables et colorées, filtre par équipement et bouton « Copier pour le forum ». Les mots de passe, le PIN et les clés ne sont plus affichés.

**Pièces et équipements :**

- Fenêtre d'une pièce redessinée : une carte par équipement avec ses familles de types génériques et les avertissements du dernier démarrage, recherche et filtre, et un seul bouton Sauvegarder, puis *Redémarrer le démon* pour voir les nouveaux avertissements.
- Dans cette fenêtre, le menu des types génériques suggère ceux qui correspondent à la commande dans les familles de l'équipement, les actions affichent le nom de l'état auquel elles sont liées, et le pseudo se modifie directement dans l'en-tête de la carte (l'alerte de recréation ne s'affiche que si on change vraiment le nom).
- Un conseil s'affiche quand une action et son état n'ont pas des types de la même famille, ou quand, dans un équipement avec plusieurs interrupteurs, une action On ou Off n'est liée à aucun état (l'avertissement au démarrage le dit aussi clairement, au lieu de « Pas de type générique »).
- Page du plugin : une pastille rouge (erreur) ou orange (avertissement) sur les pièces qui ont des équipements à vérifier après le dernier démarrage du démon. Dans la fenêtre d'une pièce, les équipements en erreur sont en rouge.
- Correction : en ouvrant une deuxième pièce dans le plugin, sa fenêtre de configuration ne fonctionnait plus correctement (erreur JavaScript).

**Accessoires :**

- Puissance électrique (Eve) : une puissance négative (injection solaire) ou au-delà de 65 kW s'affiche maintenant correctement. Le niveau sonore (dB) n'est plus limité à 255.
- Identifier un accessoire ne déclenche plus deux notifications quand l'identification s'arrête plus tôt.
- Thermostat : les modes Éteint et Auto proposés automatiquement dans la fenêtre de la pièce sont appliqués même sans sauvegarder.
- Alarme et thermostat : un mode laissé sur « Aucun » (Domicile, Nuit, Climatisation…) n'est plus signalé comme un avertissement, il n'est simplement pas proposé dans Maison.
- Qualité d'air (Indice Personnalisable) : les seuils sont aussi pris en compte quand la commande est du texte qui contient un nombre, et l'avertissement au démarrage explique mieux ce qui manque.

**Installation :**

- Si le paquet Homebridge a déjà été mis à jour à la main dans une version plus récente, l'installation des dépendances le garde au lieu d'échouer.
- Jeedom en container Docker sans systemd (NAS notamment) : les dépendances s'installent de nouveau et le démon démarre, s'arrête et affiche son état correctement.

19-12-2026
----------

- Mise à jour paquet Homebridge en 2.0.30

04-12-2026
----------
- Mise à jour de Homebridge (2.5.1) : corrections de stabilité.
- Mise à jour du paquet Homebridge (2.0.28) : NodeJS 26.14 (utilisé uniquement par Homebridge) et interface Homebridge (Config-UI-X 5.30.2). Le paquet ne supprime plus la liste des plugins Homebridge si son fichier est abîmé (coupure de courant pendant une mise à jour par exemple).

17-11-2026 (Juste les dépendances)
-------
- **Portails / Garages avec bouton toggle** : plus d'impulsion quand l'ouvrant est déjà dans l'état demandé. Par exemple, « Dis Siri, ferme tous les portails » n'ouvre plus un portail déjà fermé.

15-11-2026
----------
- Mise à jour de Config-ui-x via le paquet apt homebridge

13-11-2026
----------
- Mise à jour du paquet apt homebridge (qui met à jour le NodeJS utilisé par Homebridge)
- retiré le message d'erreur à la mise à jour de nodejs

10-11-2026
----------
- **Thermostats** : nouvelle ligne « Auto » dans la personnalisation des modes : renvoyer la consigne (comme avant, par défaut), masquer Auto dans Maison, ou exécuter une commande (par exemple le mode Auto d'une climatisation, aussi utilisé par Siri pour « allume la clim »).
- **Thermostats** : nouvelle ligne « Éteint » dans la personnalisation des modes (thermostat et thermostat HC) pour choisir la commande d'arrêt. Elle est proposée automatiquement d'après son nom (Arrêt, Éteint, Stop, Off…, avec ou sans accents ni majuscules). Rien ne change pour les thermostats déjà configurés : si « Éteint » ne faisait rien dans Maison, rouvrir la personnalisation et enregistrer.
- **Thermostats** : un avertissement apparaît dans le log homebridge quand aucune commande d'arrêt n'est configurée (« Éteint » dans Maison ne fait alors rien).
- **Thermostats** : Maison affiche maintenant si le thermostat chauffe ou refroidit même sans commande « Etat (HUMAIN) » (déduit de l'état et du mode).
- **Thermostats HC** : Maison affiche maintenant si le thermostat est allumé et s'il chauffe ou refroidit (la tuile restait sur « Éteint »).
- **Thermostats HC** : correction des modes Chauffer, Refroidir et Éteint qui ne faisaient rien.
- **Thermostats HC** : allumer depuis Maison dans un mode (ex. Chauffage depuis Éteint) ne repasse plus dans un autre mode (Climatisation) quelques secondes après.
- **Thermostats** : Maison affichait « Auto » quand le mode du thermostat portait le nom de la commande d'arrêt (ex. « Éteint ») ou un nom accentué : le bon mode est maintenant affiché.
- **Thermostats** : la tuile ne passe plus brièvement par « Auto » lors d'un changement de mode (cas des thermostats virtuels).
- **Identifier** : identifier un accessoire depuis Maison (ou pendant son ajout) affiche une notification sur la page de configuration du plugin, avec son nom.
- La page de configuration du plugin est réservée aux administrateurs.
- Mise à jour de Homebridge (2.5.0).
- Mise à jour du paquet Homebridge (2.0.24).
- Mise à jour du paquet NodeJS en version 26 (utilisé uniquement par Homebridge).
- Mise à jour de la librairie axios.

30-10-2026
----------
- **Lumières** : migration automatique (une seule fois, à la mise à jour) vers le fonctionnement Info/Lumière Etat binaire + Info/Lumière Luminosité : l'ancien Info/Lumière Etat (Binaire) devient Info/Lumière Etat et l'ancien Info/Lumière Etat numérique devient Info/Lumière Luminosité. Les équipements ayant à la fois un Info/Lumière Etat binaire et un Info/Lumière Etat numérique (qui apparaissaient comme deux lumières) sont aussi migrés. Les équipements multi-lumières ne sont pas migrés. Le détail est dans le log homebridge.
- **CO** : nouveau type générique « CO Alarme (Homebridge) » pour les détecteurs binaires (0 = normal, 1 = CO détecté). Le type générique « CO (ppm) » du core est maintenant lu comme un niveau en ppm (affiché dans Maison) avec une alarme à partir de 50 ppm s'il n'y a pas de CO Alarme sur l'équipement. Les commandes binaires qui avaient le type CO sont passées automatiquement en CO Alarme à la mise à jour.
- **Multi-prises** : la puissance, la consommation et l'indicateur « en utilisation » sont maintenant rattachés à chaque prise (dans l'ordre des commandes), s'il y en a autant que de prises.
- **Multi-lumières** : la luminosité, la couleur et la température couleur (et leurs commandes) sont maintenant rattachées à chaque lumière (dans l'ordre des commandes), s'il y en a autant que de lumières.
- Nouveau type générique « **Qualité d'air (PM2.5) (Homebridge)** », affiché avec l'indice de qualité d'air. Sans indice sur l'équipement, la qualité d'air est calculée à partir du PM2.5 (norme européenne).
- **Lumières** : correction de la couleur et de la température couleur affichées quand l'équipement en a plusieurs.
- **Lumières** : correction d'une température couleur invalide quand la valeur est vide ou à 0.
- **Lumières** : sans minimum/maximum sur l'action Température Couleur, la plage par défaut de HomeKit est utilisée.
- **Configuration du plugin** : le choix reste visible quand une interface est enregistrée (même s'il n'y en a plus qu'une), une interface cochée mais absente est signalée et ignorée, pré-sélection corrigée (IP interne exacte).
- **DebugInfo** : affichage de l'interface (ou des interfaces) utilisée(s) par Homebridge.
- **Vérification de la mémoire** : fonctionne maintenant aussi en conteneur (LXC, Docker), et plus d'erreur « dmesg » dans le log http.error.
- Amélioration des graphiques Eve.
- Refactorisation et simplification du code.
- Mise à jour de la librairie express.
- Mise à jour du paquet Homebridge (2.0.22).
- **Équipements découpés** (multi-prises, multi-lumières, multi-relais…) : nom « Équipement - Commande » (au lieu de « / », non autorisé sur HomeKit) et prise en compte du pseudo.

> Les équipements découpés (multi-prises, multi-lumières, multi-relais) changent de nom (« Équipement - Commande » au lieu de « Équipement / Commande »). Ils reviennent donc dans la pièce par défaut de Maison : il faut les replacer et vérifier les automatisations qui les utilisent.

22-10-2026
----------
- mise a jour NodeJS 24.22.1

28-09-2026
----------
- Nouveau Type Générique « DOORBELL_STATE » « Sonnette Etat (Homebridge) » qui s’applique sur une commande info de type binaire. Lors du passage à la valeur 1 de cette info (à vous de la repasser à 0 côté Jeedom si besoin), elle déclenche un évènement de type sonnette dans Homekit => à configurer dans l’app Maison. Vous pouvez faire sonner les HomePods de la maison et vous recevrez une notification du type « Quelqu’un a sonné à la porte » dans la pièce où vous avez mis l’équipement (qui apparaîtra comme « Non géré » dans Maison, mais c’est normal). Cela permet de résoudre le délai de lancement des sons depuis AirPlay 2 pour le plugin homePTalk si vous l’utilisez comme sonnette !
- Correction lorsqu’on a mis le type générique Énergie et pas Consommation
- Correction de la tolérance sur les types génériques Volets/Volets inversés et Fenêtres Motorisées à 1%
- Correction d’une currentValue oubliée pour le type générique « Fenêtres Motorisées » et d’un état en temps réel sur les Volets
- Correction des unités sur le type générique Visibilité
- Correction de la désactivation du HTTPS pour seulement le plugin homebridge-jeedom et pas les autres plugins pour Homebridge
- Correction de la double assignation des services non nécessaire, démarrage plus rapide du démon

27-09-2026
----------
- Correction d'exclusion du backup (environ 80Mb gagnés sur la taille du backup)

25-09-2026
----------
- Mise à jour du paquet Homebridge

16-09-2026
----------
- Correction du videoProcessor si vous en aviez un configuré

11-09-2026
--------
- **Nécessite Jeedom 4.6 et Debian 12**
- Passage à Homebridge 2.4.0 (version fixée) en mode APT
- Passage au mode Service (hb-service)
- Passage à Homebridge-Config-UI-X 5.28.0 (latest)
- Utilisation d'un NodeJS et NPM à part de celui de Jeedom : NodeJS 24
- Plus de réinstallation de NodeJS du core si on fait "Réinstaller" ou "Réparer et Réinstaller"
- Installation de homebridge-camera-ffmpeg v4 d'office si pas de caméra et si vous avez des caméras, proposition de migration (nécessaire pour Homebridge 2).
- Retrait d'une ancienne migration de homebridge-camera-ffmpeg qui pouvait encore s'afficher parfois...
- Passage à l'advertiser AVAHI plutot que Bonjour-HAP.
- Meilleure gestion des plugins scopés @repo/homebridge-exemple (mais pas encore de possibilité de les installer/désinstaller via "Gerer les plugins pour Homebridge", uniquement Config-ui-x)
- Vérification que homebridge-jeedom est bien là avant de lancer le démon, pour éviter de reset tous les équipements dans la pièce par défaut si c'est pas le cas.
- Mise à jour des librairies clipboard.js et de generation du QRCode.
- Retiré les binaires homebridge et les plugins du backup Jeedom (mais on garde les configurations)

> Si vous aviez des plugins supplémentaires dans homebridge, lors de la migration, on garde leurs configs **MAIS** s'ils n'ont pas indiqué qu'ils sont compatibles avec Homebridge 2, vous devez les réinstaller vous même (via Config-UI-X ou via "Gérer les plugins pour homebridge"), il est possible qu'ils reviennent dans la pièce par défaut ou qu'ils ne fonctionnent pas... S'ils ont indiqué leur compatibilité avec Homebridge 2, ils seront migrés pour vous par le plugin.

> IL N'EST PAS ENCORE CONSEILLÉ D'ACTIVER MATTER DANS CONFIG-UI-X !!! (vous aurez juste le pont sur matter mais sans accessoires jeedom pour l'instant...)

21-08-2026
----------
> Ceci est la dernière version compatible avec debian 11 (qui est hors support à partir du 30-08-2026) et Jeedom < 4.6
- Ajout des colonnes "Type de la commande", "Min/Max de la commande" et "Exemple de Valeur" à côté de l'assignation des types génériques, pour mieux se rendre compte de ce que la commande info fournit comme valeur et pour mieux trouver le type générique adéquat.
- Monter nodejs à 22 et homebridge à 1.11.2

31-10-2025
----------
- Mise à jour Homebridge 1.11.1
- En cas de réparation le nouveau nom ne contient plus de "_" car déconseillé dans les derniers iOS
- Nettoyage des logs pour retirer ce qui touche à l'interface config-ui-x en mode très verbeux
- Préparations diverses pour Homebridge v2

15-07-2025
----------
- Forcer homebridge-config-ui-x en version 4.80.0 car la version 5.0.0 a l'air de bugger sans message d'erreur clair

07-04-2025 (dépendances seulement)
----------
- Correction d'un problème de ExpressJS 5. (Breaking change, changing "query parser" to "extended")
- Correction pour un crash si une couleur n'est pas une chaine de caractère (mauvais type générique appliqué)

24-03-2025
----------
- Suppression de l'analyse de gpu_mem dans /boot/config.txt pour les rpi 4+
- Correction en préparation de Homebridge V2

26-02-2025
----------
- Retiré l'alerte sur jsonRPC qui serait activé ou pas dans jeedom puisque cette clé n'existe plus (aucune incidence sur le reste du plugin)

21-02-2025
----------
- Homebridge 1.9.0
- Homebridge-camera-ffmpeg en v4 SI vous avez accepté la fenêtre qui s'ouvre dans la configuration de homebridge (et donc fait le nécessaire coté json et Maison) (modification de la source d'installation)
- Meilleures traductions

27-01-2025
----------
- Nouvelle version en urgence. Homebridge-camera-ffmpeg a sortir une version 4 cette nuit qui force les caméras a être en "unbridged" mode (ça veut dire qu'il faut ajouter les cameras manuellement une par une à Maison).
- Cette version gardera la version 3.1.4 de Homebridge-camera-ffmpeg tant que vous n'avez pas accepté la fenêtre qui s'ouvre dans la configuration de homebridge (et donc fait le nécessaire coté json et maison)

22-11-2024 - Dépendances seulement
----------
- Correction pour le type générique "Fuite D'eau" pour qu'il fonctionne comme "Innondation"

06-11-2024
----------
- Homebridge 1.8.5 : aucun changement notable

25-09-2024
----------
- Retrait de OMX car déprécié, il y a plus que V4L (sur RPI)
- Correction d'un bug qui empêchait la mise à jour de la liste des plugins pour homebridge installés s'il y a une mise à jour npm en attente

24-09-2024
--------
- Plus d'informations sur le système quand on utilise l'icone "Communauté"
- Si aucun utilisateur adéquat n'est trouvé pour homebridge, un est créé
- Mise à jour traductions
- Ajout des autres plugins qui pourraient utiliser les mêmes types génériques entre () dans le plugin (par ex Jeemate, FreeboxOS etc)
- Installation de ffmpeg-for-homebridge séparément de homebridge-camera-ffmpeg (sinon bizarrement il installe pas sa version spéciale de ffmpeg ?!)
- Utilisation forcée de ffmpeg-for-homebridge comme videoProcessor de homebridge-camera-ffmpeg

12-09-2024
-------------
- Migration vers NodeJS 20

10/11-09-2024
----------
- Mise à jour pour autoriser les mises à jour en debian > 12.0

29-08-2024
----------
- Correction plantage plugin Weather (Météo)
- Jeedom 4.4 Obligatoire
- Debian 11 Obligatoire

27-08-2024
----------
- Possibilité de refuser le support en inscrivant "AucunSupport" dans le champ magique caché en bas de la configuration du plugin (Permet de relancer les dépendances sous Debian 10)
- **MAIS ATTENTION : A PARTIR DE FIN SEPTEMBRE, JEEDOM VA PASSER EN NODEJS 20 QUI NE FONCTIONNE PAS SUR DEBIAN 10, VOUS SEREZ DONC QUAND MEME BLOQUÉ, DONC MIGREZ !**

12-08-2024
-------
- Correction sur niveau Warning pour affichage en couleur sur Jeedom 4.4
- Alignement des niveaux de logs pour le log de création (homebridge_start)
- Si on a pas d'action ON/OFF pour les lumières mais uniquement un variateur de luminosité, adaptation pour que le ON/OFF sur homekit mette la luminosité à 0 ou à max.
- Corrections pour rentre compatible avec HAP-NodeJS v1 et Homebridge v2
- Mise à jour Homebridge 1.8.4
- Traductions et mise à jour des traductions en Anglais, Allemand, Espagnol, Italien, Portugais

04-07-2024
----------
- Correction pièce vide et juste une alarme sur debian12 php8
  
03-07-2024
----------
- Homebridge 1.8.3
- Aucune autre modification, juste une mise à jour pour indiquer dans le market que Debian 10 Buster n'est plus supporté.

12-06-2024
----------
- Afficher un avertissement si vous êtes toujours en Debian 10 Buster, à partir du 1er juillet 2024, votre système ne sera plus supporté. Vous ne pourrez donc plus faire appel au support pour ce plugin. Mettez à jour en Debian 11.
- Ajout dans DebugInfo d'une alerte s'il y a des problèmes de mémoire sur votre système.
- Ajout dans la configuration du plugin d'une alerte s'il y a des problèmes de mémoire sur votre système.

28-05-2024
----------
- Ne plus forcer à installer les dépendances sur buster après le 30 juin 2024 (fin du support de buster). Cela permet que le démon continue de tourner comme il est sans forcer les dépendances s'il y a des mises à jour de libraires. A partir de cette date, buster ne sera plus supporté par le plugin, mais il devrait continuer à fonctionner tel quel grace à cette modification. Sauf pour les nouvelles installations sous buster, mais ça ne devrait pas arriver.
- Correction pour l'envoi des informations sur communauté quand on cliques sur l'icone, les informations de debug sont maitenant entre ''' pour être affichées comme du code.

20-05-2024
----------
- Homebridge 1.8.2
- Meilleure gestion des conversions de valeurs pour les volets 0-99 0-255.
- Meilleur stop du démon.

14-04-2024
----------
- Meilleure gestion de la version de NodeJS et NPM et de la surveillance des dépendances pour ces versions.
- Mise à jour de NPM si besoin.
- Correction d'un bug de log dans la commande restore du plugin.
- Changement de site pour la génération du QR Code, Google a stoppé son service.

11-03-2024
----------
- Bouton Réinstaller dans la config du plugin : meilleure désinstallation avant réinstall.
- Alerte incompatibilité Debian Stretch (9) à l'install. Demande de mettre à jour (il est temps !).

18-02-2024
----------
- Modification des paramètres des dépendances.
- Fix du stop démon qui pouvait ne pas attendre que le démon soit stoppé

15-02-2024
----------
- Modification de l'appel au script des dépendances, les arguments sont maintenant nommés et plus en fonction de leur ordre. Cela n'implique aucun changement pour la plupart des utilisateurs.

14-02-2024
-------
- Refactorisation du code et optimisations diverses.
- Utilisation d'axios à la place de request qui est déprécié.
- Homebridge 1.7.0 (Aucun changement).
- Prise en charge du plugin Boiler.
- Retiré la coloration, le Core 4.4 s’en chargera.
- Correction des valeurs d'actions avec une virgule qui ne passaient plus (thermostat, etc).
- Amélioration des logs en cas d'erreur.
- Plus besoin de redémarrer le démon quand on change le niveau de log dans la config du plugin, l'info est envoyée au démon directement.
- 5min après le cron Jeedom Daily, on vérifie s'il a regénéré la clé de l'admin, si c'est le cas, on relance le démon pour éviter les "Vous n'êtes pas autorisé à effectuer cette action".
- Dans ce cadre, changement dans la sélection de l'administrateur pour faire les appels au Core :
	- S'il existe un administrateur qui a coché la case "Ne pas regénérer la clé" on prendra cet administrateur. (Pour éviter justement ces relances de démon tous les 3 mois).
	- S'il existe un administrateur local on prendra cet administrateur.
	- Sinon on prend un administrateur qui a juste l'api d'activée (comme avant).
	- Si aucun administrateur, on affiche un message clair dans le log.
- Le démon écoute sur un port aléatoire sauf sur docker (8582) **à ouvrir si votre docker est externe à jeedom** !
- Mise en place d'une file de traitement pour envoyer les actions à Jeedom, elles sont envoyées une par une à Jeedom séquentiellement et chronologiquement. Permet d'éviter que Jeedom sature quand on dit "Dis Siri, éteint toutes les lumières" ou qu'on lance une grosse scène par exemple.
- Amélioration de la gestion des Volets et Fenêtres motorisées.
- Icone Communauté pour Jeedom 4.4.
- Meilleure surveillance du process homebridge.
- Meilleur arret du process homebridge.
- Meilleure gestion des interfaces lors de la restauration de Jeedom sur un système différent.
- Meilleure surveillance des dépendances et vérification de plus de paramètres pour déterminer que les dépendances sont OK.
- Plus d'informations dans la page Santé de Jeedom.
- Amélioration de la génération des commandes et eqLogic pour envoyer au plugin : lancement du démon plus rapide.
- Forcage des dépendances en ipv4

>Problème connu : Types génériques "Interrupteur Programmable (Multi-Valeur)" et "Interrupteur Programmable Binaire" toujours problématiques.

05-01-2024
----------
- Imposer NodeJS 18.15 minimum en prévision de Homebridge 1.7.0 (relance des dépendances si pas le cas)
- On retire mqtt des dépendances, pas besoin et chargé par une autre dépendance.

31-10-2023
----------
- Dépendances seulement : modification pour ne pas bugger si le plugin ne tourne pas sur jeedom.

30-09-2023
--------
- NodeJS 18

23-08-2023
----------
- Retour en arrière pour les inversion binaires car c'est pas très clair les valeurs qui doivent s'afficher (widget core présence semble inversé par rapport au widget core default)

22-08-2023
--------
- Retiré la migration de sendToApp -> sendToHomebridge (ancienne migration plus nécessaire)
- Prise en compte de l'invertion binaire sur *Présence Occupation (Homebridge)* et sur *Présence* (ne semblait pas nécessaire avant mais certaines personnes sur IPX ont le cas...)

17-07-2023
----------
- Homebridge 1.6.1 pour tout le monde (pas uniquement ceux qui relancent les dépendances)

05-05-2023 - Dépendances uniquement
----------
- Homebridge 1.6.1 (aucun changement (maj pour ceux qui utilisent homebridge sans jeedom + pour les developpeurs de plugins (pas concerné)))
- Meilleure comparaison des modes d'alarmes (en minuscule)
- Renommage des détecteurs de mouvements multiples dans un même équipement, on prend le nom de la commande coté jeedom (pour mieux réijecter l'Aqara FP2 par ex)

21-04-2023
----------

- Meilleure comparaison des fichiers de config pour savoir si la modif vient de config-ui-x ou de jeedom (certains systèmes ajoutent un caractère spécial à la fin du fichier et ne gèrent pas les / de la même manière)

03-04-2023
----------

- Petit fix pour erreurs ajax en Jeedom 4.4

24-02-2023
------

- **Grosse nouveauté** : Les plateformes et accessoires sont modifiables directement via config-ui-x sans les copier ensuite dans les plateformes et accessoires supplémentaires comme préconisé avant ! ATTENTION : il n'est pas possible de modifier le bridge ou la plateforme homebridge-jeedom ou homebridge-config-ui-x !!! uniquement les supplémentaires (plateformes et accessoires).
- Nouveau log homebridge_start contenant le début du log homebridge_daemon (la création des équipements) même si jeedom a supprimé le début du log.
- Fix message d'erreur dans les logs mais qui n'a aucune conséquence (sur les noms des modes etc).
- Ajout du nombre d'équipements et scénarios cochés pour "Envoi dans Homebridge" par pièce directement sur la liste des pièces.
- L'interface config-ui-x est maintenant dans la même langue que le navigateur, plus en Français forcé.
- Modification de l'import des caméras du plugin Surveillance Station (Synology) car le plugin a été modifié

01-01-2023
----------------

- Support pour le type générique "Info/Lumière Luminosité" et mise à jour doc + exemples lumières
- Fix erreur si pas de stack d'erreur
- Gestion des portes de garages venant de hkControl
- Augmentation du temps limite d'install des dépendances à 60min
- Plugin Diagral_eOne : avec accord de @mguyard : retiré la config des modes car son plugin le fait deja et pas besoin de le modifier
- Correction d'activation des Interrupteurs Programmables dans l'interface du plugin.
- Fix pour iOS16+ : quand il y avait plusieurs interrupteurs dans un même équipement (plugin mode, Haut/Bas/Stop sur certains volets, Enregistrement camera, Interrupteurs multiples dans le même équipement, etc) depuis iOS16, ils prenaient le nom de l'équipement et plus de la commande etat de cet interrupteur car Apple avait changé un comportement de leur coté. Maitenant j'utilise ConfiguredName qui permet de changer ce nom directement ! par contre il écrasera celui que vous auriez pu mettre !
- Cacher le warning pour les concentrateurs homekit, car ceux-ci ne sont plus annoncés sur le réseau si on a migré vers la nouvelle architecture homekit en iOS 16.2
- Homebridge 1.6.0

**Bug Connu**

- Le type générique "Info/Interrupteurs Programmables (Multi-Valeur)" -*uniquement si vous utilisez des boutons multiples !*- (si vous avez des ; dans les valeurs) a des problèmes apparemment depuis iOS16.2. Je recherche une solution.

24-08-2022
----------------

- Mémorisation de la version précédente à chaque mise à jour pour éviter les utilisateurs qui disent "depuis la dernière mise à jour" sans avoir de quelle version ils viennent précisément (affiché en haut du log des dépendances)
- Meilleure surveillance du démon


03-08-2022
----------------

- Activation Authentification dans homebridge-config-ui-x par défaut (car ils ont changé et rendent ca obligatoire)
- Retiré l'auto configuration des lumières dans zigbee2mqtt en prévision d'une modification du démon à venir
- Zigbee2mqtt, on retire le type générique température sur les device_temperature (aucun sens...)


27-07-2022
----------------

- Homebridge 1.5.0
- Apres une restauration d'une sauvegarde jeedom, on vérifie la liste des interfaces réseau si elle n'a pas changé (restauration sur autre système). Si les noms d'interfaces ont changés, on les retire de la sélection. S'il ne reste plus d'interface choisie, on reset le choix.
- Ajout d'un bouton réinstaller pour uniquement réinstaller Homebridge et NodeJS (sans réparer et donc en gardant l'existant).
- Exclure le plugin "conso" car les équipements ont plus de 100 commandes et homebridge n'aime pas.
- Ajout dans DebugInfo de la compatibilité avec v4l2m2m (codec video pour Raspberry remplacant omx)
- Remaniement des phrases d'alertes lors des réparations, réparer et réinstaller et réinstaller. Meilleure gestion du "loading" pendant la réparation et mise à jour du nouveau nom du homebridge via refresh.
- Suppression des configurations du plugin s'il est supprimé de jeedom
- Ajout d'un bouton pour exporter le DebugInfo d'un seul équipement à coté du nom de l'équipement quand on est en log de niveau Debug ou Info
- Meilleur daemon_stop
- L'installation des dépendances se stoppe sans continuer le reste pour certaines erreurs (plus rapide à voir l'erreur plutot que de continuer alors que ça sert à rien)

01-06-2022
--------------------

- Ignore les équipements du plugin mobile qui peuvent poser problème
- Corrections Orthographe
- homebridge 1.4.1
- Sur Raspberry Pi, support du codec h264_v4l2m2m qui promet de meilleures performance mais surtout omx est déprécié (et non compatible 64bit). (il faut réimporter la camera ou modifier le vcodec dans la plateforme.)
- Plus de détails pendant l'installation des dépendances entre 70 et 80%
- Correction en cas de thermostat de température négative
- Utilise NodeJS 16

14-04-2022
-------------------------------

**Nouvelles Fonctionnalités :**

- Traduction complète en ES (gracias @Bull)
- Migration des commandes custom directement dans la configuration des équipements (grosse modification !!)
- Migration des types génériques homebridge dans le type de la commande directement (mieux pour les jeedom >4.2.5, pour les autres, le type générique peut apparaitre vide dans l'écran de la commande dans le core)
- En Test : si jeedom est en https sur le réseau local (avant : non supporté, maintenant : reste non conseillé), le démon ignorera les problèmes éventuels de certificat (et affichera un warning)
- Gestion de "Météo Pluie (homebridge)", "Météo Neige (homebridge)" et "Météo Température min" dans Eve seulement !
- Nouveau Type Générique "Qualité d'air (Indice Personnalisable)(homebridge)" pour définir les paliers de qualité d'air. DOIT utiliser l'unité µg/m3 ou ppb.
- Les paramètres des alarmes, des thermostats, de qualité d'air (indice personnalisable), des boutons programmables et des garages/portails s'affichent maintenant dynamiquement lors du choix du type générique ! plus besoin de recharger la fenêtre !
- Si en mode Debug : Affichage barré rouge des équipements désactivés dans la configuration des pièces (avec une alerte pour dire qu'ils ne seront pas envoyés dans homebridge)
- Affichage des pièces désactivées en rouge
- Affichage du lien vers la configuration de l'équipement (dans une nouvelle fenêtre)
- Retiré le nom de la pièce devant l'équipement (car doublon) et ordonné les équipements par nom dans les pièces
- Affichage des pièces comme dans 4.2 avec couleurs et mode table
- Simplification du code

>**Attention :** Par défaut, une nouvelle pièce n'est plus envoyée directement dans Homebridge, il faut la cocher (votre ancien choix est normalement préservé)

**Correctifs :**

- Ne pas afficher l'interface docker dans les choix d'interface où envoyer/écouter homebridge.
- Correction pour les lampes Zigbee2MQTT du plugin ZigbeeLinker. (types générique "Info/Lumière Etat (Binaire)" sur cmd Etat et "Lumière Etat" sur cmd Luminosité (Valeur))
- Correction : Si on fait une réparation sur un système sans nom, on nomme quand même le pont Jeedom_...
- Gestion et corrections des types génériques pour plugin MeteoFull.
- Changements cosmétiques et d'alignement.

11-04-2022
----------
- Absolument rien n'a changé, j'ai juste recliqué sans faire exprès sur "publier sur le market"...

20-03-2022
----------
- Fix migration pièces qui n'ont jamais été sauvegardées comme s'ajoutant automatiquement dans homebridge. (pour ceux qui n'avaient pas encore migré, les autres, il faut re-cocher vos pièces)

28-02-2022
----------
- Fix pour Jeedom 4.2.13 (forcer activation de l'api)

16-02-2022
----------
- Version de Jeedom 4.0 MINIMUM !!! le plugin sur une V3 ne recevra plus de mise à jour et n'est plus supporté !

**Nouvelles Fonctionnalités :**

- Eclairage adaptatif (sur les ampoules qui gèrent la température couleur) : en test pour l'instant (fonctionnalité en beta pour vérifier si on prend en compte tous les cas, faites-moi des retours !), test intégré si l'ampoule a les bonnes commandes, deux cas :
	- soit l'ampoule s'allume lorsque la température couleur est modifiée : on doit retirer l'éclairage adaptatif à chaque fois qu'on éteint l'ampoule, sinon elle s'allumera toute seule !
	- soit l'ampoule ne s'allume pas lorsque la température couleur est modifiée : situation idéale ! on peut garder l'éclairage adaptatif en permanence !
- Test intégé pour voir dans quel cas l'ampoule est ! ce test va modifier la température couleur et vérifier ensuite si l'ampoule s'est allumée.
- Mise en cache de la liste des concentrateurs homekit, car il est obligatoire d'un avoir **au moins un** pour utiliser l'éclairage adaptatif.
- "Activer la pièce" : est maintenant indépendant de l'app mobile. une pièce activée dans homebridge l'est uniquement pour homebridge !
- Le type générique "Action/Serrure Bouton Fermer" n'est plus obligatoire pour les serrures (pour les gaches par exemple)
- On peut maintenant utiliser plusieurs types "Interrupteurs" normaux dans un même équipement ! (la référence à l'état dans les commandes est obligatoire, voir doc troubleshooting > Point important)
- Les états définis pour une porte de garage/portail peuvent maintenant être une chaine de caractère.
- Si un état garage/portail a une valeur non définie dans les valeurs configurables, l'état sera "Stoppé en cours d'ouverture". (Pour gérer les garages à pourcentage d'ouverture)
- Homebridge 1.4.0
- Repassé sur le "latest" de homebridge-gsh à la place de la 2.2.0 (qui était la dernière déjà mais ca permet de prendre la prochaine nouvelle version)
- Ajout de traductions en_US (100% traduit), pt_PT (100% traduit merci @BLRPERES !), es_ES (56% traduit) et de_DE (40% traduit)

**Correctifs :**

- Meilleure gestion dans le cas d'une alarme sans modes.
- Correctif pour plugin Météo, il y avait des doublons de types génériques dans le plugin officiel.
- Correctif pour l'état des thermostats si on utilise es_ES ou pt_PT ou de_DE
- Correctif cosmétique pour l'affichage des plugins pour homebridge installés pour 4.2
- Correctif cosmétique pour l'affichage des alertes json pour les plateformes et accessoires supplémentaires pour 4.2
- Correctif pour un warning dans le log démon quand on affichait tous les logs
- Correctif pour les graphiques Eve si le serial de l'équipement contenait un "/" (jMQTT ou zigbee2mqtt par ex), les graphs ne s'affichaient pas (il faut décocher/relancer le démon/recocher et relancer le démon si ca vous est arrivé)
- Correctif pour les plugins alarme (officiel + verisure + diagralOne) lorsqu'on passait de Désactivé à un mode différent que le mode précédemment choisi.


10-02-2022
----------

- Freeze de la version du plugin pour Jeedom V3 sur la stable du 17-12-2021. La V3 n'aura plus d'update du plugin. Fin du support pour la V3. Si vous avez reçu cette mise à jour, vous êtes toujours en V3, mettez à jour en V4 minimum au plus vite !

17-12-2021
----------

- Si un volet n'as pas d'état et uniquement les boutons Up et/ou Down et/ou Stop, il sera créé des interrupteurs pour ces boutons.
- Fix images en 4.2 + copier coller dans debugInfo
- Compat GenType avec 4.2
- Type générique "Fuite D'eau" passe comme le type générique "Inondation" (c'est un doublon mais bon...)
- Ajout du mode 0 si aucun mode n'a été trouvé pour l'alarme (Maison se comporte mieux en cas d'utilisation non normale des types génériques alarme)
- Ne pas retourner de valeur pour l'alarme si ALARM_ENABLE_STATE = 1 (Maison se comporte mieux en cas d'utilisation non normale des types génériques alarme)
- Etat Volet peut maintenant être un binaire (et Etat Volet Fermeture aussi) et l'invertBinary dans ce cas est supporté aussi.

08-12-2021
----------
- Homebridge 1.3.8
- Homebridge-gsh 2.2.0
- ajout de --allow-releaseinfo-change à apt update pour éviter les erreurs si debian passe d'une release

16-09-2021
----------
- Homebridge-gsh 2.1.0

18-08-2021
----------
- Compatibilité Debian 11 (utilisation de node à la place de nodejs)

17-08-2021
----------
- Homebridge 1.3.4 (en utilisant 'bonjour-hap' à la place de 'ciao' tant que 'ciao' n'est pas au point)
- Support d'un nouveau Type générique spécifique à homebridge "Info/Volet Etat Fermeture (homebridge)" qui gère les Volets qui ont un pourcentage de fermeture (100% = fermé / 0% = ouvert) à la place d'ouverture
- QRcode plus rapide à s'afficher (mise en cache)
- Simplification du code si jeedom >3.2.1 (ce qui sera toujours le cas puisque le plugin requière 3.3.24)
- Gestion multi-interfaces réseau, si c'est le cas (autre que tun), la configuration du plugin laissera le choix de selectionner l'interface sur laquelle publier le mDNS de homebridge (attention aux boucles !!! ne doit être utilisé que si le système fait le pont entre deux réseaux !!!)
- Fix petit bug d'affichage thermostats à la config des modes
- Meilleur affichage en cas d'erreur de code pin dans le plugin
- Augmentation du délais de 3 secondes à 7 secondes lors du check de github

16-03-2021
----------
- Fix pour accessories vide

20-02-2021
----------
- Correction validation JSON en cas de plateformes et accessoires vides
- Désactivation de la correction orthographique sur les textarea des plateformes et accessoires
- Changement du mode d'installation du plugin homebridge-jeedom pour être compatible avec npm 7
- Bloquer homebridge en 1.1.7 tant que 1.3.x n'a pas été testé en beta

08-02-2021
-----------
- Correction pour repasser à Aucun type générique si le type générique est un type (homebridge) sur safari.
- Validateur JSON dans les plateformes et accessoires supplémentaires (obligatoire pour sauvegarder).
- Message dans config.json pour éviter que les utilisateurs le modifient directement et qu'il se retrouve écrasé.
- Cacher le "heartbeat" dans la configuration du plugin, car pas de sens puisque pas d'eqLogic.
- Correction : Thermostat avec seulement une consigne(info+action), garde le thermostat activé

20-01-2021
-------------
- Mise à jour homebridge 1.1.7
- Nouveaux types génériques pour gérer l'inclinaison des volets soit horizontale, soit verticale. (un état et une action)
	- Volet Etat Inclinaison Horizontale (Homebridge)
	- Volet Slider Inclinaison Horizontale (Homebridge)
	- Volet Etat Inclinaison Verticale (Homebridge)
	- Volet Slider Inclinaison Verticale (Homebridge)
- "scheduledBackupDisable" dans config-ui-x, jeedom se charge du backup, pas besoin.
- Meilleur fix pour les problèmes de prefix NodeJS.
- Fix pour problème d'ordre des commandes pour les Volets et Fenêtres automatiques.
- Ajouté le HomePod Mini à la liste des concentrateurs homekit reconnus.
- Fix message d'erreur si google réponds pas pour la création du qrCode.
- Homebridge ne recevra plus les evenements jeedom des commandes appartenant à des équipements non envoyés dans homebridge.
- Meilleure indication de l'utilité de l'équipement camera dans sa pièce. Plus d'affichage du json à cet endroit (utiliser l'import).
- Amélioration DebugInfo pour le cache.
- Correction si Consommation totale (électrique) est en Wh -> convertir en kWh et si la puissance est en kW -> convertir en W
- Correction couleur de lumière, devrait être bcp plus précis (et plus rouge alors que c'était blanc)
- Gestion de l'authentification de Config-UI-X, une fois activé dans la config de homebridge, vous pouvez aller modifier dans Config-UI-X > trois points en haut à droite > Gestion Utilisateurs.  Possible que votre cookie reste valide, déconnectez vous de Config-UI-X (menu trois points) pour vérifier.
- Ajout (?) dans la configuration en plus du tooltip pour donner plus d'informations sur certaines fonctions.
- Meilleur stop du démon plus respectueux, pour laisser le temps à homebridge d'écrire son cache si le système est trop lent.

18-01-2021
----------
- Message d'erreur dans le log "homebridge" lorsque vous ajoutez une plateforme supplémentaire avec un json invalide.
- Ajout de la plateforme malgré l'erreur de json invalide -> crash du démon mais au moins vous aurez un message d'erreur.
- Vérification si NodeJS est installé pour les dépendances_info.

07-01-2021
----------
- Nouvelle image dans le market
- Icone sans nom du plugin (nouvelle norme)

23-12-2020
----------
- Fix description (multilingue) et captures sur le market

23&24-11-2020
-------------
- Fix npm prefix seulement si npm est existant sur la machine

16&17-11-2020
----------
- Mise à jour documentation pour différents points
- Corrections orthographiques.
- Mise à jour install nodejs 12.19.0 sur arm6l (Mini+, raspberry 1 et 2 ou 0). non supporté mais best effort.
- Fix pour problèmes de prefix sur votre install (dû à un autre plugin ou une manipulation manuelle)
- Log de commande vide en erreur (bug quand on clique Tester sur la commande d'un autre plugin) dans log "homebridge"
- Bloquage de l'installation sur i386 32bits buster.

06&07-11-2020
-------------
- Fusion automatique des plateformes camera-ffmpeg multiples en une seule plateforme contenant plusieurs cameras.
- Ajout de la possibilité de ne pas intégrer automatiquement un équipement dans homebridge par défaut (voir configuration du plugin).
- Import via un bouton des caméras venant du plugin camera (**si celles-ci ont une "URL de flux"**, vérifier ensuite dans les plateformes supplémentaire l'import ! **Ne pas modifier le serialNumber par après, sinon au prochain import, vous aurez un doublon**).
- Import via un bouton des caméras venant du plugin Hikvision.
- Import via un bouton des caméras venant du plugin Synology Surveillance Station.
- Installation des dépendances corrigent automatiquement certaines erreurs Linux sur le gestionnaire de paquets.
- Séparation des logs debug natifs de homebridge et de ses plugins dans un bouton dans la configuration du plugin. Afin de simplifier le log même en mode debug et rendre celui-ci plus lisible aux utilisateurs ainsi que de simplifier le support avec des logs plus concis.
- Installation via les dépendances de homebridge-config-ui-x + bouton pour y accéder. (installation/désinstallation/mettre à jour plugin + redémarrer homebridge + visualiser si les accessoires fonctionnent (pratique pour ceux qui utilisent homebridge-alexa ou homebridge-gsh et qui n'ont pas de iDevice) !)

>**_ATTENTION_ : Toute modification faite à la config dans cette interface ne sera pas (encore) prise en compte, c'est à titre de test pour l'instant !**

- Suppression de la possibilité de migrer **homebridge du plugin mobile** à **homebridge indépendant** (la séparation a eu lien il y a 3 ans)
- Fin du support avec Debian 8 Jessie officiellement.
- Mise à jour Homebridge en 1.1.6 et HAP-NodeJS en 0.7.9 (les versions suivantes ont des problèmes chez certains...)
- Mise à jour homebridge-alexa en dernière version
- Mise à jour homebridge-camera-ffmpeg en dernière version (ffmpeg intégré qui supporte l'audio avec codec natif)
- Installation de homebridge-config-ui-x en dernière version
- Installation de homebridge-gsh en dernière version

>**_ATTENTION_ : depuis la version 2.0.0 de homebridge-camera-ffmpeg, les cameras font partie du Pont Jeedom !!! Après redémarrage du démon lors de cette mise à jour, vous allez vous retrouver avec vos caméra en double dans Maison, il vous faudra supprimer l'ancienne et garder celle qui est liée au Pont Jeedom, pour voir la différence, cliquez sur l'engrenage sur la cam sous "inclure dans les favoris" vous verrez "Pont >"**

![Exemple](https://raw.githubusercontent.com/NebzHB/jeedom_docs/master/plugins/homebridge/images/exemple.jpg){:width="300px"}
**Exemple de caméra à CONSERVER lors de la migration !**

- Pour vous aider à faire cette modification, une petite aide s'affichera dans la configuration du plugin la première fois SI le démon est démarré et SI vous avez des caméras et SI vous ne l'avez pas encore validée.

![ProcedureMigrationCameras](../images/migrationCameras.png){:height="300px"}

>**_ATTENTION_ : Si vous avez des problèmes de flux après la migration, changez le nom de la camera dans les plateformes supplémentaires et relancez le démon**



30-07-2020
----------
- Préparation de jeedom pour l'upgrade (ceci ne veut pas dire qu'elle va arriver le 1er Aout ;) il reste des choses à débugger)

11&12-05-2020
-------------
- Préparation du support du FFMPEG intégré si homebridge-camera-ffmpeg >= 0.1.17 (si pas indiqué dans videoProcessor dans la plateforme supplémentaire)
- Ajout audio:true si c'est le cas dans la proposition de configuration de camera dans la pièce.
- Modification priorités custom config pour alarme et thermostat (pré config dans les plugins alarme).
- Réaffichage des modes pour verisure pour permettre aux utilisateurs de reconfigurer la pré-config.
- **_ATTENTION_ : après le 30-06-2020, le plugin ne sera plus compatible avec Debian Jessie (8), c'est déjà un peu le cas actuellement, mais chez ceux qui n'ont pas mis à jour depuis longtemps, il était possible que le plugin fonctionne...**

> https://community.jeedom.com/t/homebridge-et-tous-mes-plugins-utilisant-nodejs-fin-de-support-de-debian-8-jessie-le-30-juin/26999

- **_ATTENTION_ : les systèmes x86 en 32bits ne sont plus supportés depuis un petit temps dans NodeJS12, l'installation des dépendances devient donc impossible dans ce cas avec un message clair.**

27&28-04-2020
-------------
- Contournement problème repo jeedom

19-04-2020
-------------
- Fix estimations framerate et taille des cameras dans la propostion de json affichée
- Fix si pas d'url de capture d'image mais uniquement un flux rtsp des cameras dans la propostion de json affichée
- Fix detection RPI pour propose OMX comme codec des cameras dans la propostion de json affichée
- Preset des modes alarmes et thermostat pour les plugins tiers (Verisure par exemple)
- Fix install dépendance sur vieux systèmes et smart

30-03-2020
-------------

- Fix branche dans DebugInfo
- Fix couleurs orange dans les select pour Fenetres motorisées + CO
- Changement Police des logs en monospaced
- Nouveau système de log dépendances plus clair, on voit tout de suite s'il y a un problème ou pas


13-02-2020
-------------

- Utilisation de la méthode de filtrage (via cache homebridge::event) des évenements du core (event::changes) pour ne plus recevoir les evenements sur des commandes qui n'ont pas de type générique (réduction de la charge de traitement et simplification des logs, surtout pour ceux qui ont blea et unifi ou tout plugin qui fait bcp de mise a jours)
- Affichage de la branche dans les dépendances
- Ligne d'info du système au débug de l'install des dépendances
- fix du "copier tout" dans debugInfo

28-01-2020
-------------

- Logs plus clairs dans le démon
- Architecture dans DebugInfo
- Affichage info debug au début de l'installation des dépendances
- Test si npm existe avant l'installation/désinstallation d'un plugin pour homebridge

17-01-2020
-------------

- Fix erreur si $eqLogicToSave est vide
- Affichage de tous les types génériques (même Alarme, Camera, Mode, Meteo etc)
- Affichage config des modes alarmes meme si pas plugin alarme (besoin d'un refresh après avoir définit Action/Alarme Mode et sauvegardé)
- Reclassification du type générique "Qualité d'air (Indice AQI) (Homebridge)" dans Environnement
- Re-coloration orange des types génériques spécifiques à Homebridge (fonctionnait en V3) pour la V4

09-01-2020
-------------

- Fix erreur 500 à l'installation d'un plugin pour homebridge
- Lancement du démon en Insecure si config pour google-smarthome (comme alexa)

02-01-2020
-------------

- Meilleur calcul de résolution de cam (moins de 0) pour le json camera et "UNKNOWN PLEASE SEE CAM DOCUMENTATION" si on ne sait pas trouver l'info.
- Installation nodejs v12 sur i686 32bits aussi. (retour en arrière 03-01-2020)
- Fix pour bug core si l'object_id = -1.
- Ajout tag V4 dans info.json pour afficher dans le market.
- Installation améliorée (suppression de package-lock.json et remise des droits www-data:www-data sur le dossier node_modules).
- Désactivation d'avahi au démarrage du système uniquement sur smart (pour le bug ou elle démarre en 1970) et plus sur les autres systèmes.
- Plateformes supplémentaires : si un champ dans une plateforme contient | dans sa valeur, ca ne fonctionne pas (à cause du séparateur de plateformes), on contourne en laissant la possibilité de mettre [pipe] dans le champ. Dans ce cas, ca fonctionne ! (pour homebridge-nest).
- Fix pour les lumières qui utilisent Info/Lumière Etat (binaire) et Info/Lumière Etat et le cas particulier où Info/Lumière Etat (binaire) se trouve après Info/Lumière Etat dans l'ordre des commandes
- Fix pour les boutons poussoirs (retour de l'interrupteur à éteint automatiquement après allumage)
- Ajout des Types génériques Info/Valve générique Durée et Info/Valve générique Durée Restante pour les valves dans Eve


30-12-2019
-------------

- Aucune modification, version pour égaliser un retour à la ligne avec la beta


10-12-2019
-------------

- contournement pour modification plugin mode

15-10-2019
-------------

- updates compatibilité V4 (design)

09-09-2019
-------------

- version jeedom minimale : 3.3.24 (pour compatibilité V4)

06-09-2019
-------------

- correctif pour i386 (i686) 32 bits (install version 8)

v1.4.9 (28&29-08-2019) (et les quelques jours qui ont suivit...)
-------------

- changement de limite à 149 périph
- détection concentrateur homekit + alerte si aucun (pour indiquer que l'accès à distance impossible)
- compatibilité buster et nodejs12 (+ sur smart)


v1.4.8 (22&23-03-2019) + (29&30-03-2019)
-------------

- BugFix : retirer un type générique (homebridge)
- BugFix : --allow-unauthenticated pour le package non signé sur le repo.jeedom sur smart

v1.4.7 (28&29-01-2019)
-------------

- Ajout du type générique CO (monoxyde de carbonne)
- Meilleure suppression de homebridge-alexa global pour ne pas avoir de conflict avec l'existant
- Mise à jour version Homebridge en 0.4.46


v1.4.6 (09&10-01-2019)
-------------

- Déménagement de la doc dans une doc centralisée
- Corrections dans la doc

v1.4.5 (23&24-11-2018)
-------------

- Suppression du type Humidité pour le nouvel élément du plugin Thermostat (inutile car lien vers un autre élément)
- Correction bug sur type générique Info/Batterie En Charge
- Ajout d'un detecteur CO2 dans l'accessoire de qualité d'air pour CO2 qui déclenche >=1400ppm
- Détection si Raspberry et si conditions pour utiliser h264_omx sont rassemblées si on a une camera
- Correction bug sur type générique Info/Générique de type Autre : s'affiche maintenant dans Eve (pour UPSAPC)
- Correction Nuki : gache plus obligatoirement en interrupteur + Fix Status
- Correction des Seuils CO2 pour coller à Netatmo
- Gestion du Type générique info/Bruit (db) + Evaluation du bruit (sur base des seuils netatmo)
- Correction bug install dépendances pour vieilles architectures (arm6l)
- Mise à jour version Homebridge en 0.4.45

v1.4.4 (18&19-10-2018)
-------------

- Nouveaux types :
	- Sirène (configuré comme une alarme sans mode)
	- Fenetre motorisée
- Cache les modes thermostats ou alarme non configurés.
- Meilleure intégration Jeelink pour alarme et thermostat.
- Auto configuration serrure Nuki

v1.4.3 (05&06-09-2018)
-------------

- Nouveaux types Valves :
	- Robinet
	- Irrigation
	- Valve générique (s'affiche comme un robinet dans Maison mais différent dans Eve)
- Nouveau type Ventilateur (On/Off ou bien avec un variateur de vitesse pourcentage)
- Meilleur affichage des Info/Générique
- Ajout de www-data au groupe video (accès à l'accélération hardware)
- Possibilité de forcer le videoProcessor des cameras (ffmpeg ou avconv)
- Petite interface pour gérer les modules npm homebridge-* installés sur le système (hors Alexa et camera-ffmpeg qui sont déjà installés)
- Mise à jour doc + traductions anglaises (j+1) + traductions espagnoles (gracias a Bull !)
- Possibilité de renommer un accessoire directement dans Jeedom (pseudo)
- Changements cosmétiques dans les pièces du plugin, checkbox "Envoyer dans homebridge" se trouve devant le nom de l'equipement.

v1.4.2 (02&03-07-2018)
-------------

- Installation des dépendances plus rapide.

- Update version Homebridge, moins de compilation, plus de caractères spéciaux début des logs

- Fix bug reconnaissance docker avec derniers Core (Docker -> docker)

- préparation pour autoconfig cameras sur base du plugin camera, affichage config.

- préparation pour gestion des listes pour les thermostats

- pré-installation de homebridge-alexa, il reste plus qu'à ajouter la config dans les plateformes supplémentaires.

- intégration du plugin Mode : création d'un interrupteur par mode (chacun est mutuellement exclusif). Permet : "Dis siri, active le mode vacance". Si on désactive un interrupteur actif on effectue l'action jeedom "Mode Précédent".

v1.4.1 (24&25-04-2018)
-------------

- Plugins Météo, Darksky, METAR en partie compatibles (Température et Humidité dans maison) (Plus d'informations dans Elgato Eve ! (Pression, Vitesse et Direction du vent, IndexUV etc))

- Compatibilité Smart sous Stretch

- Type Générique CO2 avec graphique de qualité d'air sur Eve

- Correction d'un bug si Jeedom renvoie "" dans une commande info de type numérique.

- Mise à jour pour compatibilité Jeedom Core 3.2.x

> Attention : la mise à jour doit être effectuée APRÈS la mise à jour vers Jeedom Core 3.2.x pour que les données existantes soient migrées vers le nouveau système de type_génériques du Core.

v1.4.0 (22&23-03-2018)
-------------

- Documentation au nouveau format + mise à jour par @BPhoque

- Meilleur code de génération pour le QRcode (en php).

- Changement de plusieurs libellés dans la configuration du plugin.

- Nouveau type spécifique homebridge : "Occupation" légèrement différent de "mouvement" dans Maison et dans Eve, il est plus clair pour par exemple afficher une présence (plutot qu'un mouvement).

- Nouveau type spécifique homebridge : "Online" permettant de passer le composant en "Sans réponse" dans Maison s'il a la valeur de 0.

- Nouveau type spécifique homebridge : "Bouton poussoir" qui est en fait un interrupteur mais qui s'éteint tout seul. Cela permet d'associer n'importe quelle commande action de type "autre".

- Support du type générique Action/Générique pour les commandes action de type "Défaut" seulement. (Comme un Bouton poussoir).

- Support des commandes camera comme Bouton poussoir (Haut,Bas,Gauche,Droite,Zoom,DéZoom,Preset) et de l'enregistrement comme un interrupteur.

- Meilleur gestion du type Haut-Parleur (si pas de Mute).

- Gestion automatique pour la serrure TheKeys.

- Séparation des types "Prise" et "Interrupteur".

- Les prises dans Jeedom sont maintenant des vrais prises dans Homebridge.

- Les scénarios Jeedom sont ajoutés en tant qu'interrupteur dans Homebridge (si sélectionné dans la configuration).

- Composant "Pression" modifié pour apparaitre mieux dans Eve.

- Les interrupteur programmables dans homekit font leur apparition.

    - Interrupteur Programmable (Multi-Valeur) (Homebridge) : 
        - Il s'agit d'un interrupteur avec une commande de type info qui contiendra plusieurs valeurs en fonction du type de click effectué. ("click", "double_click", "long_click"

    - Interrupteur Programmable Binaire (Simple Click) (Homebridge) : 
        - Il s'agit d'un interrupteur ou la commande de type info est un binaire et correspond à un simple click sur le bouton.
    - Interrupteur Programmable Binaire (Double Click) (Homebridge) :
        - Il s'agit d'un interrupteur ou la commande de type info est un binaire et correspond à un double click sur le bouton.
    - Interrupteur Programmable Binaire (Long   Click) (Homebridge) :
        - Il s'agit d'un interrupteur ou la commande de type info est un binaire et correspond à un long click sur le bouton.
 
- Compatibilité (Alpha) avec Docker : (toujours aucun support) mais quelques modifications ont été faites pour faciliter l'utilisation du plugin sous Docker officiel Jeedom en mode réseau "Host".

- Affichage des graphiques dans l'application Eve (support Alpha). Fonctionne pour les types suivants :

    - Température (chaque point de donnée est une moyenne des 10min précédentes)
    - Humidité (chaque point de donnée est une moyenne des 10min précédentes)
    - Pression (chaque point de donnée est une moyenne des 10min précédentes)
    - Porte ou Fenêtre 
    - Mouvement 
    - Puissance Electrique (chaque point de donnée est une moyenne des 10min précédentes)

> Il s'agit d'un support Alpha, juste car c'est fun :) Les graphiques ont été développés par ingénierie inversée des composants Elgato Eve et il peut y avoir des incohérences. Les données des graphiques sont les données collectées lorsque le démon Homebridge est démarré, il peut donc manquer certaines informations. Les graphiques sont là à titre informatif. A part les trois premiers types qui peuvent être dans le même Périphérique, les autres ne peuvent pas être combinés (il faut coller aux produits Elgato).

> Pour faire apparaître les graphs, il faut des données et si vous ne voyez rien la première fois, il faut fermer complètement l'app Eve puis la réouvrir pour qu'il rafraîchisse les composants.

v1.3.5 (12-12-2017)
------------------
- Suppression du besoin de sélection de l'utilisateur
- Plus besoin que les actions réfèrent l'état auquel elles sont liées sauf si multi-prises ou multi-relay (on split)
- QRCode pour configurer le bridge (attention, les cameras et plateformes supplémentaires doivent toujours scanner le PIN)
- Plus jolie config
- Afficher une erreur si l'adresse interne est en https
- Mise à jour de Homebridge en 0.4.32 et HAP-Nodejs en 0.4.36

v1.3.4 (29-11-2017)
-------------------
- Réécriture du mode de fonctionnement des thermostats, plus logique :)
- Accessoire supplémentaire pour installer les plugin Homebridge qui ne publient qu'un accessoire
- Mise à jour documentation.
- Corrections de bugs

v1.3.3 (13-11-2017)
-------------------
- Modification documentation
- Gestion des actions Ouvrir et Fermer pour les portes de garages.
- DebugInfo affiche maintenant le log de création d'accessoires (si celui-ci n'est pas encore tronqué)

v1.3.2 (09 et 10 et 12-11-2017)
---------------------
- Fichier fusionné pour la doc
- Autre bug sur Inversion corrigé
- Bug Siri "Ouvre tous les volets du salon" corrigé
- Meilleure réparation et réinstallation
- Documentation corrigée

v1.3.1 (31-10-2017)
---------------
- Bug invertBinary sur présence sans inversion
- Mise à jour documentation
- Compatibilité Serrure Nuki

v1.3 (30-10-2017)
------------------
- Plugin séparé du plugin App Mobile.
- Récupération de la configuration du plugin App Mobile s'il est installé.
- Meilleure réparation et installation plus poussée pour éviter des problèmes divers.
- Documentation complètement réécrite et adaptée par @bphoque, près de 60 pages A4 !!!
- Type "Info/Générique" supporté pour les infos Jeedom de type Numérique, Binaire, Autre dans l'application Eve uniquement (pas encore disponnible dans "Maison").

>Ne pas modifier ce type dans Jeedom pendant que Homebridge fonctionne

- Les types génériques "Info/Choc", "Info/Vent (direction)", "Info/Vent (vitesse)", "Info/Pluie (mm/h)", "Info/Pluie (accumulation)", "Info/Pression", "Info/Son (dB)" sont gérés comme des "Info/Générique" et affichés dans Eve.
- Lumières : Fonctionnement est corrigé pour certains plugins (voir annonce forum)
> Si vous aviez un pont Philips Hue v1, vous avez maintenant accès à HomeKit.
- Alarme : les modes sont liables aux modes imposés d'HomeKit : Absent, Nuit, Présent, Désactivé. Fonctionne en consultation ET action.
- Thermostat : (Fonctionne mieux dans Eve) : Température de consigne fonctionne, les modes peuvent être liés aux modes imposés d'HomeKit : Chauf., Clim.. L'asservissement se faisant dans Jeedom, le mode auto ne sert à rien dans HomeKit. Le statut est dans un champ générique (visible dans Eve) (cette façon de faire permet de lier les modes et d'avoir une fonctionnalité supplémentaire au lieu  de simplement vous montrer que votre chauffage chauffe). Le verrouillage apparait aussi dans Eve.
- Nouveau design du plugin, simplification, plus besoin de choisir les plugins qui seront envoyés à Homebridge, le choix est maintenant par équipement.
- Fenêtre "DebugInfo" (en niveau de log "info" ou "debug") pour donner des éléments importants de votre configuration en cas de demande d'aide sur le forum (à la demande).
- Périphériques invisibles ajoutés à Homebridge, tant que "Envoyer dans Homebridge" est coché.
- Temporisation des Slider des lumières et des volets et volumes, sinon toutes les valeurs sont envoyées à Jeedom, maintenant elles ne le sont que si le slider dans Maison ne bouge plus depuis 500ms.
- Type Générique officiel Sabotage supporté (binaire).
- Possibilité de personnaliser les états des Portes de Garage (Ouvert (255), En Ouverture (254), Stopé (253), En Fermeture (252), Fermé (0)) avec d'autres valeurs.
- Les types spécifiques à Homebridge : j'ai maintenant la possibilité de créer des types spécifiques pour Homebridge, ceux-ci ne font pas partie du core (comme les types génériques) mais les complètent. Il faut néanmoins les définir manuellement dans le plugin (les types génériques restent utilisés principalement, ces types sont un ajout pour les types génériques qui n'existent pas).
- Nouveaux types spécifiques à Homebridge : 
    - Status Defectueux (binaire : 0:non/ 1:oui -> peut-être mappé à un binaire représentant par exemple un lien mort chez Z-Wave) .
    - Status Actif (binaire : 0:non/ 1:oui -> peut-etre mappé au status "online" d'une Xiaomi Yeelight par exemple).
- Haut-parleurs, il devrait fonctionner automatiquement avec le plugin Sonos par exemple (à tester), les types sont : 
    - Info/Haut-parleur Mute (binaire)
    - Info/Haut-parleur Volume (pourcentage)
    - Action/Haut-parleur Mute
    - Action/Haut-parleur Unmute
    - Action/Haut-parleur Toggle Mute (soit Toggle soit Mute/Unmute, les deux choix sont possibles séparément)
    - Action/Haut-parleur Volume (typiquement un slider)

>Info/Haut-parleur Mute est obligatoire, c'est étrange mais c'est une obligation coté HomeKit.

v1.2.1
--------
- Bugfix : capteurs Fenêtres
- Bugfix : volets Somfy
- Bugfix : Consommation Electrique qui bug sur composants Z-Wave
- Bugfix : En chargement pour périf avec batterie

v1.2.0
-------
- Realease Stable

v1.1.4
----
- Bugfix : unregister Accessories si on a une erreur
- Update Homebridge & HAP-NodeJS
- Bugfix : Temperature isNaN -> 0
- pré-support Sabotage
- Bugfix : Interdire une valeur Null ou Undefined d'être envoyée à HomeKit
    
v1.1.2
----
- Support basique Alarme : besoin d'une config coté plugin pour mapper les modes NUIT, ABSENT, PRESENT avec des ALARM_SET_MODE Jeedom
    
v1.1.1
--------
- Bugfix : Restauration des valeurs en cache au redémarrage
- Bugfix : Bornage des valeurs du détecteur de lumière

v1.1.0
--------
- Support des Plateformes Homebridge en mode expert (Cameras, autre...)
- Documentation code
- Freeze des fonctionnalités, debugging à faire en vue de version stable

v1.0.27
---------
- Simplifié l'ajout/suppression des services
- Commencé à résoudre les problèmes LightBulbs mais pas terminé

v1.0.26
----------
- Gestion pourcentage batterie via le type générique "BATTERY"
- Si < 20% on set un flag "LowBattery" dans Homekit pour afficher dans Maison/Eve/...
- Gestion du "charge en cours" définit sur "non chargeable" pour l'instant car il faut voir comment on gère ca coté Jeedom

v1.0.25 
--------
- Nettoyage du code et simplification
- Meilleure gestion des services en cas de modification de ceux-ci (modification des types génériques)

v1.0.24
----------
- Optimisation (on break les boucles si on a trouvé l'élément, plus rapide sur les grosses installations)

v1.0.23
--------
- si un volet est ouvert à 95% afficher 100% dans Maison (usure mécanique, recalibration)

v1.0.22
--------
- Préparation des Sonnettes en prévision du support dans HomeKit par Apple

v1.0.21
----------
- Corrigé la gestion des Serrures, elles fonctionnent
*!!! si vous utilisez un iPad comme concentrateur HomeKit, pensez a désactiver Siri pour éviter à qqun de crier "siri ouvre la porte d'entrée" par la boite aux lettres (c'est arrivé !) !!!*

v1.0.20
-------
- Logs plus clairs et plus de verbosité sur la création des Characteristics

v1.0.19
---------
- Support pour les portes de garage/barrières, N'utiliser que BARRIER_STATE ou GARAGE_STATE (même traitement, états 255,254,253,252,0) et GB_TOGGLE

v1.0.18
--------
- Combiné les types OPENING et OPENING_WINDOW car c'est un même type dans Homebridge.
- Ajout du Model (nom du type de l'eqLogic) et du Serial Number (id de l'objet + id logique) dans Homebridge.

v1.0.17
--------
- Prise en charge du niveau de debug du plugin App Mobile (il faut sauver le niveau et relancer le demon pour prise en charge)
- Simplification du code (retiré des choses inutiles comme la création d'un serveur http)

v1.0.16
--------
- activation d'un mode debug dans la plateforme, il sera lié au status du plugin.
- Francisation des messages du log, plus de verbosité, plus de clareté et de détails pour encore mieux vous aider en cas de problème.
- Modification des paramètres de composition des UUID, uniquement l'id Jeedom et le nom du périphérique (la pièce Jeedom entrait en considération).

>Cela signifie qu'à l'installation de cette version, vos périphériques dans Maison vont disparaitre pour réapparaitre dans la pièce par défaut (et casser vos scènes et automations).

    - Point positif : vous pouvez maintenant changer de pièce dans Jeedom les périphériques sans les perdre dans Maison. Malheureusement, ils ne changeront pas dans Maison (non-implémenté dans Homebridge).
    - j'ai gardé le nom du périphérique pour l'instant dans l'identifiant car le renommage d'un périphérique dans Jeedom casserait tout dans Maison (pour l'instant) de toute façon.
- Modification du délais d'interrogation-longue pour optimiser les systèmes avec moins de changements d'états.
- Modification du modèle de fonctionnement. Maintenant on prend un état des périphérique au démarrage du plugin et on le met à jour en temps réel à chaque changement dans Jeedom ou Maison. Moins de requêtes sur l'API Jeedom, plus petits temps de réponse dans Maison.
- Ajout d'un ramasse miettes à la fin de l'ajout des périphériques présent dans Jeedom à Homebridge, tout ce qui n'a pas été ajouté/modifié est supprimé d'Homebridge (si vous avez rendu invisible un périf ou supprimé dans Jeedom par exemple).
- Suppression du bouton Regénérer le fichier de configuration : plus besoin, lorsqu'on sauvegarde la configuration, on regénère le fichier automatiquement et on relance le daemon.
- Suppression du bouton Effacer le cache : plus besoin, on gère la suppression individuelle des périphériques. 

>Si vous avez un problème avec un périphérique malgré tout : décochez "Envoyer à Homebridge" | relancez le daemon | décochez "Envoyer à Homebridge" | relancez le daemon : il sera recréé tout proprement (et dans la pièce par défaut de Maison).

- Ajout d'avertissements et de messages d'attention si on s'approche du nombre fatidique de 100 accessoires envoyés dans Homebridge (HomeKit ne supporte pas plus de 100 accessoires).
- Au démarrage du daemon, vérification si avahi-daemon et dbus sont bien lancés, sinon, les démarrer.
- A l'install des dépendances, passer avahi-daemon et dbus à enabled si pas le cas.
- Corrections diverses, simplifications et optimisations.
    

