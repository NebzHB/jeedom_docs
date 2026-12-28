---
layout: default
lang: it_IT
title: Plugin aTVRemote (beta)
description: Documentazione della versione beta del plugin aTVRemote
---

Questo plugin consente di monitorare e controllare da Jeedom le vostre **Apple TV** e i vostri **HomePod**: cosa è in riproduzione (titolo, artista, copertina, avanzamento), riproduzione / pausa / precedente / successivo, volume, riproduzione casuale, ripetizione, **web radio** sugli HomePod e, per l’Apple TV, il telecomando, la modalità standby e l’avvio delle applicazioni.

Si basa sulla libreria [pyatv](https://pyatv.dev/) (protocolli AirPlay e Companion).

Dispositivi supportati
========================

| Dispositivi | Modelli |
|---|---|
| Apple TV | Apple TV 3 (funzionalità limitate), Apple TV HD, Apple TV 4K (dalla 1ª alla 4ª generazione, compresa quella del 2026) |
| HomePod | HomePod (1ª e 2ª generazione), HomePod mini, HomePod mini 2 (tutti i colori) |

I modelli troppo recenti per pyatv (che in tal caso fornisce solo l'ID Apple, ad esempio `AppleTV18,1`) vengono comunque riconosciuti.

Prerequisiti
=========

- **Jeedom 4.4** o versione successiva e **Debian 12** o versione successiva.
- Non supportati: Debian 11 e versioni precedenti, Docker, Jeedom Mini+, Raspberry Pi 1 e 2, Raspberry Zero (armv6), sistemi a 32 bit (i386).
- Il dispositivo deve trovarsi **sulla stessa rete di Jeedom** (senza routing: viene rilevato tramite Bonjour / mDNS).
- Si consiglia di utilizzare un **indirizzo IP fisso** per Apple TV e HomePod (riservazione DHCP). Se l'indirizzo cambia, il plugin lo rileva automaticamente e si riconnette al nuovo indirizzo.
- Un dispositivo spento o che si riavvia (aggiornamento...) viene ricollegato automaticamente non appena torna in rete, senza dover riavviare il demone.
- Un dispositivo supportato (Apple TV 3 e versioni successive, HomePod) rilevato sulla rete ma non ancora aggiunto viene segnalato una volta nel centro messaggi: aggiungilo utilizzando la funzione di ricerca dispositivi del plugin.
- Su Apple TV: **Impostazioni > AirPlay e HomeKit > AirPlay: Sì**, e **Consenti accesso: «Tutti» o «Chiunque sulla stessa rete»**.

Cosa non è possibile fare
-------------------------

- Il pulsante «Micro» (Siri) del telecomando.
- Su Apple TV 3: modalità standby, pressione prolungata dei pulsanti, come verificare se è in standby. Le informazioni di riproduzione vengono riproposte solo se la riproduzione è stata avviata da Jeedom (altrimenti interrogarla la farebbe uscire dalla modalità standby). Suggerimento: attivate la modalità standby automatica.
- La casualità e la ripetizione sono utilizzabili solo se la fonte le accetta (vedere la sezione «Casualità e ripetizione»).

Configurazione del plugin
=======================

Dopo l'installazione, attiva il plugin e poi avvia le **dipendenze**. Jeedom le riavvia automaticamente se ne manca una; riavviale anche dopo un aggiornamento quando il changelog lo indica (ad esempio, una nuova versione di pyatv).

Demon
-----

Il plugin utilizza un demone Python, che mantiene una connessione con ciascun dispositivo:
- lo stato (riproduzione, volume, modalità standby, funzioni disponibili) viene ricevuto **in tempo reale**, senza che Jeedom debba interrogare i dispositivi;
- la **copertina** viene recuperata non appena cambia il brano. Se il dispositivo non la fornisce, viene cercata altrove: su Spotify per un brano Spotify, su Apple per un brano Apple Music trasmesso tramite AirPlay dall'app Musica di un iPhone, iPad o Mac. Un file personale trasmesso tramite AirPlay mantiene l'immagine predefinita;
- ogni comando restituisce il proprio **risultato effettivo** (vedere la sezione «Notifiche»);
- risorse minime: un unico processo, circa 72 MB per dispositivo e qualche MB in più per ogni dispositivo aggiuntivo (circa 100 MB per 13 dispositivi), e meno dello 0,5% della potenza del processore. Funziona con una priorità leggermente ridotta: dà la precedenza a Jeedom, pur rimanendo reattivo anche quando il sistema è sotto carico.

Il suo log è **aTVremote_daemon**. All'avvio, mostra la data del file e la versione di pyatv, quindi «Connessione riuscita!» per ogni dispositivo.

Personalizzazione del widget
--------------------------

**Modalità di scorrimento dei campi Titolo, Artista e Album**: *Alternato* (il testo si sposta avanti e indietro) o *Scorrimento* (il testo scorre in loop) quando è troppo lungo per il widget. Funziona anche su Safari (iPhone, iPad, Mac).

**Paese dello store Apple Music**: paese dello store aperto tramite il link Apple Music presente nei widget (Francia per impostazione predefinita).

Radio
------

È possibile creare il proprio elenco di stazioni radio, disponibili nel comando **Radio** e nel pannello **Radio** dei widget HomePod, selezionandole dalla directory libera [Radio Browser](https://www.radio-browser.info/):

- **Le mie radio**: le tue radio, nell'ordine in cui vengono visualizzate. Modifica l'ordine trascinando una radio (maniglia a sinistra) o utilizzando le frecce, ed eliminane una con la croce. L'elenco viene **salvato immediatamente**, senza bisogno di premere il pulsante Salva.
- **Aggiungi stazioni radio**: scegli un paese (il tuo viene proposto per primo, seguito dai paesi francofoni, ispanofoni, anglofoni, germanofoni, italofoni, lusofoni e tutti gli altri, oppure «Tutti i paesi») e digita il nome di una stazione radio se necessario. Vengono proposte tutte le stazioni radio del paese, a partire da quelle più ascoltate: il resto si carica scorrendo l’elenco. La ricerca non tiene conto né delle maiuscole, né degli accenti, né degli spazi o dei trattini («franceinter», «France-Inter» o «FRANCE INTER» restituiscono France Inter); la ricerca viene effettuata prima nel nome, poi nel genere e nella regione della radio («rock», «bruxelles»). Una radio disponibile in un formato leggibile non mostra i suoi altri flussi in AAC. Una radio in un formato che il plugin non legge (AAC…) appare disattivata.
- **+** aggiunge la radio dopo averla **testata senza riprodurla**: Jeedom legge alcuni secondi del flusso e verifica che risponda, che si tratti effettivamente di **MP3, OGG o FLAC** (alcune radio indicate come MP3 nella directory trasmettono in realtà AAC) e che i dati arrivino. Il test dura da 2 a 4 secondi. Se fallisce, viene visualizzato il motivo (flusso in AAC, errore, pagina web al posto di un flusso, flusso bloccato…) e il pulsante diventa **Aggiungi comunque**.

Ogni notte, il plugin rilegge dalla directory l'indirizzo, il nome e il logo delle vostre stazioni radio (una stazione che cambia indirizzo continua a funzionare). Una stazione radio che non è più presente nella directory, o segnalata come fuori servizio, conserva le proprie informazioni.

Aggiunta di dispositivi
=====================

Avvia un **rilevamento** dalla pagina del plugin (Plugin > Multimedia > aTV Remote). Ogni dispositivo rilevato viene aggiunto **disattivato e invisibile**: aprilo, attivalo, rendilo visibile, assegnalo a una stanza e salva. Un'Apple TV viene attivata e resa visibile automaticamente una volta completato l'accoppiamento (vedi sotto). Un nuovo rilevamento aggiorna i dati dei dispositivi esistenti (IP, modello, versione del sistema operativo).

Gli HomePod sono denominati «… (AirPlay)».

Scheda "Attrezzature"
-----------------

- **Nome**, **Oggetto padre**, **Attiva**, **Visibile**: come per qualsiasi dispositivo Jeedom.
- **Dispositivo, Versione, Sistema operativo, Versione del sistema operativo**: rilevati automaticamente.
- **IP**, **MAC**: indirizzo del dispositivo (in sola lettura).
- **Colore** (HomePod di prima generazione, HomePod mini e mini 2): colore dell'HomePod visualizzato sul widget. HomePod: nero, bianco; HomePod mini: nero, bianco, rosso, giallo, blu; HomePod mini 2: nero, bianco, verde, rosa, blu.
- **Volume + / Volume -** (Apple TV): comandi Jeedom da utilizzare per regolare il volume della TV (tramite un dispositivo a infrarossi, Harmony…), quando l'Apple TV non è in grado di farlo autonomamente.
- **Accoppiamento** (Apple TV): vedi sotto.

**HomePod collegati a un'Apple TV**: non è necessario effettuare alcuna configurazione in Jeedom, il plugin li riconosce automaticamente e monitora in tempo reale le modifiche apportate nell'app Casa.

- **Home Cinema** (Apple TV 4K di quarta generazione): gli HomePod configurati in modalità Home Cinema dall'Apple TV.
- **Uscita audio predefinita**: gli HomePod (o la coppia stereo) selezionati come altoparlanti predefiniti su un'Apple TV senza Home Cinema. Vengono riconosciuti quando l'Apple TV entra in modalità standby (un singolo invio AirPlay dall'Apple TV non li associa, quindi).

In entrambi i casi, i relativi widget vengono nascosti (quello dell'Apple TV li sostituisce), assumono il volume dell'Apple TV e visualizzano la dicitura «Riproduzione tramite» quando riproducono l'audio. Se rimossi dall'Apple TV nell'app Casa, oppure se l'Apple TV viene eliminata da Jeedom, tornano ad essere visibili come prima.

Su un HomePod del sistema Home Cinema, la casella **Visibile** è bloccata:

![Case Visible bloccato su un HomePod dell'impianto home cinema](../images/homepod-home-cinema-visible.png)

Accoppiamento delle Apple TV
======================

Le Apple TV richiedono un accoppiamento, da effettuare una sola volta, per autorizzare Jeedom:

- **AirPlay**: telecomando, riproduzione, stato, copertina;
- **Companion** (Apple TV 4 e versioni successive): avvio delle app, accensione/spegnimento, tastiera.

Gli HomePod non richiedono l'accoppiamento.

La riga **Accoppiamento** del dispositivo indica lo stato complessivo: **Accoppiato** solo se tutti i protocolli richiesti da Apple TV sono accoppiati, altrimenti **Da accoppiare**, con i dettagli (ad esempio «AirPlay ✓ · Companion ✗»).

1. Accendete la TV e l'Apple TV (non in modalità standby) e rimanete davanti allo schermo.
2. Fare clic su **Accoppia**: la procedura guidata illustra i passaggi e elenca i protocolli da accoppiare.
3. Per ogni protocollo, l'Apple TV visualizza un **codice a 4 cifre**: inseriscilo in Jeedom (sul telefono si aprirà la tastiera numerica e il codice verrà convalidato alla quarta cifra).
4. Le chiavi vengono registrate e la connessione viene riavviata automaticamente, senza riavviare il demone. Se l'Apple TV fosse ancora disattivata (subito dopo il rilevamento), viene attivata e resa visibile.

![Assistente di accoppiamento, fase AirPlay](../images/appairage-airplay.png)
![Assistente di accoppiamento, fase Companion](../images/appairage-companion.png)

Se il codice non viene visualizzato: verificare che il televisore rilevi correttamente l'Apple TV e controllare le impostazioni AirPlay dell'Apple TV (vedere la sezione «Prerequisiti»). Il codice rimane valido per circa 3 minuti; il pulsante **Nuovo codice** ne richiede uno nuovo. Una volta completato l'accoppiamento, il pulsante diventa **Ripeti accoppiamento**.

**Disaccoppiare**: eliminate il dispositivo in Jeedom (le sue chiavi di accoppiamento verranno eliminate insieme ad esso), quindi su Apple TV, in **Impostazioni > Telecomandi e dispositivi > App Remote e dispositivi**, selezionate «Jeedom AirPlay» e poi **Dimentica questo dispositivo**, e fate lo stesso per «Jeedom Companion » («Jeedom» per un accoppiamento effettuato prima di questa versione).

Il widget HomePod
=================

![Widget HomePod in riproduzione](../images/homepod-widget.png)
![Pannello informativo del widget HomePod, con « Riproduzione tramite »](../images/homepod-info.png)

- **Copertina** del brano su uno sfondo sfocato. Rimane visibile quando la riproduzione si interrompe (la riproduzione riprende da questo brano).
- **Barra di avanzamento** sotto la copertina; al passaggio del mouse: posizione, durata, percentuale e tempo rimanente.
- **Indicatore** accanto alla custodia: equalizzatore durante la riproduzione, animazione di caricamento dopo i comandi "precedente"/"successivo" o quando il dispositivo si sta caricando (massimo 20 secondi) e indicazione quando il dispositivo è spento.
- **Precedente / Successivo** rimangono disattivati finché il brano non cambia.
- **Volume**: cursore circolare e pulsanti + / -.
- **Pannello Informazioni** (pulsante *i*, in basso a sinistra sulla copertina): pannello grande, titolo, artista e album (scorrimento se troppo lungo), avanzamento, un link **Apri in Apple Music** quando il brano proviene da Apple Music, oppure **Apri in Spotify** quando proviene da Spotify (nulla per una radio o un altro flusso AirPlay), e «Riproduzione tramite …» quando l’HomePod riceve l’audio da una Apple TV o da un altro HomePod. Si chiude con la croce o con Esc (i testi rimangono selezionabili per essere copiati).
- **Pannello Uscite** (pulsante in alto a sinistra della custodia): vedere «Uscite audio (multiroom)» di seguito.
- **Pannello Radio** (pulsante radio in alto a destra della tasca): vedi «Web radio» di seguito.
- Utilizzabile **tramite tastiera e con uno screen reader**; testi tradotti in inglese, tedesco, spagnolo, italiano e portoghese.
- Stesso widget sulla Dashboard e sul cellulare; sul touchscreen, i pulsanti non rimangono più «premuti».

Il widget Apple TV
==================

![Widget Apple TV in riproduzione](../images/atv-widget.png)
![Pannello App dell'Apple TV](../images/atv-apps.png)

- Altezza pari a **due widget HomePod** sovrapposti, in modo da allinearsi con essi sulla Dashboard.
- **Copertina** del brano su uno sfondo sfocato, con il **telecomando** sovrapposto (frecce al passaggio del mouse, selezione al centro). In basso a destra della copertina, l'**icona Apple** apre il brano in Apple Music (solo per i brani di Apple Music, non per film o serie TV), mentre l'**icona Spotify** lo apre in Spotify se si tratta di un brano di Spotify.
- Sotto la copertina: un **indicatore di avanzamento** che si sposta durante la riproduzione (al passaggio del cursore o al tocco: posizione, durata e tempo rimanente), seguito da titolo, artista e album (scorrimento se troppo lungo) e dal tipo di file multimediale.
- **Indicatore**: equalizzatore durante la riproduzione, animazione di caricamento dopo i comandi "precedente"/"successivo" o quando il dispositivo si sta caricando (massimo 20 secondi) e indicazione quando il demone è inattivo.
- Pulsanti Menu, Home, Riproduzione, Precedente/Successivo (disattivati fino al cambio di brano sul touchscreen), Canale +/-, Volume +/-.
- Quando l'Apple TV invia l'audio agli **HomePod** (uscita audio predefinita o AirPlay dal Centro di controllo o dall'app Musica), il volume è quello di questi HomePod: i pulsanti + e - aumentano o diminuiscono il volume di ogni HomePod nella stessa misura, il **Regolatore di volume** li porta tutti allo stesso livello e il volume visualizzato è la loro media. In modalità **Home Cinema** (Apple TV 4K di quarta generazione, configurata nell’app Casa), il volume dell’Apple TV corrisponde a quello dei suoi HomePod; se viene aggiunto un altro HomePod, l’Home Cinema lo considera come un altoparlante in più nel calcolo della media. Vedi anche l’impostazione **Home Cinema** dell’Apple TV.
- In alto a sinistra della copertina: pulsante del pannello **Uscite**, vedere «Uscite audio (multiroom)» di seguito.
- In alto: accendi/metti in standby, l'applicazione in esecuzione e il pulsante del pannello **App**: applicazione in esecuzione, elenco per avviare un'applicazione, pulsante **Aggiorna elenco** (è necessario l'accoppiamento con Companion). Il pannello scende nella parte superiore del widget (tutti i pulsanti rimangono visibili) e si chiude dopo l'avvio di un'app o premendo Esc.
- Utilizzabile **tramite tastiera** e con uno screen reader; testi tradotti.
- Su Apple TV 3: nessuna modalità standby, nessun canale, nessun avvio di app, nessun collegamento ad Apple Music e nessuna opzione di disattivazione casuale o ripetizione, ma un pulsante "Aggiorna".

Radio online
=========

Gli HomePod possono riprodurre una web radio trasmessa dal demone tramite AirPlay audio. Le radio non sono disponibili su Apple TV: se trasmessa a un'Apple TV che a sua volta la riproduce sugli HomePod, la radio viene messa in pausa (l'audio AirPlay trasmesso dall'Apple TV non viene riprodotto).

- **Pannello Radio** del widget HomePod (pulsante radio in alto a destra nella scheda): le tue stazioni radio, selezionate nelle impostazioni del plugin, nell'ordine che preferisci, con i rispettivi loghi e un campo di ricerca quando l'elenco è lungo. Basta un tocco per avviare la stazione radio. La stazione attualmente in riproduzione viene evidenziata, con un pulsante per interromperla. Il pannello si chiude con la croce o con il tasto Esc.
- Durante la riproduzione, il **logo della radio** diventa l'immagine di copertina del widget e il suo nome viene visualizzato sul widget proprio come sull'HomePod. Quando la radio si spegne, torna l'immagine di copertina precedente e il widget riprende la riproduzione dell'HomePod.
- La radio viene riprodotta **solo sull'HomePod a cui viene inviata**: né sugli altri HomePod di un gruppo multiroom, né sull'altro HomePod di una coppia stereo (gli HomePod non trasmettono questo audio agli altri altoparlanti). Durante la riproduzione della radio, il pannello **Uscite** è bloccato e i comandi relativi alle uscite non vengono accettati, per evitare che vengano visualizzati altoparlanti che sembrerebbero in riproduzione senza trasmettere nulla.
- Durante la riproduzione di una delle tue stazioni radio, i pulsanti **Avanti** e **Indietro** consentono di passare alla stazione successiva o precedente nell'elenco (dopo l'ultima, si torna alla prima), sia dal widget che da uno scenario.
- La radio riproduce **senza limiti di durata**. Si interrompe con **Pausa** o **Pulsante Stop**, il pulsante del pannello Radio, un'altra radio o quando il dispositivo riproduce qualcos'altro (AirPlay dall'iPhone, Siri…). **Riproduzione** invia quindi un semplice comando di riproduzione al dispositivo, che decide cosa riprodurre.
- In uno scenario: comando **Radio**, selezionando la stazione dall'elenco. È anche possibile specificare il **nome** di una stazione.
- Un indirizzo di streaming che non è presente nell'elenco viene avviato con il **Comando personalizzato**: `stream_file=https://icecast.radiofrance.fr/franceinter-midfi.mp3`. Se l'indirizzo corrisponde a una radio presente nell'elenco, viene visualizzato anche il relativo logo.

I loghi vengono scaricati una volta da Jeedom e visualizzati da Jeedom (senza ricorrere a siti di terze parti ad ogni visualizzazione). Una radio senza logo mostra l'icona di una radio.

Annunci con homepTalk
=======================

Con il plugin **homepTalk**, i suoi comandi sugli HomePod (comando **Parla**, suoni) passano automaticamente tramite aTVremote quando è installato e il suo demone è in esecuzione. Non c'è nulla da configurare.

- **Più veloci**: l'annuncio viene pubblicato da 1 a 3 secondi dopo l'azione.
- Durante la riproduzione dell'annuncio, il widget mostra **Annuncio** come tipo di contenuto multimediale, il testo dell'annuncio come titolo e l'**icona di homepTalk** come copertina.
- Dopo l'annuncio, il volume torna normale e **la riproduzione riprende**: musica, radio, audio trasmesso da una Apple TV, film dall'Home Cinema. Un HomePod che faceva parte di un gruppo multiroom viene reinserito nel gruppo.
- **Coppia stereo**: l'annuncio proviene dall'HomePod che funge da capofila della coppia. **Home Cinema**: l'annuncio proviene da un HomePod in primo piano e il suo volume viene applicato all'intero sistema Home Cinema per tutta la durata dell'annuncio; il film viene messo in pausa e poi riprende.
- **Più annunci consecutivi** vengono riprodotti uno dopo l'altro, e ciò che era in riproduzione prima del primo riprende dopo l'ultimo (un brano in pausa rimane in pausa).
- **Più Jeedom sugli stessi HomePod**: un annuncio interrotto da un altro Jeedom (o da un iPhone, un Mac…) viene riprodotto di nuovo dall'inizio non appena l'HomePod è libero, per un massimo di 30 secondi. Quando è un altro Jeedom a riprodurre, il suo nome appare nel widget: assegnare un nome diverso a ciascuno (**Impostazioni → Sistema → Configurazione**, «Nome del tuo Jeedom»).
- **Pausa** o **Pulsante Stop** interrompono l'annuncio.
- Annuncio relativo all'unico HomePod in grado di gestire un gruppo multiroom durante la riproduzione di Apple Music: la musica può passare a un altro brano.

Casualità e ripetizione
=======================

Sono utilizzabili solo se la sorgente li accetta. Ad esempio, Apple Music riprodotto direttamente su un HomePod non li accetta: l'HomePod risponde «ok» ma non cambia nulla. Il plugin ricontrolla le funzioni disponibili dopo ogni cambio di brano o di applicazione e **disattiva** i pulsanti quando non sono disponibili (rimangono cliccabili: un clic li ricontrolla).

Notifiche
=============

- Un comando non disponibile per la sorgente corrente (pulsante disattivato) visualizza una **notifica** sulla Dashboard, senza errori nel log; un vero e proprio errore (dispositivo che rifiuta, nessuna risposta, parametro non valido) è un errore del comando, visibile anche nel centro messaggi e nel log degli scenari.
- Se si invia un comando mentre il demone è **arrestato**, viene visualizzato il messaggio «demone aTVremote arrestato, comando non inviato».

Scheda Comandi
================

Non tutti i comandi sono visualizzati per impostazione predefinita: è possibile rinominarli, decidere se visualizzarli o meno e riorganizzarli.

Informazioni
-----

- **Stato**: stato visualizzato: Riproduzione in corso, In pausa, Interrotta, Caricamento in corso, Avanti/Indietro veloce, Inattivo, Nessun contenuto multimediale.
- **Riproduzione in corso**: valore binario, 1 se il dispositivo sta riproducendo.
- **Fuori modalità standby** (Apple TV 4 e versioni successive): valore binario, 1 se l'Apple TV è accesa.
- **Titolo**, **Artista**, **Album**, **Genere**, **Tipo di contenuto multimediale**: informazioni sul brano in riproduzione, se disponibili. **Tipo di contenuto multimediale** può essere «Musica», «Video», «TV» o «Annuncio».
- **Posizione**: posizione e durata, ad esempio `5s/03:50 (2%)`.
- **URL immagine di copertina**: percorso della copertina.
- **Ripetizione** / **Ripetizione umana**, **Casuale** / **Casuale umana**: stato delle modalità.
- **App attiva**: ID dell'applicazione in esecuzione (ad esempio `com.apple.Music`).
- **Info Volume**: volume da 0 a 100.
- **Hash** (nascosto): identificativo del brano.
- Nascoste, utilizzate dal widget e utilizzabili negli scenari:
  - **Riproduzione casuale disponibile**, **Riproduzione in loop disponibile** (HomePod, Apple TV 4 e versioni successive): 1 se la sorgente corrente le supporta;
  - **ID iTunes** (HomePod, Apple TV 4 e versioni successive): ID iTunes Store del brano (`-` per le altre fonti);
  - **Uscite audio** (HomePod, Apple TV 4 e altri): dispositivi che riproducono l'audio di questo dispositivo, separati da virgole, con il loro nome in Jeedom (ad esempio `Soggiorno TV, Soggiorno (Airplay), Soggiorno (2) (Airplay)`);
  - **Riproduzione tramite** (HomePod): nome dell'Apple TV o dell'HomePod che invia l'audio a questo HomePod, vuoto in caso contrario;
  - **Uscite audio (dettagli)** (HomePod, Apple TV 4 e altri): stato del pannello Uscite in formato JSON (dispositivo controllato, uscite disponibili, uscite attuali con il relativo volume).

Queste due informazioni vengono create al momento del salvataggio dell'apparecchio (l'aggiornamento del plugin lo fa per tutti). Il collegamento tra un'uscita audio e un apparecchio Jeedom avviene tramite l'identificativo di uscita del dispositivo, registrato al momento della connessione: un dispositivo non ancora connesso appare con il nome assegnato dall'Apple TV.

Uscite audio (multiroom)
-------------------------

Il pannello **Uscite** dei widget Apple TV (4 e versioni successive) e HomePod seleziona gli HomePod che riproducono l'audio del dispositivo, proprio come il selettore AirPlay dell'iPhone:

- una riga per il dispositivo stesso (**Televisore (HDMI)** per un'Apple TV, **Home Cinema** o **Uscita predefinita** per un'Apple TV con HomePod collegati, oppure il nome dell'HomePod), quindi una riga per ogni HomePod riconosciuto da Jeedom;
- la casella aggiunge o rimuove l'altoparlante dall'uscita, il cursore ne regola il volume quando è presente;
- un HomePod rimane sempre sulla propria uscita (la sua voce è sempre selezionata, si regola solo il volume); per un'Apple TV, l'ultima uscita non può essere rimossa;
- il pannello segue le modifiche apportate altrove (iPhone, telecomando, scenario);
- **coppia stereo** di HomePod: funziona come un unico altoparlante; entrambi gli HomePod vengono selezionati o deselezionati insieme, e l'aggiunta o la rimozione di uno di essi comporta l'aggiunta o la rimozione dell'intera coppia. Spesso una coppia rifiuta la prima aggiunta: il plugin riprova una volta. Il widget di un HomePod in coppia mostra una **catena** in basso a destra, con l’altro HomePod della coppia in un tooltip, ed entrambi i widget riproducono lo stesso brano. Una coppia creata o sciolta nell’app Casa viene visualizzata immediatamente;
- un HomePod che riceve l'audio da un altro dispositivo («Riproduzione tramite…») non può creare un proprio gruppo: il suo pannello visualizza e regola l'uscita di quel dispositivo (ad esempio «Apple TV test · Televisore (HDMI)» in cima), proprio come sull'iPhone. Lo stesso vale per i comandi relativi alle uscite.

![Pannello "Uscite" di una Apple TV: due HomePod selezionati con il volume regolato](../images/atv-sorties.png)
![Pannello "Uscite" di una Apple TV con Home Cinema: la riga "Home Cinema" è sempre selezionata](../images/atv-sorties-home-cinema.png)

Gli HomePod collegati a un'Apple TV (Home Cinema, uscita audio predefinita) non sono disponibili separatamente: formano la linea **Home Cinema** o **Uscita predefinita**, sempre selezionata. Inoltre, non possono essere rimossi tramite i comandi degli scenari. Sono riservati alla propria Apple TV: l’Home Cinema funziona solo come destinazione unica, i suoi HomePod non compaiono nei pannelli Uscite né nei comandi degli altri dispositivi. Un HomePod compare negli elenchi non appena il plugin si è connesso ad esso per la prima volta. Le stesse azioni sono disponibili nei comandi per gli scenari (vedere «Multiroom negli scenari» di seguito).

Azioni
-------

- **Aggiorna**: rilegge lo stato del dispositivo.
- **Pulsante Riproduci**, **Pulsante Pausa**, **Pulsante Stop**, **Pulsante Indietro**, **Pulsante Avanti**.
- **Pulsante Casuale ON/OFF**, **Pulsante Ripetizione Tutto/Brano/OFF**.
- **Pulsante Volume + / -**, **Regolatore del volume** (HomePod).
- Apple TV 4 e versioni successive:
  - **Pulsante On/Off**: uscita dalla modalità standby, attivazione della modalità standby;
  - **Pulsante Su / Giù / Sinistra / Destra / Selezione**, **Pulsante Menu**, **Pulsante Home**: telecomando;
  - **Pulsante Canale Su/Giù**;
  - **Aggiornamento "Elenco app"** e **"Avvia app"**: elenco delle applicazioni installate e avvio di una di esse (è necessario l'accoppiamento con l'app Companion).
- **Radio** (HomePod, nascosta): avvia una stazione radio dall'elenco, vedi «Radio web».
- Uscite audio (HomePod, Apple TV 4 e altri dispositivi), nascoste, per gli scenari:
  - **Aggiungi un'uscita** / **Rimuovi un'uscita**: selezionare l'HomePod dall'elenco;
  - **Definire le uscite**: nomi dei dispositivi separati da virgole (ad esempio `Soggiorno TV, Cucina (Airplay)`), compreso il nome del dispositivo stesso se deve continuare a riprodurre;
  - **Volume di un'uscita**: `apparecchio:volume` (ad esempio `Cucina (Airplay):30`).
- **Comando personalizzato** (nascosto): invia uno o più comandi Python grezzi, separati da `|` (ad esempio `features`, `set_volume=30|volume`, oppure `stream_file=<indirizzo di uno stream>` per una web radio).

Multiroom negli scenari
----------------------------

I comandi delle uscite sono nascosti nel widget ma disponibili negli scenari, come tutti i comandi nascosti. Vengono attivati sul dispositivo che invia l'audio (l'Apple TV o l'HomePod in riproduzione); se attivati su un HomePod che riceve l'audio da un altro dispositivo («Riproduzione tramite…»), agiscono sull'uscita di quel dispositivo, come nel pannello Uscite.

Un altoparlante viene identificato con il **nome del dispositivo** in Jeedom (senza l'oggetto: `Cucina (Airplay)`, non `[Cucina][Cucina (Airplay)]`, maiuscole indifferenti) o con il suo identificativo di dispositivo. Il nome stesso del dispositivo indica la sua uscita: la TV (HDMI) per un'Apple TV, il suo Home Cinema se ne possiede uno.

Esempi, con una Apple TV "Soggiorno TV" e HomePod "Cucina (AirPlay)", "Camera da letto (AirPlay)", "Ufficio (AirPlay)":

- **Trasmettere la musica anche in cucina**: azione `#[Soggiorno][Soggiorno TV][Aggiungi un'uscita]#`, selezionare `Cucina (Airplay)` dall'elenco.
- **Rimuoverlo**: azione `#[Soggiorno][Sala TV][Rimuovi un'uscita]#`, selezionare `Cucina (Airplay)`.
- **Impostare l'intero gruppo in una volta sola**: azione `#[Soggiorno][Soggiorno TV][Imposta uscite]#` con il messaggio `Soggiorno TV, Cucina (AirPlay), Camera da letto (AirPlay)` (la TV e due HomePod). Senza `Sala TV`, la TV smette di riprodurre e vengono riprodotti solo gli HomePod indicati: `Cucina (AirPlay), Camera da letto (AirPlay)`. Gli altoparlanti non presenti nell'elenco vengono rimossi, tranne quelli che rimangono sempre nell'uscita (l'HomePod in riproduzione, l'Home Cinema di una Apple TV).
- **Regolare il volume di un singolo altoparlante del gruppo**: azione `#[Soggiorno][Sala TV][Volume di un'uscita]#` con il messaggio `Cucina (Airplay):25`. Il **Regolatore di volume** dell'Apple TV, invece, imposta tutti i suoi altoparlanti allo stesso livello, mentre **Volume + / -** li alza o li abbassa tutti della stessa quantità.
- **Raggruppare due HomePod senza Apple TV**: la musica proviene dall'HomePod che sta riproducendo; eseguire l'azione `#[Ufficio][Ufficio (AirPlay)][Aggiungi un'uscita]#`, selezionare `Camera (AirPlay)`. L'HomePod che sta riproducendo rimane sempre nella propria uscita.

Per individuare la provenienza del suono, in una determinata situazione:

- `#[Soggiorno][TV][Uscite audio]# corrisponde a "/Cucina/"`: la cucina fa parte dell'uscita dell'Apple TV;
- `#[Cucina][Cucina (AirPlay)][Riproduzione tramite]# == "Soggiorno TV"`: l'HomePod in cucina riproduce l'audio dell'Apple TV (vuoto quando riproduce il proprio audio).

Queste due informazioni fungono anche da trigger: uno scenario avviato su **Uscite audio** reagisce alle modifiche apportate da Jeedom, dall'iPhone o dal telecomando.

In caso di problema, il comando si interrompe con un messaggio nello scenario: altoparlante sconosciuto (nome digitato in modo errato o HomePod mai collegato dal demone), HomePod dell'Home Cinema di una Apple TV (funziona solo con essa) o uscita che non può essere rimossa (lo stesso HomePod, l'Home Cinema).

Domande frequenti
===

**Il servizio non si avvia o non viene segnalato nulla.**
Riavvia i servizi, riavvia il demone in modalità debug e controlla il log **aTVremote_daemon**. La riga di avvio indica la data del file e la versione di pyatv, dopodiché ogni dispositivo dovrebbe visualizzare il messaggio «Connessione riuscita!».

**Le funzioni "Casuale" e "Ripeti" non hanno alcun effetto.**
La sorgente non li supporta (ad esempio Apple Music riprodotto direttamente su HomePod): i pulsanti sono disattivati. Vedi la sezione «Riproduzione casuale e ripetizione».

**La mia Apple TV di recente acquisto viene visualizzata con un sistema operativo sconosciuto o senza comandi.**
Esegui nuovamente il rilevamento dopo l'aggiornamento del plugin: i modelli troppo recenti per pyatv vengono ora riconosciuti.

**Una radio non è presente nell'elenco.**
Cercatela per nome in **Aggiungi radio**, nel suo paese (la ricerca riguarda tutte le radio) o con «Tutti i paesi». Se è disattivata o se il test indica AAC, trasmette solo in questo formato, che il plugin non supporta. Se conosci l’indirizzo di un flusso MP3, avviala con il **Comando personalizzato** (`stream_file=…`).

**La radio si spegne da sola.**
Un altro suono ha preso il posto sull'HomePod (AirPlay da un iPhone, Siri, Apple Music o un'Apple TV che utilizza questo HomePod come uscita audio e lo riproduce), oppure il flusso radio si è interrotto: il log **aTVremote_daemon** indica «Flusso interrotto» con la relativa motivazione.

**«Avvia app» non esegue alcuna operazione o visualizza un errore.**
Per l'avvio è necessario l'accoppiamento con Companion. Se l'app è stata **rimossa** (impostazione tvOS «Rimuovi app inutilizzate») o non è installata, Apple TV non la apre: il comando visualizza quindi un errore. Reinstallate l'app da Apple TV, quindi riprovate.
