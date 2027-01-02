---
layout: default
lang: it_IT
title: Plugin Homebridge
description: Documentazione del plugin Homebridge
---

>**Se volete integrare in Jeedom i dispositivi HomeKit in rete, questo non è il plugin giusto: in tal caso usate [#plugin-hkControl](https://nebzhb.github.io/jeedom_docs/plugins/hkControl/fr_FR/){:target="_blank" rel="noopener"}!!**

Presentazione di Homebridge
=======================

*Il plugin Homebridge* è un demone che permette di interagire con un sistema domotico tramite l'assistente vocale Siri su iOS. HomeKit è stato introdotto con iOS 8, ma è davvero operativo da iOS 10 grazie all'app Casa.

![homekit-logo](../images/homekit-logo.jpg)

Il plugin Homebridge di Jeedom permette quindi di esporre i dispositivi Jeedom, che saranno visti come accessori compatibili con il protocollo *HomeKit*.

Può anche esporli in *Matter*, lo standard comune ad Apple, Google, Amazon e Samsung: i vostri dispositivi Jeedom si comandano allora anche da **Google Home**, **Amazon Alexa**, **Samsung SmartThings** o qualsiasi altra app compatibile. Vedi [Aggiungere Jeedom a Matter](#aggiungere-jeedom-a-matter).

>Homebridge non è supportato ufficialmente da Apple. Apple può bloccare questo protocollo in qualsiasi momento.

Cosa si può fare con Homebridge?
---------------------------------

![schemaHomebrdige](https://market.jeedom.com/filestore/market/plugin/images/homebridge_screenshot1.png)

Homebridge si può usare con un'app compatibile con HomeKit (Casa o Eve) o con l'assistente vocale Siri.

Da iOS 10, l'app Casa (inclusa in iOS) permette di comandare i dispositivi compatibili con HomeKit. Esiste anche l'app Eve, che mostra molti più tipi generici e i grafici per alcuni di essi (se l'opzione è selezionata nella configurazione del plugin)

![cuisine-homekit](../images/cuisine-01.png) ![cuisine-homekit](../images/salon-01.png) ![cuisine-homekit](../images/salle-de-bain-01.png)

I dispositivi si possono ordinare per stanza. Si possono anche mettere degli accessori tra i preferiti nella pagina iniziale. Una pagina dedicata mostra lo stato di tutti gli accessori.

![piece-homekit](../images/piece-homekit.jpg) ![piece-homekit](../images/accueil-01.png) ![etat](../images/etat.png)

Sono supportati molti accessori.

![garage-homekit](../images/acchb.png)

Anche Siri può interagire: risponde alle domande ed esegue azioni.  

![siri-01](../images/siri-01.jpg) ![siri-02](../images/siri-02.jpg)

Il plugin supporta gli scenari. Si possono eseguire direttamente dall'app Casa di Apple.

HomeKit ha il vantaggio di essere utilizzabile anche fuori casa. Unica condizione: serve un hub domestico.
Apple TV e HomePod possono fare da hub domestico (l'iPad non più, dalla nuova architettura HomeKit di 16.2). Devono essere collegati allo stesso account iCloud.
>Per un funzionamento ottimale si consiglia di usare un'Apple TV o un HomePod come hub domestico. Essendo alimentati dalla rete elettrica, sono molto più affidabili.

>HomeKit è il nome ufficiale del protocollo sviluppato da Apple. Homebridge è il suo equivalente open source sviluppato da nfarina, che ha esteso il progetto HAP-NodeJS, il motore di Homebridge.

Installazione e attivazione del plugin Homebridge
==============================================

Il plugin Homebridge va installato dal Market di Jeedom.

![pluginHB](../images/pluginHB.png) ![pluginHB](../images/pluginHB2.png)

Una volta installato, basta attivare il plugin cliccando su "Attivare".

![activationHB](../images/activationHB.png)

Installazione delle dipendenze
----------------------------

Jeedom installa automaticamente le dipendenze entro 5 minuti. Se necessario, vengono reinstallate anche con un aggiornamento del plugin.

![installationDep](../images/installationDep.png)

*Il tempo di installazione delle dipendenze può variare in base all'hardware usato.*

Una volta installate le dipendenze, il demone si avvia (entro 5 minuti). Se lo stato non è "OK", cliccate su "(Ri)avvia".

>**Jeedom in un container Docker**: il container deve essere in rete *host*, altrimenti l'app Casa non trova il bridge (per Matter va bene anche una rete *macvlan* con IPv6 attivato). Se il container non esegue systemd, il plugin avvia e sorveglia da solo Homebridge (oltre a D-Bus e avahi): non c'è nulla da configurare.

![demon-homebridge](../images/demon-homebridge.png)

Aggiornamento manuale delle dipendenze
------------------------------------

Per aggiornare manualmente le dipendenze, cliccate su "Rivivere".

![dependances-homebridge](../images/dependances-homebridge.png)

File LOG
------------

I file di log permettono di analizzare passo per passo l'attività interna del processo e le sue interazioni con l'ambiente.

Questi file possono servire in caso di malfunzionamento del plugin.

![log](../images/log.png)

* Homebridge: registra tutte le comunicazioni con il demone Homebridge.

* Homebridge_daemon: registra le azioni eseguite da Homebridge (per esempio, se un accessorio viene inviato a Homebridge ma non appare nell'app Casa, è qui che bisogna guardare).

* Homebridge_dep: registra tutte le fasi dell'installazione delle dipendenze (se il demone si rifiuta di avviarsi, per esempio, un'occhiata può aiutare).

* Homebridge_start: contiene il log della creazione dei dispositivi in HomeKit; può indicarvi perché un dispositivo non appare, o appare male, in HomeKit

* Homebridge_historique: conserva, da un avvio del demone all'altro, la data di ciò che è cambiato e può influire su Homebridge. Aiuta a capire perché un accessorio ha lasciato la sua stanza o non funziona più come prima. È mostrato anche in DebugInfo, dal più recente.
  * Accessori aggiunti, rimossi o ricreati in Casa, con il motivo (deselezionato, disattivato, nome cambiato…).
  * Tipi generici, impostazioni dei comandi (inversione, minimo, massimo…) e impostazioni della finestra della stanza (garage, qualità dell'aria, pulsanti, modalità…).
  * Configurazione del plugin (senza codici né password) e versioni installate.
  * È solo indicativo: le stanze e le automazioni sono salvate da Apple, il plugin non può ripristinarle. I valori dei comandi non ci sono, si trovano nella cronologia di Jeedom.

* DebugInfo: non è un vero e proprio log, ma informazioni di debug che possono aiutare a diagnosticare il problema. Per ottenerle, impostate i log del demone su "Debug" o "Info", poi aggiornate la finestra (F5). Accanto a "Configurazione", nel plugin Homebridge, appare l'icona DebugInfo. Basta cliccarci sopra.
  * In alto, un riepilogo riprende lo stato del banner della pagina di configurazione (problemi, versioni, numero di accessori).
  * Ogni categoria si apre con un clic e ha il proprio pulsante di copia; le più lente (Avahi, cache Homebridge…) si riempiono qualche secondo dopo l'apertura.
  * Il campo *Filtra i dispositivi* (nome o ID) mantiene solo il dispositivo interessato, i suoi comandi, la sua stanza e il suo accessorio nella cache Homebridge.
  * La *Cache Homebridge* è riassunta (una riga per accessorio); filtrate per vedere un accessorio intero, oppure usate *Scaricare* per il file completo.
  * *Copia per il forum* prepara un messaggio da incollare così com'è sul forum, una categoria per blocco espandibile; con un filtro vengono copiati solo i dati del dispositivo filtrato.
  * Password, token, chiavi e PIN sono mascherati, e i codici di accoppiamento (ultima sezione) non vengono mai copiati per il forum.

![ExempleDebugInfo](../images/debugInfo.png)

Configurazione del plugin Homebridge
=================================

Creazione del bridge Homebridge
--------------------------

Per creare il bridge Homebridge, andate nella sezione "Gestione" e cliccate su "Configurazione".

![gestion](../images/gestion.png)

La pagina di configurazione è organizzata in sezioni: il banner di stato in alto, poi **Accoppiamento**, **Opzioni**, **Strumenti** e **Assistenza tecnica** (chiusa, cliccate sul titolo per aprirla).

![page-configuration](../images/hb2-matter-page-configuration.png)

### Banner di stato

In cima alla pagina, il banner indica se Homebridge può funzionare. Il suo colore segue il problema più grave:

* verde, *È tutto a posto*;
* arancione, *Da verificare*;
* rosso, *Problema* (o *Problemi* se ce ne sono diversi).

Tutti i problemi trovati sono elencati sotto, dal più grave al meno grave, con un'icona rossa o arancione. Quando è possibile, un pulsante permette di correggere direttamente (*Riavviare il demone*, *Riavviare avahi*). Se il demone è fermo, avviatelo con il pulsante del riquadro **Demone** di Jeedom, appena sopra. Il banner controlla in particolare:

* l'indirizzo interno di Jeedom (non valido o in https) e che Jeedom risponda a Homebridge (IP in whitelist);
* che il demone sia in funzione, che non si riavvii in continuazione e che Homebridge non vada in crash;
* che homebridge-jeedom risponda, e in quanto tempo;
* il **numero di accessori** del bridge: HomeKit ne accetta al massimo 149, oltre il bridge viene rifiutato;
* le **modifiche non ancora applicate** (opzioni, piattaforme, dispositivi, tipi generici, stanze, dispositivi inviati o no a Homebridge…): riavviate il demone per applicarle;
* che avahi e D-Bus siano in funzione: senza di loro il bridge non viene annunciato sulla rete e l'app Casa non lo trova;
* gli errori dell'ultima ora nei log homebridge e homebridge_daemon, e l'eventuale fallimento dell'ultima installazione delle dipendenze (log homebridge_dep);
* che Config-UI-X risponda;
* per **Matter**: IPv6 attivo sull'interfaccia di rete di Jeedom, rete del container Docker, hub (HomePod, Apple TV) raggiungibili in IPv6, ora del sistema sincronizzata e bridge Matter avviato (vedi [La rete](#la-rete));
* le nuove dipendenze disponibili, GMP, la memoria;
* a titolo informativo: il debug integrato di Homebridge, il terminale di Config-UI-X o il log del plugin in debug lasciati attivi.

Sotto i messaggi, delle etichette riassumono lo stato (passateci sopra il mouse per i dettagli):

* l'indirizzo con cui Homebridge raggiunge Jeedom (127.0.0.1, sulla stessa macchina), il tempo di risposta di homebridge-jeedom e il numero di accessori del bridge con un indicatore (verde, arancione vicino a 149, rosso oltre);
* le versioni di Homebridge, Config-UI-X, Node.js (quello integrato in Homebridge) e homebridge-jeedom, quest'ultima in arancione quando è disponibile una nuova versione.

Le semplici informazioni (log in debug, terminale Config-UI-X attivo…) appaiono in etichette blu a destra del titolo.

Il banner e lo stato di accoppiamento si aggiornano da soli ogni 5 secondi (i controlli più pesanti, ogni minuto): dopo una correzione o un accoppiamento dall'iPhone non serve ricaricare la pagina.

Questi controlli sono ripresi anche nella pagina **Salute** di Jeedom (righe *Accesso interno a Jeedom*, *Accessori sul bridge HomeKit* e *Controllo Homebridge*, senza le semplici informazioni) e nelle informazioni di debug (pagina informazioni del plugin e messaggio preparato dal pulsante *Comunità*).

### Accoppiamento

Per creare il bridge basta dargli un nome e un codice "PIN". Il bridge Matter viene creato contemporaneamente, con i propri codici.

![homekit-non-appaire](../images/hb2-homekit-non-appaire.png)

* *Nome Homebridge*: permette di dare un nome al bridge Homebridge (HomeKit e Matter). Deve essere unico sulla rete.


>Cambiare il nome Homebridge può obbligare a rimuovere e riaggiungere il bridge nell'app Casa (stanze, scene e automazioni da rifare), e lo stesso nelle vostre app Matter: se il bridge è già accoppiato, una conferma lo ricorda quando modificate il nome.

* Il blocco **HomeKit** mostra il *PIN Homebridge* e il *codice QR* del bridge: l'uno o l'altro si scansiona con l'iPhone dall'app Casa (+ > Aggiungi accessorio).

* *PIN Homebridge*: permette di personalizzare il codice PIN di Homebridge (formato XXX-XX-XXX). Non è necessario modificarlo, non aggiunge alcuna sicurezza.

* Accanto al titolo HomeKit, un'etichetta indica se il bridge è già stato aggiunto nell'app Casa: verde *Accoppiato* o grigia *Non ancora accoppiato*. Una volta accoppiato, sotto il PIN e il codice QR appare un promemoria: telecamere, piattaforme e accessori aggiuntivi si aggiungono con il PIN, non con il codice QR.

![homekit-appaire](../images/hb2-homekit-appaire.png)

* Il blocco **Matter**, accanto, mostra il *Codice di accoppiamento manuale* e il *codice QR* del bridge Matter, da usare in Google Home, Amazon Alexa, Samsung SmartThings… Questi codici sono creati da Homebridge e non si modificano. L'etichetta indica se il bridge è già accoppiato e con quanti controller, e dei contrassegni sotto i codici mostrano quali. Vedi [Aggiungere Jeedom a Matter](#aggiungere-jeedom-a-matter).

![matter-appaire](../images/hb2-matter-appaire.png)


>Per HomeKit, i PIN seguenti non sono accettati da Apple: 000-00-000, 111-11-111 -> 999-99-999, 123-45-678, 876-54-321. Se lo cambiate, dovrete riconfigurare le app HomeKit.

### Opzioni

* *Interfaccia/e Homebridge*: mostrata se Jeedom ha più interfacce di rete (o se un'interfaccia è già stata selezionata), una per riga con il suo indirizzo IP: interfaccia/e su cui Homebridge è in ascolto. Se non ne selezionate nessuna, Homebridge decide per voi. Se ne selezionate diverse, attenzione ai loop. Un'interfaccia selezionata che non esiste più è mostrata in rosso (*assente*) per poterla deselezionare.

* *Invia i nuovi dispositivi Jeedom a Homebridge per impostazione predefinita*: deselezionando questa casella, ogni nuovo dispositivo aggiunto a Jeedom non sarà aggiunto a Homebridge al prossimo riavvio del demone. Bisognerà selezionare manualmente la casella davanti al nome del dispositivo (vedi capitolo successivo). Selezionata per impostazione predefinita, come nel comportamento precedente.

* *Attivare i grafici in Eve*: permette di raccogliere i dati per usarli in Eve come grafici. (Nessun supporto) Funziona per: temperatura, umidità, pressione, luminosità, qualità dell'aria, movimento, porta/finestra, luce, interruttore, scenario, potenza e termostato. Un dispositivo con più sensori mostra tutti i suoi grafici. I grafici sono stati sviluppati tramite reverse engineering dei componenti Elgato Eve e possono esserci delle incongruenze. I dati dei grafici sono quelli raccolti mentre il demone Homebridge è in funzione, quindi possono mancare delle informazioni. I grafici sono solo a titolo informativo.

* *Attivare il debug integrato di Homebridge e dei suoi plugin*: molto dettagliato, da attivare solo per una diagnosi. Attiva la modalità di debug completa di Homebridge e degli altri plugin (modalità DEBUG=* di Homebridge, serve un riavvio del demone). È separato dal livello di log del plugin per mantenere il log leggibile, anche in debug.

* *Visualizza i log interni di Matter*: aggiunge al log homebridge_daemon i messaggi interni del motore Matter di Homebridge (righe `[Matter/...]`). Molto dettagliato, da attivare solo per una diagnosi. Se deselezionato, restano visibili solo i suoi errori. Serve un riavvio del demone.

* *Attivare il terminale in Config-UI-X*: dà accesso a un terminale (shell) dall'interfaccia Config-UI-X. Rischio per la sicurezza: da selezionare solo in caso di bisogno.

### Strumenti

* *Apri Config-UI-X*: apre l'interfaccia homebridge-config-ui-x (preinstallata e configurata) in una nuova scheda, dopo un messaggio che ricorda cosa viene ripreso e cosa no. Le modifiche fatte in questa interfaccia vengono riprese al prossimo riavvio di Homebridge, tranne:
  * il bridge Homebridge (nome, PIN, Matter…): da modificare nella pagina di configurazione del plugin;
  * il plugin homebridge-jeedom, gestito dal plugin Jeedom;
  * il plugin Config-UI-X stesso;
  * l'aggiornamento di Homebridge, fortemente sconsigliato (installa un secondo Homebridge sul sistema): rilanciate piuttosto le dipendenze del plugin, che rimetteranno tutto a posto se l'avete fatto;
  * se usate il plugin hkControl, i bridge dei dispositivi esposti tramite Homebridge (piattaforma HkControl): vengono ricreati a ogni riavvio, modificateli in hkControl (*Exposer via Homebridge*).

  Config-UI-X è accessibile solo dalla rete locale (porta 33221). Se non vedete l'interfaccia, provate con http://vostroIP:33221/

> **IMPORTANTE**: l'interfaccia Config-UI-X chiede sempre di accedere (l'opzione per disattivare l'autenticazione è stata rimossa: questa interfaccia è raggiungibile da tutta la rete e permette di modificare Homebridge). Se non avete mai effettuato l'accesso, i valori predefiniti sono: utente admin e password admin. **Cambiate questa password** in Config-UI-X, menu a tre puntini in alto a destra > Account utente. Se avevate già effettuato l'accesso, il cookie resta valido finché non vi disconnettete.

* *Plugin per Homebridge*: permette di installare e gestire altri plugin Homebridge (moduli npm homebridge-xxx). Leggete la documentazione di ogni plugin prima di aggiungerlo. La finestra mostra le versioni di Node.js e di Homebridge usate, poi:
  * *Installare un plugin*: digitate il nome (`xxx`, `homebridge-xxx` o `@autore/homebridge-xxx`), poi *Cerca*. Una scheda indica l'ultima versione, la descrizione, i link alla pagina npm e al GitHub, e se dichiara di essere compatibile con il vostro Node.js e Homebridge. Cliccate poi su *Installare*;
  * *Plugin installati*: una scheda per plugin, con la versione, i link npm / GitHub, la descrizione e il pulsante *Disinstallare*. Gli aggiornamenti vengono controllati automaticamente all'apertura («verifica…» accanto alla versione, npm è lento): il bordo della scheda diventa verde se il plugin è aggiornato, arancione se esiste una nuova versione, e il pulsante *Aggiornare* appare solo in questo caso. *Controlla aggiornamenti* ripete la verifica;
  * *Configurare* (sui plugin che offrono un modulo, cioè la maggior parte): apre la pagina Plugin di Config-UI-X, dove il plugin si configura con un modulo, più semplice che incollare del JSON (solo dalla rete locale). Dopo l'installazione di un plugin di questo tipo, la finestra propone direttamente di aprire Config-UI-X; una volta configurato il plugin, riavviate il demone. Resta possibile incollare la configurazione in *Piattaforme e accessori*;
  * durante un'installazione, un aggiornamento o una disinstallazione, un riquadro «Installazione di …» lo indica: non chiudete la finestra, può richiedere diversi minuti;
  * alla disinstallazione, se una piattaforma o un accessorio aggiuntivo usa questo plugin, la conferma lo segnala e propone di eliminare anche la sua configurazione (senza il plugin, Homebridge la ignora o si rifiuta di avviarsi);
  * in basso, in piccolo: i plugin gestiti dal plugin Jeedom (homebridge-jeedom, Config-UI-X…), aggiornati insieme alle dipendenze.

  Dopo un'installazione o una disinstallazione, la finestra propone di riavviare il demone.

* *Piattaforme e accessori*: apre una finestra con due schede, *Piattaforme* e *Accessori*. Ogni configurazione (fornita dalla documentazione del suo plugin: homebridge-camera-ffmpeg o homebridge-nest per una piattaforma, homebridge-freemote per un accessorio, per esempio) è in un proprio blocco:
  * il titolo del blocco riporta il suo nome, con il plugin che lo gestisce quando è riconosciuto («probabile» se è solo dedotto dal nome);
  * ogni blocco viene controllato durante la digitazione: JSON non valido, array `"platforms"` incollato per intero invece dell'oggetto che contiene, piattaforma incollata nella scheda Accessori (o viceversa)…;
  * *Formattare* reindenta il JSON, la freccia chiude o apre il blocco, il cestino lo elimina;
  * *Aggiungi una piattaforma* (o *un accessorio*) crea un nuovo blocco vuoto;
  * se il plugin offre un modulo, il pulsante *Configurare in Config-UI-X* del blocco lo apre: spesso è più semplice. Ciò che viene salvato in Config-UI-X viene ripreso qui al riavvio del demone.

  *Salva* salva le due schede (impossibile finché un blocco contiene un errore), poi propone di riavviare il demone.

>Questi due strumenti sono funzioni avanzate, senza supporto: viene chiesta una conferma prima di aprirli.

* *Importare telecamere* (mostrato solo se uno di questi plugin è installato): importa automaticamente le telecamere nelle piattaforme aggiuntive (BETA, da verificare):
  * *Dal plugin Camera*: la telecamera deve avere il campo "URL dello stream" compilato;
  * *Dal plugin Hikvision*;
  * *Da Synology Surveillance Station*.

>L'importazione rischia di creare un doppione se avevate già incluso la telecamera in precedenza; una volta importata, una telecamera non viene più modificata da questa importazione (grazie al "serialNumber").

>Riservato a utenti esperti. Non ci sarà alcun supporto per queste configurazioni di plugin aggiuntivi e importazioni.

### Assistenza tecnica

I pulsanti di riparazione non sono subito visibili: la sezione è chiusa in fondo alla pagina; **cliccate su *Assistenza tecnica* per aprirla** e mostrare i pulsanti (vedi la parte bassa della schermata della pagina di configurazione, all'inizio di questo capitolo).

* *Riparare*: ricrea il bridge HomeKit: nuovo identificativo, nuovo nome («Jeedom Repaired xx»), cache degli accessori cancellata. Il PIN non cambia. Anche il bridge Matter viene ricreato, con un nuovo codice QR. Una conferma spiega cosa succederà.


>Rimuovete prima il bridge dall'app Casa (Impostazioni casa > Bridge), e il bridge Matter da ogni app in cui è stato aggiunto. Dopo la riparazione, aggiungetelo di nuovo (codice QR o PIN) e rimettete gli accessori nelle loro stanze: le scene e le automazioni HomeKit che li usavano sono da rifare.

>**Conservate il nuovo nome del bridge** dato dalla riparazione, non rimettete il vecchio in *Nome Homebridge*. Sulla rete il bridge si annuncia con il suo nome (Bonjour/mDNS) e l'iPhone conserva per un po' questo annuncio in memoria. Se il nuovo bridge riprende il vecchio nome, l'app Casa può confonderlo con il precedente: l'aggiunta fallisce o il bridge resta introvabile. Un nome nuovo obbliga tutti i dispositivi a prendere il nuovo annuncio. Potete poi rinominare il bridge nell'app Casa senza rischi: sulla rete non cambia nulla.

* *Riparare e reinstallare*: ripara come *Riparare* (nuovo identificativo, nuovo nome da conservare, cache eliminata), poi reinstalla completamente Homebridge e le sue dipendenze.

>Da fare solo su consiglio di un membro del forum, e bisogna rimuovere il bridge dall'app "Casa".

* *Reinstallare*: reinstalla completamente Homebridge SENZA toccare il bridge (identificativi e cache conservati).

>Da fare solo su consiglio di un membro del forum

* *Riparare Matter*: ricrea solo il bridge Matter (cache Matter cancellata, nuovo codice QR). Il bridge HomeKit non viene toccato. Il demone si riavvia entro 5 minuti, oppure riavviatelo a mano.

>Rimuovete prima il bridge Matter da ogni app in cui è stato aggiunto (Google Home, Alexa, Casa…) e, su iPhone, in Impostazioni > Generali > Accessori Matter. Poi aggiungetelo di nuovo con il nuovo codice QR.


Una volta compilati correttamente i campi *Nome Homebridge* e *PIN Homebridge*, la configurazione si conclude cliccando su **Salva**. Il demone si riavvia.


>Viene generato automaticamente un codice QR. Facilita l'integrazione del bridge Jeedom in HomeKit. Vedi la parte "Aggiungere Jeedom a HomeKit".

Aggiungere accessori e scenari a Homebridge
------------------------------------

I dispositivi vanno aggiunti manualmente: cliccate su una stanza nella pagina del plugin.

Per ogni stanza, la pagina indica il numero di dispositivi e scenari **inviati** a Homebridge, non il numero totale nella stanza. Ciò che è disattivato in Jeedom non viene inviato, quindi non è contato. Una stanza disabilitata è in grigio e non invia nulla, né dispositivi né scenari. I filtri sopra le stanze mostrano solo quelle da verificare, abilitate o disabilitate.

I contrassegni di una stanza indicano quanti dispositivi sono interessati all'ultimo avvio del demone: in **rosso** quelli in errore, in **arancione** quelli da verificare. Il dettaglio è nella stanza. Durante l'avvio del demone, un avviso è mostrato accanto al titolo e i contrassegni appaiono alla fine.

Il pulsante a destra della ricerca passa alla vista a elenco: una riga per stanza, con le stesse informazioni in colonne.

In cima alla finestra, l'interruttore **Stanza inviata a Homebridge** deve essere attivo. Accanto, un riepilogo indica il numero di dispositivi, quelli inviati a Homebridge, quelli con avvisi e quelli senza tipo generico. Il campo di ricerca (nome del dispositivo, nickname o nome di un comando) e il filtro (*Tutti*, *Inviati*, *Non inviati*, *Con avvisi*, *Senza tipo generico*) aiutano a orientarsi in una stanza grande.

Ogni dispositivo ha la sua scheda. Chiusa, mostra l'essenziale:

* l'interruttore **Invia a Homebridge** (vale per HomeKit e per Matter);
* le famiglie dei tipi generici scelti (Luce, Tapparella, Presa…) e il numero di comandi che hanno un tipo generico;
* gli avvisi di Homebridge all'ultimo avvio del demone, per esempio « Pas de type générique "Info/Lumière Etat" » (questi messaggi sono in francese: qui manca il tipo generico Info/Stato illuminazione): la scheda diventa allora arancione (rossa se c'è un errore). Passando il mouse sul contrassegno degli avvisi si vede la data di quell'avvio. Se nel frattempo avete modificato il dispositivo, riavviate il demone per verificare che l'avviso sia scomparso.

Il bordo della scheda è verde se il dispositivo viene inviato, arancione se ha degli avvisi, rosso se ha un errore, grigio se non ha alcun tipo generico, e blu se è gestito da hkControl o proviene da reverseHomebridge. Finché una scheda ha modifiche non salvate, tutta la sua cornice è arancione. Le famiglie, il numero di comandi con un tipo e la dicitura *Non inviato* seguono le vostre scelte senza attendere il salvataggio.

Il menu **⋮** della scheda permette di **rinominare il dispositivo in Casa** (nickname: il nome diventa modificabile direttamente nell'intestazione della scheda, Invio per confermare, Esc per annullare; si può anche cliccare sul nickname mostrato accanto al nome), di aprire il dispositivo in Jeedom o di copiare le sue informazioni di debug. Se il dispositivo è già in Casa con il vecchio nome, viene eliminato e ricreato: apparirà nella stanza in cui si trova il bridge. Lo stesso accade se il dispositivo viene rinominato in Jeedom e non ha un nickname. In questo caso, il banner in cima alla configurazione del plugin lo segnala prima del riavvio del demone (basta mettere il vecchio nome come nickname per mantenere l'accessorio così com'è), e il log di creazione lo indica all'avvio.

Gli scenari sono in fondo alla finestra, ognuno con il suo interruttore. In Casa diventano interruttori: accendendolo si avvia lo scenario; spegnendolo lo si ferma (se era ancora in esecuzione). L'interruttore resta acceso finché lo scenario è in esecuzione. Ogni scenario conta come un accessorio (al massimo 149 per bridge). In Matter appaiono come prese.

Il pulsante **Salva** è sempre visibile in fondo alla finestra, con il numero di modifiche in sospeso. Se chiudete la finestra con modifiche non salvate, una conferma ve lo ricorda. Dopo il salvataggio, il pulsante **Riavviare il demone** applica le modifiche: la finestra si ricarica da sola una volta avviato Homebridge, con gli avvisi di questo nuovo avvio.

>Se sono state fatte delle modifiche, come il cambio del tipo generico, la modifica di un parametro o l'aggiunta di un accessorio, è indispensabile riavviare il demone perché Homebridge ne tenga conto.

Configurazione dei tipi generici
=================================

Informazioni generali
----------

Cliccando sulla scheda di un dispositivo appaiono i suoi comandi con il loro valore attuale e il loro tipo generico, usato per la comunicazione tra Jeedom e Homebridge. Per un comando azione collegato a uno stato (campo *Valore* dell'azione in Jeedom), la colonna del valore mostra il nome di questo stato, preceduto da una piccola catena.

Il menu dei tipi generici propone in **Suggerimenti** quelli che corrispondono al comando (info o azione, binario, numerico…) nelle famiglie già scelte sul dispositivo, con la famiglia come etichetta. Seguono poi tutti i tipi ordinati per famiglia, quelle del dispositivo per prime; in ogni famiglia, quelli che corrispondono al comando sono in testa e gli altri sono in grigio (ma restano selezionabili). Digitate qualche lettera per cercare un tipo. I tipi propri di Homebridge portano l'etichetta *Homebridge*.

Se un comando azione è collegato al suo stato (campo *Valore* dell'azione in Jeedom) e i loro tipi generici non sono della stessa famiglia (un'azione *Interruttore* su uno stato *Presa*, per esempio), sotto la tabella appare un consiglio. Ogni azione viene confrontata solo con il proprio stato: un relè multiplo con una luce e una presa resta coerente.

Se un dispositivo ha più *Interruttore Stato*, ogni azione *Interruttore Pulsante On/Off* deve avere il suo stato nel campo *Valore*: è così che Homebridge sa quale interruttore comanda (l'ordine dei comandi non conta). Un'azione senza stato collegato mostra «Nessuno stato collegato» in arancione e un consiglio lo ricorda sotto la tabella.

Alcuni tipi generici hanno impostazioni aggiuntive (modalità di allarme o di termostato, stati di un cancello o di un garage, soglie di qualità dell'aria, pulsanti di un interruttore programmabile, illuminazione adattiva): appaiono sotto la tabella non appena si sceglie il tipo in questione.

La maggior parte dei tipi generici è già compilata. In alcuni casi sarà necessaria una configurazione manuale (per il plugin Virtuale o se lo sviluppatore del plugin non li ha compilati).

Ecco i tipi generici disponibili:

Luce
----------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:---------:|-------------|
|Info/Stato illuminazione|`SÌ`|Binario<br/>0 = Spento<br/>1 = Acceso<br/>oppure, se un solo comando fornisce stato e luminosità, la luminosità:<br/>0-100 o 0-99 o 0-255<br/>(in base al massimo di Action/Luce Slider)<br/>0 = Spento<br/>diverso da 0 = Acceso|
|Info/Luce Luminosità|`NO`|Luminosità<br/>0-100 o 0-99 o 0-255<br/>(in base al massimo di Action/Luce Slider)<br/>Con Info/Stato illuminazione sul comando binario|
|Action/Luce Slider|`Se dimmerabile`|Rif. a Info/Luce Luminosità<br/>(o Info/Stato illuminazione se un solo comando fornisce stato e luminosità)|
|Action/Luce Pulsante On|`SÌ`|Rif. a Info/Stato illuminazione|
|Action/Luce Pulsante Off|`SÌ`|Rif. a Info/Stato illuminazione|
|Info/Luce Colore|`NO`|Formato #RRGGBB|
|Action/Luce Colore|`Se Info/Luce Colore`|Rif. a Info/Luce Colore|
|Info/Luce Temperatura Colore|`NO`|Mired (<=500) o Kelvin (>500)|
|Action/Luce Temperatura Colore|`Se Info/Luce Temperatura Colore`|Rif. a<br/>- Info/Luce Temperatura Colore<br/>Min e max obbligatori|
|Action/Interruttore luce|`NON utilizzato`|N/A|
|Action/Luce Modo|`NON utilizzato`|N/A|

`(Vedi gli esempi in 9.1 per le spiegazioni)`

Prese
----------

|Tipo generico  | Obbligatorio | Valori possibili |
|----------------|:-----------:|------------|
|Info/Presa Stato|`SÌ`|0 = Spento<br/>1 = Acceso|
|Action/Presa con pulsante On|`SÌ`|Rif. a Info/Presa Stato|
|Action/Presa con pulsante Off|`SÌ`|Rif. a Info/Presa Stato|
|Info/Presa In uso|`NO`|0 = Non in uso<br/>1 = In uso<br/>Se assente: dedotto da Info/Potenza elettrica (> 1 W)|
|Action/Presa Slider|`NON utilizzato`|N/A|

Ventilatore
----------

|Tipo generico  | Obbligatorio | Valori possibili |
|----------------|:-----------:|------------|
|Info/Ventilatore Stato|`SÌ`|0 = Spento<br/>1 = Acceso<br/>o percentuale se ha la velocità|
|Action/Ventilatore Pulsante On|`SÌ`|Rif. a Info/Ventilatore Stato|
|Action/Ventilatore Pulsante Off|`SÌ`|Rif. a Info/Ventilatore Stato|
|Action/Ventilatore Velocità di rotazione|`NO`|0-100<br/>Rif. a Info/Ventilatore Stato|

Valvole
----------

|Tipo generico  | Obbligatorio | Valori possibili |
|----------------|:-----------:|------------|
|Info/Rubinetto Stato|`SÌ`|0 = Spento<br/>1 = Acceso|
|Action/Rubinetto Pulsante On|`SÌ`|Rif. a Info/Rubinetto Stato|
|Action/Rubinetto Pulsante Off|`SÌ`|Rif. a Info/Rubinetto Stato|

|Tipo generico  | Obbligatorio | Valori possibili |
|----------------|:-----------:|------------|
|Info/Irrigazione Stato|`SÌ`|0 = Spento<br/>1 = Acceso|
|Action/Irrigazione Pulsante On|`SÌ`|Rif. a Info/Irrigazione Stato|
|Action/Irrigazione Pulsante Off|`SÌ`|Rif. a Info/Irrigazione Stato|

|Tipo generico  | Obbligatorio | Valori possibili |
|----------------|:-----------:|------------|
|Info/Valvola generica Stato|`SÌ`|0 = Spento<br/>1 = Acceso|
|Action/Valvola generica Pulsante On|`SÌ`|Rif. a Info/Valvola generica Stato|
|Action/Valvola generica Pulsante Off|`SÌ`|Rif. a Info/Valvola generica Stato|
|Action/Valvola generica Durata|`NO`|0-3600 secondi|
|Info/Valvola generica Durata residua|`NO`|0-3600 secondi|

Interruttori
----------

|Tipo generico  | Obbligatorio | Valori possibili |
|----------------|:-----------:|------------|
|Info/Interruttore Stato|`SÌ`|0 = Spento<br/>1 = Acceso|
|Action/Interruttore Pulsante On|`SÌ`|Rif. a Info/Interruttore Stato|
|Action/Interruttore Pulsante Off|`SÌ`|Rif. a Info/Interruttore Stato|

Pulsante
----------

|Tipo generico  | Obbligatorio | Valori possibili |
|----------------|:-----------:|------------|
|Action/Pulsante|`NO`|tipo = "Predefinito" in Jeedom|

Tapparelle
--------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Scheda Stato|`NO, ma un solo stato`|Se binario:<br/>0 = Chiuso<br/>1 = Aperto<br/>Se binario invertito:<br/>1 = Chiuso<br/>0 = Aperto<br/>Se numerico:<br/>min dello slider (altrimenti 0) = Chiuso <br/>max dello slider (altrimenti 100) = Aperto|
|Info/Tapparella Stato Chiusura|`NO, ma un solo stato`|Se binario:<br/>1 = Chiuso<br/>0 = Aperto<br/>Se binario invertito:<br/>0 = Chiuso<br/>1 = Aperto<br/>Se numerico:<br/>min dello slider (altrimenti 0) = Aperto<br/>max dello slider (altrimenti 100) = Chiuso|
|Action/Tapparella Pulsante Montare|`Se c'è Giù`|Senza stato -> interruttore<br/>Con stato: rif. a Info/Scheda Stato|
|Action/Tasto per abbassare la tapparella|`Se c'è Su`|Senza stato -> interruttore<br/>Con stato: rif. a Info/Scheda Stato|
|Action/Tapparella Pulsante Stop|`NO`|Senza stato -> interruttore<br/>Con stato: pulsante di arresto, usato solo in Matter|
|Action/Tenda a scorrimento|`Se da solo`|Rif. a Info/Scheda Stato|
|Info/Tapparella Stato Inclinazione orizzontale|`NO`|Angolo 0->90°|
|Action/Tapparella Slider Inclinazione orizzontale|`Se c'è lo stato inclinazione O`|Angolo 0->90°<br/>modificabile con il min-max dello slider|
|Info/Tapparella Stato Inclinazione verticale|`NO`|Angolo 0->90°|
|Action/Tapparella Slider Inclinazione verticale|`Se c'è lo stato inclinazione V`|Angolo 0->90°<br/>modificabile con il min-max dello slider|

Veneziane (BSO)
----------

Non ancora supportate (ma possibile con le Tapparelle normali e le inclinazioni)

Finestre motorizzate
-------------------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Finestra motorizzata Stato|`SÌ`|0 = Chiuso<br/>100 = Aperto|
|Action/Finestra motorizzata Su|`Se c'è Giù`|Rif. a Info/Finestra motorizzata Stato|
|Action/Finestra motorizzata Giù|`Se c'è Su`|Rif. a Info/Finestra motorizzata Stato|
|Action/Finestra motorizzata Slider|`Se da solo`|Rif. a Info/Finestra motorizzata Stato|

Riscaldamento a filo pilota
---------------------

Usate il plugin Thermostat.

Serrature
--------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Stato della serratura|`SÌ`|0 = Non sicura (sbloccata)<br/>1 = Sicura (bloccata)|
|Action/Serratura con pulsante di apertura|`SÌ`|Rif. a Info/Stato della serratura|
|Action/Serratura Pulsante Chiudi|`NO`|Rif. a Info/Stato della serratura|

Allarme
------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Alarme état|`SÌ`|1 = Scattato<br/>(ha la priorità sullo stato attivo e sulle modalità)|
|Info/Alarme état activée|`SÌ`|0 = Disinserito<br/>(ha la priorità sulle modalità)|
|Info/Alarme mode|`SÌ se associato a una modalità HomeKit`<br/>`NO altrimenti`|Esattamente il nome di un Action/Alarme mode<br/> da associare a Notte, Presente o Assente|
|Action/Allarme attivato|`SÌ`|Inserisce l'allarme|
|Action/Allarme disattivato|`SÌ`|Disinserisce l'allarme|
|Action/Alarme mode|`NO`|Modalità da associare a una modalità HomeKit (max 3)|

Sirene
-------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Sirena di stato|`SÌ`|Diverso da 1 = Non suona<br/>1 = Suona|

Campanello
-------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Stato campanello|`SÌ`|Diverso da 1 = Non suona<br/>1 = Suona|

> Il campanello appare come "Non supportato" in Casa, è normale. Se avete degli HomePod, suoneranno quando viene attivato. Se ne avete diversi, potete scegliere quali suoneranno nell'app Casa, sull'HomePod: "Suoneria del campanello" o in "Impostazioni casa" > "Telecamere e campanelli" > "Campanello" > "Suoneria del campanello".

> In Matter, il campanello è un pulsante a pressione singola, utilizzabile nelle automazioni.

Termostati
-------------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Termostato Stato (BINARIO)|`NO`|0 = Spento<br/>1 = In funzione (riscalda o raffredda secondo la modalità)<br/>Usato solo senza lo stato (UMANO)|
|Info/Termostato Stato (UMANO)|`NO`|'heat' o 'chauffage'<br/>'cool' o 'climatisation'<br/>altro valore ('off', 'arrêté'…) = spento<br/>Senza lo stato (UMANO) né (BINARIO), lo stato mostrato è dedotto dalla modalità|
|Info/Modalità termostato|`SÌ se associato a una modalità HomeKit`|'Off' o 'Arret' = OFF<br/>'Aucun' o 'Thermostat' = AUTO<br/>Esattamente il nome di un Action/Modalità termostato<br/> da associare a HEAT o COOL|
|Action/Modalità termostato|`NO`|Modalità da associare a una modalità HomeKit: Riscaldamento, Raffreddamento, Spento e Auto (vedi la personalizzazione delle modalità nella configurazione del dispositivo)|
|Info/Termostato temperatura esterna|`NON utilizzato`|N/A|
|Info/Termostato Temperatura ambiente|`NO`|-50 → 100|
|Info/Termostato di riferimento|`SÌ`|10 → 38|
|Action/Termostato di riferimento|`SÌ`|10 → 38<br/>(o il min/max del comando azione se impostati)|
|Info/Termostato con blocco|`NO`|0 = Non bloccato<br/>1 = Bloccato|
|Action/Termostato con blocco|`SÌ se c'è Info/Blocco`|N/A|
|Action/Sblocco termostato|`SÌ se c'è Info/Blocco`|N/A|

Termostati HC
-------------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Termostato HC Stato (BINARIO)|`NO`|0 = Spento<br/>1 = Acceso<br/>Senza, lo stato acceso / spento è dedotto dalla modalità (Spento o no)|
|Info/Termostato HC Stato (UMANO)|`NO`|'heat' o 'chauffage'<br/>'cool' o 'climatisation'<br/>altro valore = a riposo<br/>Senza, lo stato mostrato (riscalda / raffredda) è dedotto dalla modalità|
|Info/Termostato HC Modalità|`SÌ se associato a una modalità HomeKit`|'Aucun' o 'Thermostat' = AUTO<br/>Esattamente il nome di un Action/Termostato HC Modalità<br/> da associare a HEAT o COOL|
|Action/Termostato HC Modalità|`NO`|Modalità da associare a una modalità HomeKit: Riscaldamento, Raffreddamento, Spento e Auto (vedi la personalizzazione delle modalità nella configurazione del dispositivo)|
|Info/Termostato HC Temperatura ambiente|`NO`|-50 → 100|
|Info/Termostato HC setpoint Caldo|`SÌ`|10 → 38|
|Info/Termostato HC setpoint Freddo|`SÌ`|10 → 38|
|Action/Termostato HC setpoint Caldo|`SÌ`|10 → 38<br/>(o il min/max del comando azione se impostati)|
|Action/Termostato HC setpoint Freddo|`SÌ`|10 → 38<br/>(o il min/max del comando azione se impostati)|
|Info/Blocco del termostato HC|`NO`|0 = Non bloccato<br/>1 = Bloccato|
|Action/Blocco del termostato HC|`SÌ se c'è Info/Blocco`|N/A|
|Action/Sblocco del termostato HC|`SÌ se c'è Info/Blocco`|N/A|

Cancelli o garage
--------------------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Portone (a battente) Stato<br/>Info/Garage (con porta apribile) Stato<br/>(stesso trattamento)|`SÌ`|0 = Chiuso<br/>252 = In chiusura<br/>253 = Fermo<br/>254 = In apertura<br/>255 = Aperto<br/>(configurabile come numero o testo)|
|Action/Portone o garage pulsante a levetta|`Se da solo`|Rif. a Info/Portone (a battente) Stato<br/>o<br/>Rif. a Info/Garage (con porta apribile) Stato|
|Action/Pulsante di apertura per cancello o garage|`Se non c'è Toggle`|Rif. a Info/Portone (a battente) Stato<br/>o<br/>Rif. a Info/Garage (con porta apribile) Stato|
|Action/Pulsante di chiusura per cancello o garage|`Se non c'è Toggle`|Rif. a Info/Portone (a battente) Stato<br/>o<br/>Rif. a Info/Garage (con porta apribile) Stato|

Con il pulsante toggle, l'impulso non viene inviato se il cancello è già nello stato richiesto (aperto o in apertura per «Apri», chiuso o in chiusura per «Chiudi»), in base a Info/Portone (a battente) Stato o Info/Garage (con porta apribile) Stato. È utile per i comandi di gruppo come «Ehi Siri, chiudi tutti i cancelli»: un cancello già chiuso non si apre più. Se è fermo o in uno stato sconosciuto, l'impulso viene inviato come prima.

Altoparlanti (Eve e Matter)
-----------------------------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Altoparlante Muto|`NO`|1 = Muto<br/>0 = Audio attivo|
|Action/Altoparlante Muto|`Se non c'è Toggle`|Rif. a Info/Altoparlante Muto|
|Action/Altoparlante Riattiva audio|`Se non c'è Toggle`|Rif. a Info/Altoparlante Muto|
|Action/Altoparlante Alterna muto|`Se da solo`|Rif. a Info/Altoparlante Muto|
|Info/Altoparlante Volume|`SÌ`|%|
|Action/Altoparlante Volume|`SÌ`|Rif. a Info/Altoparlante Volume|

Multimedia (Eve e Matter)
-----------------------------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Volume|`SÌ`|Come Info/Altoparlante Volume|
|Action/Volume|`SÌ`|Rif. a Info/Volume<br/>Come Action/Altoparlante Volume|

Interruttore programmabile multivalore
--------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Interruttore programmabile (multivalore)|`NO`|Valori corrispondenti<br/>(una colonna per pulsante)<br/>Separare con ;|

Interruttori programmabili binari
--------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Interruttore programmabile "binario"<br/>(Doppio clic)|`NO`|Numero del pulsante<br/>per il raggruppamento|
|Info/Interruttore programmabile "binario"<br/>(Clic lungo)|`NO`|Numero del pulsante<br/>per il raggruppamento|
|Info/Interruttore programmabile "binario"<br/>(Clic singolo)|`NO`|Numero del pulsante<br/>per il raggruppamento|

Generico/Ambiente/Meteo
-------------

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Presenza Occupazione|`NO`|0 = Nessuno<br/>1 = Qualcuno|
|Info/Qualità dell'aria (indice AQI)|`NO`|indice AQI|
|Info/Qualità dell'aria (indice personalizzato)|`NO`|ppb o µg/m3<br/>Le soglie (Eccellente, Buona, Media, Inferiore, Scarsa) si impostano sotto i comandi del dispositivo. Il comando può essere numerico o un testo che contiene un numero (come lo crea a volte MQTTDiscovery)|
|Info/Qualità dell'aria (PM2.5)|`NO`|µg/m3 (0 → 1000)<br/>Con Info/Qualità dell'aria (indice AQI) sul dispositivo: mostrato insieme all'indice<br/>Senza indice: la qualità dell'aria è calcolata dal PM2.5 secondo l'indice europeo (EAQI), con soglie fisse 5, 15, 50 e 90 µg/m3 (da Eccellente a Scarsa)|
|Info/Allarme CO|`NO`|0 = CO normale<br/>1 = CO anomalo<br/>(i comandi binari che avevano il tipo CO sono passati ad Allarme CO con l'aggiornamento del plugin)|
|Info/CO (ppm)|`NO`|Livello di CO in ppm (0 → 100 in HomeKit)<br/>Senza Info/Allarme CO sul dispositivo: allarme da 50 ppm|
|Info/Luminosità|`NO`|0 → 100000 lux|
|Info/Presenza|`NO`|0 = Nessun movimento<br/>1 = Movimento|
|Info/Umidità|`NO`|%|
|Info/CO2 (ppm)|`NO`|PPM|
|Info/Meteo Indice UV|`NO`|Generico (solo Eve)|
|Info/UV|`NO`|Indice UV (solo Eve)|
|Info/Meteo Pioggia|`NO`|0 = Niente pioggia<br/>1 = Pioggia<br/>(solo Eve)|
|Info/Meteo Neve|`NO`|0 = Niente neve<br/>1 = Neve<br/>(solo Eve)|
|Info/Meteo Visibilità|`NO`|Generico (solo Eve)|
|Info/Potenza elettrica|`NO`|Watt (Eve e Matter), valore negativo accettato (immissione solare)<br/><br/>*da aggiungere a un dispositivo esistente*<br/>*Non come unico comando di un dispositivo*|
|Info/Consumo elettrico|`NO`|kWh (Eve e Matter)<br/><br/>*da aggiungere a un dispositivo esistente*<br/>*Non come unico comando di un dispositivo*|
|Info/Produzione di energia elettrica|`NO`|kWh (solo Matter)<br/><br/>*da aggiungere a un dispositivo esistente*<br/>*Non come unico comando di un dispositivo*|
|Info/Temperatura|`NO`|-270 → 100 °C (limiti di HomeKit)|
|Info/Batteria|`NO`|%|
|Info/Batteria in carica|`NO`|0 = NO<br/>Diverso da 0 = SÌ<br/>Non presente = Non ricaricabile|
|Info/Rilevamento di fumo|`NO`|0 = Nessun fumo<br/>1 = Fumo rilevato|
|Info/Allagamento<br/>Info/Perdita d'acqua|`NO`|0 = Nessuna perdita rilevata<br/>1 = Perdita rilevata|
|Info/Porta<br/>Info/Finestra<br/>(stesso trattamento)|`NO`|**Se non invertito:**<br/>0 = Nessun contatto (aperto)<br/>1 = Contatto (chiuso)<br/>**Se invertito:**<br/>0 = Contatto (chiuso)<br/>1 = Nessun contatto (aperto)|
|Info/Sabotaggio|`NO`|**Se non invertito:**<br/>1 = Nessuna manomissione<br/>0 = Manomissione<br/>**Se invertito:**<br/>0 = Nessuna manomissione<br/>1 = Manomissione<br/><br/>*da aggiungere a un dispositivo esistente*<br/>*Non come unico comando di un dispositivo*|
|Info/Shock|`NO`|Generico (solo Eve)|
|Info/Pressione|`NO`|Generico (solo Eve)|
|Info/Rumore (dB)|`NO`|Generico (solo Eve)|
|Info/Pioggia (mm/h)|`NO`|Generico (solo Eve)|
|Info/Pioggia (accumulo)|`NO`|Generico (solo Eve)|
|Info/Vento (direzione)|`NO`|Generico (solo Eve)|
|Info/Vento (velocità)|`NO`|Generico (solo Eve)|
|Info/Generico|`NO`|Valore < 64 caratteri<br/>con o senza unità indicata<br/>(solo Eve)|
|Action/Generico|`NO`|Tipo "Predefinito"<br/>soltanto<br/><br/>Come un pulsante|

Stati dei dispositivi
----------
Questi tipi generici si aggiungono a un dispositivo, non possono essere da soli in un dispositivo.

|Tipo generico  | Obbligatorio | Valori possibili |
|---------------|:----------------:|----------------|
|Info/Stato attivo|`NO`|0 = inattivo<br/>1 = attivo|
|Info/Connettività online|`NO`|0 = offline<br/>1 = online|
|Info/Stato difettoso|`NO`|0 = no<br/>1 = sì|

*Alla fine della documentazione sono disponibili degli esempi di configurazione*

Per confermare, andate nella configurazione del plugin e riavviate il demone Homebridge cliccando su "(Ri)avvia".

![demon-homebridge](../images/demon-homebridge.png)

Aggiungere Jeedom a HomeKit
===========================

Sull'App Store esistono diverse app compatibili con HomeKit. Questa documentazione si basa sull'app "Casa" di Apple.

![app-domicile](../images/app-domicile.jpg)

Il bridge può essere aggiunto manualmente, inserendo o scansionando il codice PIN e selezionando il bridge, oppure automaticamente scansionando il codice QR.

Aggiungere il bridge con il codice QR
-------------------------

Per aggiungere il bridge a HomeKit basta scansionare il codice QR del blocco **HomeKit** con l'app "Fotocamera". In cima allo schermo appare una notifica. Basta toccarla e il bridge viene aggiunto automaticamente a HomeKit.

![qr-code](../images/qr-code.png)
![qr-code1](../images/qr-code1.png)
![qr-code21](../images/qr-code21.png)

>Come spiegato sopra nella documentazione, Homebridge non è riconosciuto ufficialmente da Apple. Un messaggio indica che l'accessorio non è certificato; bisogna confermare toccando "Aggiungi comunque".

Il bridge è ora integrato in HomeKit.

Aggiungere il bridge manualmente
-------------------

Per aggiungere Jeedom a HomeKit, aprite l'app "Casa" e toccate "Aggiungi accessorio".

![home-1](../images/home-1.jpg)


>Nell'esempio, la casa si chiama "Test". Il nome si può cambiare nelle impostazioni dell'app.

Bisogna scansionare il codice PIN e selezionare il bridge da aggiungere. Il bridge Jeedom sarà integrato in HomeKit

![home-2](../images/home-2.jpg)
![home-3](../images/home-3.jpg)
![home-4](../images/home-4.png)


>Il codice PIN si può inserire anche manualmente toccando "Codice mancante o impossibile da scansionare?"

>Le piattaforme e gli accessori aggiuntivi vanno aggiunti manualmente (non con il codice QR)

>Non è possibile aggiungere il bridge Jeedom su più dispositivi iOS. Per usare Homebridge su più dispositivi iOS, basta condividere la casa seguendo questa procedura:

![partage](../images/partage.png)

Organizzare gli accessori in HomeKit
====================================

Gli accessori vanno organizzati correttamente in HomeKit. Bisognerà creare delle stanze in cui inserirli.


>Le stanze di Jeedom non vengono importate in Homebridge. Non dipende da Jeedom ma dalla gestione delle stanze da parte di Apple.

Il primo accessorio da "sistemare" è il bridge Jeedom. Bisogna selezionare la stanza in cui sarà collocato. Se non esiste, bisogna crearla toccando "Crea" e poi definire il nome della nuova stanza. È anche possibile assegnarle uno sfondo dedicato. Per completare la creazione della stanza, toccate "Salva".

![home-5](../images/home-5.jpg)
![home-05](../images/home-05.jpg)
![home-051](../images/home-051.jpg)

Ora non resta che sistemare tutti gli accessori nelle varie stanze.

![home-052](../images/home-052.jpg)


>La funzione "Includi nei preferiti" permette di mostrare l'accessorio nella pagina principale dell'app

![home-053](../images/home-053.jpg)

**Gli accessori vanno "sistemati" uno per uno. Se sono molti, questa parte richiederà tempo**.

La documentazione completa dell'app "Casa" di Apple è disponibile a questo indirizzo: [https://support.apple.com/it-it/HT204893](https://support.apple.com/it-it/HT204893){:target="_blank" rel="noopener"}.

Aggiungere Jeedom a Matter
===========================

Matter è uno standard per la casa connessa comune ad Apple, Google, Amazon, Samsung e altri. Oltre al bridge HomeKit, il plugin crea un **bridge Matter** che contiene i vostri dispositivi Jeedom: potete comandarli da Google Home, Amazon Alexa, Samsung SmartThings, Home Assistant o qualsiasi altra app compatibile con Matter. Tutto passa dalla vostra rete locale.

>Homebridge non è certificato Matter. Quando si aggiunge il bridge, le app avvertono che l'accessorio non è certificato: è normale.

HomeKit o Matter?
-------------------

* **Nell'app Casa (iPhone, iPad, Mac), mantenete HomeKit**: mostra più tipi di dispositivi (allarme, garage, cancelli, valvole, telecamere…).
* **Per Google Home, Amazon Alexa, Samsung SmartThings e gli altri, usate Matter.**

I due bridge funzionano contemporaneamente, con gli stessi dispositivi.

>Non aggiungete i due bridge nell'app Casa: ogni dispositivo vi apparirebbe due volte.

Cosa serve
-------------

* **Dipendenze aggiornate**: Homebridge 2.5.1 o più recente. La versione è mostrata nel banner di stato.
* **IPv6 sulla rete locale**: vedi *La rete*, subito dopo.
* **Un hub Matter**, della stessa marca dell'app:

|App|Hub domestico|
|---------------|----------------|
|Apple Home (Casa)|HomePod, HomePod mini o Apple TV 4K<br/>Da iOS 18 il bridge si può aggiungere senza hub, ma ne serve uno per comandare quando si è fuori casa|
|Google Home|Dispositivo Google che funge da hub Matter: altoparlante o schermo Nest, Google TV Streamer…|
|Amazon Alexa|Echo compatibile con Matter|
|Samsung SmartThings|Hub SmartThings compatibile con Matter|

>Thread non è necessario: riguarda solo piccoli dispositivi senza fili, non il bridge di Jeedom.

La rete
---------

Matter funziona solo in **IPv6**, sulla rete locale. Non serve una connessione Internet in IPv6: basta l'indirizzo locale che ogni apparecchio si assegna da solo (comincia con `fe80::`).

* Jeedom, gli hub e il telefono devono essere sulla **stessa rete**. Le VLAN, le reti ospiti e il routing tra reti **non sono supportati**.
* Sul vostro modem o router: IPv6 attivato sulla rete locale, isolamento Wi-Fi disattivato, multicast (mDNS) non filtrato.
* Se su Jeedom è attivo un firewall, lasciate passare mDNS (porta UDP 5353) e Matter (porta UDP 5540; se era già occupata, il log *homebridge* indica la porta usata).
* **Jeedom in un container Docker**: rete *host*, oppure *macvlan* con IPv6 attivato. In rete *bridge*, Matter non può funzionare.

Il banner di stato della pagina di configurazione verifica questi punti e indica cosa fare:

|Messaggio del banner|Cosa fare|
|---------------|----------------|
|IPv6 disattivato o senza indirizzo fe80::|Attivate IPv6 sull'interfaccia di rete indicata. Se è stato disattivato durante l'installazione di Jeedom (opzione di alcuni script per Proxmox), il banner fornisce il comando da copiare ed eseguire|
|Docker in rete «bridge»|Passate il container alla rete *host* (o *macvlan*, con IPv6 attivato)|
|I vostri hub rispondono in IPv4 ma non in IPv6|I vostri HomePod o Apple TV ci sono, ma la rete blocca IPv6 tra loro e Jeedom: controllate il router (IPv6 locale, isolamento Wi-Fi, multicast), il firewall di Jeedom e che tutto sia sulla stessa rete|
|L'ora del sistema non è sincronizzata|Regolate l'ora di Jeedom (NTP): con un'ora sbagliata l'accoppiamento può non riuscire|
|Il bridge Matter non si è avviato|Guardate gli errori nel log *homebridge_daemon*, poi riavviate il demone|

Aggiungere il bridge
---------------

I codici si trovano nella configurazione del plugin, sezione *Accoppiamento*, blocco **Matter**. Scansionate il *codice QR* o digitate il *codice di accoppiamento manuale*: il risultato è lo stesso.

![matter-non-appaire](../images/hb2-matter-non-appaire.png)

>Il codice QR di HomeKit e quello di Matter sono diversi: prendete quello del blocco **Matter**.

>Il bridge accetta il primo accoppiamento per 48 ore dopo l'avvio del demone. Trascorso questo tempo, riavviate il demone.

### Google Home

Google accetta un bridge non certificato solo se è dichiarato in un progetto a vostro nome. Si fa una volta sola, **con lo stesso account Google dell'app Google Home**:

1. Aprite la [Google Home Developer Console](https://console.home.google.com/projects){:target="_blank" rel="noopener"} e create un progetto.
2. Aggiungetevi un'integrazione *Matter* e scegliete un tipo di dispositivo (*Bridge* se è proposto).
3. In *Vendor ID* scegliete *Test VID* e poi `0xFFF1`. In *Product ID* mettete `0x8001`.
4. Salvate. Non c'è nulla da pubblicare.

Poi, nell'app Google Home: *Dispositivi* > *Aggiungi* > *Dispositivo compatibile con Matter*, quindi scansionate il codice QR.

### Amazon Alexa

Nell'app Alexa: *Dispositivi* > *+* > *Aggiungi dispositivo* > *Matter*, quindi scansionate il codice QR.

### Samsung SmartThings

Nell'app SmartThings: *+* > *Aggiungi dispositivo*, quindi scansionate il codice QR.

### Apple Home (Casa)

Da fare solo se non usate il bridge HomeKit in Casa (altrimenti tutto vi apparirà doppio):

1. *+* > *Aggiungi accessorio*, quindi scansionate il codice QR del blocco **Matter**.
2. Confermate l'aggiunta dell'accessorio non certificato.
3. Sistemate gli accessori nelle loro stanze.

>In Casa, il bridge si chiama «Matter Accessory» e non con il nome dato nel plugin: l'app non riprende questo nome. Gli accessori, invece, mantengono il loro.

Aggiungere una seconda app
--------------------------------

Uno stesso bridge Matter può essere in più app contemporaneamente. Ma **il codice QR e il codice del plugin servono solo per la prima**. Per le successive, è un'app già accoppiata a fornire un nuovo codice:

* **Casa**: nelle impostazioni del bridge, attivate la modalità di abbinamento;
* **Alexa**: nelle impostazioni del dispositivo, *Altri assistenti e app* > *Aggiungi un altro*;
* **Google Home, SmartThings**: nelle impostazioni del dispositivo, l'opzione di condivisione Matter.

Inserite subito questo codice nella nuova app: è valido solo per qualche minuto.

>In Casa, un bridge già aggiunto da un'altra app dell'iPhone si trova in *Aggiungi accessorio* > *Altre opzioni*.

Sotto i codici, il blocco **Matter** mostra le app che hanno aggiunto il bridge, con il nome che hanno dato:

![matter-appaire](../images/hb2-matter-appaire.png)

>*iOS (condivisione)* viene aggiunto automaticamente dall'iPhone o dall'iPad durante l'accoppiamento, per poter condividere il bridge con altre app. Conta nel numero di controller, ma non è un apparecchio in più. *Controller non certificato* corrisponde a un software domotico (Gladys, un plugin…).

Dispositivi inviati in Matter
-----------------------------

Non c'è altro da configurare: un dispositivo *inviato a Homebridge* va in HomeKit **e** in Matter, con gli stessi tipi generici e le stesse impostazioni.

Ogni app mostra i tipi che conosce:

|In Jeedom|Apple Home (Casa)|Google Home|Amazon Alexa|Samsung SmartThings|
|---------------|:------:|:------:|:------:|:------:|
|Luci|✔|✔|✔|✔|
|Prese, interruttori, scenari|✔|✔|✔|✔|
|Modalità, pulsanti, tapparelle senza stato|✔|✔|✔|✔|
|Tapparelle|✔|✔|✔ (4)|✔|
|Serrature|✔|Parziale (1)|✔|✔|
|Termostati|✔|✔|✔|✔|
|Ventilatori|✔|✔|✔|Parziale|
|Temperatura, umidità, luminosità, meteo|✔|✔|✔|✔|
|Porta, finestra, movimento, presenza|✔|✔|✔|✔|
|Fumo, CO|✔|✔|✔|✔|
|Perdita d'acqua, allagamento|✔|✖|✔|✔|
|Qualità dell'aria, CO2, PM2.5|✔|✔|✔ (4)|✔|
|Interruttori programmabili, campanelli|✔|✖|✔|✔|
|Garage, cancelli, finestre motorizzate|✖|Parziale (2)|✖|✔|
|Altoparlanti|✖|✔|✖|✔|
|Rubinetti, irrigazione, valvole|✖|✖|✖|✔|
|Potenza, consumo, produzione|Parziale (3)|Non verificato|✖|Non verificato|

(1) Google Home non permette di sbloccare una serratura Matter senza codice PIN.<br/>
(2) Solo nell'app Android.<br/>
(3) A partire da iOS 27, e la potenza solo sulle prese. Nella sezione Energia, i dispositivi di un bridge contano solo nel totale.<br/>
(4) Amazon non indica né l'inclinazione delle tapparelle né la CO2.

>Situazione a dicembre 2026, secondo la documentazione delle app ([Google](https://developers.home.google.com/matter/supported-devices){:target="_blank" rel="noopener"}, [Amazon](https://developer.amazon.com/docs/alexaplus/smarthome/supported-matter-device-categories.html){:target="_blank" rel="noopener"}) e i riscontri della community. Questi elenchi evolvono con gli aggiornamenti delle app: un dispositivo assente oggi può apparire più avanti, senza cambiare nulla in Jeedom.

**Cosa non viene inviato in Matter**: l'allarme, le sirene, l'immagine delle telecamere, la pressione, il rumore, gli UV, il vento, la pioggia, gli urti, la manomissione e i tipi generici «Info/Generico». Restano disponibili in HomeKit.

Dettagli per tipo di dispositivo
----------------------------

* **Luci**: accensione semplice senza *Action/Luce Slider*, dimmer con esso. Il colore e la temperatura del colore si aggiungono se il dispositivo ha l'info **e** l'azione. Una luce a colori senza azione di temperatura del colore propone comunque i bianchi: vengono inviati sotto forma di colore.
* **Scenari**: una presa per scenario, come gli interruttori di HomeKit.
* **Tapparelle**: posizione, senso del movimento e inclinazione delle lamelle (una sola in Matter: quella orizzontale se il dispositivo le ha entrambe). Il pulsante di arresto usa *Action/Tapparella Pulsante Stop*; senza questo comando non fa nulla.
* **Tapparelle senza stato**: una presa per pulsante (Su, Giù, Stop) che si spegne da sola.
* **Serrature**: bloccare e sbloccare. Senza *Action/Serratura Pulsante Chiudi*, il blocco viene rifiutato dall'app e non viene inviato nulla.
* **Ventilatori**: spento, basso (33 %), medio (66 %), alto (100 %), e la velocità in % con *Action/Ventilatore Velocità di rotazione*.
* **Garage, cancelli, finestre motorizzate**: aprire e chiudere. L'arresto viene rifiutato (Jeedom non ha un tipo generico per questo), e una finestra non può essere portata a una percentuale. Con un pulsante toggle, l'impulso non viene inviato se lo stato richiesto è già raggiunto.
* **Rubinetti, irrigazione, valvole**: aprire e chiudere. La durata richiesta dall'app viene inviata a *Action/Valvola generica Durata* se esiste.
* **Termostati**: il setpoint e le modalità Riscaldamento e Spento, più Raffreddamento se è configurato nella personalizzazione delle modalità del plugin. Non c'è la modalità Auto, perché Matter richiede per essa due setpoint: la modalità Auto o manuale di Jeedom viene mostrata come Riscaldamento (o Raffreddamento, se il termostato sta raffreddando). Riscaldamento avvia la modalità Riscaldamento configurata o, in mancanza, la modalità Auto. Una modalità senza comando viene rifiutata.
* **Termostati HC**: i due setpoint, e le modalità scelte nella personalizzazione delle modalità del plugin. Una modalità senza comando viene rifiutata, e Auto non viene proposto se è nascosto. Matter impone un setpoint di raffreddamento almeno uguale a quello del riscaldamento.
* **CO**: l'allarme, e il livello in ppm se il dispositivo ce l'ha. Un rilevatore di fumo e di CO dà due accessori.
* **Qualità dell'aria**: la qualità, con le stesse soglie di HomeKit, più il livello di CO2 (ppm) o di PM2.5 (µg/m³) se il dispositivo ce l'ha.
* **Interruttori programmabili e campanelli**: un solo accessorio per dispositivo, con un pulsante per numero. Nelle automazioni sono proposte solo le pressioni configurate (singola, doppia, lunga). Un campanello è un pulsante a pressione singola.
* **Pulsanti e Azione/Generico**: una presa che si spegne da sola.
* **Modalità**: una presa per modalità, accesa quando è quella attuale. Spegnendola si torna alla modalità precedente.
* **Altoparlanti**: volume, e disattivare o riattivare l'audio.
* **Potenza, consumo e produzione**: aggiunti all'accessorio quando il dispositivo ha una sola cosa da comandare (presa, luce, tapparella…). Altrimenti (contatore, trifase…) hanno un proprio accessorio. *Info/Produzione di energia elettrica* esiste solo in Matter. Un consumo senza potenza non viene seguito in Matter.
* **Batteria**: il livello e la carica sono aggiunti a ogni accessorio del dispositivo.
* **Meteo**: temperatura e umidità.

>Dopo un comando, l'app mostra subito lo stato richiesto. Se il dispositivo non ha seguito, il suo vero stato ritorna qualche secondo dopo (20 secondi per una serratura).

Nome, stanza e modifiche
---------------------------

* **Nome**: quello del dispositivo, o il suo nickname. Matter lo limita a 32 caratteri, e una lettera accentata conta doppio: un nome troppo lungo viene tagliato.
* **Stanza**: le stanze di Jeedom non vengono trasmesse, bisogna sistemare gli accessori in ogni app. Per orientarsi, la stanza e il nome Jeedom sono indicati nel *produttore* dell'accessorio.
* **Identifica**: se l'app propone di identificare un accessorio, il suo nome viene scritto nel log *homebridge_daemon* e mostrato nella pagina di configurazione del plugin se è aperta.
* **Riavvio del demone**: gli accessori riprendono lo stato attuale di Jeedom.
* **Dispositivo rimosso, disattivato o deselezionato**: scompare anche da Matter al riavvio successivo.
* **Potenza, consumo o batteria aggiunti a un dispositivo già in Matter**: non appaiono da soli, e il log lo indica. Deselezionate il dispositivo, riavviate il demone, selezionatelo di nuovo e riavviate ancora. Bisognerà rimetterlo nella sua stanza.
* **Numero di accessori**: il limite di 149 del bridge HomeKit resta lo stesso, perché i due bridge condividono gli stessi dispositivi.

Rimuovere o ricreare il bridge Matter
---------------------------------

Per non usare più un'app, eliminate semplicemente il bridge al suo interno. Se non è più in alcuna app, riavviate il demone: il codice QR del plugin può servire di nuovo. Con Casa può restare una traccia: eliminatela anche in Impostazioni dell'iPhone > Generali > Accessori Matter (o *Matter* > *Accessori* secondo la versione di iOS).

Per ripartire da zero, usate il pulsante *Riparare Matter* della sezione *Assistenza tecnica*: viene creato un nuovo bridge, con un nuovo codice QR. Il bridge HomeKit non viene toccato. Rimuovete prima il vecchio bridge da **tutte** le app.

Installare plugin per Homebridge
=====================================

>Attenzione: riservato agli utenti avanzati che capiscono l'inglese.

A volte i tipi generici non bastano per integrare un dispositivo, perché il suo comportamento non è **generico** ma davvero **specifico**, oppure perché in Jeedom non esiste un plugin per integrarlo. In questi casi potete ricorrere a un "*plugin per Homebridge*".

>**Attenzione al vocabolario**: come avrete capito, è facile confondersi con la parola plugin... di quale plugin si parla? Per Jeedom? Per Homebridge? Sono state quindi scelte queste denominazioni:

* ***Plugin per Homebridge***: modulo che si aggiunge a Homebridge per collegarsi al vostro dispositivo.
* ***Plugin Homebridge***: il plugin Jeedom che si chiama Homebridge, installato su Jeedom dal Market.
* ***Plugin Jeedom xxx***: un plugin xxx installato su Jeedom dal Market (o altrove)

Il software Homebridge è stato infatti progettato in modo modulare e vi si possono aggiungere dei moduli (plugin) che si collegano direttamente ai vostri dispositivi (un esempio è il *plugin per Homebridge* chiamato homebridge-camera-ffmpeg, già incluso nelle dipendenze, che permette di importare le telecamere del *plugin Jeedom Camera*). Un altro esempio sono i plugin
e homebridge-alexa (anch'essi preinstallati), che sono un po' diversi dagli altri; potete consultare il [Tutorial per homebridge-gsh sulla Community (in francese)](https://community.jeedom.com/t/tuto-homebridge-et-google-smart-home/13855){:target="_blank" rel="noopener"} e il [Tutorial per homebridge-alexa sulla Community (in francese)](https://community.jeedom.com/t/homebridge-et-homebridge-alexa-question-sur-les-noms/66104/15){:target="_blank" rel="noopener"}.

![schema partiel](../images/partialSchema.png)

>Alcuni *plugin per Homebridge* offrono anche Matter: è indicato nella loro documentazione. I loro dispositivi possono allora avere un proprio codice QR Matter.

Primo metodo (dalla configurazione del plugin)
----------------

>Questo metodo si può usare sia da casa (in locale) sia a distanza, perché usa la normale interfaccia di Jeedom.

Per aggiungere un *plugin per Homebridge*, bisogna prima trovare quello adatto... Cercate in questo elenco: [http://www.homebridge.io](http://www.homebridge.io){:target="_blank" rel="noopener"}, poi in "Find a plugin" (ce ne sono centinaia!!). Forse ne troverete diversi: confrontateli e guardate quelli aggiornati di recente, quelli ancora attivi e quelli con le funzioni che desiderate.
![findAPlugin.png](../images/findAPlugin.png)

Una volta trovato quello adatto, andate nella configurazione del *plugin Homebridge* e cliccate sul pulsante "*Plugin per Homebridge*". ![bouton-plugins](../images/hb2-bouton-plugins.png)

Digitate il nome del plugin (con o senza homebridge- all'inizio, oppure @autore/homebridge-xxx per un plugin pubblicato con il nome del suo autore), cliccate su "Cerca", verificate sulla scheda che si dichiari compatibile con la vostra installazione, poi cliccate su "Installare".

![fenetre-plugins](../images/hb2-fenetre-plugins.png)

Primo passo fatto ;-) Sulla pagina GitHub del *plugin per Homebridge* che avete trovato c'è probabilmente un comando del tipo npm install ... **non eseguitelo!** Questo primo passo l'ha già fatto per voi :-) (alcuni spiegano anche come installare Homebridge: come immaginate, anche questo è già fatto...)

![noNPM](../images/noNPM.png)

Secondo passo: bisogna fornire la configurazione del *plugin per Homebridge*... Sul loro GitHub, la maggior parte dei plugin indica una struttura JSON di configurazione. Se il plugin offre un modulo in Config-UI-X (pulsante *Configurare* in *Plugin per Homebridge*), è la via più semplice, dalla rete locale. Altrimenti bisogna copiarla in un nuovo blocco della scheda **Piattaforme** o **Accessori** (pulsante *Piattaforme e accessori* della configurazione del plugin Homebridge, poi *Aggiungi una piattaforma* o *Aggiungi un accessorio*).

![bouton-plateformes](../images/hb2-bouton-plateformes.png)

![fenetre-plateformes](../images/hb2-fenetre-plateformes.png)

È possibile che il *plugin per Homebridge* non sia una piattaforma ma un accessorio

![thisIsAccessory](../images/thisIsAccessory.png)![thisIsPlatform](../images/thisIsPlatform.png)

In questo caso, bisogna aggiungerlo negli **Accessori aggiuntivi**

>Attenzione: bisogna copiare solo l'oggetto platform (un oggetto comincia con { e finisce con }), non tutto l'array platforms (con la s!!). (Idem per accessories e accessory)

![onlyPlatform](../images/onlyPlatform.png)![onlyAccessory](../images/onlyAccessory.png)

>Ogni piattaforma (o accessorio) ha il proprio blocco: per aggiungerne un'altra cliccate su *Aggiungi una piattaforma*, non c'è più alcun separatore da mettere.

>Attenzione: il formato JSON è piuttosto difficile da scrivere; copiate bene le " e le , a fine riga, ecc.!!! Ogni blocco viene controllato durante la digitazione e indica l'errore.

![bloc-erreur](../images/hb2-bloc-erreur.png)

Una volta copiata, bisogna adattarla al vostro sistema... modificare login/password, chiavi, IP, ecc. (non posso aiutarvi per questa parte... ogni *plugin per Homebridge* ha le sue particolarità... bisogna leggere bene le istruzioni sul GitHub del plugin in questione...).

Quando è fatto, potete salvare e riavviare il demone... e pregare ;-) No, in realtà bisogna guardare il log homebridge_daemon, che vi indicherà se ci sono errori (di norma le righe cominciano con il nome del plugin tra parentesi quadre...).

![logEx](../images/logEx.png)

Se ci sono errori, in genere è un problema di password, di chiave o di IP... controllate i vostri dati e il GitHub per vedere come ottenerli. Se ancora non risolvete, potete scrivere un post sulla Community con il tag **#plugin-homebridge** perché io veda se tutto mi sembra coerente... se lo è, molto probabilmente vi rimanderò al GitHub del *plugin per Homebridge* in questione per fare le domande a loro (in inglese...). **(Capirete che non posso fare supporto per centinaia di plugin sviluppati da tante persone in tutto il mondo...)**

Se tutto va bene, ecco: avete configurato il vostro *plugin per Homebridge*! Buon divertimento ;-)

Secondo metodo (dall'interfaccia Config-UI-X)
--------------------------------------------------------

>Questo metodo si può usare solo da casa (in locale), perché questa interfaccia usa una porta diversa da Jeedom (33221) e quindi, per impostazione predefinita, non sarà raggiungibile (per esempio tramite il DNS Jeedom) senza inoltro della porta (sconsigliato!) o reverse proxy (già meglio :))

Da poco l'interfaccia **Config-UI-X** è stata aggiunta al *plugin Homebridge*; è accessibile con il pulsante seguente:

![bouton-configuix](../images/hb2-bouton-configuix.png)

Il plugin si può installare anche dalla scheda "Plugin" di questa interfaccia; cercate nella barra in alto:

![cuixPlugins](../images/cuix-plugins.png)

E cliccate su "installa".

![pluginEx](../images/pluginEx.png)

Una volta installato il *plugin per Homebridge*, o non prevede delle Impostazioni (in questo caso cliccate su "Apri l'editor di config" e fate riferimento al primo metodo per le regole di scrittura nel file di configurazione JSON (tranne il \| ovviamente))

![manualPlugin](../images/manualPlugin.png)

oppure prevede un pulsante "Impostazioni" per aiutarvi a configurarlo (purtroppo in inglese, non ancora traducibile):

![pluginExOK](../images/pluginExOK.png)

Una volta terminata la configurazione, cliccate su Salva in fondo a questa finestra.

![enregistrer](../images/enregistrer.png)

Ora basta riavviare il demone perché la nuova configurazione venga applicata; potete farlo in Jeedom oppure nell'interfaccia con il pulsante di accensione in alto a destra

![immagine](https://user-images.githubusercontent.com/28622481/211325734-f348d49f-da65-4e16-a79d-2898fa191ba0.png)



Risoluzione dei problemi
=================

Supporto
-------
**Vi preghiamo di passare dal forum, di creare *un* argomento per richiesta e di leggere gli altri argomenti se somigliano al vostro (quelli creati dopo l'uscita di questo plugin, è logico :-))**

Punto importante per multipresa/multirelè
------------------------------------------

>I riferimenti allo stato nelle azioni sono fondamentali se avete un dispositivo con più stati simili (multipresa, multirelè)!! Altrimenti non è possibile collegare lo stato alle sue azioni.

Per un "virtuale":

![RefEtat](../images/reference-etat.png)

Per un accessorio fisico (Dimmer 2 di Fibaro, per esempio):

![Dimmer](../images/ref2.png)

Domande frequenti
----

**-> Il bridge Homebridge non appare nell'app Casa!**

>Verificate che lo stato del demone Homebridge sia OK.

![demon-homebridge.png](../images/demon-homebridge.png)

>Per aggiungere Jeedom a HomeKit tramite un'app compatibile (per esempio Casa o Eve), verificate che il dispositivo iOS sia collegato alla stessa rete di Jeedom. (Non ci può essere **alcun routing** tra Jeedom e il dispositivo iOS)

![page-configuration](../images/hb2-matter-page-configuration.png)

**-> Il demone Homebridge non vuole avviarsi!**

>Verificate di avere l'ultima versione delle dipendenze. In caso di dubbio, potete reinstallarle cliccando su "Rivivere". Se la reinstallazione delle dipendenze non funziona o indica un errore nel log delle dipendenze, aprite la sezione *Assistenza tecnica* in fondo alla pagina di configurazione del plugin e cliccate su *Riparare e reinstallare*.

![dependances-homebridge](../images/dependances-homebridge.png)

**-> Il mio dispositivo non appare in Homebridge!**

>Verificate che la casella "Invia a Homebridge" sia selezionata nella configurazione della stanza del plugin Homebridge.

**-> La casella "Invia a Homebridge" è selezionata ma il mio dispositivo continua a non apparire!**

>Verificate nella configurazione del dispositivo che sia attivato e in una stanza.

<br/>

>Verificate che i tipi generici siano configurati bene. Ogni dispositivo inviato a Homebridge deve avere almeno un tipo generico "Stato".

![ypegelumi](../images/ypegelumi.png)

>Guardate il dispositivo nella finestra della sua stanza. Se è in rosso, un errore ha impedito di crearlo all'avvio del demone: è indicato sulla sua scheda. Se era già in Casa, vi resta con «Nessuna risposta», con la sua stanza e le sue automazioni, fino alla correzione. Gli altri dispositivi non sono coinvolti.

**-> Il mio Homebridge non esegue i comandi!**

>Bisogna tenere aggiornato il plugin. Verificate il tipo generico del comando.

**-> Ricevo lo stato di un dispositivo ma non riesco a comandarlo!**

>Verificate che i tipi generici siano configurati bene. Deve esserci coerenza tra i tipi. Se avete il tipo "Info/Stato illuminazione", verificate che le azioni siano di tipo "Action/Luce Pulsante On", ecc. Vedi anche il riferimento allo stato (il punto importante qui sopra)

**-> Il messaggio "Nessuna risposta" appare nell'app Casa o Eve su diversi dispositivi**

![sans-reponse](../images/sans-reponse.png)

1. Riavviate il vostro iPhone, iPad o Mac (quello che indica "Nessuna risposta"). Se non si risolve, passate al punto successivo.
2. Se avete degli hub HomeKit (iPad (se vecchia architettura HomeKit)/Apple TV/HomePod), riavviateli tutti!
3. Se non avete alcun hub HomeKit (iPad (se vecchia architettura HomeKit)/Apple TV/HomePod), verificate di essere collegati alla stessa rete di Jeedom. (Il protocollo HomeKit non supporta il routing)
4. Se non si risolve, riavviate il vostro modem/router.
5. Se non si risolve, verificate che il demone sia attivo. Se non lo è, riavviatelo. Verificate che non ci siano errori nel log.
6. Se non si risolve, avviate una riparazione: pulsante *Riparare* della sezione *Assistenza tecnica* (da aprire) in fondo alla configurazione del plugin (bisogna rimuovere il bridge da Casa).
7. Se non si risolve, avete un problema di rete: assicuratevi di attivare il multicast/multicast DNS/mDNS su tutto il percorso tra Jeedom, il vostro iPhone/iPad/... e l'hub HomeKit (iPad (se vecchia architettura HomeKit)/Apple TV/HomePod). Nessun routing tra questi tre dispositivi è supportato. Provate anche il parametro IGMP Snooping: se è attivo, disattivatelo e viceversa (ma mantenete la coerenza tra i vostri apparati).

**-> L'aggiunta del bridge Matter fallisce o il bridge non viene trovato**

1. Guardate il banner di stato del plugin: verifica IPv6, Docker, l'ora del sistema e l'avvio del bridge.
2. Verificate che il telefono, l'hub e Jeedom siano sulla stessa rete (niente VLAN, niente rete ospiti, niente VPN attiva sul telefono).
3. Verificate di scansionare il codice QR del blocco **Matter**, non quello di HomeKit.
4. Il bridge è già in un'altra app? Il codice del plugin serve solo per la prima: vedi *Aggiungere una seconda app*.
5. Il demone è in funzione da più di due giorni senza che il bridge sia stato aggiunto? Riavviatelo: il bridge accetta un primo accoppiamento solo nelle 48 ore dopo il suo avvio.
6. Con Google Home, verificate il progetto nella Google Home Developer Console: stesso account Google, *Vendor ID* `0xFFF1` e *Product ID* `0x8001`.
7. Come ultima risorsa, *Riparare Matter* nella sezione *Assistenza tecnica*, poi aggiungete il bridge con il nuovo codice QR.

**-> Un dispositivo è in HomeKit ma non nella mia app Matter**

>Forse l'app non conosce questo tipo di dispositivo: vedi la tabella del capitolo *Dispositivi inviati in Matter*. Se il tipo è supportato, verificate nel log homebridge_daemon che non ci siano errori nella creazione dell'accessorio.

**-> I miei dispositivi appaiono due volte in Casa**

>I bridge HomeKit e Matter sono stati aggiunti entrambi in Casa. Rimuovetene uno (mantenete preferibilmente HomeKit).

**-> Un comando fallisce o lo stato torna indietro**

>Guardate il log homebridge_daemon: se il comando non esiste in Jeedom, indica « rien n'est envoyé » (non viene inviato nulla) e il tipo generico mancante.

>Nei log ci sono molte informazioni; il prossimo capitolo vi spiega come analizzarli.

Interpretazione dei log di Homebridge
-----------------------------------

<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 1 (111)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ Accessoire visible, pas coché pour Homebridge
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ KO : Accessoire Ignoré
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>L'accessorio 1 è visibile ma la casella "Invia a Homebridge" non è selezionata. L'accessorio non sarà quindi aggiunto a Homebridge.

<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 2 (222)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ Nouvel accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ OK : Ajout de l'accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>
o
<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 2 (222)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ OK :  Mise à jour de l'accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>L'accessorio 2 è visibile e la casella "Invia a Homebridge" è selezionata. L'accessorio sarà quindi aggiunto a Homebridge.

<pre><code>----
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 3 (333)
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Info/Prise Etat"
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] │ Accessoire sans Type Générique
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] │ KO : Accessoire Ignoré
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>L'accessorio 3 è visibile e la casella "Invia a Homebridge" è selezionata. Ma non c'è alcun tipo generico "Stato" (o non è visibile). L'accessorio non sarà quindi integrato in Homebridge. Per correggere, aggiungete il tipo generico "Info/Presa Stato" all'accessorio (o selezionate la casella "visibile").

<pre><code>----

[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 4 (444)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Info/Lumière Etat" ou "Info/Lumière Couleur"
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Action/Prise Bouton On" ou reférence à l'état non définie sur la commande On
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] │ Nouvel accessoire (Accessoire 4)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] │ OK : Ajout de l'accessoire (Accessoire 4)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>C'è un'incoerenza tra i tipi generici. I tipi "azione" non corrispondono al tipo "info". Per correggere, modificate i tipi generici dell'accessorio mantenendo la coerenza tra i tipi azione e info.

<pre><code>----
HAP Warning: Characteristic E863F129-079E-48FF-8F27-9C2605A29F52 not in required or optional characteristics for service 00000080-0000-1000-8000-0026BB765291. Adding anyway.
----</code></pre>

>Questo avviso può essere ignorato.

<pre><code>----
sh: 1: homebridge: not found
----</code></pre>

>Le dipendenze di Homebridge non sono installate o mancano dei file. Cliccate su "Rivivere"

![dependances-homebridge](../images/dependances-homebridge.png)

<pre><code>----
[12/25/2026, 4:10:00 AM] [Jeedom] [INFO] [Commande de Matter] Nom:Volet salon(d1383075-0a3a-4bd7-bc78-4d8510e04a62):40%
[12/25/2026, 4:10:01 AM] [Jeedom] [INFO] [Commande envoyée à Matter] Cause de modif: "Etat" (1796) Envoi position:40% dans Volet salon
----</code></pre>

>La prima riga è una richiesta proveniente da un'app Matter. La seconda è uno stato di Jeedom inviato a Matter, con il comando Jeedom che l'ha provocato e il suo ID.

<pre><code>----
[12/25/2026, 4:10:00 AM] [Jeedom] [INFO] [Matter] Lampe bureau : état remis à jour (onOff, levelControl)
----</code></pre>

>Lo stato della lampada era cambiato mentre il demone era fermo: è stato corretto all'avvio.


Esempi di configurazione
=========================

Luce
-------

Tipo di accessorio: Dimmer 2 di Fibaro (Z-Wave)

![lumiere](../images/lumiere.png)

Tipo di accessorio: Doppio contatto di Nodon (EnOcean)

![lumiere-2](../images/lumiere-2.png)

Se si usano entrambi i contatti, copiate i tipi generici di On-1 su On-2, di Off-1 su Off-2 e di Etat-1 su Etat-2.

**Esempio di luce semplice con 3 comandi: info di stato binario (0 o 1)/pulsante accendi/pulsante spegni:**

|Tipo generico|A quale comando applicarlo|
|--------------|-----------------------------|
|Info/Stato illuminazione|Al comando info che indica lo stato binario della luce<br/>0 = Spento<br/> 1 = Acceso|  
|Action/Luce Pulsante On|Al comando che accende la luce|
|Action/Luce Pulsante Off|Al comando che spegne la luce|

<br/>
**Esempio di luce dimmerabile (stato e luminosità separati):**

|Tipo generico|A quale comando applicarlo|
|--------------|-----------------------------|
|Info/Stato illuminazione|Al comando info che indica lo stato binario della luce<br/>0 = Spento<br/> 1 = Acceso<br/>**Questo tipo generico DEVE essere usato, altrimenti il dispositivo non sarà considerato una luce!**|
|Info/Luce Luminosità|Al comando info che indica il valore della luminosità|
|Action/Luce Slider|Al comando azione che varia la luminosità|
|Action/Luce Pulsante On|Al comando che accende la luce|
|Action/Luce Pulsante Off|Al comando che spegne la luce|

<br/>
**Esempio di luce dimmerabile, con un solo comando che fornisce stato e luminosità:**

|Tipo generico|A quale comando applicarlo|
|--------------|-----------------------------|
|Info/Stato illuminazione|Al comando info che indica il valore della luminosità, che indica anche se è accesa:<br/>0 = Spento<br/> diverso da 0 = Acceso<br/>**Questo tipo generico DEVE essere usato, altrimenti il dispositivo non sarà considerato una luce!**|
|Action/Luce Slider|Al comando azione che varia la luminosità|
|Action/Luce Pulsante On|Al comando che accende la luce|
|Action/Luce Pulsante Off|Al comando che spegne la luce|

Temperatura e igrometria
---------------------------

Tipo di accessorio: Sonda Oregon (RFXCOM) e Xiaomi Aqara

![temperature](../images/temperature.png)

Sensore di apertura
----------------------

Tipo di accessorio: Sensore Fibaro (Z-Wave)

### Finestra #

![fenetre](../images/fenetre.png)

Se si usa un sensore di temperatura, impostate "Info/Temperatura" sul comando Temperatura.

### Porta #

![porte](../images/porte.png)

Se si usa un sensore di temperatura, impostate "Info/Temperatura" sul comando Temperatura.

Sensore di perdite
------------------

Tipo di accessorio: Sensore Fibaro (Z-Wave)

![fuite](../images/fuite.png)

Rilevatore di fumo
--------------------

Tipo di accessorio: Sensore Fibaro (Z-Wave)

![fumee](../images/fumee.png)

Tapparelle
----------------- 

Tipo di accessorio: Fibaro FGR-222 (Z-Wave)

![volet](../images/volet.png)

Porta del garage
-----------------

Tipo di accessorio: Aeotec - Controller per porta del garage (GEN5) (Z-Wave)

![garage](../images/garage.png)

Interruttore programmabile
-----------------------

### Interruttore programmabile multivalore #

Tipo di accessorio: NODON Interruttore da parete Z-Wave Plus

![bouton](../images/bouton.png)

La tabella qui sopra indica i valori restituiti dall'interruttore per ogni tipo di pressione. Bisogna riportare questi valori nei parametri del plugin.

![tg-inter](../images/tg-inter.png)

Ecco il risultato nell'app Casa:

![inter01](../images/inter01.png)
![inter02](../images/inter02.png)

Tipo di accessorio: Pulsante semplice Click Xiaomi Aqara

![bouton-xiaomi](../images/bouton-xiaomi.png)

### Interruttore programmabile binario #

Questo tipo generico ha 3 opzioni (clic singolo, clic lungo e doppio clic). L'accessorio deve avere un comando info per ogni tipo generico. Questo comando deve essere binario.

Tipo di accessorio: NODON Interruttore da parete EnOcean

L'interruttore EnOcean di NODON ha 4 informazioni (bt1, bt2, bt3 e bt4). Ognuna è di tipo binario:

![enocean](../images/enocean.png)

Ecco i parametri per questo accessorio:

![tg-bouton02](../images/tg-bouton02.png)

Homebridge creerà 1 accessorio con 4 pulsanti:

![bt01](../images/bt01.png)

Tipo di accessorio: EDISIO interruttore a 4 pulsanti:

Questo accessorio ha 2 azioni per pulsante, ma con 2 ID binari diversi (1 ID per azione).

![edisio](../images/edisio.png)

Ecco i parametri per questo accessorio:

![edisio02](../images/edisio02.png)

Homebridge creerà 1 accessorio con 4 pulsanti e 2 azioni per pulsante:

![edisio03](../images/edisio03.png)

Pulsante
------------------------------------------------

Questo tipo generico è usato dagli accessori che non hanno bisogno di un ritorno di stato. Il pulsante è l'esempio perfetto.
In questo esempio, una semplice pressione del pulsante avvia uno script (con il plugin Script).

Il pulsante sarà creato con il plugin Virtuale.

![BP](../images/bp.png)

Ecco i parametri per questo accessorio:

![TGBP](../images/tgbp.png)

Nell'app Casa, il pulsante è rappresentato come un interruttore. Toccandolo si avvia lo script e l'interruttore torna su OFF (0) da solo.

>I comandi della telecamera (zoom avanti, zoom indietro, su, giù, sinistra, destra, preset) e gli Azione/Generico (di tipo "Predefinito") sono creati automaticamente come pulsanti.

Virtuale
--------

Tipo di accessorio: Interruttore bistabile con il plugin Virtuale

![virtuel](../images/virtuel.png)

![virtuel-tg](../images/virtuel-tg.png)

Telecamera
------

Homebridge supporta le telecamere.

![camera2.](../images/camera2.png)

Toccando l'immagine della telecamera desiderata, la si vede a schermo intero e in diretta!

![camera3](../images/camera3.png)

Secondo la configurazione hardware, la qualità della trasmissione può variare. Per esempio, su un NUC gen7 core i7 è quasi in diretta! La latenza è molto bassa.

### Notifica con foto #
Le telecamere possono mostrare una notifica quando un sensore di presenza rileva un movimento.

![notif](../images/notif.jpg)

**Prima di iOS 13**: la telecamera e il sensore dovevano essere configurati nella stessa stanza e le notifiche del sensore dovevano essere attive.

**Da iOS 13**: il sensore di movimento deve far parte dello stesso dispositivo. Per aggirare il problema bisogna:
1. Aggiungere *"motion":true,* nel **JSON della telecamera** come nell'esempio (questo creerà un sensore di movimento e un interruttore "virtuali" nella telecamera. Azionando l'interruttore, si attiva il sensore integrato nella telecamera).
2. Creare un'**automazione** in Casa che attivi l'interruttore della telecamera quando si attiva il sensore di movimento di Jeedom.
3. **Attivare le notifiche** nella telecamera (ingranaggio > Notifiche).
4. Fate scattare il sensore di movimento di Jeedom: ricevete una notifica

<pre><code>
{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Salon",
	 "motion":true,
         "videoConfig":{
            [...]
         }
      }
   ]
}
</code></pre>

> Maggiori informazioni (in inglese) qui: [Wiki Homebridge-Camera-FFMPEG](https://sunoo.github.io/homebridge-camera-ffmpeg/automation/switch.html)

### Esempi di configurazione #

Le telecamere descritte qui sotto sono state testate, quindi funzionano in Homebridge.

Le telecamere si integrano con il pulsante rosso "Piattaforma Homebridge aggiuntiva".

![plateforme-hb](../images/plateforme-hb.png)

Basterà poi aggiungere le telecamere configurate dal menu "Casa" dell'app "Casa": toccate il pulsante "+", poi "Aggiungi accessorio". Scansionate il codice PIN Homebridge del plugin e selezionate la telecamera da aggiungere (attenzione: non bisogna scansionare il codice QR, altrimenti apparirà il messaggio "Accessorio già aggiunto" e l'aggiunta non sarà possibile).

>Da homebridge-camera-ffmpeg > 2.0.0 le telecamere vengono aggiunte automaticamente, non serve più aggiungerle manualmente!!!

### Foscam C1 #

>Questa telecamera dà problemi a causa di una dimensione dei pixel non conforme, quindi è quasi impossibile farla funzionare correttamente: è sconsigliata!

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Salon",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:554/videoMain",
            "stillImageSource":"-i http://192.168.1.121:88/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30,
            "vcodec": "h264"
         }
      }
   ]
}</code></pre>

Sostituite xxx.xxx.xxx.xxx con l'indirizzo IP della telecamera, login con il login della telecamera e password con la password della telecamera.

### Foscam C1 V2 #

>Questa telecamera dà problemi a causa di una dimensione dei pixel non conforme, quindi è quasi impossibile farla funzionare correttamente: è sconsigliata!

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Il suo nome",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:Portrtsp/videoMain",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:Port/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30
         }
      }
   ]
}</code></pre>

Sostituite xxx.xxx.xxx.xxx con l'indirizzo IP della telecamera, login con il login della telecamera e password con la password della telecamera.

### Foscam FI9821P #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"il suo nome",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:Port/videoMain",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:Port/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30
         }
      }
   ]
}</code></pre>

