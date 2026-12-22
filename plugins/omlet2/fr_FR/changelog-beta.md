---
layout: default
lang: fr_FR
title: Plugin Omlet2 - Changelog (beta)
description: Changelog de la version beta du plugin Omlet2
---
Si rien n'est indiqué, il s'agit probablement d'une petite mise à jour d'orthographe, de librairie ou pour la compatibilité Jeedom V4

# Changelog

## Beta
- Types génériques de Ouvrir porte et Fermer porte corrigés (GB_OPEN et GB_CLOSE, « Portail ou garage bouton d'ouverture / de fermeture »). Les commandes existantes sont corrigées à la mise à jour, sauf si un autre type générique a été choisi
- Périodicité modifiée : appliquée tout de suite en tenant compte des webhooks (planning des équipements sur piles conservé). Webhooks décochés ou jeton renouvelé : retour immédiat au relevé normal, sans attendre 24 h
- Plus de démon ni de dépendances (NodeJS) : le relevé passe par une tâche planifiée du plugin (omlet2::pull, chaque minute, qui ne contacte le cloud que lorsqu'un relevé est dû), les webhooks et les commandes sont traités directement par Jeedom. Mêmes périodicités et même protection contre le blocage de l'adresse IP. Debian 11 de nouveau accepté. A la mise à jour, l'ancien démon est arrêté et supprimé automatiquement ; équipements, commandes, clé et webhook ne changent pas
- Suivi après une action : relecture 1, 2 et 3 minutes après (au lieu de 15, 45 et 90 secondes)
- Page Santé : état du cloud Omlet et heure du prochain relevé
- Première version beta du plugin Omlet2 (identifiant `omlet2`).
- Connexion au cloud Omlet avec une clé API de la Developer Console, ou en se connectant une fois avec son compte Omlet (pays du compte en liste déroulante, le mot de passe n'est pas enregistré)
- Découverte automatique des équipements du compte, et bouton Découverte (recrée aussi un équipement supprimé)
- Equipements créés activés et visibles, avec leur type et leur couleur repris de l'API
- Icônes de la liste des équipements selon le modèle : porte rotative ou à glissière, verte ou grise, et mangeoire
- Fiche équipement : type de porte (rotative ou à glissière), numéro de série et identifiant floutés
- Widget dashboard et mobile pour la porte et la mangeoire
- Porte automatique (Smart Autodoor) : Porte ouverte, Ouvrir porte, Fermer porte, Arrêter porte, défaut, luminosité, dernières ouverture et fermeture, modes et horaires (modifiables)
- Lumière du poulailler : état, allumer/éteindre, mode
- Mangeoire : premières commandes d'après l'API (pas encore testées sur un vrai équipement)
- Commande Vérification des commandes (minutes, masquée) : mode d'alimentation de l'application Omlet (10 en Notifications et contrôle, 1440 en Notifications uniquement)
- Alimentation (Batterie ou Secteur) et niveau de batterie, sans alerte batterie quand l'équipement est sur secteur
- Commande En ligne pour chaque équipement : une porte sur batterie qui dort entre deux contacts avec le cloud reste en ligne, elle passe hors ligne après deux synchronisations manquées (environ 12 h). Commande Connecté au cloud (masquée) pour l'état brut
- Masquées par défaut : Etat porte (le détail reste disponible pour les scénarios) et les actions de maintenance (calibration, réinitialisation, recherche de mise à jour...). Signal wifi n'est pas historisé. Le titre de Choisir heure ouverture / fermeture est marqué « Non utilisé »
- Relevé du cloud toutes les 300 secondes (minimum et valeur par défaut, en dessous le cloud Omlet bloque l'adresse IP de Jeedom), avec un suivi rapproché juste après une action
- Webhooks Omlet (optionnels) pour une mise à jour immédiate des commandes : le jeton va dans le champ Token chez Omlet (pas dans l'URL), boutons Copier utilisables aussi en HTTP, appels reçus visibles dans le log. Avec les webhooks, relevé de secours choisi par équipement : périodicité configurée sur secteur ; sur piles, 30 minutes en « Notifications et contrôle », et en « Notifications uniquement » 15 minutes après chaque ouverture et fermeture prévues, peu après le réveil quotidien et au plus tard toutes les 6 heures. Le plus proche l'emporte
- Cloud injoignable : essais espacés jusqu'à toutes les 3 heures, y compris après un redémarrage de Jeedom
- Nombre d'appels au cloud sur la dernière heure dans le log
