---
layout: default
lang: fr_FR
title: Plugin homepTalk (beta)
description: Documentation de la version beta du plugin homepTalk
---

Présentation HomepTalk
=======================

Ce plugin permet de faire parler en TTS vos Apple HomePod.

>**Important** : Vos HomePods ne doivent pas être protégés par mot de passe :

![config](../images/homepTalk-homekitConf.gif)

Configuration du plugin 
=======================

Après installation du plugin, il vous suffit de l’activer. Si vous voulez aller plus vite, vous pouvez lancer les dépendances ou attendre ~5min.

>**Important** : L'installation des dépendances prend beaucoup de temps !!! soyez patient...

Configuration des équipements 
=============================

La configuration des HomePods est accessible à partir du menu
plugins puis Multimedia. Vous retrouvez ici :

-   un bouton pour chercher les HomePods sur votre réseau (pas de routage, même réseau obligatoire)

-   un bouton pour créer un équipement manuellement (utilisez la découverte de préférence, sinon pas de support)

-   (si plusieurs HomePods) un bouton pour créer un groupe

-   un bouton pour afficher la configuration du plugin

-   un bouton qui vous donne une vue d'ensemble de tous vos équipements

-   enfin en dessous vous retrouvez la liste de vos équipements

En cliquant sur un de vos équipements vous arrivez sur la page
configuration de votre équipement comprenant 2 onglets, équipement et
commandes.

**Onglet Equipement** :
-----------------------

-   **Nom de l’équipement** : Nom de votre HomePod

-   **Activer** : Permet de rendre votre équipement actif

-   **Visible** : Le rend visible sur le dashboard

-   **Version AirPlay** : Vous pouvez choisir d'utiliser AirPlay 1 (Ancienne librairie RAOP) ou AirPlay 2 (par défaut et conseillé pour HomePods). Les groupes doivent donc être homogènes AirPlay 1 ou AirPlay 2 !

-   **Objet parent** : Indique l’objet parent auquel appartient l’équipement

-   **Adresse IP** : L'ip du HomePod en question