Sostituite xxx.xxx.xxx.xxx con l'indirizzo IP della telecamera, login con il login della telecamera e password con la password della telecamera.

### Foscam FI9803 V3 #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Il suo nome",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:Portrtsp/videoMain",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:Port/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30
         }
      }
   ]
}</code></pre>

### wanscam rtsp HW0043 #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Arrière",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:554/1",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx/web/tmpfs/snap.jpg",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30,
            "vcodec": "h264"
         }
      }
   ]
}</code></pre>

Sostituite xxx.xxx.xxx.xxx con l'indirizzo IP della telecamera, login con il login della telecamera e password con la password della telecamera.

### Dlink DCS-5020L #

<pre><code>{
  "platform": "Camera-ffmpeg",
  "cameras": [
	{
	  "name": "Camera Cellier",
	  "videoConfig": {
		"source": "-f mjpeg -i http://login:password@xxx.xxx.xxx.xxx/mjpeg.cgi",
		"stillImageSource": "-f mjpeg -i http://login:password@xxx.xxx.xxx.xxx/image/jpeg.cgi",
		"maxStreams": 2,
		"maxWidth": 640,
		"maxHeight": 480,
		"maxFPS": 30,
            "vcodec": "h264"
	  }
	}
  ]
}
</code></pre>

