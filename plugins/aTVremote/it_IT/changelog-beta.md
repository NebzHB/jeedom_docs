---
layout: default
lang: it_IT
title: Plugin aTVRemote - Cronologia delle modifiche (beta)
description: Registro delle modifiche della versione beta del plugin aTVRemote
---
Se non è specificato nulla, probabilmente si tratta di un piccolo aggiornamento ortografico o per la compatibilità con Jeedom V4.x

# Registro delle modifiche

## 22-12-2026 - beta
- Home Cinema di un'Apple TV: non viene più perso mentre l'Apple TV riceve musica in AirPlay da un iPhone o da un Mac. Prima, i suoi HomePod ricomparivano durante la riproduzione (widget, uscite audio, volume)

## 18-12-2026 - beta
- Annunci homepTalk: al termine di un annuncio, viene riprodotta nuovamente solo la musica (o il video) che era in riproduzione in precedenza. Un annuncio o un suono che era in riproduzione immediatamente prima (ad esempio inviato da un altro Jeedom o una notifica di pochi secondi) non fa ripartire la musica dell'HomePod
- Più dispositivi Jeedom collegati allo stesso HomePod: un annuncio interrotto dal suono proveniente da un altro dispositivo Jeedom (o da un iPhone, un Mac…) viene riprodotto dall’inizio non appena l’HomePod è libero, per un massimo di 30 secondi. Ciò che stava suonando prima dell’annuncio riprende una volta che l’altro è terminato, senza interromperlo. Una radio interrotta da un annuncio proveniente da un altro dispositivo Jeedom riprende quindi la riproduzione
- I suoni riprodotti dal plugin (annunci, radio) riportano il nome del Jeedom, ad esempio «Jeedom Casa vacanze»: questo viene visualizzato nel widget quando è un altro Jeedom a riprodurre il suono
- Annunci homepTalk in sequenza sullo stesso HomePod: si susseguono direttamente, la radio o la musica precedente riprende solo dopo l'ultimo annuncio (niente più frammenti di radio né attese tra un annuncio e l'altro)

## 16-12-2026 - beta
- Un dispositivo spento, scollegato o in fase di riavvio (aggiornamento di un HomePod o di una Apple TV…) non viene più considerato abbandonato se non viene rilevato immediatamente: il plugin si riconnette automaticamente non appena il dispositivo torna in rete. In precedenza, era necessario riavviare il demone

## 13-12-2026 - beta
- Notifiche homepTalk inviate in rapida successione: la seconda non riavvia più, al termine, un brano musicale che era stato messo in pausa
- Demonio: priorità leggermente meno ridotta sul dispositivo (nice 10 invece di 19), per garantire una buona reattività quando Jeedom è in esecuzione (comandi, notifiche)
- Traduzioni aggiornate (inglese, tedesco, spagnolo, italiano, portoghese)

## 08-12-2026 - beta
- Sicurezza: il demone ora accetta solo le richieste provenienti da Jeedom, sulla stessa macchina (127.0.0.1) e con la chiave API del plugin. In precedenza, qualsiasi dispositivo della rete poteva controllarlo (eseguire un comando su Apple TV e HomePod, un annuncio, un accoppiamento o spegnerlo)
- Se la chiave API del plugin viene rigenerata in Jeedom, riavviare il demone (un messaggio lo indica nel log)

## 06-12-2026 - beta
- Copertine: la musica trasmessa tramite AirPlay dall'app Musica di un iPhone, iPad o Mac ora mostra la copertina (l'HomePod non la visualizza: viene recuperata da Apple in base al brano), invece dell'immagine predefinita dopo circa venti secondi

