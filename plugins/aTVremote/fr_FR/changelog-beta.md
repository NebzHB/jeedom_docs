---
layout: default
lang: fr_FR
title: Plugin aTVRemote - Changelog (beta)
description: Changelog de la version beta du plugin aTVRemote
---
Si rien n'est indiqué, il s'agit probablement d'une petite mise à jour d'orthographe ou pour la compatibilité Jeedom V4.x

# Changelog

## 22-12-2026 - beta
- Home Cinéma d'une Apple TV : il n'est plus perdu pendant que l'Apple TV reçoit de la musique en AirPlay depuis un iPhone ou un Mac. Avant, ses HomePod réapparaissaient le temps de la lecture (widgets, sorties audio, volume)

## 18-12-2026 - beta
- Annonces homepTalk : à la fin d'une annonce, seule une vraie musique (ou vidéo) qui jouait avant est relancée. Une annonce ou un son qui passait juste avant (par exemple envoyé par un autre Jeedom, ou une notification de quelques secondes) ne fait plus repartir la musique du HomePod
- Plusieurs Jeedom sur les mêmes HomePod : une annonce coupée par le son d'un autre Jeedom (ou d'un iPhone, d'un Mac…) est rejouée depuis le début dès que le HomePod est libre, pendant 30 secondes au plus. Ce qui jouait avant l'annonce reprend une fois que l'autre a fini, sans le couper. Une radio coupée par une annonce d'un autre Jeedom repart ensuite
- Les sons joués par le plugin (annonces, radios) portent le nom du Jeedom, par exemple « Jeedom Maison vacances » : il s'affiche dans le widget quand c'est un autre Jeedom qui joue
- Annonces homepTalk à la suite sur un même HomePod : elles s'enchaînent directement, la radio ou la musique d'avant ne reprend qu'après la dernière (plus de bout de radio ni d'attente entre deux annonces)

## 16-12-2026 - beta
- Un appareil éteint, débranché ou qui redémarre (mise à jour d'un HomePod ou d'une Apple TV…) n'est plus abandonné s'il n'est pas retrouvé tout de suite : le plugin se reconnecte tout seul dès qu'il revient sur le réseau. Avant, il fallait redémarrer le démon

## 13-12-2026 - beta
- Annonces homepTalk envoyées coup sur coup : la deuxième ne relance plus à sa fin une musique qui était en pause
- Démon : priorité un peu moins réduite sur la machine (nice 10 au lieu de 19), pour rester réactif quand Jeedom est chargé (commandes, annonces)
- Traductions mises à jour (anglais, allemand, espagnol, italien, portugais)

