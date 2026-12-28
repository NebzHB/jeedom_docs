---
layout: default
lang: fr_FR
title: Plugin Mérite - Changelog
description: Changelog du plugin Mérite (deserve)
---
Si rien n'est indiqué, il s'agit probablement d'une petite mise à jour d'orthographe ou pour la compatibilité Jeedom V4.x

# Changelog

## 28-12-2026
- Ajout d'un cron d'incrémentation ou de décrémentation avec condition.

## Etat initial
- Exécution des actions méritantes (but atteint) et déméritantes (but perdu), dans l'ordre, avec une condition facultative par évènement
- Sauvegarde des évènements et refonte de la mise en page de l'équipement
- Option « Remise à zéro » par équipement, sans déclencher les actions déméritantes
- *Est Méritant* est recalculé quand le but change
- Sélecteur de mots-clés de scénario pour les actions (message, variable, scénario…)
- Nouvelles commandes « Pourcentage du but » et « Manque »
- Paliers configurables en pourcentage du but
- Points réguliers : ajout ou retrait de points selon un cron, avec une condition facultative
- Nettoyage du code et version minimale Jeedom 4.3