Sostituite xxx.xxx.xxx.xxx con l'indirizzo IP della telecamera, login con il login della telecamera e password con la password della telecamera.

### DCS-932L #

<pre><code> {
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera Garage1",
         "videoConfig":{
            "source":"-i http://login:password@xxx.xxx.xxx.xxx:port/video.cgi",
 "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:port/image.jpg",
           "maxStreams":5,
     "maxWidth": 1280,
      	"maxHeight": 720,
"vcodec": "h264_omx",
            "maxFPS":30
         }
      }
   ] 
} 
</code></pre>

Sostituite xxx.xxx.xxx.xxx con l'indirizzo IP della telecamera, login con il login della telecamera e password con la password della telecamera. Grazie a gui59169 per l'integrazione di questa telecamera.

###  Synology Surveillance Station #

<pre><code> {
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Salon",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:554/Sms=CAMID.unicast",
            "stillImageSource":"-rtsp_transport tcp -i rtsp://login:password@IP:554/Sms=CAMID.unicast -updatefirst",
            "maxStreams":2,
            "maxWidth":2688,
            "maxHeight":1520,
            "maxFPS":20,
            "vcodec": "h264"
         }
      }
   ]
}
</code></pre>

Sostituite xxx.xxx.xxx.xxx con l'indirizzo IP della telecamera, login con il login della telecamera e password con la password della telecamera. Grazie a mguyard per l'integrazione di questa telecamera.

