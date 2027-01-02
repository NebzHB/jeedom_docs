---
layout: default
lang: fr_FR
title: Plugin Omlet2 - Changelog (beta)
description: Changelog de la version beta du plugin Omlet2
---
Si rien n'est indiqué, il s'agit probablement d'une petite mise à jour d'orthographe, de librairie ou pour la compatibilité Jeedom V4

# Changelog

## Beta
- Équipements sur piles : estimation de la date de changement des piles, détection des piles neuves et durée des précédentes. Nouvelles commandes **Jours restants des piles**, **Changement de piles prévu le**, **Piles changées le** et **Durée des dernières piles** (masquées), bloc **Piles** sur la page de l'équipement, rappel sur le widget dans les 14 derniers jours et alerte 7 jours avant (réglable)
- Porte ouverte : affichage inversé (option Inverser) pour les widgets de Jeedom, qui montrent maintenant la porte fermée en vert et la porte ouverte en rouge. La valeur ne change pas (1 = ouverte) : scénarios, historique et widget du plugin restent les mêmes. Appliqué aux portes existantes à la mise à jour, sauf si un autre widget a été choisi pour la commande (avec le type générique Porte ou Fenêtre, toujours appliqué)
- Case Inverser dans la liste des commandes, pour les commandes binaires
- En ligne n'a plus de type générique : sur piles la porte dort presque tout le temps, et Homebridge affichait « Sans réponse »
- Plugin Homebridge : la porte ouverte n'est plus vue fermée ou arrêtée, avec le type générique Portail (Etat) comme avec Porte. Redémarrez le démon du plugin Homebridge après la mise à jour (il ne relit les réglages qu'à son démarrage)
- Porte : alerte immédiate quand elle signale un défaut (bloquée, anti-écrasement, câblage), et alerte si l'horloge du boîtier est fausse
- Après une panne du cloud ou un arrêt de Jeedom, les mouvements manqués de la porte sont relus en un seul appel (log et historique)
- Fuseau horaire de l'équipement donné sous forme de décalage : l'heure d'été est prise en compte
- Porte : option Suivre le soleil, qui règle chaque jour les heures d'ouverture et de fermeture d'après le lever et le coucher du soleil (décalages et limites réglables), en mode Heure ou Luminosité
- Prochain contact : tient compte des ouvertures et fermetures programmées, et s'affiche sur le widget
- Widget : heures de lever et de coucher du soleil
- Périodicité en minutes, 5 au minimum. Vide (par défaut) : le plugin choisit selon l'alimentation et le rythme de réveil de chaque équipement. A la mise à jour, l'ancienne valeur est convertie, et 300 secondes devient « vide »
- Alertes de la porte : message, et commande de notification au choix, si la porte n'est pas vue fermée le soir ou pas vue ouverte le matin (délai réglable, 30 minutes par défaut), ou si elle semble ouverte et ne donne plus de nouvelles depuis X heures. Fonctionne aussi quand le cloud ne répond plus
- En ligne indique maintenant si l'équipement est connecté en ce moment (0 quand il dort). **Adaptez vos scénarios** : pour détecter une panne, utilisez la nouvelle commande Contact manqué. Nouvelles commandes Dernier contact et Prochain contact ; Connecté au cloud, en double, est supprimée
- Action en attente : commande et affichage sur le widget, avec l'heure du prochain contact
- Nouveaux réglages : seuils et délais du mode lumière de la porte, allumage avant fermeture et durée maximum de la lumière
- Mangeoire : binaires Mangeoire en défaut et Nourriture basse, réglage du mode, des seuils et des 4 heures d'ouverture et de fermeture (pas testé sur un vrai équipement)
- Suivi après une action : 1, 2 et 3 minutes après si l'équipement est connecté, juste après son prochain réveil sur piles
- Webhooks : relecture ratée retentée à la minute suivante puis 5 minutes après, porte relue si l'annonce de fin de mouvement se perd, rafales regroupées, webhook manquant détecté
- Cloud injoignable : essais espacés de 5 minutes à 6 heures (15 minutes à 6 heures si Omlet demande de ralentir), y compris après un redémarrage de Jeedom
- Rafraichir reprend un relevé de moins de 5 minutes au lieu de rappeler le cloud
- Un équipement supprimé puis recréé par la Découverte retrouve toutes ses commandes
- Page Santé : état du cloud, prochain relevé, dernier webhook, appels de l'heure précédente et dernier contact de chaque équipement
- Types génériques de Ouvrir porte et Fermer porte corrigés (GB_OPEN et GB_CLOSE, « Portail ou garage bouton d'ouverture / de fermeture »). Les commandes existantes sont corrigées à la mise à jour, sauf si un autre type générique a été choisi
- Plus de démon ni de dépendances (NodeJS) : le relevé passe par une tâche planifiée du plugin (omlet2::pull, chaque minute, qui ne contacte le cloud que lorsqu'un relevé est dû), les webhooks et les commandes sont traités directement par Jeedom. Mêmes périodicités et même protection contre le blocage de l'adresse IP. Debian 11 de nouveau accepté. A la mise à jour, l'ancien démon est arrêté et supprimé automatiquement ; équipements, commandes, clé et webhook ne changent pas
- Première version beta du plugin Omlet2 (identifiant `omlet2`).
- Connexion au cloud Omlet avec une clé API de la Developer Console, ou en se connectant une fois avec son compte Omlet (pays du compte en liste déroulante, le mot de passe n'est pas enregistré)
- Découverte automatique des équipements du compte, et bouton Découverte (recrée aussi un équipement supprimé)
- Equipements créés activés et visibles, avec leur type et leur couleur repris de l'API
- Icônes de la liste des équipements selon le modèle : porte rotative ou à glissière, verte ou grise, et mangeoire
- Fiche équipement : type de porte (rotative ou à glissière), numéro de série et identifiant floutés
- Widget dashboard et mobile pour la porte et la mangeoire
- Porte automatique (Smart Autodoor) : Porte ouverte, Ouvrir porte, Fermer porte, Arrêter porte, défaut, luminosité, dernières ouverture et fermeture, modes et horaires (modifiables)
- Lumière du poulailler : état, allumer/éteindre, mode
- Mangeoire : premières commandes d'après le SDK officiel d'Omlet (pas encore testées sur un vrai équipement)
- Commande Vérification des commandes (minutes, masquée) : mode d'alimentation de l'application Omlet (10 en Notifications et contrôle, 1440 en Notifications uniquement)
- Alimentation (Batterie ou Secteur) et niveau de batterie, sans alerte batterie quand l'équipement est sur secteur
- Masquées par défaut : Etat porte (le détail reste disponible pour les scénarios) et les actions de maintenance (calibration, réinitialisation, recherche de mise à jour...). Signal wifi n'est pas historisé. Le titre de Choisir heure ouverture / fermeture est marqué « Non utilisé »
- Webhooks Omlet (optionnels) pour une mise à jour immédiate des commandes : le jeton va dans le champ Token chez Omlet (pas dans l'URL), boutons Copier utilisables aussi en HTTP, appels reçus visibles dans le log. Avec les webhooks, relevé de secours choisi par équipement (voir la documentation)
- Nombre d'appels au cloud sur la dernière heure dans le log
