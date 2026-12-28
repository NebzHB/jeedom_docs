---
layout: default
lang: fr_FR
title: Plugin Omlet2 - Changelog
description: Changelog du plugin Omlet2
---
Si rien n'est indiqué, il s'agit probablement d'une petite mise à jour d'orthographe, de librairie ou pour la compatibilité Jeedom V4

# Changelog

## Stable initiale
- Première version stable du plugin Omlet2 : suivi et pilotage des équipements connectés Omlet par l'API cloud officielle, sans dépendances à installer
- Connexion avec une clé API de la Developer Console, ou en se connectant une fois avec son compte Omlet (le mot de passe n'est pas enregistré)
- Découverte automatique des équipements du compte, et bouton Découverte (recrée aussi un équipement supprimé, avec toutes ses commandes)
- Porte automatique (Smart Autodoor) : ouvrir, fermer, arrêter, position, défaut, luminosité, dernières ouverture et fermeture
- Réglages de la porte modifiables depuis Jeedom : modes et heures d'ouverture et de fermeture, seuils et délais du mode lumière
- Porte : option Suivre le soleil, qui règle chaque jour les heures d'ouverture et de fermeture d'après le lever et le coucher du soleil (décalages et limites réglables), en mode Heure ou Luminosité
- Alertes de la porte, par message et par une commande de notification au choix : pas vue fermée le soir, pas vue ouverte le matin, ouverte et sans nouvelles depuis X heures, défaut (bloquée, anti-écrasement, câblage), horloge du boîtier fausse. Les trois premières fonctionnent aussi quand le cloud ne répond plus
- Lumière du poulailler : état, allumer, éteindre, mode, allumage avant fermeture et durée maximum
- Mangeoire : ouvrir, fermer, état, niveau de nourriture, défaut, nourriture basse, réglage du mode, des seuils et des heures (d'après le SDK officiel d'Omlet, pas encore testé sur un vrai équipement)
- Suivi de la connexion : En ligne (0 quand l'équipement dort), Dernier contact, Prochain contact, et Contact manqué pour détecter une panne
- Action en attente : action envoyée que l'équipement n'a pas encore exécutée
- Alimentation (Batterie ou Secteur) et niveau de batterie, sans alerte batterie quand l'équipement est sur secteur
- Widget dashboard et mobile pour la porte et la mangeoire, avec l'action en attente, le prochain contact et les heures de lever et de coucher du soleil
- Icônes des équipements selon le modèle : porte rotative ou à glissière, verte ou grise, et mangeoire
- Périodicité des relevés automatique, selon l'alimentation et le rythme de réveil de chaque équipement, ou réglable en minutes (5 au minimum)
- Après une action, l'équipement est relu rapidement pour en voir le résultat : dans les 3 minutes s'il est connecté, juste après son prochain réveil sur piles
- Webhooks Omlet (optionnels) pour une mise à jour immédiate des commandes, avec un relevé périodique de secours
- Cloud injoignable : essais de plus en plus espacés, pour éviter le blocage de l'adresse IP par Omlet. Les mouvements de la porte manqués sont ensuite ajoutés au log et à l'historique
- Page Santé : état du cloud, prochain relevé, dernier webhook, nombre d'appels au cloud et dernier contact de chaque équipement