In Surveillance Station, clic destro sulla telecamera e poi scegliere "Share streaming Path"

### Netatmo Welcome #

Questa telecamera diventerà ufficialmente compatibile con HomeKit nel corso del 2018.
La sua integrazione in Homebridge è comunque possibile.

<pre><code>{
  "platform": "Camera-ffmpeg",
  "cameras": [
		{
		"name": "Camera Name",
	  "videoConfig": {
			"source": "-i http://xxx.xxx.xxx.xxx/Local_Access_Key/live/files/high/index.m3u8",
			"stillImageSource": "-i http://xxx.xxx.xxx.xxx/Local_Access_Key/live/snapshot_720.jpg",
		"maxStreams": 2,
     "maxWidth": 1280,
      	"maxHeight": 720,
			"maxFPS": 30
			}
		}
	]
}</code></pre>


Sostituite xxx.xxx.xxx.xxx con l'indirizzo IP della telecamera e Local_Access_Key -> vedi nel plugin Camera l'URL di cattura /Local_Access_Key/live/snapshot_720.jpg.

![camera](../images/camera.png)

### Configurare più telecamere (o piattaforme) #

Per configurare più piattaforme basta mettere ogni configurazione in un proprio blocco (*Aggiungi una piattaforma*).
Per configurare più telecamere, bisogna metterle entrambe nell'array "**cameras**" separate da una virgola (o, per semplicità, in una nuova platform: "Camera-ffmpeg", saranno unite automaticamente).