## 02-12-2026 - beta
Radio online (HomePod):
- Configurazione del plugin: nuova sezione **Radio**, per creare **il proprio elenco di stazioni radio** cercarle nella directory libera Radio Browser, per paese (prima quelle francofone, poi per lingua, poi tutte le altre) e per nome, e ordinarle a proprio piacimento (trascina e rilascia). Ogni stazione radio viene **testata senza essere riprodotta** al momento dell’aggiunta: flusso che risponde, formato effettivo MP3, OGG o FLAC (non AAC), dati in arrivo. Indirizzi, nomi e loghi aggiornati ogni notte
- L'elenco automatico delle stazioni radio più ascoltate per paese presente nella versione beta precedente è stato sostituito: dopo l'aggiornamento l'elenco risulta vuoto e va compilato nelle impostazioni
- Nuovo comando **Radio** (elenco di opzioni) per gli scenari; accetta anche il nome di una stazione
- Widget HomePod: pulsante **Radio** in alto a destra della copertina (il pulsante *i* si sposta in basso a sinistra), con l'elenco delle stazioni radio e i relativi loghi, una funzione di ricerca, la stazione radio attualmente in riproduzione in primo piano e un pulsante per interromperne la riproduzione
- Durante l'ascolto di una stazione radio, il suo logo diventa l'immagine di copertina del widget
- Uno streaming avviato con `stream_file` (comando personalizzato o radio) non viene più interrotto dopo 10 secondi con il messaggio «nessuna risposta dal dispositivo»: continua a riprodursi fino a quando non viene premuto il **pulsante Stop**, non viene selezionata un'altra radio o non viene riprodotto un altro suono sul dispositivo
- È ora possibile cambiare stazione radio mentre ne sta trasmettendo un'altra (prima: «errore del dispositivo»)
- Il nome della radio viene visualizzato sul dispositivo e nel widget, al posto di «Streaming with pyatv»
- **Pausa** spegne la radio, come il tasto Stop (l'HomePod non ha un tasto Stop)
- Durante la riproduzione di una stazione radio, **Successiva** / **Precedente** consentono di passare alla stazione successiva / precedente nell'elenco
- Ricerca delle stazioni radio: una stazione radio disponibile in formato MP3 non mostra più gli altri feed in formato AAC; una stazione radio disponibile solo in formato AAC rimane visualizzata una volta, ma è disattivata
- Il pannello "Radio" dei widget mostra correttamente "Le mie radio" senza ricaricare la pagina
- Ricerca di stazioni radio tra tutte quelle del Paese, senza tenere conto di maiuscole, accenti, spazi o trattini, anche per genere o regione; il resto dell'elenco viene caricato scorrendo la pagina (non è presente il pulsante «Altre stazioni radio»)
- Radio solo su HomePod: il comando **Radio** e il pulsante **Radio** sono stati rimossi dall'Apple TV (quando si inviava un comando a un'Apple TV collegata a un HomePod, la radio veniva messa in pausa)
- La radio viene riprodotta solo sull'HomePod a cui viene inviata (né sul resto di un gruppo multiroom, né sull'altro HomePod di una coppia stereo): durante la riproduzione della radio, il pannello **Uscite** rimane bloccato e i comandi relativi alle uscite non vengono accettati
- Se un HomePod non accetta la prima connessione audio (coppia stereo, modalità standby), si riprova una volta
- Quando la radio si spegne, torna la copertina precedente (il logo rimaneva fino al brano successivo)
- Cambiare stazione radio mentre un'altra si avvia non provoca più il messaggio «Problema di comunicazione con il demone»
- L'animazione di riproduzione del widget rimane visibile finché la radio è in riproduzione, anche quando l'HomePod non segnala il proprio stato
- Il logo della radio viene visualizzato non appena l'HomePod inizia a riprodurla (prima: 5 secondi dopo)

Annunci su homepTalk:
- Con il plugin **homepTalk**, gli annunci sugli HomePod passano tramite aTVremote senza bisogno di alcuna configurazione: sono più veloci e la musica, la radio, l'audio dell'Apple TV o il film dell'Home Cinema riprendono subito dopo, allo stesso volume
- Durante un annuncio: tipo di media **Annuncio** e icona di homepTalk in copertina
- Con Edge-TTS, la voce di homepTalk viene riprodotta man mano che viene generata: l'annuncio inizia entro uno o due secondi, anche nel caso di testi lunghi
- Coppia stereo e Home Cinema: l'annuncio riguarda un solo HomePod (quello che fa da capofila alla coppia, oppure quello della coppia che funge da radio; un HomePod nella parte anteriore dell'impianto Home Cinema)
- Annuncio su più HomePod: un HomePod lento nel regolare il volume non ritarda più l'annuncio rispetto agli altri

