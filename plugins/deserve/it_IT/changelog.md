---
layout: default
lang: it_IT
title: Plugin Mérite - Cronologia delle modifiche
description: Registro delle modifiche del plugin Mérite (deserve)
---
Se non è specificato nulla, probabilmente si tratta di un piccolo aggiornamento ortografico o per la compatibilità con Jeedom V4.x

# Registro delle modifiche

## 28-12-2026
- Aggiunto un cron di incremento o decremento con condizione.

## Stato iniziale
- Esecuzione delle azioni di merito (obiettivo raggiunto) e di demerito (obiettivo perso), in ordine, con una condizione facoltativa per evento
- Salvataggio degli eventi e riprogettazione del layout delle apparecchiature
- Opzione «Reset» per dispositivo, senza eseguire le azioni di demerito
- *È meritevole* viene ricalcolato quando l'obiettivo cambia
- Selettore di parole chiave dello scenario per le azioni (messaggio, variabile, scenario…)
- Nuovi comandi «Percentuale dell'obiettivo» e «Mancante»
- Livelli configurabili in percentuale dell'obiettivo
- Punti regolari: aggiunta o rimozione di punti secondo un cron, con una condizione facoltativa
- Riorganizzazione del codice e versione minima di Jeedom 4.3
