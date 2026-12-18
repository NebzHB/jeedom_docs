---
layout: default
lang: fr_FR
title: Plugin Omlet - Changelog (beta)
description: Changelog de la version beta du plugin Omlet
---
Si rien n'est indiqué, il s'agit probablement d'une petite mise à jour d'orthographe, de librairie ou pour la compatibilité Jeedom V4

# Changelog

## 19-12-2026 - beta
- Première version beta du plugin Omlet
- Connexion au cloud Omlet avec une clé API de la Developer Console, ou en se connectant une fois avec son compte Omlet (le mot de passe n'est pas enregistré)
- Découverte automatique des équipements du compte au démarrage du démon, et bouton Découverte
- Equipements créés activés et visibles, avec leur type et leur couleur repris de l'API
- Porte automatique (Smart Autodoor) : état, ouverture/fermeture, défaut, luminosité, dernières ouverture et fermeture, modes et horaires (modifiables)
- Lumière du poulailler : état, allumer/éteindre, mode
- Ventilateur et mangeoire : premières commandes d'après l'API (pas encore testées sur un vrai équipement)
- Batterie ou secteur : niveau de batterie, alimentation, et pas d'alerte batterie quand l'équipement est sur secteur
- Commande En ligne pour chaque équipement
- Relevé du cloud toutes les 60 secondes par défaut (réglable, 30 secondes minimum), suivi rapproché juste après une action
- Webhooks Omlet (optionnels) pour une mise à jour immédiate des commandes