<pre><code>{
  "platform": "Camera-ffmpeg",
  "cameras": [
	{
	  "name": "Cellier 1",
	  "videoConfig": {
		"source": "-f mjpeg -i http://login:password@adresseIP/mjpeg.cgi",
		"stillImageSource": "-f mjpeg -i http://login:password@adresseIP/image/jpeg.cgi",
		"maxStreams": 2,
		"maxWidth": 640,
		"maxHeight": 480,
		"maxFPS": 30,
            "vcodec": "h264"
	  }
	},{
	  "name": "Salon 1",
	  "videoConfig": {
		"source": "-i http://adresseip/xxxxxxx/live/files/high/index.m3u8",
		"stillImageSource": "-i http://adresseIP/xxxxxx/live/snapshot_720.jpg",
		"maxStreams": 2,
     "maxWidth": 1280,
      	"maxHeight": 720,
			"maxFPS": 30
	  }
	}
  ]
}</code></pre>

E, in un altro blocco:

<pre><code>{
    "platform": "Alexa",
    "name": "Alexa",
    "username": "....",
    "password": "...."
}</code></pre>

**Questo vale anche per qualsiasi altra piattaforma, come il termostato NEST, Alexa o Google Smart Home, per esempio.**

### Migrazione delle telecamere a homebridge-camera-ffmpeg > 2.0.0 #