Multiroom:
- **Coppie stereo** di HomePod: la coppia viene visualizzata come un'unica uscita; i due HomePod rimangono selezionati insieme nei pannelli **Uscite** (in precedenza: la casella veniva deselezionata) e, rimuovendone uno, si rimuove l'intera coppia
- Un altoparlante che si disconnette subito dopo essere stato aggiunto (fenomeno frequente con una coppia) viene aggiunto nuovamente una volta
- Widget HomePod: una **catena** in basso a destra indica un HomePod in configurazione stereo, con l'altro HomePod visualizzato in un fumetto
- Una coppia creata o eliminata nell'app Casa viene visualizzata immediatamente e i due widget di una coppia riproducono lo stesso brano
- L'**indirizzo IP** visualizzato sul dispositivo si aggiorna in base alle modifiche della rete e il plugin si riconnette immediatamente quando un dispositivo cambia indirizzo
- Nuova dipendenza: **riavviare le dipendenze** dopo l'aggiornamento (il demone non si avvia finché non sono complete)
- Un Apple TV o un HomePod supportato, rilevato sulla rete ma non ancora aggiunto, viene segnalato **una volta** nel centro messaggi («Nuovo dispositivo rilevato… Avvia una scansione nel plugin per aggiungerlo»). Nessuna aggiunta automatica

Home cinema:
- Gli HomePod del **Home Cinema** di una Apple TV vengono riconosciuti automaticamente e monitorati in tempo reale quando cambiano nell'app Casa. L'impostazione da selezionare nelle impostazioni dell'Apple TV è stata rimossa
- Gli HomePod, in quanto **uscita audio predefinita** di un'Apple TV senza sistema Home Cinema (Apple TV HD…), vengono gestiti come sistema Home Cinema (widget nascosti, volume dell'Apple TV, «Riproduzione tramite»), non appena l'Apple TV entra in modalità standby

Correzioni multiroom:
- Volume di una coppia stereo monitorato nel pannello Uscite e media di un'Apple TV collegata ad essa
- "Riproduzione tramite" un HomePod come uscita predefinita di una Apple TV: solo quando riproduce effettivamente l'audio
- Pannello "Uscite di una coppia di HomePod": l'altro HomePod della coppia rimane selezionato e non può essere rimosso singolarmente
- Apple TV con un'uscita predefinita: la riga «Uscita predefinita» e «Imposta uscite» non ripristina più l'audio della TV
- Pannelli Uscite e Radio aggiornati dopo un aggiornamento del plugin, senza ricaricare la pagina

Widget Apple TV:
- Titolo, poi artista, poi album, come sul widget HomePod; il genere musicale non viene più visualizzato
- Tipo di contenuto multimediale in francese: il comando **Type Media** ora assume i valori «Musique», «Vidéo» o «TV» (in precedenza: «Music», «Video», «TV»); **da adattare nei vostri scenari** che verificano questo valore

Velocità:
- Comandi inviati più rapidamente: la verifica che il demone sia in esecuzione, effettuata prima di ogni comando, è ora quasi istantanea

Buste:
- La copertina viene visualizzata anche quando arriva dopo il brano (Spotify o altra app trasmessa da un telefono tramite AirPlay)
- Spotify in riproduzione dal telefono: viene visualizzata la copertina del brano (prelevata da Spotify quando il dispositivo non la fornisce)
- Link **Apri su Spotify** nei widget per un brano di Spotify, al posto del link Apple Music
- Il link **Apri in Apple Music** apre lo store del Paese selezionato nelle impostazioni del plugin; l'impostazione predefinita è la Francia (in precedenza: sempre lo store americano)
- Pubblicità su Spotify: immagine predefinita immediata (prima: circa venti secondi di attesa)

Immagini:
- Pagina delle apparecchiature: gli HomePod di seconda generazione (HomePod 2 e HomePod mini 2) hanno un'immagine con un «2» (stesse immagini di homepTalk), mentre le Apple TV mostrano il modello sotto il logo (3, HD, 4K, 4K (Gen 2), 4K (Gen 3), 4K (Gen 4)). Gli HomePod 2 già aggiunti vengono riconosciuti all’aggiornamento del plugin
- Icona del plugin: un HomePod e un HomePod mini accanto all'Apple TV

Sezione Salute:
- Ordinamento e ricerca per colonna
- Modello leggibile con la versione del sistema («HomePod mini 2 (26.1)», «Apple TV 4K (3ª gen.) (26.1)»)
- ID dell'apparecchio al passaggio del mouse sul suo nome

Pagina delle apparecchiature:
- Pulsante **Community** per aprire una richiesta di assistenza sul forum

## 29-11-2026 - beta
Nuovo demone in Python, ora l'unico demone del plugin (riavviare le dipendenze dopo l'aggiornamento):
- Un unico programma che mantiene una connessione con ogni dispositivo: un consumo di memoria e di risorse del processore notevolmente inferiore. Misurazioni effettuate su un impianto composto da 13 dispositivi:

