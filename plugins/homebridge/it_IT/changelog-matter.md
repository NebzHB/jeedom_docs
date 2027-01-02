---
layout: default
lang: it_IT
title: Plugin Homebridge - Changelog Matter
description: Changelog della parte Matter del plugin Homebridge
---

Changelog Matter
================

In beta
----------

**Novità: Matter**

- I vostri dispositivi Jeedom si comandano ora anche da **Google Home**, **Amazon Alexa**, **Samsung SmartThings** e da qualsiasi app compatibile con **Matter**, oltre a HomeKit. Niente da riconfigurare: sono gli stessi dispositivi, gli stessi tipi generici e le stesse impostazioni. Tutto è spiegato nella documentazione (capitolo *Aggiungere Jeedom a Matter*).
- HomeKit non cambia. Nell'app Casa, mantenete il bridge HomeKit e non aggiungete anche il bridge Matter: ogni dispositivo vi sarebbe doppio.
- Matter richiede IPv6 sulla rete locale e un hub compatibile (HomePod, Apple TV, Google Nest, Echo, hub SmartThings…).

**Dispositivi disponibili in Matter:**

- **Luci**: accensione, dimmer, temperatura del colore e colore.
- **Prese, interruttori e scenari.**
- **Tapparelle**: posizione, arresto e inclinazione delle lamelle. Le tapparelle senza stato hanno un pulsante per azione.
- **Serrature**: bloccare e sbloccare.
- **Termostati**: il setpoint e le modalità Riscaldamento, Raffreddamento e Spento. I termostati HC hanno in più i loro due setpoint e la modalità Auto.
- **Ventilatori**: accensione, spegnimento e velocità.
- **Garage, cancelli e finestre motorizzate**: aprire e chiudere.
- **Rubinetti, irrigazione e valvole**: aprire e chiudere, con la durata.
- **Sensori**: temperatura, umidità, luminosità, porta e finestra, movimento, presenza, fumo, CO, perdita d'acqua, qualità dell'aria, CO2, PM2.5, temperatura e umidità del meteo.
- **Interruttori programmabili e campanelli**: pressioni singola, doppia e lunga, utilizzabili nelle automazioni. Un telecomando è un solo accessorio con tutti i suoi pulsanti.
- **Pulsanti e modalità**: sotto forma di prese.
- **Altoparlanti**: volume e muto.
- **Potenza, consumo e produzione elettrica**, su tutti i dispositivi. La produzione esiste solo in Matter.
- **Batteria**: livello e carica, su ogni accessorio del dispositivo.
- Ogni app mostra i tipi che conosce: per esempio, Casa non mostra ancora i garage, le valvole né gli altoparlanti in Matter. Una tabella nella documentazione fa il punto.

**Pagina di configurazione del plugin:**

- Nuovo blocco **Matter** accanto a HomeKit: codice QR, codice di accoppiamento manuale ed elenco delle app che hanno aggiunto il bridge. Una volta aggiunto il bridge, ricorda come aggiungere un'altra app.
- Il banner di stato verifica ciò di cui Matter ha bisogno: IPv6, rete del container Docker, hub raggiungibili, ora del sistema e avvio del bridge. Indica cosa fare, con un comando da copiare quando IPv6 è stato disattivato all'installazione.
- Nuovo pulsante *Riparare Matter* in *Assistenza tecnica*: ricrea il bridge Matter senza toccare HomeKit. *Riparare* li ricrea entrambi.
- Nuova opzione *Visualizza i log interni di Matter*, deselezionata per impostazione predefinita per mantenere un log leggibile.
- Identificare un accessorio da un'app Matter mostra il suo nome nella pagina di configurazione, come per HomeKit.

**Da sapere:**

- Homebridge non è certificato Matter: le app mostrano un avviso quando si aggiunge il bridge, è normale.
- **Google Home** richiede inoltre di dichiarare il bridge in un progetto a vostro nome presso Google, una volta sola: la procedura è nella documentazione.
- Il codice QR del plugin serve per la prima app. Per le successive, condividete il bridge dalla prima.
- Se aggiungete una potenza, un consumo o una batteria a un dispositivo già in Matter, bisogna deselezionarlo e riselezionarlo perché appaia (il log lo indica).

Cronologia dello sviluppo
===========================

Dettaglio per data, per memoria. I numeri sono quelli delle PR (**HJ**: homebridge-jeedom, **PL**: plugin Jeedom).