Dall'ultima versione del plugin homebridge-camera-ffmpeg, le telecamere appaiono automaticamente in Casa senza bisogno di aggiungerle manualmente. Tuttavia, se le avevate già aggiunte manualmente, avrete dei doppioni. Ecco la procedura per individuare la vecchia telecamera ed eliminarla da Casa:

![ProcedureMigrationCameras](../images/migrationCameras.png)

(questa procedura appare anche nella configurazione di Homebridge se il demone è avviato e non avete ancora cliccato su "J'ai fait ces modifications, merci!")


Stazione meteo NETATMO
---------------------

Tipi di accessorio: Modulo interno, modulo esterno e modulo interno aggiuntivo.

### Modulo interno #

![netatmo-1](../images/netatmo-1.png)

### Modulo esterno #

![netatmo-2](../images/netatmo-2.png)

### Modulo interno aggiuntivo #

![netatmo-3](../images/netatmo-3.png)

Rappresentazione grafica in Casa:

![netatmo-4](../images/netatmo-4.png)

Rappresentazione grafica in Eve con i grafici:

![netatmo-5](../images/netatmo-5.png)

Tipo generico Info/Generico
---------------------

Il tipo generico "Info/Generico" permette di portare in Homebridge qualsiasi valore "info" di qualsiasi tipo. **In questo capitolo sono descritti alcuni esempi.**

