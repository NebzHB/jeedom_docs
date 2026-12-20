---
layout: default
lang: fr_FR
title: Plugin Omlet2 - Changelog (beta)
description: Changelog de la version beta du plugin Omlet2
---
Si rien n'est indiqué, il s'agit probablement d'une petite mise à jour d'orthographe, de librairie ou pour la compatibilité Jeedom V4

# Changelog

## 20-12-2026 (12) - beta
- Plugin renommé Omlet2, identifiant `omlet2` (l'identifiant `omlet` est déjà pris sur le Market) : la version précédente (id `omlet`) est à désinstaller, puis installez celle-ci et refaites la configuration (clé API, webhooks)

## 20-12-2026 (11) - beta
- Relevé du cloud toutes les 300 secondes minimum : les configurations à 60 secondes sont ramenées à 300 (le cloud Omlet bloquait l'adresse IP de Jeedom)
- Cloud injoignable : essais espacés jusqu'à toutes les 3 heures, y compris après un redémarrage du démon
- Découverte et suivi après une action plus économes en appels au cloud
- Nombre d'appels au cloud sur la dernière heure dans le log du démon

## 20-12-2026 (10) - beta
- Correction : les libellés du widget s'affichaient entre accolades

## 19-12-2026 (9) - beta
- Relevé du cloud toutes les 300 secondes par défaut (60 minimum), suivi après action plus léger, pas d'insistance quand le cloud Omlet ne répond pas
- Avec les webhooks, relevé de secours toutes les 30 minutes seulement
- Correction : la découverte recrée bien un équipement supprimé

## 19-12-2026 (8) - beta
- Widget dashboard et mobile pour la porte et la mangeoire

## 19-12-2026 (7) - beta
- Icônes de la liste des équipements selon le modèle : porte rotative ou à glissière, verte ou grise, et mangeoire

## 19-12-2026 (6) - beta
- Type de porte (rotative ou à glissière) affiché dans la fiche de l'équipement

## 19-12-2026 (5) - beta
- Webhooks : les boutons Copier fonctionnent aussi en HTTP, l'URL ne contient plus le jeton (il va dans le champ Token chez Omlet), et les appels reçus (dont l'appel d'essai) sont visibles dans le log

## 19-12-2026 (4) - beta
- Numéro de série et identifiant floutés dans la fiche équipement
- Actions renommées Ouvrir porte, Fermer porte, Arrêter porte
- Alimentation affiche Batterie ou Secteur
- Configuration : pays du compte Omlet en liste déroulante

## 19-12-2026 (3) - beta
- Correction : un équipement pouvait être créé en double après avoir été sauvegardé depuis sa page (ex. choix de la pièce). L'équipement concerné est réparé automatiquement s'il n'a pas déjà été recréé

## 19-12-2026 (2) - beta
- Nouvelle icône
- En ligne : une porte sur batterie qui dort entre deux contacts avec le cloud n'est plus affichée hors ligne. Elle passe hors ligne après deux synchronisations manquées (environ 12 h). Nouvelle commande Connecté au cloud (masquée)
- Etat porte masqué par défaut (Porte ouverte suffit à l'affichage, le détail reste disponible pour les scénarios)
- Signal wifi n'est plus historisé
- Actions de maintenance (calibration, réinitialisation, recherche de mise à jour...) masquées par défaut
- Choisir heure ouverture / fermeture : le titre est marqué « Non utilisé »
- Ces réglages sont appliqués aux commandes déjà créées lors de la mise à jour

## 19-12-2026 - beta
- Première version beta du plugin Omlet
- Connexion au cloud Omlet avec une clé API de la Developer Console, ou en se connectant une fois avec son compte Omlet (le mot de passe n'est pas enregistré)
- Découverte automatique des équipements du compte au démarrage du démon, et bouton Découverte
- Equipements créés activés et visibles, avec leur type et leur couleur repris de l'API
- Porte automatique (Smart Autodoor) : état, ouverture/fermeture, défaut, luminosité, dernières ouverture et fermeture, modes et horaires (modifiables)
- Lumière du poulailler : état, allumer/éteindre, mode
- Mangeoire : premières commandes d'après l'API (pas encore testées sur un vrai équipement)
- Batterie ou secteur : niveau de batterie, alimentation, et pas d'alerte batterie quand l'équipement est sur secteur
- Commande En ligne pour chaque équipement
- Relevé du cloud toutes les 60 secondes par défaut (réglable, 30 secondes minimum), suivi rapproché juste après une action
- Webhooks Omlet (optionnels) pour une mise à jour immédiate des commandes