| | Nuovo demone | Vecchio demone | Guadagno |
|---|---|---|---|
| Processo | 1 | 29 | |
| Memoria | ≈ 103 MB | ≈ da 1,9 a 2 GB | ≈ 19 volte meno |
| Processore in lettura | 0,34 % | 2,40 % | ≈ 7 volte meno |
| Processore in standby | 0,36 % | 1,92 % | ≈ 5 volte meno |

- Dipendenze più leggere e più veloci da installare; i file del vecchio demone vengono eliminati al momento dell'aggiornamento e i relativi processi vengono arrestati
- Configurazione semplificata del plugin: non è più necessario scegliere il demone né utilizzare il pulsante di riparazione
- Apple TV 3: riproduzione in corso riprodotta dal demone, senza avviare ogni volta un nuovo programma
- Volume, modalità standby e funzioni disponibili ricevute in tempo reale: Jeedom non interroga più i dispositivi ogni minuto
- Cartella recuperata dal demone non appena cambia il brano, una per dispositivo
- Volume dell'HomePod regolabile anche quando non è in riproduzione
- Errori effettivi dei comandi: notifica se una funzione non è disponibile con la sorgente corrente (ad es. riproduzione casuale con Apple Music su HomePod), errore se il dispositivo rifiuta
- Rilevamento dei dispositivi da parte del demone
- Accoppiamento delle Apple TV da Jeedom con una guida passo passo (disponibile anche su dispositivi mobili, con tastierino numerico preimpostato); non è più necessario utilizzare SSH; un solo pulsante e uno stato globale «Accoppiata / Da accoppiare»; l'Apple TV viene attivata e resa visibile una volta accoppiata
- Rilevamento delle Apple TV troppo recenti per pyatv, tra cui la nuova Apple TV 4K (4ª generazione) del 2026 (sistema operativo sconosciuto e nessun comando creato in precedenza)
- Notifica quando si fa clic su un pulsante mentre il servizio è arrestato
- Apple TV: viene visualizzato un errore quando un'app non può essere avviata (app scaricata o non installata) invece di non fare nulla
- Le chiavi di accoppiamento vengono rimosse insieme all'apparecchiatura
- Su Apple TV, le appairage si chiamano «Jeedom AirPlay» e «Jeedom Companion» (anziché due «Jeedom»)
- Apple TV: le chiavi di accoppiamento vengono sempre caricate al momento della connessione (in precedenza, un'Apple TV non ancora rilevata o un'Apple TV HD potevano connettersi senza di esse, da cui il messaggio «app_list non supportata» e lo stato di standby sconosciuto), e l'elenco delle app viene inviato ad ogni connessione
- **Debian 12 o versione successiva**

Widget Apple TV, gli stessi miglioramenti del widget HomePod e altro ancora:
- Titolo, artista e album vengono visualizzati in formato CSS quando sono troppo lunghi (funziona anche su Safari)
- Animazione di caricamento dopo i pulsanti "Precedente" e "Successivo" o durante il caricamento del dispositivo, e indicazione quando il demone è inattivo
- La posizione avanza in tempo reale durante la riproduzione
- Le opzioni "Casuale" e "Ripeti" sono disattivate quando la sorgente non le supporta (2 nuove informazioni: "Casuale" disponibile / "Ripeti" disponibile anche su Apple TV 4 e versioni successive)
- Testi tradotti, widget utilizzabile tramite tastiera e con uno screen reader
- Widget alto quanto due widget HomePod; l'album viene visualizzato sotto il titolo; indicatore di avanzamento sotto la copertina (posizione e tempo rimanente al passaggio del mouse o al tocco, oltre che nella riga scorrevole)
- Pannello informativo rimosso (non mostrava altro che il widget): il pulsante «i» diventa l'icona Apple «Apri in Apple Music», visualizzata quando il brano proviene da Apple Music (nuova informazione sull'ID iTunes su Apple TV 4 e versioni successive)
- Pannello App rinnovato: scende dall'alto fino a posizionarsi sopra i pulsanti Menu / Home (tutti i pulsanti rimangono visibili), opaco, con l'applicazione attualmente in esecuzione, un elenco di avvio leggibile e un pulsante «Aggiorna elenco»
- Icone in formato SVG, nitide sugli schermi Retina