-   **Volume** : Le volume est un pourcentage (sans le signe pourcent). Utilisé si le champ Options ne donne pas d'autre information.
-   **Langue** : La langue a utiliser si le champ Options ne donne pas d'autre information.
-   **Multiplicateur de vitesse** : Valeur pour accélérer ou ralentir le flux de la voix, valeur de 0.5 à 2 (avec décimale point). Utilisé si le champ Options ne donne pas d'autre information.
-   **Jingle** : Jingle à jouer avant une commande "Parle", permet d'éviter que le son soit coupé si vous enchainez une commande son et puis parle par exemple. Utilisé si le champ Options ne donne pas d'autre information.
-   **Système de TTS** : Edge-TTS est recommandé (voix naturelles, et avec le plugin aTVremote la voix est jouée pendant qu'elle est générée). Utilisé si le champ Options ne donne pas d'autre information.
-   **Voix VoiceRSS** (avec *VoiceRSS*) : la liste propose les voix de la langue choisie plus haut. Une voix enregistrée d'une autre langue est gardée et signalée *(pas pour cette langue)* : choisissez-en une de la liste.
-   **Hauteur du widget** : par défaut la hauteur du widget suit son contenu ; cochez *Fixe* pour garder celle réglée en mode édition du Dashboard.

**Onglet Commandes** :
----------------------

Il existe une commande **Parle**. Elle contient deux champs, un champ Options et un Message.

**Utilisation du Widget ou dans un Scénario** :
-----------------------------------------------

Exemple d'options pour le champ *Options* : *volume=10,vitesse=1.2,tts=picotts,lang=en_US*
>**Important** : Les options doivent être séparées par des virgules sans importance d'ordre. Aucune option n'est obligatoire, si elle n'est pas présente, la valeur de l'équipement sera utilisée.

Champ *Options* - choix valides :
-	**volume=** pourcentage du volume, valeur comprise entre *0* et *100* (sans le signe %).
-	**jingle=** *jingle=oui* ou *jingle=non* pour utiliser le jingle par défaut *notif* (ou forcer sans jingle si la valeur par défaut en défini un) ou *jingle=sncf* ou *jingle=DingDong* ou *jingle=Confirm* ou *jingle=Erreur* ou *jingle=NotifDouce* ou *jingle=Bienvenue* ou *jingle=Rappel* ou un des autres jingles qu'on trouve dans la liste des valeurs par défaut (majuscules ou minuscules, peu importe : *jingle=dingdong* marche aussi). Les noms anglais *Error*, *SoftNotif*, *Welcome* et *Reminder* sont acceptés aussi.
-	**norestart** sans signe égal, permet de **ne pas** relancer la musique après avoir joué le son (si elle devait se relancer, donc : s'il y en avait une qui jouait avant, si c'est pas un groupe et si le HomePod est pas en multi-room).
-	**vitesse=** multiplicateur de vitesse, valeur comprise entre 0.5 et 2 (avec décimales possibles et un POINT !) pour parler plus vite ou plus lentement.
-	**tts=** choisir entre *edgetts* (Recommandé) ou *googletts* ou *picotts* (pas compatible mini+ ou rPI1/2) ou *jeedom* (Expérimental) ou *osx* (via SSH) ou *voicerss* (Besoin d'une clé API) ou *ttswebserver* (si vous avez le plugin).
- **cache=** permet avec une valeur *non* ou *no* de ne pas sauvegarder le texte dans le cache du plugin (utile si vous utilisez des variables dans le texte ou des conditionnelles ou des alternatives.)
- **stream=** avec *tts=edgetts* et le plugin aTVremote (voir « Avec le plugin aTVremote »), la voix commence à être jouée pendant qu'elle est encore générée : l'annonce démarre bien plus vite, surtout pour un long texte. Activé par défaut ; *stream=non* ou *stream=no* pour le désactiver (la voix est alors générée en entier avant d'être jouée).
-	**lang=** choisir parmi les langues suivantes : *fr_FR* ou *fr_CA* ou *en_US* ou *en_GB* ou *de_DE* ou *es_ES* ou *it_IT* ou *pt_PT*.
- **voix=** si *tts=osx* alors choisir parmi les voix suivantes : *Thomas* ou *Aurelie* ou *Audrey* (si installées)  (testé sur Mojave)
- **voix=** si *tts=ttswebserver* alors choisir parmi les voix listées dans l'interface (dépendant de ce que vous avez installé)
- **voix=** si *tts=voicerss* alors vous pouvez aussi ajouter la voix choisie en option, une voix de la langue utilisée (sinon c'est la première de la liste) :
  - *fr_FR* : *Bette*, *Iva*, *Zola*, *Axel*
  - *fr_CA* : *Emile*, *Olivia*, *Logan*, *Felix*
  - *en_US* : *Linda*, *Amy*, *Mary*, *John*, *Mike*
  - *en_GB* : *Alice*, *Nancy*, *Lily*, *Harry*
  - *de_DE* : *Hanna*, *Lina*, *Jonas*
  - *es_ES* : *Camila*, *Sofia*, *Luna*, *Diego*
  - *it_IT* : *Bria*, *Mia*, *Pietro*
  - *pt_PT* : *Leonor*
- **voix=** si *tts=edgetts* alors vous pouvez aussi ajouter la voix choisie en option : *fr-FR-YvetteNeural* ou *fr-BE-CharlineNeural* ou *fr-CA-AntoineNeural* etc, (n'importe quelle voix que vous trouvez dans le premier onglet, champ Voix Edge-TTS, sensible à la case)

Champ *Message* : Ecrivez le texte qui doit être prononcé par votre HomePod.
Vous pouvez utiliser ces quelques astuces :

```
[Bonjour|Salut], ça va ? => Donnera soit “Bonjour, ça va ?” ou “Salut, ça va ?”
```

```
{(test) ?vrai:faux} => exemple : {(#[Maison][Météo][Température Max]# < 12) ?il va faire froid:il va faire beau !}
```

>Pour *tts=osx* vous devez avoir activé SSH sur votre mac dans Préférences système > Partages > Sessions Distantes et vérifiez que vous avez bien activé toutes les voix Personnalisées de votre langue dans Préférences système > Accessibilité > Parole  (testé sur Mojave et sur le plugin Jailbreak)

>Pour *tts=voicerss* vous avez besoin d'une clé API (gratuite pour moins de 350 TTS/jour) : http://www.voicerss.org/login.aspx

>Pour *tts=jeedom* vous pouvez écrire #idDeVotreSon# qui correspond à l'id de votre son dans le *plugin Officiel Son* dans le message et il sera lu (seul)


Il existe des commandes **Son natif ---**. Permet de jouer les sons natifs (trouvés dans le firmware HomePod par des Hackeurs).

Il existe des commandes **Son ---**. Permet de jouer les sons ajoutés au plugin : *sncf*, *cff*, **DingDong** (pour une sonnette ou un portail), **Confirm** (deux notes montantes, pour dire « c'est fait » après une action), **Erreur** (deux notes graves, en cas d'échec), **NotifDouce** (deux notes douces, plus discrètes, pour la nuit), **Bienvenue** (pour une arrivée à la maison) et **Rappel** (trois petites notes, pour un rappel).

Il existe une commande **Stop**. Elle arrête ce que joue le HomePod (ou chaque HomePod du groupe). Avec le plugin aTVremote, elle arrête aussi l'annonce en cours et remet le volume d'avant, sans relancer ce qui jouait.

Le widget
=========

Sur le Dashboard et sur mobile, chaque HomePod (et chaque groupe) a son widget. Il prend les couleurs du thème de Jeedom, clair ou sombre.

![Widget d'un HomePod, thème sombre](../images/homepTalk_screenshot1.png) ![Widget d'un HomePod, thème clair](../images/homepTalk_screenshot2.png) ![Widget d'un groupe, liste des enceintes au survol](../images/homepTalk_screenshot3.png)

### De haut en bas

- **L'en-tête** : le modèle et la date de la dernière annonce.
  - Pour un HomePod, « via aTVremote » ou « AirPlay direct » (si le plugin aTVremote est installé) indique par où partiront les annonces.
  - Pour un groupe, le bouton « 6 enceintes » : passez la souris dessus (ou touchez-le sur une tablette) pour voir la liste des enceintes, avec pour chacune « via aTVremote » ou « AirPlay direct ». La pastille est verte si toutes passent par aTVremote, orange sinon.
- **Les options de la voix** : système TTS, voix, langue, vitesse, et trois cases :
  - *Reprendre la musique* : relancer ce qui jouait avant l'annonce (pour un groupe, seulement avec aTVremote) ;
  - *Lecture immédiate* : avec Edge-TTS et aTVremote, la voix est jouée pendant qu'elle est générée ;
  - *Garder en cache* : garder la phrase pour la rejouer plus vite la prochaine fois (décochez-la pour un texte qui change à chaque fois).
- **Le texte**, puis **Parle** (**Annoncer partout** pour un groupe) et **Stop**.
- **Le volume**, pour la voix comme pour les sons.
- **Les sons** du HomePod, et l'interrupteur **Jouer | Jingle**.

### Comment il fonctionne

- **Les réglages de l'équipement comme point de départ.** À l'ouverture, toutes les options sont celles de l'équipement (onglet Équipement). Vous pouvez les changer pour une annonce : seule cette annonce en tient compte, l'équipement n'est pas modifié. Au prochain affichage du Dashboard, le widget repart des réglages de l'équipement.
- **Ce que le widget envoie.** Appuyer sur **Parle** lance la commande **Parle** de l'équipement avec votre texte, et en *Options* seulement ce que vous avez changé (par exemple *volume=40,voix=fr-BE-CharlineNeural*). C'est exactement ce que vous écririez dans un scénario. Si rien n'a changé, aucune option n'est envoyée.
- **Les voix suivent la langue.** Avec Edge-TTS et VoiceRSS, la liste Voix propose les voix de la langue choisie. En changeant de langue, la première voix de cette langue est prise ; en revenant à la langue de l'équipement, sa voix revient.
- **Jouer un son.** En mode **Jouer**, touchez un son : la tuile demande « Jouer ? ». Touchez ✓ pour l'envoyer au HomePod (ou au groupe), ✕ pour annuler ; sans réponse, la question disparaît après quelques secondes. Rien ne part donc sur une fausse manœuvre. Le son est joué au volume du curseur.
- **Pré-écouter un son.** Le petit ▶ dans le coin d'une tuile joue le son sur l'appareil où vous regardez le widget (ordinateur, tablette, téléphone), pas sur le HomePod. Touchez-le à nouveau pour l'arrêter.

  ![Pré-écoute d'un son dans le navigateur](../images/homepTalk_screenshot4.png)

- **Choisir le jingle.** En mode **Jingle**, toucher un son le choisit comme jingle de l'annonce : il est entouré de vert, et la ligne sous les sons le rappelle. Retouchez-le pour ne pas mettre de jingle. Comme les autres options, ce choix ne vaut que pour les annonces envoyées depuis le widget.
- **Stop** arrête ce que joue le HomePod (ou chaque HomePod du groupe), y compris une annonce en cours quand elle passe par aTVremote.

### Les sons du plugin Sons

Avec le système TTS *Jeedom* et le plugin officiel **Sons**, tapez `#` au début du message puis l'ID du son : une bulle propose vos sons, de plus en plus précisément au fil de la frappe (leur nom est rappelé à droite). Choisissez-en un (clic, ou flèches puis Entrée) : le message devient `#idDuSon#` et le son sera joué. Le plugin Sons ne joue un son que si le message ne contient que lui : pas de texte autour.

### Hauteur

La hauteur du widget suit son contenu. Pour garder celle réglée en mode édition du Dashboard, cochez *Hauteur du widget : Fixe* sur l'équipement.

Avec le plugin aTVremote
========================

Si le plugin **aTVremote** est installé, actif et que son démon tourne, homepTalk lui passe automatiquement ses annonces (commande **Parle**, sons) sur les HomePod qui ont aussi un équipement dans aTVremote. Rien à régler.

- **Beaucoup plus rapide** : l'annonce part 1 à 3 secondes après l'action (une dizaine de secondes sans aTVremote).
- **Voix edge-tts** : la voix est jouée pendant qu'elle est générée, l'annonce démarre en une à deux secondes même pour un long texte (sans aTVremote, il faut attendre que toute la voix soit générée). Sans jingle, ce qui joue continue jusqu'à l'arrivée de la voix, pour ne pas laisser de blanc. Si le service de Microsoft envoie la voix moins vite qu'elle ne se parle, de courtes pauses sont faites entre deux mots. Option *stream=non* pour revenir à la voix générée en entier avant d'être jouée.
- **Avant l'annonce**, la musique s'arrête, ou la radio d'aTVremote. **Après**, le volume revient et ce qui jouait reprend : musique, radio, son envoyé par une Apple TV, film du Home Cinéma. L'option **norestart** est respectée.
- **Groupes** : l'annonce part en même temps sur tous les HomePod du groupe, et chacun retrouve ensuite son volume et ce qu'il jouait.
- **Paire stéréo** : l'annonce sort du HomePod qui mène la paire (ou de celui de la paire qui joue une radio d'aTVremote), une seule fois même si les deux HomePod sont dans le groupe.
- **Home Cinéma** d'une Apple TV : l'annonce sort d'un HomePod de l'avant, une seule fois. Son volume s'applique à tout le Home Cinéma le temps de l'annonce ; le film se met en pause puis reprend.
- **HomePod en multiroom** ou qui reçoit le son d'une Apple TV : il est remis dans son groupe ou dans la sortie de l'Apple TV après l'annonce, et le son reprend (quelques secondes pour une Apple TV).
- Dans le widget aTVremote du HomePod : **Annonce** comme type de média et l'icône de homepTalk en pochette pendant l'annonce.
- Le HomePod est retrouvé dans aTVremote par son adresse MAC, ou par son adresse IP si elle a changé (HomePod réinitialisé).
- **Plusieurs Jeedom sur les mêmes HomePod** : si un autre Jeedom (ou un iPhone, un Mac…) envoie un son sur le HomePod pendant une annonce, l'annonce est rejouée depuis le début dès que le HomePod est libre, pendant 30 secondes au plus. Ce qui jouait avant l'annonce reprend une fois que l'autre a fini, sans le couper. Donnez un nom différent à chaque Jeedom (**Réglages → Système → Configuration**, « Nom de votre Jeedom ») : il s'affiche dans le widget aTVremote quand c'est un autre Jeedom qui joue. Pour que tout se passe bien dans les deux sens, les deux Jeedom doivent avoir une version récente d'aTVremote.

Il faut une version d'aTVremote de décembre 2026 ou plus récente. Sans aTVremote (pas installé, désactivé ou démon arrêté), avec une version plus ancienne, ou pour un HomePod sans équipement aTVremote, homepTalk fonctionne comme avant, sans attente supplémentaire.

Sans aTVremote, plusieurs lectures en même temps sur le même HomePod ne sont pas gérées : un son envoyé par un autre Jeedom pendant une annonce la coupe, et elle n'est pas rejouée.

Limite : une annonce sur le seul HomePod qui mène un groupe multiroom pendant de la musique Apple Music peut faire reprendre la musique sur une autre chanson.

**FAQ** :
---------

1. Quand je fait parler mon HomePod avec le plug-in, ça coupe la musique
>Oui normal, le plug-in utilise AirPlay 2 pour envoyer la voix sur votre HomePod. Ensuite si vous jouiez une source interne au HomePod (Apple Music), le son est rejoué (sauf pour les groupes, ou les HomePods configurés en Multi-Room au moment du son), si c'était un flux AirPlay venant d'un iPhone ou d'une AppleTV, il n'est malheureusement plus disponible après avoir joué votre son, et donc n'est pas rejoué... Avec le plugin aTVremote, la musique, la radio, le son d'une Apple TV ou le film du Home Cinéma reprennent aussi pour les groupes et le multiroom (voir « Avec le plugin aTVremote »).
2. Quand je fais parler mon HomePod avec le plug-in, ça change le volume actuel de mon HomePod
>Oui normal, vous avez défini un volume par défaut dans le plug-in, mais le plugin remet le volume précédent après la lecture. (Nouveauté AirPlay 2)
3. Je voudrais jouer de la voix sur un autre périphérique AirPlay, c'est possible ?
>Peut-être... mais je ne supporte rien d'autre que HomePod, si vous y arrivez tant mieux, venez le partager sur le forum ! *Il est possible que certains haut-parleurs nécessitent la première fois de jouer une musique en airplay2 avec votre iDevice, pour ensuite lancer une voix (on dirait que les Sonos par exemple, nécessitent une "initialisation" de airplay2 via un périphérique Apple la première fois...). Mais normalement les fois suivantes ce n'est plus nécessaire (sauf reboot peut-être ?)*
4. Pouvez vous ajouter mon son personnel de canard qui croasse au plugin ?
>Non, par contre en utilisant le plug-in officiel "Sons", c'est possible ! Indiquez tts=jeedom dans les options et #idDeVotreSon# dans le message
5. Quand j'enchaine deux sons, le second coupe le premier.
>C'est normal, mais vous pouvez utiliser la nouvelle fonctionnalité jingle pour jouer un son avant une annonce Parle.
6. Pourquoi ça va plus vite le deuxième fois que je fais prononcer la même phrase ?
>Car le plug-in garde en cache 30 jours les messages pour une utilisation plus rapide la prochaine fois. Cette durée est prolongée de 30 jours à chaque utilisation (lecture). Vous pouvez supprimer ce comportement avec l'option cache=non (utile si variables dans le texte)
7. Pour le système de TTS OSX, dois-je laisser tout le temps mon mac allumé ?
>A chaque fois que vous prononcez une nouvelle phrase avec ce système TTS oui, pour les déjà prononcées (dans les 30 jours) pas besoin, il y a le cache! Ou alors une vm *Hackintosh*. Vous avez également la possibilité d'utiliser le plugin Jailbreak sur un iPad/iPhone Jailbreaké
8. J'ai envie de voix plus fun ou mieux faites
>Je vous invite à tester le plug-in ttswebserveur, il vous permet d'utiliser un android (ou une vm android) pour générer la voix, il existe plein de voix très expressives gratuites ou à bas prix chez *Voxygen*
9. Les mêmes phrases toujours prononcées c'est un peu monotone.
>Vous pouvez utiliser les alternatives :
```
[Bonjour|Hello|Salut] comment vas-tu ?
```
>Et les conditions :
```
Il fait #[domicile][meteo][temperature]# degrés, {(#[domicile][meteo][temperature]# >25) ? Il fait chaud : bonne journée }
```
>Mais évidemment, le cache a moins de chance d'exister dans ce cas...
10. Je parle une autre langue que celles proposées par le plug-in.
>Aucun problème, contactez moi je le ferai un plaisir de l'ajouter, il faudra juste espérer que votre système TTS préfèré la supporte....
11. Parfois je n'entends pas le debut de la phrase, on dirait que c'est coupé
>~~Ca peut arriver quand vous n'avez plus utilisé le HomePod depuis un certain temps, je suppose qu'il passe en veille... la solution consiste a ajouter un mot (comme "Bonjour" ou "Cher Tim") avant le message important ou encore mieux faire un "Stop" juste avant de jouer votre phrase (ca joue un petit son silencieux).~~ C'est résolu avec AirPlay 2 :)
12. Le plugin peut fonctionner avec les (anciennes) bornes Airport Express modèle A1264 en Airplay 1 (mais ce n'est pas garanti et aucun support est fait dessus)
>Même si elle ne seront pas maintenues car obsolètes, pour info vous pouvez faire parler Jeedom sur une borne Aiport A1264. En firmware 7.8.1, il faut ajouter un équipement manuel avec l'adresse IP de votre borne sur votre réseau (exp. 192.168.1.X) et indiquer le port n°5000.
13. La connexion SSH ne fonctionne pas vers macOS Ventura.
>Ils ont changé les clés SSH et du coup ça ne fonctionne plus avec certains debian (10). Il faut donc réautoriser les clés rsa comme ceci (en terminal):
```
cd /etc/ssh/sshd_config.d
sudo nano homepTalk
```
collez ceci dans le fichier :
```
HostkeyAlgorithms +ssh-rsa
PubkeyAcceptedAlgorithms +ssh-rsa
```
Ctrl+X pour fermer et sauvegardez puis relancez ssh :
```
sudo launchctl unload /System/Library/LaunchDaemons/ssh.plist
sudo launchctl load -w /System/Library/LaunchDaemons/ssh.plist
```
Et retentez de vous connecter !