25-12-2026
----------

- Tapparelle: posizione, arresto, inclinazione (HJ #377).
- Serrature (HJ #379).
- Ventilatori (HJ #380).
- Garage, cancelli e finestre motorizzate (HJ #381).
- Rubinetti, irrigazione e valvole (HJ #382).
- Monossido di carbonio. I rilevatori di fumo indicano anche perché suona l'allarme (HJ #383).
- Qualità dell'aria, CO2 e PM2.5 (HJ #384).
- Interruttori programmabili e campanelli (HJ #386).
- Pulsanti e tapparelle senza stato (HJ #387).
- Modalità (HJ #388).
- Potenza, consumo e produzione su tutti i dispositivi, e non più solo sulle prese (HJ #389).
- Termostati HC (HJ #390).
- Termostati con un solo setpoint (HJ #394).
- Temperatura e umidità del meteo (HJ #391).
- Altoparlanti (HJ #392).
- Banner di stato: controllo della rete Docker e degli hub in IPv6, comando da copiare per riattivare IPv6 (PL #400).
- Blocco Matter: promemoria, una volta aggiunto il bridge, che le app successive si aggiungono dalla prima (PL #403).

20-12-2026
----------

- Identificare un accessorio non provoca più due notifiche quando l'identificazione si ferma prima (HJ #375).

15-12-2026
----------

- DebugInfo: i codici di accoppiamento Matter sono in una sezione a parte, mai copiata per il forum (PL #338, #341).

14-12-2026
----------

- Elenco delle app che hanno aggiunto il bridge, con il loro nome (PL #331, #333).

13-12-2026
----------

- Pagina di configurazione: blocco Matter accanto a HomeKit, con il codice di accoppiamento manuale e lo stato di accoppiamento aggiornato da solo (PL #297, #299, #301, #307).
- Banner di stato: controllo di IPv6, dell'ora del sistema e dell'avvio del bridge Matter (PL #318).
- Pulsanti di risoluzione dei problemi: la conferma spiega cosa succede al bridge Matter (PL #309).
- Cambiare il nome del bridge chiede una conferma se è già accoppiato in Matter (PL #318).

08-12-2026
----------

- Corretti errori all'avvio con i nomi lunghi che contengono accenti (HJ #364).

29-11-2026
----------

- Compatibilità con Homebridge 2.5.1: il comando «commuta» (Google, Alexa, SmartThings…) arriva correttamente a Jeedom, e anche un dimmer tenuto premuto (HJ #360).
- Una misura aggiunta dopo la creazione di un accessorio non riempie più il log di errori: un solo messaggio spiega come ottenerla (HJ #361).

03-11-2026
----------

- Dopo un riavvio del demone, gli accessori riprendono lo stato attuale di Jeedom invece di quello dell'avvio precedente (HJ #344).

01-11-2026
----------

- Passaggio a Homebridge 2.5.0, necessario per i colori e i termostati (PL #272, HJ #343).

30-10-2026
----------

- Luci: accensione, dimmer, temperatura del colore e colore (HJ #329, #330, #331).
- Luci: viene mostrato il colore giusto quando una lampadina restituisce sia il colore sia la temperatura del colore (HJ #332, #333).
- Prese: commutare non invia più due comandi (HJ #328).
- Identificare un accessorio scrive il suo nome nel log e lo mostra nella pagina di configurazione (HJ #337, #338, PL #267).
- Opzione per mostrare o no i log interni di Matter (PL #265).

22-10-2026
----------

- Codice di accoppiamento mostrato passando il mouse sul codice QR Matter (PL #249).

21-10-2026
----------

- Batteria: livello, avviso di livello basso e carica (HJ #309).
- Produzione elettrica (HJ #316).
- Multiprese: potenza e consumo associati alla presa giusta (PL #247).
- Un dispositivo rimosso, disattivato o deselezionato scompare anche da Matter (HJ #312, #314).
- Luminosità: i valori molto bassi o molto alti sono accettati (HJ #310).

Inizio ottobre 2026
----------

- 05-10: codice QR Matter e pulsante *Riparare Matter* nella pagina di configurazione del plugin.
- 02-10: sensori di temperatura, umidità, luminosità, porta e finestra, movimento, presenza, fumo e perdita d'acqua.
- 01-10: scenari.

30-09-2026
----------

- Prima versione: prese e interruttori (HJ #303).