I tooltip dei widget di HomePod e Apple TV sono meno invadenti: non ci sono più tooltip sui pulsanti più evidenti; quelli che rimangono (modello, riproduzione casuale/ripetizione non disponibili, stato di riproduzione, posizione, Apple Music) sono quelli discreti del browser.
Multiroom:
- Nuove informazioni su **Uscite audio** (HomePod, Apple TV 4 e altri) e **Riproduzione tramite** (HomePod): quali dispositivi riproducono l'audio e da dove proviene il suono di un HomePod
- Widget HomePod: «Riproduzione tramite …» nel pannello Informazioni
- Apple TV che invia l'audio agli HomePod: i pulsanti + / - e il regolatore regolano il volume di questi HomePod (non separatamente, ma allo stesso livello), il volume visualizzato corrisponde alla loro media (prima, i pulsanti + / - non facevano nulla)
- Home Cinema (Apple TV 4K di quarta generazione): nuova impostazione **Home Cinema** su Apple TV, per attivare gli HomePod; questi rilevano il volume e visualizzano la dicitura «Riproduzione tramite» quando riproducono l'audio
- Volume all'avvio del servizio: su un Apple TV viene visualizzato erroneamente un valore superiore a 50, mentre sugli HomePod di un sistema Home Cinema non viene visualizzato alcun valore (0)
- Pannello **Uscite** nei widget Apple TV e HomePod: selezionare gli HomePod da cui riprodurre l'audio (casella di spunta) e regolare il volume di ciascuno; comandi **Aggiungi un'uscita**, **Rimuovi un'uscita**, **Imposta le uscite** e **Volume di un'uscita** per gli scenari
- Un HomePod che riceve l'audio da un altro dispositivo regola l'uscita di tale dispositivo dal proprio pannello Uscite; l'HomePod stesso e l'Home Cinema rimangono sempre nell'uscita; gli HomePod di un Home Cinema sono riservati alla propria Apple TV
- Impostazioni Home Cinema: salvate solo se sono selezionati tutti e 4 gli HomePod (o nessuno); i relativi widget sono nascosti e la casella "Visibile" rimane bloccata finché fanno parte del gruppo

Widget:
- Indicatore di avanzamento dell'HomePod: posizione al passaggio del mouse aggiornata in tempo reale
- Pannelli Info (HomePod) e App (Apple TV): nessun effetto di rimbalzo all'apertura; il pannello Info si chiude ora solo con la croce (testo selezionabile)
- Il cursore del mouse si posiziona solo sugli elementi cliccabili; non è più presente la barra di scorrimento nel pannello Info di Firefox
- I caratteri speciali (apostrofo...) vengono visualizzati correttamente nei titoli; il volume dell'Apple TV è centrato tra + e -

- Documentazione aggiornata

## 27-11-2026 - beta
Molto lavoro sui widget, soprattutto quello dell'HomePod:
- Dispositivi mobili: il widget per dispositivi mobili riprende quello della Dashboard (non visualizzava più nulla)
- Sfondo sfocato pulito su iPhone/iPad: niente più bordi nitidi durante il caricamento o il cambio di brano
- Dopo un aggiornamento, Safari non memorizza più nella cache lo stile dei widget
- Touchscreen: nessun pulsante disattivato che rimane "bloccato" dopo averlo premuto; i pulsanti "precedente" e "successivo" rimangono disattivati fino al cambio di brano
- Nuovo pannello Info (pulsante i): copertina sfocata sullo sfondo, titolo / artista / album su un'unica riga con scorrimento se troppo lungo (l'opzione di scorrimento ora funziona anche su Safari)
- Accanto alla copertina: animazione di caricamento dopo "precedente" / "successivo" o quando il dispositivo è in fase di caricamento (massimo 20 secondi) e indicazione quando il demone è arrestato
- Barra di avanzamento sotto la scheda e nel pannello Info (al passaggio del mouse: posizione, durata, percentuale e tempo rimanente)
- Icone in formato SVG, nitide sugli schermi Retina
- Testi del widget tradotti (inglese, tedesco, spagnolo, italiano, portoghese) e widget utilizzabile tramite tastiera e con uno screen reader
- Le opzioni "Riproduzione casuale" e "Ripetizione" appaiono in grigio quando la sorgente non le supporta (ad es. Apple Music riprodotto direttamente su HomePod), con 2 nuove informazioni: "Riproduzione casuale disponibile" / "Ripetizione disponibile"
- Collegamento «Apri in Apple Music» nel pannello Informazioni quando il brano proviene da Apple Music (nuova informazione ID iTunes)
- Tema nero predefinito se il tema configurato non esiste più
- Pulizia: rimossi i vecchi modelli per dispositivi mobili, le immagini e il codice inutilizzato
- Aggiornamento delle traduzioni e della dipendenza da Axios