## 08-12-2026 - beta
- Sécurité : le démon n'accepte plus que les demandes de Jeedom, sur la même machine (127.0.0.1) et avec la clé API du plugin. Avant, n'importe quel appareil du réseau pouvait le piloter (lancer une commande sur vos Apple TV et HomePod, une annonce, un appairage, ou l'arrêter)
- Si la clé API du plugin est régénérée dans Jeedom, redémarrez le démon (un message l'indique dans le log)

## 06-12-2026 - beta
- Pochettes : la musique envoyée en AirPlay depuis l'app Musique d'un iPhone, d'un iPad ou d'un Mac affiche maintenant sa pochette (le HomePod ne la donne pas : elle est prise chez Apple d'après le morceau), au lieu de l'image par défaut au bout d'une vingtaine de secondes

## 02-12-2026 - beta
Webradios (HomePod) :
- Configuration du plugin : nouvelle section **Radios**, pour composer **sa liste de radios** en les cherchant dans l'annuaire libre Radio Browser, par pays (francophones en tête, puis par langue, puis tous les autres) et par nom, et les ranger dans son ordre (glisser-déposer). Chaque radio est **testée sans être jouée** quand on l'ajoute : flux qui répond, vrai format MP3, OGG ou FLAC (pas l'AAC), données qui arrivent. Adresses, noms et logos remis à jour chaque nuit
- La liste automatique des radios les plus écoutées par pays de la bêta précédente est remplacée : liste vide après la mise à jour, à composer dans la configuration
- Nouvelle commande **Radio** (liste de choix) pour les scénarios ; elle accepte aussi le nom d'une station
- Widget HomePod : bouton **Radios** en haut à droite de la pochette (le bouton *i* passe en bas à gauche), avec la liste des radios et leur logo, une recherche, la radio en cours mise en avant et un bouton pour l'arrêter
- Pendant la lecture d'une radio, son logo devient la pochette du widget
- Un flux lancé avec `stream_file` (Commande Personnalisée ou radio) n'est plus coupé au bout de 10 secondes avec « pas de réponse de l'appareil » : il joue jusqu'à **Bouton Stop**, une autre radio ou un autre son sur l'appareil
- Changer de radio pendant qu'une autre joue fonctionne (avant : « erreur de l'appareil »)
- Le nom de la radio s'affiche sur l'appareil et dans le widget, au lieu de « Streaming with pyatv »
- **Pause** arrête la radio, comme Stop (le HomePod n'a pas de bouton Stop)
- Pendant une radio, **Suivant** / **Précédent** passent à la radio suivante / précédente de la liste
- Recherche de radios : une radio disponible en MP3 n'affiche plus ses autres flux en AAC ; une radio seulement en AAC reste affichée une fois, grisée
- Le panneau Radios des widgets affiche bien « Mes radios » sans recharger la page
- Recherche de radios sur toutes les radios du pays, sans tenir compte des majuscules, accents, espaces ni tirets, aussi par style ou région ; la suite de la liste se charge en faisant défiler (plus de bouton « Plus de radios »)
- Radios seulement sur les HomePod : commande **Radio** et bouton **Radios** retirés des Apple TV (envoyée à une Apple TV qui sort sur des HomePod, la radio s'y mettait en pause)
- La radio ne joue que sur le HomePod où on l'envoie (ni sur le reste d'un groupe multiroom, ni sur l'autre HomePod d'une paire stéréo) : pendant la radio, le panneau **Sorties** est figé et les commandes de sorties sont refusées
- Un HomePod qui refuse la première connexion audio (paire stéréo, veille) est réessayé une fois
- Quand la radio s'arrête, la pochette d'avant revient (le logo restait jusqu'au morceau suivant)
- Changer de radio pendant qu'une autre démarre ne provoque plus « Problème de communication avec le démon »
- L'animation de lecture du widget reste affichée tant que la radio joue, même quand le HomePod ne donne pas son état
- Le logo de la radio s'affiche dès que le HomePod la joue (avant : 5 secondes plus tard)

Annonces homepTalk :
- Avec le plugin **homepTalk**, ses annonces sur les HomePod passent par aTVremote, sans rien régler : plus rapides, et la musique, la radio, le son de l'Apple TV ou le film du Home Cinéma reprennent après, au même volume
- Pendant une annonce : type de média **Annonce**, et l'icône de homepTalk en pochette
- Avec Edge-TTS, la voix de homepTalk est jouée pendant qu'elle est générée : l'annonce démarre en une à deux secondes, même pour un long texte
- Paire stéréo et Home Cinéma : l'annonce sort d'un seul HomePod (celui qui mène la paire, ou celui de la paire qui joue une radio ; un HomePod de l'avant du Home Cinéma)
- Annonce sur plusieurs HomePod : un HomePod lent à changer de volume ne retarde plus son annonce par rapport aux autres

Multiroom :
- **Paires stéréo** de HomePod : la paire apparaît comme une seule sortie ; ses deux HomePod restent cochés ensemble dans les panneaux **Sorties** (avant : la case se décochait), et retirer l'un retire la paire
- Une enceinte qui ressort de la sortie juste après son ajout (fréquent avec une paire) est rajoutée une fois
- Widget HomePod : une **chaîne** en bas à droite indique un HomePod en paire stéréo, avec l'autre HomePod en infobulle
- Une paire créée ou défaite dans l'app Maison est vue tout de suite, et les deux widgets d'une paire affichent le même morceau
- L'**adresse IP** affichée dans l'équipement suit les changements du réseau, et le plugin se reconnecte tout de suite quand un appareil change d'adresse
- Nouvelle dépendance : **relancez les dépendances** après la mise à jour (le démon ne démarre pas tant qu'elles sont incomplètes)
- Une Apple TV ou un HomePod pris en charge, vu sur le réseau mais pas encore ajouté, est signalé **une fois** dans le centre de messages (« Nouvel appareil détecté… Lancez un scan dans le plugin pour l'ajouter »). Pas d'ajout automatique

Home Cinéma :
- Les HomePod du **Home Cinéma** d'une Apple TV sont reconnus tout seuls, et suivis en direct quand il change dans l'app Maison. Le réglage à cocher dans l'équipement Apple TV est retiré
- Les HomePod de la **sortie audio par défaut** d'une Apple TV sans Home Cinéma (Apple TV HD…) sont traités comme son Home Cinéma (widgets masqués, volume de l'Apple TV, « Lecture via »), dès que l'Apple TV se met en veille

Corrections multiroom :
- Volume d'une paire stéréo suivi dans le panneau Sorties et la moyenne d'une Apple TV qui sort dessus
- « Lecture via » d'un HomePod en sortie par défaut d'une Apple TV : seulement quand il joue vraiment son son
- Panneau Sorties d'un HomePod en paire : l'autre HomePod de la paire reste coché, il ne peut pas être retiré seul
- Apple TV avec une sortie par défaut : ligne « Sortie par défaut », et « Définir les sorties » ne remet plus le son de la télé
- Panneaux Sorties et Radios à jour après une mise à jour du plugin, sans recharger la page

Widgets Apple TV :
- Titre, puis artiste, puis album, comme sur le widget HomePod ; le genre musical n'est plus affiché
- Type de média en français : la commande **Type Media** vaut maintenant « Musique », « Vidéo » ou « TV » (avant : « Music », « Video », « TV ») ; **à adapter dans vos scénarios** qui testent cette valeur

Rapidité :
- Commandes envoyées plus vite : la vérification que le démon tourne, faite avant chaque commande, est maintenant quasi instantanée

Pochettes :
- Pochette affichée aussi quand elle arrive après le morceau (Spotify ou autre app envoyée depuis un téléphone en AirPlay)
- Spotify envoyé depuis un téléphone : la pochette du morceau s'affiche (prise chez Spotify quand l'appareil ne la donne pas)
- Lien **Ouvrir dans Spotify** dans les widgets pour un morceau de Spotify, à la place du lien Apple Music
- Le lien **Ouvrir dans Apple Music** ouvre la boutique du pays choisi dans la configuration du plugin, France par défaut (avant : toujours la boutique américaine)
- Publicités Spotify : image par défaut tout de suite (avant : une vingtaine de secondes d'attente)

Images :
- Page des équipements : les HomePod de 2e génération (HomePod 2 et HomePod mini 2) ont leur image avec un « 2 » (mêmes images que homepTalk), et les Apple TV affichent leur modèle sous le logo (3, HD, 4K, 4K (Gen 2), 4K (Gen 3), 4K (Gen 4)). Les HomePod 2 déjà ajoutés sont reconnus à la mise à jour du plugin
- Icône du plugin : un HomePod et un HomePod mini à côté de l'Apple TV

Page Santé :
- Tri et recherche par colonne
- Modèle lisible avec la version du système (« HomePod mini 2 (26.1) », « Apple TV 4K (gen 3) (26.1) »)
- ID de l'équipement au survol de son nom

Page des équipements :
- Bouton **Community** pour ouvrir une demande d'aide sur le forum

## 29-11-2026 - beta
Nouveau démon en Python, désormais le seul démon du plugin (relancez les dépendances après la mise à jour) :
- Un seul programme qui garde une connexion avec chaque appareil : beaucoup moins de mémoire et de processeur. Mesures sur une installation de 13 appareils :

| | Nouveau démon | Ancien démon | Gain |
|---|---|---|---|
| Processus | 1 | 29 | |
| Mémoire | ≈ 103 Mo | ≈ 1,9 à 2 Go | ≈ 19× moins |
| Processeur en lecture | 0,34 % | 2,40 % | ≈ 7× moins |
| Processeur au repos | 0,36 % | 1,92 % | ≈ 5× moins |

- Dépendances plus légères et plus rapides à installer ; les fichiers de l'ancien démon sont supprimés à la mise à jour, et ses processus arrêtés
- Configuration du plugin simplifiée : plus de choix du démon ni de bouton de réparation
- Apple TV 3 : lecture en cours relue par le démon, sans lancer de nouveau programme à chaque fois
- Volume, veille et fonctions disponibles reçus en temps réel : Jeedom n'interroge plus les appareils toutes les minutes
- Pochette récupérée par le démon dès le changement de morceau, une par appareil
- Volume des HomePod réglable même hors lecture
- Vraies erreurs des commandes : notification si une fonction n'est pas disponible avec la source en cours (ex. aléatoire avec Apple Music sur HomePod), erreur si l'appareil refuse
- Détection des appareils par le démon
- Appairage des Apple TV depuis Jeedom avec un assistant pas à pas (aussi sur mobile, clavier numérique ouvert d'office), plus besoin de SSH ; un seul bouton et un état global « Appairée / À appairer » ; l'Apple TV est activée et rendue visible une fois appairée
- Détection des Apple TV trop récentes pour pyatv, dont la nouvelle Apple TV 4K (gen 4) de 2026 (OS inconnu et aucune commande créée avant)
- Notification quand on clique sur un bouton alors que le démon est arrêté
- Apple TV : erreur affichée quand une app ne peut pas être lancée (app déchargée ou pas installée) au lieu de ne rien faire
- Les clés d'appairage sont supprimées avec l'équipement
- Sur l'Apple TV, les appairages s'appellent « Jeedom AirPlay » et « Jeedom Companion » (au lieu de deux « Jeedom »)
- Apple TV : les clés d'appairage sont toujours chargées à la connexion (avant, une Apple TV pas encore détectée ou une Apple TV HD pouvait se connecter sans, d'où « app_list non prise en charge » et la veille inconnue), et la liste des apps est envoyée à chaque connexion
- **Debian 12 minimum**

Widgets Apple TV, mêmes améliorations que le widget HomePod, et plus :
- Titre, artiste et album défilent en CSS quand ils sont trop longs (fonctionne aussi sous Safari)
- Animation de chargement après précédent / suivant ou quand l'appareil charge, et indication quand le démon est arrêté
- La position avance en direct pendant la lecture
- Aléatoire / répétition grisés quand la source ne les accepte pas (2 nouvelles infos Aléatoire disponible / Répétition disponible aussi sur les Apple TV 4 et plus)
- Textes traduits, widget utilisable au clavier et avec un lecteur d'écran
- Widget de la hauteur de deux widgets HomePod ; l'album s'affiche sous le titre ; jauge d'avancement sous la pochette (position et temps restant au survol ou au toucher, plus dans la ligne qui défile)
- Panneau Info supprimé (il ne montrait rien de plus que le widget) : le bouton « i » devient l'icône Apple « Ouvrir dans Apple Music », affichée quand le morceau vient d'Apple Music (nouvelle info Identifiant iTunes sur les Apple TV 4 et plus)
- Panneau Apps refait : il descend du haut jusqu'au-dessus des boutons Menu / Accueil (tous les boutons restent visibles), opaque, avec l'application en cours, une liste de lancement lisible et un bouton « Actualiser la liste »
- Icônes en SVG, nettes sur écran Retina

Infobulles des widgets HomePod et Apple TV moins envahissantes : plus d'infobulle sur les boutons évidents ; celles qui restent (modèle, aléatoire / répétition indisponibles, état de lecture, position, Apple Music) sont celles, discrètes, du navigateur.
Multiroom :
- Nouvelles infos **Sorties audio** (HomePod, Apple TV 4 et plus) et **Lecture via** (HomePod) : quels appareils diffusent le son, et d'où vient le son d'un HomePod
- Widget HomePod : « Lecture via … » dans le panneau Info
- Apple TV qui envoie son son à des HomePod : + / - et le variateur règlent le volume de ces HomePod (même pas pour chacun, ou même niveau), volume affiché = leur moyenne (avant, + / - ne faisaient rien)
- Home Cinéma (Apple TV 4K 4e génération) : nouveau réglage **Home Cinéma** sur l'Apple TV, pour cocher ses HomePod ; ils prennent son volume et affichent « Lecture via » quand ils jouent son son
- Volume au démarrage du démon : plus de 50 affiché par erreur sur une Apple TV, ni de 0 sur les HomePod d'un Home Cinéma
- Panneau **Sorties** dans les widgets Apple TV et HomePod : choisir les HomePod qui diffusent le son (case à cocher) et régler le volume de chacun ; commandes **Ajouter une sortie**, **Retirer une sortie**, **Définir les sorties** et **Volume d'une sortie** pour les scénarios
- Un HomePod qui reçoit le son d'un autre appareil règle la sortie de cet appareil depuis son panneau Sorties ; le HomePod lui-même et le Home Cinéma restent toujours dans la sortie ; les HomePod d'un Home Cinéma sont réservés à leur Apple TV
- Réglage Home Cinéma : enregistré seulement avec ses 4 HomePod cochés (ou aucun) ; leurs widgets sont masqués et leur case Visible verrouillée tant qu'ils en font partie

Widgets :
- Jauge de progression du HomePod : position au survol mise à jour en temps réel
- Panneaux Info (HomePod) et Apps (Apple TV) : plus de rebond à l'ouverture ; le panneau Info ne se ferme plus qu'avec la croix (texte sélectionnable)
- Curseur doigt seulement sur ce qui est cliquable ; plus de barre de défilement dans le panneau Info sous Firefox
- Caractères spéciaux (apostrophe…) affichés correctement dans les titres ; volume de l'Apple TV centré entre + et -

- Documentation mise à jour

## 27-11-2026 - beta
Gros travail sur les widgets, surtout celui du HomePod :
- Mobile : le widget mobile reprend celui du Dashboard (il n'affichait plus rien)
- Fond flouté propre sur iPhone / iPad : plus de bords nets au chargement ni au changement de chanson
- Le style des widgets n'est plus gardé en cache par Safari après une mise à jour
- Écran tactile : plus de bouton grisé « collé » après un appui ; précédent / suivant restent grisés jusqu'au changement de chanson
- Nouveau panneau Info (bouton i) : pochette floutée en fond, titre / artiste / album sur une ligne avec défilement si trop long (l'option de défilement fonctionne maintenant aussi sous Safari)
- À côté de la pochette : animation de chargement après précédent / suivant ou quand l'appareil charge (20 s maximum), et indication quand le démon est arrêté
- Barre de progression sous la pochette et dans le panneau Info (au survol : position, durée, pourcentage et temps restant)
- Icônes en SVG, nettes sur les écrans Retina
- Textes du widget traduits (anglais, allemand, espagnol, italien, portugais) et widget utilisable au clavier et avec un lecteur d'écran
- Aléatoire / répétition grisés quand la source ne les accepte pas (ex. Apple Music lu directement sur le HomePod), avec 2 nouvelles infos : Aléatoire disponible / Répétition disponible
- Lien « Ouvrir dans Apple Music » dans le panneau Info quand le morceau vient d'Apple Music (nouvelle info Identifiant iTunes)
- Thème noir par défaut si le thème configuré n'existe plus
- Ménage : anciens templates mobile, images et code inutilisés supprimés
- Mise à jour des traductions et de la dépendance axios

## 11-11-2026
- retrait des artworks des backups, gain de place non négligable

## 30-10-2026
- plein de mise à jour depuis 2024 mais celle du jour permet de supporter les nouveaux HomePods Mini 2 sortis aujourd'hui et on gère même leurs nouvelles couleurs :)

## 05-11-2024
- Mise à jour de la lib pyatv

## 06-10-2024
- Forcer la réinstallation du venv pour le problème chacha
- retiré un warning en php 8

## 12-09-2024
- Migration vers NodeJS 20

## 10-09-2024 - beta
- Mise à jour pour autoriser les mises à jour en debian > 12.0

## 29-08-2024 - beta
- Jeedom 4.4 Obligatoire
- Debian 11 Obligatoire

## 12-08-2024 - beta
- Traductions et mise à jour des traductions en Anglais, Allemand, Espagnol, Italien, Portugais

## 03-07-2024 - beta
- exclusion du venv pour le backup
- Ajout dans le market que Debian Buster (10) n'est plus supporté

## 05-04-2024 - beta
- Correction pour 4.4 sur le widget

## 14-09-2023 - beta
- ATTENTION MISE A JOUR NODEJS 18 en vue du 30 septembre : ne pas faire cette mise à jour avant cette date si vous avez d'autres plugins NodeJS, il est prévu que tous les plugins migreront le 30 Septembre, mais si vous mettez à jour avant, vous risque qu'ils ne fonctionnent plus d'ici là !!!

## 02-06-2023 - beta
- Ajout de la mise à jour de wheel avant installation du plugin
- Oublis dans les changelogs précédents : nouvelle version de la lib pour support du volume en temps réel

## 03-02-2023 - beta
- Support du Homepod 2 ajouté :)

## 16-08-2022 - beta

- 321 mises à jour, trop pour lister ici, c'est une beta donc voilà...

## 08-07-2022 - beta
- Mise à jour importante (oui je sais ça fait longtemps) :)
- Compatible uniquement Apple TV 4 et plus (les 3 j'en ai plus je peux pas vérifier et c'est pas la priorité !)
- Compatible uniquement Jeedom 4.2 et plus
- Compatible uniquement Debian Buster et plus (10+)
- Il FAUT supprimer vos AppleTv existantes et redécouvrir !
- Il FAUT réinstaller vos dépendances
- Le mode de fonctionnement a changé, il faut faire deux appairages (1 seul si atv 3) de l'apple TV en SSH (un pour airplay et l'autre pour des commandes avancées (vrai éteignage et pas combinaison de touches + possiblité plus tard de lancer certaines apps) (la commande à taper est visible dans l'équipement, copiez-collez-là dans SSH puis un code va s'afficher sur votre Apple TV, tapez-le dans l'invité de la commande et puis copiez la longue chaine affichée après "You may now use these credentials :" et collez-là dans l'équipement et sauvegardez.)
- **Pas necessaire de faire des retours de ceci ou cela fonctionne ou pas. on est au courant de tout ce qui fonctionne pas. Mais cette version est juste pour vous permettre d'avoir un minimum "vital"**
- Sur aTV4 et plus : creation des commandes « Lancer App xxxxx » qui permet de lancer les apps en question sur l’apple TV (appairage companion obligatoire !)

## 01-06-2022 - beta
- utilise nodejs 16

## 21-05-2020 - beta
Projet entièrement revisité !!
- Nouveau widget ! (Merci à @Wators)
- Démon pour quasi temps réel sur aTV4+
- Panel (Merci à @Wators)
- Plein de petites nouveautés à gauche et à droite et stabilisation de l'ensemble (Merci à @Wators)

Bugs connus :
- La fonction Repeat connait des problèmes, si OFF, la lecture s'arrette.
- Les états de repeat ne correspondent pas au états réels (décallage).

## 19-04-2020 - beta

- Revisite avec @Wators


## 23-08-2018 - beta

- Initialisation