**L'informazione da portare in Homebridge non deve superare i 64 caratteri.**

>**Solo l'app Elgato Eve è compatibile con questo tipo generico. I dispositivi che usano questo tipo generico non appariranno nell'app Casa di Apple.**

>**Le interazioni con Siri e le automazioni non sono possibili con questo tipo generico**

>**Non è possibile rinominare l'accessorio**


![custom-2](../images/custom-2.png)


### Uso con il plugin Vigilance Météo #

![custom-7](../images/custom-7.png)

![custom-6](../images/custom-6.png)

Plugin specifici
===================

Plugin "Thermostat"
---------------------

>Per configurare il plugin "Thermostat", fate riferimento alla sua documentazione a questo indirizzo: (https://doc.jeedom.com/it_IT/plugins/wellness/thermostat/).

### Configurazione #

Bisogna configurare le modalità "Riscaldamento", "Raffreddamento", "Spento" e "Auto": assegnate una modalità del plugin "Thermostat" a ogni modalità di HomeKit.

Per "Spento", viene proposto automaticamente il comando il cui nome indica lo spegnimento (Off, Arrêt, Éteint, Stop…); se ne può scegliere un altro. Senza un comando per "Spento", "Spento" in Casa non fa nulla (viene scritto un avviso nel log).

>Queste impostazioni valgono anche per Matter: sono accettate solo le modalità configurate. In Matter, la modalità Auto esiste solo per i termostati HC.

La riga "Auto" propone tre scelte:
* **Inviare di nuovo il setpoint** (predefinito): "Auto" in Casa invia di nuovo il setpoint attuale, il che riporta il plugin Thermostat in modalità "Aucun" (nessuna) (vedi **E** qui sotto).
* **Nascondere**: "Auto" non viene più proposto in Casa (utile per un climatizzatore senza modalità automatica).
* **Un comando di modalità**: "Auto" in Casa esegue questo comando (per esempio la modalità Auto di un climatizzatore). Un comando chiamato Auto, Automatique… viene proposto automaticamente.

![thermostat](../images/thermostat.png)


### Presentazione #

![thermostat1](../images/thermostat1.png)

* **A**: Temperatura desiderata o setpoint: temperatura inviata al plugin Thermostat (passa in modalità Auto su Casa ed Eve / modalità "Aucun" sul widget Thermostat)
* **B**: Temperatura ambiente: temperatura di riferimento per il plugin Thermostat.
* **C**: Comando di modifica del setpoint A: aumentare o diminuire la temperatura con il cursore. Questo modifica anche la modalità di riscaldamento E, che passa ad AUCUN nella dashboard di Jeedom.
* **D**: Stato del termostato restituito dal plugin Thermostat: Fermo (o Disattivato o Spento) (cerchio verde in Casa) / Riscaldamento (cerchio arancione in Casa) / Climatizzazione (cerchio blu in Casa).

* **E**: Modalità Auto (in Casa o Eve): per impostazione predefinita corrisponde alla modalità "Aucun" in Jeedom, in cui il plugin Thermostat decide cosa fare in base alla temperatura che gli viene inviata. Questa modalità permette di regolare una temperatura desiderata con il cursore C. Può anche eseguire un comando o essere nascosta (riga "Auto" della configurazione del termostato nel plugin Homebridge)

* **F**: Modalità Clima / Raffreddamento: modalità personalizzata associata manualmente nella configurazione del termostato nel plugin Homebridge. Permette di avviare la modalità associata nel plugin Thermostat. (Torna in modalità AUTO se viene indicata una temperatura desiderata)

* **G**: Modalità Riscaldamento: modalità personalizzata associata manualmente nella configurazione del termostato nel plugin Homebridge. Permette di avviare la modalità associata nel plugin Thermostat. (Torna in modalità AUTO se viene indicata una temperatura desiderata)

* **H**: Spento / Off: permette di spegnere il termostato (comando scelto nella riga "Spento" della configurazione del termostato nel plugin Homebridge).
* **I**: Blocco/Protezione bambini (solo in Eve): permette di bloccare il termostato. (modificato)

### Utilizzo #

Toccando "RISCALDA" si attiva la modalità associata del termostato. Lo stesso vale per "RAFFREDDA".

Plugin "Alarme" (allarme)
---------------

>La funzione allarme in Homebridge è compatibile (per ora) solo con il plugin Jeedom "Alarme". Per configurare il plugin "Alarme", fate riferimento alla sua documentazione, disponibile a questo indirizzo: https://jeedom.github.io/plugin-alarm/fr_FR/.

**Questa modalità funziona con l'app Casa di Apple e con quella di Elgato Eve.**

### Configurazione #

In HomeKit, la funzione allarme ha 4 modalità: "Disattivato", "Notte", "Fuori casa" e "Casa".

![alarme](../images/alarme.png)
![alarmeeve](../images/alarmeeve.png)

La modalità "Disattivato" inibisce tutte le modalità di allarme del plugin "Alarme". Vengono avviate le azioni della scheda "Désactivation OK" (in base alla modalità da cui si esce).

![inhibe](../images/inhibe.png)

Le altre 3 modalità si definiscono nella configurazione del plugin Homebridge.


![configalarme](../images/configalarme.png)


>La "Modalità Jeedom" corrisponde alle modalità del plugin "Alarme".

![modealarme](../images/modealarme.png)

Basta assegnare la "Modalità Jeedom" alla modalità Homebridge scelta.

### Utilizzo #

Basta toccare l'icona "Allarme" nell'app Casa.

![iconealarme](../images/iconealarme.png)

E selezionare la modalità.

![selmodealarme](../images/selmodealarme.png)

L'allarme è attivo.

Sulla dashboard:

![alarmeactive](../images/alarmeactive.png)

Nell'app Casa:

![alarmeactive2](../images/alarmeactive2.png)

Per disattivarlo, basta selezionare "Disattivato". Verranno eseguite le azioni definite nella parte "Désactivation OK" del plugin "Alarme".

![desactivationok](../images/desactivationok.png)

In caso di attivazione dell'allarme, appare una notifica sul telefono.

![alarmedeclanchee](../images/alarmedeclanchee.png)
![reinitialiseralarme](../images/reinitialiseralarme.png)

Per disinserirlo, toccate l'icona "Allarme" e selezionate "Disattivato".


Verranno eseguite le azioni definite nella parte "Réinitialisation" del plugin "Alarme".

![reinitialisation](../images/reinitialisation.png)


Plugin "Météo" (meteo)
---------------

Il plugin meteo è compatibile con le app Casa ed Eve. In Casa (e in Matter), però, appaiono solo la temperatura e l'umidità. In Eve sono disponibili tutte le informazioni.

![config-meteo](../images/config-meteo.png)

Per attivare il plugin meteo, basta selezionare la casella "Invia a Homebridge". La configurazione si fa da sola.

![meteo-eve](../images/meteo-eve.png)
![meteo-home](../images/meteo-home.png)

Plugin "Mode"
---------------------

Il plugin Mode è configurato automaticamente dal plugin.
![mode](../images/mode.png)

Nell'app Casa, le modalità sono rappresentate da interruttori (prese in Matter).

![modehk](../images/modehk.png)

Per attivare una modalità, basta mettere su ON l'interruttore della modalità desiderata. L'interruttore della modalità precedente passa automaticamente su OFF. Mettendo su OFF una modalità attiva, quella precedente torna su ON.

Le modalità funzionano con Siri. Nell'esempio qui sopra, i nomi delle modalità sono i seguenti:

* **1**: Je suis présent (Sono in casa).
* **2**: Je suis absent (Sono fuori).
* **3**: Nuit (Notte).

Il plugin aggiunge automaticamente la parola "mode" davanti. Gli interruttori diventano quindi:
* **1**: Mode je suis présent.
* **2**: Mode je suis absent.
* **3**: Mode nuit.

Se il nome originale della modalità contiene già la parola "mode" (o "modo" in spagnolo), non viene aggiunta.

Per attivare la modalità "je suis absent" bisogna chiedere a Siri (qui in francese): "Dis Siri, Active le mode je suis absent".

![modesiri](../images/modesiri.png)

>Alcune modalità non funzionano con Siri, per esempio una modalità Notte o Giorno. Se chiedete a Siri di attivare la modalità notte, attiverà Night Shift. Potete aggirare il problema chiedendolo in modo esplicito: "Ehi Siri, attiva l'interruttore Modalità Notte", oppure associando l'interruttore alla scena "Buonanotte".


Registro delle modifiche
=========
[Vedi qui](changelog)