## 11-11-2026
- rimozione delle immagini dai backup, notevole risparmio di spazio

## 30-10-2026
- Ci sono stati molti aggiornamenti dal 2024, ma quello di oggi consente di supportare i nuovi HomePod Mini 2 usciti oggi e gestisce persino i loro nuovi colori :)

## 05-11-2024
- Aggiornamento della libreria pyatv

## 06-10-2024
- Forzare la reinstallazione del venv per risolvere il problema chacha
- rimosso un avviso in PHP 8

## 12-09-2024
- Migrazione a NodeJS 20

## 10-09-2024 - beta
- Aggiornamento per consentire gli aggiornamenti in Debian > 12.0

## 29-08-2024 - beta
- Jeedom 4.4 Obbligatorio
- Debian 11 Obbligatorio

## 12-08-2024 - beta
- Traduzioni e aggiornamento delle traduzioni in inglese, tedesco, spagnolo, italiano e portoghese

## 03-07-2024 - beta
- esclusione di venv dal backup
- Aggiunta nel market l'informazione che Debian Buster (10) non è più supportato

## 05-04-2024 - beta
- Correzione per la versione 4.4 del widget

## 14-09-2023 - beta
- ATTENZIONE: AGGIORNAMENTO A NODEJS 18 previsto per il 30 settembre: non effettuare questo aggiornamento prima di tale data se si dispone di altri plugin NodeJS; è previsto che tutti i plugin vengano migrati il 30 settembre, ma se si esegue l'aggiornamento prima di tale data, si rischia che smettano di funzionare entro quella data!!!

## 02-06-2023 - beta
- Aggiunta dell'aggiornamento del wheel prima dell'installazione del plugin
- Omissioni nei changelog precedenti: nuova versione della libreria per il supporto del volume in tempo reale

## 03-02-2023 - beta
- Aggiunto il supporto per HomePod 2 :)

## 16-08-2022 - beta

- 321 aggiornamenti, troppi per elencarli tutti qui, è una versione beta, quindi...

## 08-07-2022 - beta
- Aggiornamento importante (sì, lo so, è passato un po' di tempo) :)
- Compatibile solo con Apple TV 4 e versioni successive (non ho più la versione 3, quindi non posso verificarlo e non è una priorità!)
- Compatibile solo con Jeedom 4.2 e versioni successive
- Compatibile solo con Debian Buster e versioni successive (10+)
- È NECESSARIO eliminare le vostre Apple TV esistenti e ricominciare da capo!
- È NECESSARIO reinstallare le dipendenze
- La modalità di funzionamento è cambiata: è necessario effettuare due accoppiamenti (uno solo se si tratta di Apple TV 3) dell'Apple TV tramite SSH (uno per AirPlay e l'altro per i comandi avanzati, ovvero lo spegnimento completo e non una combinazione di tasti, oltre alla possibilità di avviare determinate app in un secondo momento) (il comando da digitare è visibile nel dispositivo; copiatelo e incollatelo in SSH, dopodiché verrà visualizzato un codice sulla vostra Apple TV; digitatelo nel prompt dei comandi, quindi copiate la lunga stringa visualizzata dopo "You may now use these credentials:" e incollatela nel dispositivo, infine salvate.)
- **Non è necessario segnalarci se questo o quello funziona o meno. Sappiamo già tutto ciò che non funziona. Ma questa versione serve solo a garantirvi un minimo "indispensabile"**
- Su aTV4 e oltre: creazione dei comandi «Avvia app xxxxx» che consentono di avviare le app in questione su Apple TV (è necessario l'accoppiamento con l'app companion!)

## 01-06-2022 - beta
- utilizza Node.js 16

## 21-05-2020 - beta
Progetto completamente rivisitato!!
- Nuovo widget! (Grazie a @Wators)
- Demonio per il quasi tempo reale su aTV4+
- Pannello (Grazie a @Wators)
- Tante piccole novità qua e là e stabilizzazione dell'insieme (Grazie a @Wators)

Bug noti:
- La funzione Repeat presenta dei problemi: se è disattivata (OFF), la riproduzione si interrompe.
- Gli stati di ripetizione non corrispondono agli stati reali (sfasamento).

## 19-04-2020 - beta

- Rivisitata con @Wators


## 23-08-2018 - beta

- Inizializzazione

