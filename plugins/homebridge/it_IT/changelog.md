---
layout: default
lang: it_IT
title: Plugin Homebridge - Changelog
description: Changelog del plugin Homebridge
---
Se non è indicato nulla, si tratta probabilmente di un piccolo aggiornamento di ortografia, traduzione, sicurezza, pacchetto Homebridge, libreria o compatibilità con Jeedom V4

Registro delle modifiche
=========

In beta
----------

**Novità:**

- Stanze nella vista a elenco: una riga per stanza, con il numero di dispositivi e scenari inviati, i dispositivi in errore o da verificare, e dei filtri (da verificare, abilitate, disabilitate).
- Stanze nella vista a schede: il numero di dispositivi e scenari inviati è scritto per esteso, i contrassegni indicano quanti dispositivi sono in errore o da verificare, e le stanze disabilitate sono in grigio. I filtri sono in entrambe le viste.
- Grafici in Eve: ora sono stabili, l'opzione non è più in alpha.
- Grafici in Eve: un dispositivo con più sensori (movimento e luminosità, porta e temperatura, interruttore e potenza...) mostra tutti i suoi grafici, e non più solo quello del primo sensore.
- Grafici in Eve: porte e finestre mostrano per quanto tempo sono rimaste aperte e chiuse in totale.
- Grafici in Eve: le luci, gli interruttori e gli scenari mostrano da quanto tempo sono accesi oppure, se sono spenti, il loro ultimo utilizzo.
- Grafici in Eve: i termostati semplici mostrano quando sono in funzione. Eve la chiama «posizione della valvola»: 100 % in funzione, 0 % fermo.

**Correzioni:**

- Stanze nella vista a elenco: gli avvisi e gli errori dell'ultimo avvio sono di nuovo visibili.
- Il numero di dispositivi e scenari inviati, per stanza, non conta più quelli disattivati in Jeedom.
- **Scenari: quelli di una stanza disabilitata per Homebridge non vengono più inviati**, come i dispositivi. Scompaiono quindi da Casa, insieme alle loro automazioni. Per conservarli, abilitate la loro stanza prima dell'aggiornamento.
- La batteria di un dispositivo offline mantiene in Casa il suo ultimo livello noto, invece di mostrare 0 %.
- Grafici in Eve: il consumo è più preciso, e un valore mancante, negativo o molto alto non dà più una misura falsa.
- Grafici in Eve: l'ultima apertura e il numero di aperture di una porta o di una finestra non cambiano più quando il sensore invia di nuovo lo stesso stato. Una data errata già salvata viene corretta se Jeedom conosce quella giusta, ma non il numero di aperture.
- Grafici in Eve: lo storico è leggibile fin dall'avvio di Homebridge. A volte bisognava aspettare 10 minuti.
- Grafici in Eve: rinominare un dispositivo non ne fa più perdere la cronologia, e due dispositivi con lo stesso nome hanno ciascuno la propria. Se più dispositivi hanno lo stesso nome, la loro cronologia era mescolata: riparte da zero.
- Il log non si riempie più di avvisi «Configured Name» all'avvio per i pulsanti, i campanelli e le modalità.
- Homebridge utilizza circa 100 MB di memoria in meno, e i grafici in Eve scrivono sul disco molto meno spesso. Le dipendenze devono essere reinstallate dopo l'aggiornamento del plugin.

28-12-2026
----------

**Novità:**

- A ogni avvio, una cronologia conserva ciò che è cambiato e può influire su Homebridge: accessori aggiunti, rimossi o ricreati in Casa, tipi generici, impostazioni, configurazione e versioni. Si trova in DebugInfo e nel log *homebridge_historique*.
- Aggiornamento di Homebridge (2.6.0): le dipendenze devono essere reinstallate dopo l'aggiornamento del plugin.

**Correzioni:**

- Un dispositivo che provoca un errore all'avvio non impedisce più agli altri di funzionare. Viene lasciato da parte e il suo errore è mostrato in rosso nella finestra della sua stanza. Se era già in Casa, vi resta con «Nessuna risposta» fino alla correzione: mantiene la sua stanza e le sue automazioni.
- Tapparelle con uno stato binario (aperta / chiusa): Casa segue di nuovo la posizione quando la tapparella viene mossa da Jeedom.
- Interruttori programmabili: le pressioni doppie e lunghe non vengono più scambiate per pressioni singole. Un pulsante «Multivalore» mai impostato usa i valori predefiniti (0 singola, 1 doppia, 2 lunga).
- Campanello: non suona più una seconda volta quando il suo stato torna a 0.
- Valvole: la durata impostata in Casa viene ora inviata a Jeedom (*Action/Valvola generica Durata*).
- Altoparlanti: il muto segue lo stato di Jeedom, e togliere l'audio non agisce più sul volume quando esiste un comando apposito.
- Termostati HC: quando una scena imposta i due setpoint contemporaneamente, Jeedom ora li riceve entrambi.
- Lampade: quando una scena imposta contemporaneamente la luminosità e la temperatura del colore, Jeedom ora le riceve entrambe. Lo stesso vale per le due inclinazioni di una tapparella.
- Lampade: dopo una regolazione della luminosità in Casa, le modifiche fatte in seguito da Jeedom arrivano di nuovo in Casa. Bastava una sola lampada con l'illuminazione adattiva per bloccarle su tutte.
- L'avviso «Nome cambiato» non appare più per errore quando uno scenario ha lo stesso numero di un dispositivo rinominato.

**Lingue:**

- La documentazione e il changelog esistono ora in inglese, tedesco, spagnolo, italiano e portoghese, e si aprono nella lingua di Jeedom.
- Traduzioni del plugin corrette in queste cinque lingue. In italiano, la pagina di configurazione e la finestra delle stanze funzionano di nuovo.

23-12-2026
----------

- Pagina Salute di Jeedom: un semplice avviso (accessori vicini al limite, modifiche da applicare…) non mette più il plugin in NOK. Lo fanno solo i veri problemi (demone fermo, più di 149 accessori, dipendenze non riuscite…).
- Dopo il salvataggio di una stanza, il plugin non chiede più di riavviare il demone per un dispositivo senza nickname.
- Il plugin non chiede più di riavviare il demone quando è cambiato solo il valore di un comando (un orario dell'alba, per esempio).
- Log del plugin in debug: i dettagli della sincronizzazione non si ripetono più ogni volta che Homebridge rilegge un dispositivo.

22-12-2026
----------

**Sicurezza:**

- **IMPORTANTE**: l'autenticazione dell'interfaccia Config-UI-X è ora sempre attiva (l'opzione per disattivarla è stata rimossa). Se l'avevate disattivata, l'interfaccia vi chiederà di accedere: per impostazione predefinita admin / admin se non avete mai creato un account. **Cambiate questa password** (Config-UI-X > menu a tre puntini in alto a destra > Account utente).
- Il piccolo server di Homebridge che riceve le impostazioni di Jeedom (livello di log) accetta ormai solo le richieste di Jeedom, sulla stessa macchina (127.0.0.1) e con la chiave API del plugin. Prima, qualsiasi apparecchio della rete poteva cambiare il livello di log di Homebridge.
- La chiave API usata da Homebridge non appare più nel log quando Jeedom è irraggiungibile, né nella pagina delle informazioni del plugin (chiavi dei dispositivi hkControl).
- Il nome di un plugin da installare viene ora verificato prima di essere passato a npm.

**Connessione tra Homebridge e Jeedom:**

- Homebridge raggiunge ora Jeedom tramite 127.0.0.1 (stessa macchina) invece del suo indirizzo di rete: nessun problema se l'indirizzo IP di Jeedom cambia. Se avete modificato gli IP in whitelist di Jeedom (Impostazioni > Sistema > Configurazione > Sicurezza), verificate che 127.0.0.1 sia ancora presente (lo è per impostazione predefinita).
- Se Homebridge non riesce a raggiungere Jeedom tramite 127.0.0.1, il log spiega perché: 127.0.0.1 assente dagli IP in whitelist, o accesso interno di Jeedom in https (non supportato: rimettetelo in http).
- Se la chiave API del plugin viene rigenerata in Jeedom, riavviate il demone (un messaggio lo indica nel log).

**Pagina di configurazione del plugin:**

- Pagina riorganizzata: stato della connessione in alto, accoppiamento, opzioni, strumenti, e le azioni di risoluzione dei problemi raggruppate in una sezione richiudibile.
- Si vede se il bridge è stato aggiunto nell'app Casa, e lo stato in cima alla pagina si aggiorna da solo (non serve più ricaricare).
- Il banner in alto mostra tutti i problemi rilevati, con un pulsante per correggere quando è possibile: troppi accessori per HomeKit (149 al massimo), demone che si riavvia in continuazione, modifiche non ancora applicate (bisogna riavviare il demone), avahi fermo, errori recenti nei log… Delle etichette riassumono lo stato (tempo di risposta, numero di accessori con un indicatore) e le versioni di Homebridge, Config-UI-X, Node.js e homebridge-jeedom.
- Questi controlli appaiono anche nella pagina Salute di Jeedom (con una nuova riga «Accesso interno a Jeedom») e in DebugInfo.
- Dispositivo rinominato: il banner avverte prima del riavvio del demone che l'accessorio sarà ricreato in Casa (da rimettere nella sua stanza, automazioni da verificare), e propone di mettere il vecchio nome come nickname per evitarlo. Lo segnala anche il log di creazione.
- Pulsanti di risoluzione dei problemi (Riparazione, Reinstallare…): la conferma spiega cosa succederà e cosa fare prima e dopo. Dopo una riparazione, conservate il nuovo nome del bridge («… Repaired xx»): evita che l'iPhone confonda il nuovo bridge con il vecchio.
- Piattaforme e accessori aggiuntivi: un solo pulsante *Piattaforme e accessori* e una finestra con due schede, e ogni configurazione nel proprio blocco, verificato durante la digitazione (non serve più separarle con «&#124;», e un «&#124;» in una password o in un indirizzo non dà più problemi). Le vostre configurazioni attuali vengono riprese automaticamente.
- Plugin per Homebridge: nuova finestra. Si cerca un plugin prima di installarlo (versione, descrizione, link npm e GitHub, compatibilità con la vostra installazione), i plugin installati sono presentati in schede con *Aggiornare* e *Disinstallare*, e gli aggiornamenti disponibili vengono controllati all'apertura. Alla disinstallazione, si può eliminare contemporaneamente la configurazione che usava il plugin. I plugin che offrono un modulo si configurano direttamente in Config-UI-X (pulsante *Configurare*).
- DebugInfo: riepilogo in alto, categorie espandibili e colorate, filtro per dispositivo e pulsante «Copia per il forum». Le password, il PIN e le chiavi non vengono più mostrati.

**Stanze e dispositivi:**

- Finestra di una stanza ridisegnata: una scheda per dispositivo con le sue famiglie di tipi generici e gli avvisi dell'ultimo avvio, ricerca e filtro, e un solo pulsante Salva, poi *Riavviare il demone* per vedere i nuovi avvisi.
- In questa finestra, il menu dei tipi generici suggerisce quelli che corrispondono al comando nelle famiglie del dispositivo, le azioni mostrano il nome dello stato a cui sono collegate, e il nickname si modifica direttamente nell'intestazione della scheda (l'avviso di ricreazione appare solo se si cambia davvero il nome).
- Appare un consiglio quando un'azione e il suo stato non hanno tipi della stessa famiglia, o quando, in un dispositivo con più interruttori, un'azione On o Off non è collegata ad alcuno stato (anche l'avviso all'avvio lo dice chiaramente, invece di «Pas de type générique»).
- Pagina del plugin: un contrassegno rosso (errore) o arancione (avviso) sulle stanze che hanno dispositivi da verificare dopo l'ultimo avvio del demone. Nella finestra di una stanza, i dispositivi in errore sono in rosso.
- Correzione: aprendo una seconda stanza nel plugin, la sua finestra di configurazione non funzionava più correttamente (errore JavaScript).

**Accessori:**

- Potenza elettrica (Eve): una potenza negativa (immissione solare) o superiore a 65 kW ora viene mostrata correttamente. Il livello sonoro (dB) non è più limitato a 255.
- Identificare un accessorio non provoca più due notifiche quando l'identificazione si ferma prima.
- Termostato: le modalità Spento e Auto proposte automaticamente nella finestra della stanza vengono applicate anche senza salvare.
- Allarme e termostato: una modalità lasciata su «Nessuna» (Casa, Notte, Raffreddamento…) non viene più segnalata come avviso, semplicemente non viene proposta in Casa.
- Qualità dell'aria (indice personalizzabile): le soglie vengono considerate anche quando il comando è un testo che contiene un numero, e l'avviso all'avvio spiega meglio cosa manca.

**Installazione:**

- Se il pacchetto Homebridge è già stato aggiornato a mano a una versione più recente, l'installazione delle dipendenze lo conserva invece di fallire.
- Jeedom in un container Docker senza systemd (in particolare NAS): le dipendenze si installano di nuovo e il demone si avvia, si ferma e mostra il suo stato correttamente.

19-12-2026
----------

- Aggiornamento del pacchetto Homebridge a 2.0.30

04-12-2026
----------
- Aggiornamento di Homebridge (2.5.1): correzioni di stabilità.
- Aggiornamento del pacchetto Homebridge (2.0.28): NodeJS 26.14 (usato solo da Homebridge) e interfaccia Homebridge (Config-UI-X 5.30.2). Il pacchetto non cancella più l'elenco dei plugin Homebridge se il suo file è danneggiato (interruzione di corrente durante un aggiornamento, per esempio).

17-11-2026 (Solo le dipendenze)
-------
- **Cancelli / garage con pulsante toggle**: nessun impulso quando il cancello è già nello stato richiesto. Per esempio, «Ehi Siri, chiudi tutti i cancelli» non apre più un cancello già chiuso.

15-11-2026
----------
- Aggiornamento di Config-ui-x tramite il pacchetto apt homebridge

13-11-2026
----------
- Aggiornamento del pacchetto apt homebridge (che aggiorna il NodeJS usato da Homebridge)
- rimosso il messaggio di errore all'aggiornamento di nodejs

10-11-2026
----------
- **Termostati**: nuova riga «Auto» nella personalizzazione delle modalità: inviare di nuovo il setpoint (come prima, predefinito), nascondere Auto in Casa, o eseguire un comando (per esempio la modalità Auto di un climatizzatore, usata anche da Siri per «accendi il clima»).
- **Termostati**: nuova riga «Spento» nella personalizzazione delle modalità (termostato e termostato HC) per scegliere il comando di spegnimento. Viene proposto automaticamente in base al nome (Arrêt, Éteint, Stop, Off…, con o senza accenti e maiuscole). Non cambia nulla per i termostati già configurati: se «Spento» non faceva nulla in Casa, riaprite la personalizzazione e salvate.
- **Termostati**: appare un avviso nel log homebridge quando non è configurato alcun comando di spegnimento («Spento» in Casa allora non fa nulla).
- **Termostati**: Casa mostra ora se il termostato riscalda o raffredda anche senza comando «Etat (HUMAIN)» (dedotto dallo stato e dalla modalità).
- **Termostati HC**: Casa mostra ora se il termostato è acceso e se riscalda o raffredda (il riquadro restava su «Spento»).
- **Termostati HC**: correzione delle modalità Riscaldamento, Raffreddamento e Spento che non facevano nulla.
- **Termostati HC**: accendere da Casa in una modalità (es. Riscaldamento da Spento) non passa più a un'altra modalità (Climatizzazione) qualche secondo dopo.
- **Termostati**: Casa mostrava «Auto» quando la modalità del termostato aveva il nome del comando di spegnimento (es. «Éteint») o un nome accentato: ora viene mostrata la modalità corretta.
- **Termostati**: il riquadro non passa più brevemente da «Auto» durante un cambio di modalità (caso dei termostati virtuali).
- **Identifica**: identificare un accessorio da Casa (o durante la sua aggiunta) mostra una notifica con il suo nome nella pagina di configurazione del plugin.
- La pagina di configurazione del plugin è riservata agli amministratori.
- Aggiornamento di Homebridge (2.5.0).
- Aggiornamento del pacchetto Homebridge (2.0.24).
- Aggiornamento del pacchetto NodeJS alla versione 26 (usato solo da Homebridge).
- Aggiornamento della libreria axios.

30-10-2026
----------
- **Luci**: migrazione automatica (una sola volta, all'aggiornamento) al funzionamento Info/Stato illuminazione binario + Info/Luce Luminosità: il vecchio Info/Lumière Etat (Binaire) diventa Info/Stato illuminazione e il vecchio Info/Lumière Etat numerico diventa Info/Luce Luminosità. Vengono migrati anche i dispositivi con un Info/Lumière Etat binario e uno numerico (che apparivano come due luci). I dispositivi multi-luce non vengono migrati. Il dettaglio è nel log homebridge.
- **CO**: nuovo tipo generico «Allarme CO (Homebridge)» per i rilevatori binari (0 = normale, 1 = CO rilevato). Il tipo generico «CO (ppm)» del core viene ora letto come un livello in ppm (mostrato in Casa), con un allarme da 50 ppm se il dispositivo non ha un allarme CO. I comandi binari che avevano il tipo CO sono passati automaticamente ad allarme CO con l'aggiornamento.
- **Multiprese**: la potenza, il consumo e l'indicatore «in uso» sono ora associati a ogni presa (nell'ordine dei comandi), se ce ne sono quante sono le prese.
- **Multi-luci**: la luminosità, il colore e la temperatura del colore (e i loro comandi) sono ora associati a ogni luce (nell'ordine dei comandi), se ce ne sono quante sono le luci.
- Nuovo tipo generico «**Qualità dell'aria (PM2.5) (Homebridge)**», mostrato insieme all'indice di qualità dell'aria. Senza indice sul dispositivo, la qualità dell'aria è calcolata dal PM2.5 (norma europea).
- **Luci**: correzione del colore e della temperatura del colore mostrati quando il dispositivo ne ha più di uno.
- **Luci**: correzione di una temperatura del colore non valida quando il valore è vuoto o 0.
- **Luci**: senza minimo/massimo sull'azione della temperatura del colore, viene usato l'intervallo predefinito di HomeKit.
- **Configurazione del plugin**: la scelta resta visibile quando è salvata un'interfaccia (anche se ne resta una sola), un'interfaccia selezionata ma assente viene segnalata e ignorata, preselezione corretta (IP interno esatto).
- **DebugInfo**: mostra l'interfaccia (o le interfacce) usata da Homebridge.
- **Verifica della memoria**: ora funziona anche in container (LXC, Docker), e nessun errore «dmesg» nel log http.error.
- Miglioramento dei grafici Eve.
- Refactoring e semplificazione del codice.
- Aggiornamento della libreria express.
- Aggiornamento del pacchetto Homebridge (2.0.22).
- **Dispositivi suddivisi** (multiprese, multi-luci, multirelè…): nome «Dispositivo - Comando» (invece di «/», non consentito su HomeKit) e il nickname viene considerato.

> I dispositivi suddivisi (multiprese, multi-luci, multirelè) cambiano nome («Dispositivo - Comando» invece di «Dispositivo / Comando»). Tornano quindi nella stanza predefinita di Casa: bisogna risistemarli e verificare le automazioni che li usano.

22-10-2026
----------
- aggiornamento di NodeJS a 24.22.1

28-09-2026
----------
- Nuovo tipo generico «DOORBELL_STATE» «Stato campanello (Homebridge)» che si applica a un comando info di tipo binario. Quando questa info passa a 1 (sta a voi rimetterla a 0 in Jeedom se serve), genera un evento di tipo campanello in HomeKit => da configurare nell'app Casa. Potete far suonare gli HomePod di casa e riceverete una notifica del tipo «Qualcuno ha suonato alla porta» nella stanza in cui avete messo il dispositivo (che apparirà come «Non supportato» in Casa, ma è normale). Questo risolve il ritardo di avvio dei suoni da AirPlay 2 per il plugin homePTalk se lo usate come campanello!
- Correzione quando è impostato il tipo generico Energia e non Consumo
- Correzione della tolleranza sui tipi generici Tapparelle/Tapparelle invertite e Finestre motorizzate all'1%
- Correzione di un currentValue dimenticato per il tipo generico «Finestre motorizzate» e di uno stato in tempo reale sulle Tapparelle
- Correzione delle unità sul tipo generico Visibilità
- Correzione della disattivazione di HTTPS solo per il plugin homebridge-jeedom e non per gli altri plugin per Homebridge
- Correzione della doppia assegnazione non necessaria dei servizi, avvio più rapido del demone

27-09-2026
----------
- Correzione dell'esclusione dal backup (circa 80 MB in meno sulla dimensione del backup)

25-09-2026
----------
- Aggiornamento del pacchetto Homebridge

16-09-2026
----------
- Correzione del videoProcessor se ne avevate uno configurato

11-09-2026
--------
- **Richiede Jeedom 4.6 e Debian 12**
- Passaggio a Homebridge 2.4.0 (versione fissa) in modalità APT
- Passaggio alla modalità Servizio (hb-service)
- Passaggio a Homebridge-Config-UI-X 5.28.0 (latest)
- Uso di un NodeJS e NPM separati da quelli di Jeedom: NodeJS 24
- Il NodeJS del core non viene più reinstallato con "Reinstallare" o "Riparazione e reinstallazione"
- Installazione automatica di homebridge-camera-ffmpeg v4 se non ci sono telecamere; se ne avete, viene proposta la migrazione (necessaria per Homebridge 2).
- Rimossa una vecchia migrazione di homebridge-camera-ffmpeg che a volte poteva ancora apparire...
- Passaggio all'advertiser AVAHI invece di Bonjour-HAP.
- Migliore gestione dei plugin con scope @repo/homebridge-esempio (ma non si possono ancora installare/disinstallare da "Gestire i plugin per Homebridge", solo da Config-ui-x)
- Verifica che homebridge-jeedom sia presente prima di avviare il demone, per evitare che tutti i dispositivi tornino nella stanza predefinita se non c'è.
- Aggiornamento delle librerie clipboard.js e di generazione del codice QR.
- Rimossi i binari di homebridge e i plugin dal backup di Jeedom (ma si conservano le configurazioni)

> Se avevate plugin aggiuntivi in homebridge, durante la migrazione si conservano le loro config **MA** se non hanno indicato di essere compatibili con Homebridge 2, dovete reinstallarli voi (con Config-UI-X o "Gestire i plugin per homebridge"); è possibile che tornino nella stanza predefinita o che non funzionino... Se hanno indicato la compatibilità con Homebridge 2, saranno migrati per voi dal plugin.

> NON È ANCORA CONSIGLIATO ATTIVARE MATTER IN CONFIG-UI-X!!! (avreste solo il bridge su Matter, per ora senza accessori Jeedom...)

21-08-2026
----------
> Questa è l'ultima versione compatibile con Debian 11 (fuori supporto dal 30-08-2026) e Jeedom < 4.6
- Aggiunte le colonne "Tipo del comando", "Min/Max del comando" ed "Esempio di valore" accanto all'assegnazione dei tipi generici, per capire meglio quale valore fornisce il comando info e trovare il tipo generico adatto.
- Passaggio di nodejs a 22 e homebridge a 1.11.2

31-10-2025
----------
- Aggiornamento Homebridge 1.11.1
- In caso di riparazione, il nuovo nome non contiene più "_" perché sconsigliato negli ultimi iOS
- Pulizia dei log per togliere ciò che riguarda l'interfaccia config-ui-x in modalità molto dettagliata
- Preparativi vari per Homebridge v2

15-07-2025
----------
- Forzato homebridge-config-ui-x alla versione 4.80.0 perché la versione 5.0.0 sembra avere problemi senza un messaggio di errore chiaro

07-04-2025 (solo dipendenze)
----------
- Correzione di un problema di ExpressJS 5. (Breaking change, changing "query parser" to "extended")
- Correzione di un crash se un colore non è una stringa di caratteri (tipo generico sbagliato)

24-03-2025
----------
- Rimossa l'analisi di gpu_mem in /boot/config.txt per i RPi 4+
- Correzione in preparazione di Homebridge V2

26-02-2025
----------
- Rimosso l'avviso su jsonRPC attivato o meno in Jeedom, dato che questa chiave non esiste più (nessuna incidenza sul resto del plugin)

21-02-2025
----------
- Homebridge 1.9.0
- Homebridge-camera-ffmpeg in v4 SE avete accettato la finestra che si apre nella configurazione di homebridge (e quindi fatto il necessario nel JSON e in Casa) (modifica della fonte di installazione)
- Traduzioni migliori

27-01-2025
----------
- Nuova versione urgente. Homebridge-camera-ffmpeg ha pubblicato stanotte una versione 4 che forza le telecamere in modalità "unbridged" (cioè bisogna aggiungere le telecamere manualmente una per una in Casa).
- Questa versione mantiene la versione 3.1.4 di Homebridge-camera-ffmpeg finché non accettate la finestra che si apre nella configurazione di homebridge (e quindi fatto il necessario nel JSON e in Casa)

22-11-2024 - Solo dipendenze
----------
- Correzione del tipo generico "Perdita d'acqua" perché funzioni come "Allagamento"

06-11-2024
----------
- Homebridge 1.8.5: nessun cambiamento rilevante

25-09-2024
----------
- Rimosso OMX perché deprecato, resta solo V4L (su RPi)
- Correzione di un bug che impediva l'aggiornamento dell'elenco dei plugin per homebridge installati quando c'è un aggiornamento npm in attesa

24-09-2024
--------
- Più informazioni sul sistema quando si usa l'icona "Comunità"
- Se non viene trovato un utente adatto per homebridge, ne viene creato uno
- Aggiornamento traduzioni
- Aggiunti tra () nel plugin gli altri plugin che potrebbero usare gli stessi tipi generici (per es. Jeemate, FreeboxOS, ecc.)
- Installazione di ffmpeg-for-homebridge separatamente da homebridge-camera-ffmpeg (altrimenti, stranamente, non installa la sua versione speciale di ffmpeg?!)
- Uso forzato di ffmpeg-for-homebridge come videoProcessor di homebridge-camera-ffmpeg

12-09-2024
-------------
- Migrazione a NodeJS 20

10/11-09-2024
----------
- Aggiornamento per consentire gli aggiornamenti in Debian > 12.0

29-08-2024
----------
- Correzione di un crash con il plugin Weather (Météo)
- Jeedom 4.4 Obbligatorio
- Debian 11 Obbligatorio

27-08-2024
----------
- Possibilità di rinunciare al supporto scrivendo "AucunSupport" nel campo magico nascosto in fondo alla configurazione del plugin (permette di rilanciare le dipendenze su Debian 10)
- **MA ATTENZIONE: DA FINE SETTEMBRE JEEDOM PASSERÀ A NODEJS 20, CHE NON FUNZIONA SU DEBIAN 10, QUINDI SARETE COMUNQUE BLOCCATI: MIGRATE!**

12-08-2024
-------
- Correzione sul livello Warning per la visualizzazione a colori su Jeedom 4.4
- Allineamento dei livelli di log per il log di creazione (homebridge_start)
- Se una luce non ha azioni ON/OFF ma solo un dimmer, ora l'ON/OFF su HomeKit porta la luminosità a 0 o al massimo.
- Correzioni per la compatibilità con HAP-NodeJS v1 e Homebridge v2
- Aggiornamento Homebridge 1.8.4
- Traduzioni e aggiornamento delle traduzioni in inglese, tedesco, spagnolo, italiano e portoghese

04-07-2024
----------
- Correzione stanza vuota con solo un allarme su Debian 12 PHP 8
  
03-07-2024
----------
- Homebridge 1.8.3
- Nessun'altra modifica, solo un aggiornamento per indicare nel market che Debian 10 Buster non è più supportato.

12-06-2024
----------
- Mostra un avviso se siete ancora in Debian 10 Buster: dal 1° luglio 2024 il vostro sistema non sarà più supportato. Non potrete quindi più ricorrere al supporto per questo plugin. Aggiornate a Debian 11.
- Aggiunto in DebugInfo un avviso se ci sono problemi di memoria sul sistema.
- Aggiunto nella configurazione del plugin un avviso se ci sono problemi di memoria sul sistema.

28-05-2024
----------
- Non viene più forzata l'installazione delle dipendenze su buster dopo il 30 giugno 2024 (fine del supporto di buster). Il demone può così continuare a funzionare com'è, senza forzare le dipendenze se ci sono aggiornamenti di librerie. Da quella data buster non sarà più supportato dal plugin, ma dovrebbe continuare a funzionare com'è grazie a questa modifica. Tranne per le nuove installazioni su buster, ma non dovrebbe accadere.
- Correzione dell'invio delle informazioni sulla community quando si clicca sull'icona: le informazioni di debug sono ora tra ''' per essere mostrate come codice.

20-05-2024
----------
- Homebridge 1.8.2
- Migliore gestione delle conversioni di valori per le tapparelle 0-99 e 0-255.
- Migliore arresto del demone.

14-04-2024
----------
- Migliore gestione della versione di NodeJS e NPM e del controllo delle dipendenze per queste versioni.
- Aggiornamento di NPM se necessario.
- Correzione di un bug di log nel comando restore del plugin.
- Cambio di sito per la generazione del codice QR: Google ha interrotto il suo servizio.

11-03-2024
----------
- Pulsante Reinstallare nella configurazione del plugin: migliore disinstallazione prima di reinstallare.
- Avviso di incompatibilità con Debian Stretch (9) all'installazione. Richiesta di aggiornare (è ora!).

18-02-2024
----------
- Modifica dei parametri delle dipendenze.
- Correzione dell'arresto del demone, che poteva non attendere che il demone fosse fermo

15-02-2024
----------
- Modifica della chiamata allo script delle dipendenze: gli argomenti ora hanno un nome e non dipendono più dal loro ordine. Non comporta alcun cambiamento per la maggior parte degli utenti.

14-02-2024
-------
- Refactoring del codice e ottimizzazioni varie.
- Uso di axios al posto di request, che è deprecato.
- Homebridge 1.7.0 (nessun cambiamento).
- Supporto del plugin Boiler.
- Rimossa la colorazione, se ne occuperà il Core 4.4.
- Correzione dei valori delle azioni con una virgola che non passavano più (termostato, ecc.).
- Miglioramento dei log in caso di errore.
- Non serve più riavviare il demone quando si cambia il livello di log nella configurazione del plugin, l'informazione viene inviata direttamente al demone.
- 5 minuti dopo il cron Daily di Jeedom si verifica se ha rigenerato la chiave dell'amministratore; in tal caso il demone viene riavviato per evitare i "Vous n'êtes pas autorisé à effectuer cette action" (Non siete autorizzati a eseguire questa azione).
- In questo contesto, cambia la selezione dell'amministratore per le chiamate al Core:
	- Se esiste un amministratore che ha selezionato la casella "Non rigenerare la chiave", si usa quello. (Proprio per evitare questi riavvii del demone ogni 3 mesi).
	- Se esiste un amministratore locale, si usa quello.
	- Altrimenti si usa un amministratore che ha solo l'API attivata (come prima).
	- Se non c'è alcun amministratore, appare un messaggio chiaro nel log.
- Il demone è in ascolto su una porta casuale tranne che su Docker (8582) **da aprire se il vostro Docker è esterno a Jeedom**!
- Introduzione di una coda di elaborazione per inviare le azioni a Jeedom: vengono inviate una alla volta, in sequenza e in ordine cronologico. Evita che Jeedom si saturi quando si dice "Ehi Siri, spegni tutte le luci" o si avvia una scena grande, per esempio.
- Miglioramento della gestione delle Tapparelle e delle Finestre motorizzate.
- Icona Comunità per Jeedom 4.4.
- Migliore sorveglianza del processo homebridge.
- Migliore arresto del processo homebridge.
- Migliore gestione delle interfacce quando Jeedom viene ripristinato su un sistema diverso.
- Migliore sorveglianza delle dipendenze e verifica di più parametri per stabilire che le dipendenze sono OK.
- Più informazioni nella pagina Salute di Jeedom.
- Miglioramento della generazione dei comandi e degli eqLogic da inviare al plugin: avvio del demone più rapido.
- Dipendenze forzate in IPv4

>Problema noto: i tipi generici "Interruttore programmabile (multivalore)" e "Interruttore programmabile binario" sono ancora problematici.

05-01-2024
----------
- Richiesto almeno NodeJS 18.15 in previsione di Homebridge 1.7.0 (dipendenze rilanciate se non è il caso)
- mqtt rimosso dalle dipendenze: non serve ed è caricato da un'altra dipendenza.

31-10-2023
----------
- Solo dipendenze: modifica per evitare problemi se il plugin non gira su jeedom.

30-09-2023
--------
- NodeJS 18

23-08-2023
----------
- Ritorno indietro per le inversioni binarie perché non è molto chiaro quali valori debbano essere mostrati (il widget core presence sembra invertito rispetto al widget core default)

22-08-2023
--------
- Rimossa la migrazione sendToApp -> sendToHomebridge (vecchia migrazione non più necessaria)
- L'inversione binaria viene considerata su *Presenza Occupazione (Homebridge)* e su *Presenza* (prima non sembrava necessario, ma alcune persone con IPX hanno questo caso...)

17-07-2023
----------
- Homebridge 1.6.1 per tutti (non solo per chi rilancia le dipendenze)

05-05-2023 - Solo dipendenze
----------
- Homebridge 1.6.1 (nessun cambiamento (aggiornamento per chi usa homebridge senza jeedom + per gli sviluppatori di plugin (non riguarda)))
- Migliore confronto delle modalità di allarme (in minuscolo)
- Rinominati i sensori di movimento multipli in uno stesso dispositivo: si prende il nome del comando in Jeedom (per gestire meglio l'Aqara FP2, per es.)

21-04-2023
----------

- Migliore confronto dei file di config per sapere se la modifica viene da config-ui-x o da jeedom (alcuni sistemi aggiungono un carattere speciale alla fine del file e non gestiscono le / allo stesso modo)

03-04-2023
----------

- Piccola correzione per errori ajax in Jeedom 4.4

24-02-2023
------

- **Grande novità**: le piattaforme e gli accessori si possono modificare direttamente con config-ui-x senza copiarli poi nelle piattaforme e accessori aggiuntivi come consigliato prima! ATTENZIONE: non è possibile modificare il bridge o la piattaforma homebridge-jeedom o homebridge-config-ui-x!!! solo quelli aggiuntivi (piattaforme e accessori).
- Nuovo log homebridge_start contenente l'inizio del log homebridge_daemon (la creazione dei dispositivi) anche se jeedom ha eliminato l'inizio del log.
- Correzione di un messaggio di errore nei log senza alcuna conseguenza (sui nomi delle modalità, ecc.).
- Aggiunto il numero di dispositivi e scenari selezionati per "Invia a Homebridge" per stanza direttamente nell'elenco delle stanze.
- L'interfaccia config-ui-x è ora nella stessa lingua del browser, non più forzata in francese.
- Modifica dell'importazione delle telecamere del plugin Surveillance Station (Synology) perché il plugin è stato modificato

01-01-2023
----------------

- Supporto per il tipo generico "Info/Luce Luminosità" e aggiornamento della documentazione + esempi di luci
- Correzione di un errore se non c'è lo stack di errore
- Gestione delle porte del garage provenienti da hkControl
- Aumento del tempo limite di installazione delle dipendenze a 60 min
- Plugin Diagral_eOne: d'accordo con @mguyard, rimossa la configurazione delle modalità perché il suo plugin lo fa già e non serve modificarla
- Correzione dell'attivazione degli Interruttori programmabili nell'interfaccia del plugin.
- Correzione per iOS 16+: quando c'erano più interruttori in uno stesso dispositivo (plugin Mode, Su/Giù/Stop su alcune tapparelle, registrazione telecamera, interruttori multipli nello stesso dispositivo, ecc.), da iOS 16 prendevano il nome del dispositivo e non più quello del comando di stato dell'interruttore, perché Apple aveva cambiato un comportamento. Ora uso ConfiguredName, che permette di cambiare direttamente questo nome! Sovrascriverà però quello che avevate eventualmente messo!
- Nascosto l'avviso per gli hub HomeKit, perché non sono più annunciati sulla rete se si è migrati alla nuova architettura HomeKit in iOS 16.2
- Homebridge 1.6.0

**Bug noto**

- Il tipo generico "Info/Interruttori programmabili (multivalore)" -*solo se usate pulsanti multipli!*- (se ci sono dei ; nei valori) ha dei problemi, a quanto pare da iOS 16.2. Sto cercando una soluzione.

24-08-2022
----------------

- Memorizzazione della versione precedente a ogni aggiornamento, per gli utenti che dicono "dall'ultimo aggiornamento" senza sapere esattamente da quale versione vengono (mostrata in cima al log delle dipendenze)
- Migliore sorveglianza del demone


03-08-2022
----------------

- Autenticazione attivata per impostazione predefinita in homebridge-config-ui-x (perché l'hanno cambiato e resa obbligatoria)
- Rimossa la configurazione automatica delle luci in zigbee2mqtt in previsione di una prossima modifica del demone
- Zigbee2mqtt: rimosso il tipo generico temperatura sui device_temperature (non ha senso...)


27-07-2022
----------------

- Homebridge 1.5.0
- Dopo il ripristino di un backup di jeedom, si verifica se l'elenco delle interfacce di rete è cambiato (ripristino su un altro sistema). Se i nomi delle interfacce sono cambiati, vengono tolti dalla selezione. Se non resta alcuna interfaccia scelta, la scelta viene azzerata.
- Aggiunto un pulsante per reinstallare solo Homebridge e NodeJS (senza riparare e quindi conservando l'esistente).
- Escluso il plugin "conso" perché i suoi dispositivi hanno più di 100 comandi e a homebridge non piace.
- Aggiunta in DebugInfo la compatibilità con v4l2m2m (codec video per Raspberry che sostituisce omx)
- Riviste le frasi di avviso per la riparazione, riparazione e reinstallazione, e reinstallazione. Migliore gestione del "loading" durante la riparazione e aggiornamento del nuovo nome di homebridge tramite refresh.
- Eliminazione delle configurazioni del plugin se viene eliminato da jeedom
- Aggiunto un pulsante per esportare il DebugInfo di un solo dispositivo accanto al suo nome quando il log è a livello Debug o Info
- Migliore daemon_stop
- L'installazione delle dipendenze si ferma senza continuare il resto per alcuni errori (si vede prima l'errore invece di continuare inutilmente)

01-06-2022
--------------------

- Ignora i dispositivi del plugin mobile che possono creare problemi
- Correzioni ortografiche
- homebridge 1.4.1
- Su Raspberry Pi, supporto del codec h264_v4l2m2m, che promette prestazioni migliori; soprattutto, omx è deprecato (e non compatibile 64 bit). (bisogna reimportare la telecamera o modificare il vcodec nella piattaforma.)
- Più dettagli durante l'installazione delle dipendenze tra il 70 e l'80%
- Correzione in caso di termostato con temperatura negativa
- Usa NodeJS 16

14-04-2022
-------------------------------

**Nuove funzionalità:**

- Traduzione completa in ES (gracias @Bull)
- Migrazione dei comandi custom direttamente nella configurazione dei dispositivi (grossa modifica!!)
- Migrazione dei tipi generici homebridge direttamente nel tipo del comando (meglio per i jeedom >4.2.5; per gli altri, il tipo generico può apparire vuoto nella schermata del comando nel core)
- In test: se jeedom è in https sulla rete locale (prima: non supportato, ora: resta sconsigliato), il demone ignorerà gli eventuali problemi di certificato (e mostrerà un warning)
- Gestione di "Meteo Pioggia (homebridge)", "Meteo Neve (homebridge)" e "Meteo Temperatura min" solo in Eve!
- Nuovo tipo generico "Qualità dell'aria (indice personalizzabile)(homebridge)" per definire i livelli di qualità dell'aria. DEVE usare l'unità µg/m3 o ppb.
- I parametri degli allarmi, dei termostati, della qualità dell'aria (indice personalizzabile), dei pulsanti programmabili e dei garage/cancelli appaiono ora dinamicamente alla scelta del tipo generico! non serve più ricaricare la finestra!
- In modalità Debug: i dispositivi disattivati appaiono barrati in rosso nella configurazione delle stanze (con un avviso che indica che non saranno inviati a homebridge)
- Le stanze disattivate sono mostrate in rosso
- Mostrato il link alla configurazione del dispositivo (in una nuova finestra)
- Rimosso il nome della stanza davanti al dispositivo (era un doppione) e ordinati i dispositivi per nome nelle stanze
- Stanze mostrate come in 4.2 con colori e modalità tabella
- Semplificazione del codice

>**Attenzione:** per impostazione predefinita, una nuova stanza non viene più inviata direttamente a Homebridge, bisogna selezionarla (la vostra vecchia scelta è normalmente conservata)

**Correzioni:**

- Non mostrare l'interfaccia docker nella scelta delle interfacce su cui homebridge invia/ascolta.
- Correzione per le lampade Zigbee2MQTT del plugin ZigbeeLinker. (tipi generici "Info/Lumière Etat (Binaire)" sul comando Etat e "Lumière Etat" sul comando Luminosité (valore))
- Correzione: se si fa una riparazione su un sistema senza nome, il bridge viene comunque chiamato Jeedom_...
- Gestione e correzioni dei tipi generici per il plugin MeteoFull.
- Modifiche cosmetiche e di allineamento.

11-04-2022
----------
- Non è cambiato assolutamente nulla, ho solo ricliccato per sbaglio su "pubblica sul market"...

20-03-2022
----------
- Correzione della migrazione delle stanze mai salvate come aggiunte automaticamente a homebridge. (per chi non aveva ancora migrato; gli altri devono riselezionare le proprie stanze)

28-02-2022
----------
- Correzione per Jeedom 4.2.13 (forzare l'attivazione dell'API)

16-02-2022
----------
- Versione di Jeedom 4.0 MINIMO!!! il plugin su una V3 non riceverà più aggiornamenti e non è più supportato!

**Nuove funzionalità:**

- Illuminazione adattiva (sulle lampadine che gestiscono la temperatura del colore): in test per ora (funzionalità in beta per verificare se sono considerati tutti i casi, fatemi sapere!), test integrato se la lampadina ha i comandi giusti, due casi:
	- o la lampadina si accende quando si modifica la temperatura del colore: bisogna togliere l'illuminazione adattiva ogni volta che si spegne la lampadina, altrimenti si accenderà da sola!
	- o la lampadina non si accende quando si modifica la temperatura del colore: situazione ideale! si può mantenere l'illuminazione adattiva in permanenza!
- Test integrato per vedere in quale caso si trova la lampadina! questo test modifica la temperatura del colore e verifica poi se la lampadina si è accesa.
- Messa in cache dell'elenco degli hub HomeKit, perché è obbligatorio averne **almeno uno** per usare l'illuminazione adattiva.
- "Attivare la stanza" è ora indipendente dall'app mobile: una stanza attivata in homebridge lo è solo per homebridge!
- Il tipo generico "Action/Serratura Pulsante Chiudi" non è più obbligatorio per le serrature (per gli incontri elettrici, per esempio)
- Ora si possono usare più tipi "Interruttori" normali in uno stesso dispositivo! (il riferimento allo stato nei comandi è obbligatorio, vedi doc risoluzione dei problemi > Punto importante)
- Gli stati definiti per una porta del garage/cancello possono ora essere una stringa di caratteri.
- Se uno stato garage/cancello ha un valore non definito tra i valori configurabili, lo stato sarà "Fermato durante l'apertura". (Per gestire i garage con percentuale di apertura)
- Homebridge 1.4.0
- Tornati al "latest" di homebridge-gsh al posto della 2.2.0 (che era già l'ultima, ma così si prende la prossima nuova versione)
- Aggiunte traduzioni en_US (100% tradotto), pt_PT (100% tradotto, grazie @BLRPERES!), es_ES (56% tradotto) e de_DE (40% tradotto)

**Correzioni:**

- Migliore gestione nel caso di un allarme senza modalità.
- Correzione per il plugin Meteo: c'erano dei tipi generici doppi nel plugin ufficiale.
- Correzione dello stato dei termostati se si usa es_ES, pt_PT o de_DE
- Correzione cosmetica per la visualizzazione dei plugin per homebridge installati in 4.2
- Correzione cosmetica per la visualizzazione degli avvisi JSON per le piattaforme e gli accessori aggiuntivi in 4.2
- Correzione di un warning nel log del demone quando si mostravano tutti i log
- Correzione dei grafici Eve se il serial del dispositivo conteneva un "/" (jMQTT o zigbee2mqtt, per es.): i grafici non apparivano (se vi è successo, deselezionate/riavviate il demone/riselezionate e riavviate il demone)
- Correzione per i plugin di allarme (ufficiale + verisure + diagralOne) quando si passava da Disattivato a una modalità diversa da quella scelta in precedenza.


10-02-2022
----------

- Congelata la versione del plugin per Jeedom V3 alla stable del 17-12-2021. La V3 non avrà più aggiornamenti del plugin. Fine del supporto per la V3. Se avete ricevuto questo aggiornamento, siete ancora in V3: aggiornate almeno a V4 al più presto!

17-12-2021
----------

- Se una tapparella non ha stato e ha solo i pulsanti Su e/o Giù e/o Stop, verranno creati degli interruttori per questi pulsanti.
- Correzione delle immagini in 4.2 + copia e incolla in debugInfo
- Compatibilità GenType con 4.2
- Il tipo generico "Perdita d'acqua" passa come il tipo generico "Allagamento" (è un doppione ma vabbè...)
- Aggiunta la modalità 0 se non è stata trovata alcuna modalità per l'allarme (Casa si comporta meglio in caso di uso non normale dei tipi generici di allarme)
- Non restituire alcun valore per l'allarme se ALARM_ENABLE_STATE = 1 (Casa si comporta meglio in caso di uso non normale dei tipi generici di allarme)
- Lo stato della tapparella può ora essere binario (e anche lo stato di chiusura) e in questo caso è supportato anche invertBinary.

08-12-2021
----------
- Homebridge 1.3.8
- Homebridge-gsh 2.2.0
- aggiunto --allow-releaseinfo-change ad apt update per evitare errori se debian cambia release

16-09-2021
----------
- Homebridge-gsh 2.1.0

18-08-2021
----------
- Compatibilità Debian 11 (uso di node al posto di nodejs)

17-08-2021
----------
- Homebridge 1.3.4 (usando 'bonjour-hap' al posto di 'ciao' finché 'ciao' non è a punto)
- Supporto di un nuovo tipo generico specifico di homebridge "Info/Tapparella Stato Chiusura (homebridge)" che gestisce le tapparelle con una percentuale di chiusura (100% = chiusa / 0% = aperta) al posto di apertura
- Codice QR mostrato più rapidamente (messa in cache)
- Semplificazione del codice se jeedom >3.2.1 (cosa sempre vera dato che il plugin richiede 3.3.24)
- Gestione di più interfacce di rete: in tal caso (diverse da tun), la configurazione del plugin permetterà di selezionare l'interfaccia su cui pubblicare l'mDNS di homebridge (attenzione ai loop!!! da usare solo se il sistema fa da ponte tra due reti!!!)
- Corretto un piccolo bug di visualizzazione dei termostati nella configurazione delle modalità
- Migliore visualizzazione in caso di errore del codice PIN nel plugin
- Aumento del tempo di attesa da 3 a 7 secondi durante il controllo di github

16-03-2021
----------
- Correzione per accessories vuoto

20-02-2021
----------
- Correzione della validazione JSON in caso di piattaforme e accessori vuoti
- Disattivazione della correzione ortografica nelle textarea delle piattaforme e degli accessori
- Cambio della modalità di installazione del plugin homebridge-jeedom per la compatibilità con npm 7
- Bloccare homebridge alla 1.1.7 finché la 1.3.x non è stata testata in beta

08-02-2021
-----------
- Correzione per tornare a Nessun tipo generico se il tipo generico è un tipo (homebridge) su safari.
- Validatore JSON nelle piattaforme e accessori aggiuntivi (obbligatorio per salvare).
- Messaggio in config.json per evitare che gli utenti lo modifichino direttamente e che venga sovrascritto.
- Nascosto l'"heartbeat" nella configurazione del plugin, perché non ha senso dato che non ci sono eqLogic.
- Correzione: un termostato con solo un setpoint (info+azione) resta attivo

20-01-2021
-------------
- Aggiornamento homebridge 1.1.7
- Nuovi tipi generici per gestire l'inclinazione delle tapparelle, orizzontale o verticale. (uno stato e un'azione)
	- Tapparella Stato Inclinazione orizzontale (Homebridge)
	- Tapparella Slider Inclinazione orizzontale (Homebridge)
	- Tapparella Stato Inclinazione verticale (Homebridge)
	- Tapparella Slider Inclinazione verticale (Homebridge)
- "scheduledBackupDisable" in config-ui-x: del backup si occupa jeedom, non serve.
- Migliore correzione per i problemi di prefix di NodeJS.
- Correzione di un problema di ordine dei comandi per le Tapparelle e le Finestre automatiche.
- Aggiunto l'HomePod mini all'elenco degli hub HomeKit riconosciuti.
- Correzione di un messaggio di errore se google non risponde per la creazione del codice QR.
- Homebridge non riceverà più gli eventi jeedom dei comandi appartenenti a dispositivi non inviati a homebridge.
- Migliore indicazione dell'utilità del dispositivo telecamera nella sua stanza. Il JSON non viene più mostrato lì (usare l'importazione).
- Miglioramento di DebugInfo per la cache.
- Correzione se il consumo totale (elettrico) è in Wh -> convertire in kWh e se la potenza è in kW -> convertire in W
- Correzione del colore delle luci, dovrebbe essere molto più preciso (e non più rosso quando era bianco)
- Gestione dell'autenticazione di Config-UI-X: una volta attivata nella configurazione di homebridge, potete modificarla in Config-UI-X > tre puntini in alto a destra > Gestione utenti. È possibile che il cookie resti valido: disconnettetevi da Config-UI-X (menu a tre puntini) per verificare.
- Aggiunto (?) nella configurazione, oltre al tooltip, per dare più informazioni su alcune funzioni.
- Migliore arresto del demone, più rispettoso, per lasciare a homebridge il tempo di scrivere la sua cache se il sistema è troppo lento.

18-01-2021
----------
- Messaggio di errore nel log "homebridge" quando aggiungete una piattaforma aggiuntiva con un JSON non valido.
- La piattaforma viene aggiunta nonostante l'errore di JSON non valido -> crash del demone, ma almeno avrete un messaggio di errore.
- Verifica che NodeJS sia installato per dependances_info.

07-01-2021
----------
- Nuova immagine nel market
- Icona senza il nome del plugin (nuova norma)

23-12-2020
----------
- Corretta la descrizione (multilingue) e le schermate sul market

23&24-11-2020
-------------
- Correzione dell'npm prefix solo se npm è presente sulla macchina

16&17-11-2020
----------
- Aggiornamento della documentazione su vari punti
- Correzioni ortografiche.
- Aggiornamento dell'installazione di nodejs 12.19.0 su arm6l (Mini+, raspberry 1, 2 o 0). non supportato ma best effort.
- Correzione per problemi di prefix sulla vostra installazione (dovuti a un altro plugin o a una manipolazione manuale)
- Log di comando vuoto come errore (bug quando si clicca su Prova sul comando di un altro plugin) nel log "homebridge"
- Bloccata l'installazione su i386 32 bit buster.

06&07-11-2020
-------------
- Fusione automatica di più piattaforme camera-ffmpeg in una sola piattaforma contenente più telecamere.
- Aggiunta la possibilità di non integrare automaticamente un dispositivo in homebridge per impostazione predefinita (vedi configurazione del plugin).
- Importazione tramite un pulsante delle telecamere del plugin camera (**se hanno un "URL dello stream"**, verificare poi l'importazione nelle piattaforme aggiuntive! **Non modificare in seguito il serialNumber, altrimenti alla prossima importazione avrete un doppione**).
- Importazione tramite un pulsante delle telecamere del plugin Hikvision.
- Importazione tramite un pulsante delle telecamere del plugin Synology Surveillance Station.
- L'installazione delle dipendenze corregge automaticamente alcuni errori Linux del gestore di pacchetti.
- Separazione dei log di debug nativi di homebridge e dei suoi plugin in un pulsante nella configurazione del plugin. Così il log è più semplice e leggibile per gli utenti anche in modalità debug, e il supporto è più semplice con log più concisi.
- Installazione di homebridge-config-ui-x tramite le dipendenze + pulsante per accedervi. (installare/disinstallare/aggiornare plugin + riavviare homebridge + vedere se gli accessori funzionano (pratico per chi usa homebridge-alexa o homebridge-gsh e non ha un iDevice)!)

>**_ATTENZIONE_: le modifiche alla config fatte in questa interfaccia non saranno (ancora) considerate, per ora è solo a titolo di test!**

- Rimossa la possibilità di migrare da **homebridge del plugin mobile** a **homebridge indipendente** (la separazione è avvenuta 3 anni fa)
- Fine ufficiale del supporto per Debian 8 Jessie.
- Aggiornamento di Homebridge a 1.1.6 e HAP-NodeJS a 0.7.9 (le versioni successive danno problemi ad alcuni...)
- Aggiornamento di homebridge-alexa all'ultima versione
- Aggiornamento di homebridge-camera-ffmpeg all'ultima versione (ffmpeg integrato che supporta l'audio con codec nativo)
- Installazione di homebridge-config-ui-x nell'ultima versione
- Installazione di homebridge-gsh nell'ultima versione

>**_ATTENZIONE_: dalla versione 2.0.0 di homebridge-camera-ffmpeg, le telecamere fanno parte del bridge Jeedom!!! Dopo il riavvio del demone con questo aggiornamento, vi ritroverete con le telecamere doppie in Casa: dovrete eliminare la vecchia e tenere quella collegata al bridge Jeedom. Per vedere la differenza, toccate l'ingranaggio della telecamera: sotto "Includi nei preferiti" vedrete "Bridge >"**

![Exemple](https://raw.githubusercontent.com/NebzHB/jeedom_docs/master/plugins/homebridge/images/exemple.jpg){:width="300px"}
**Esempio di telecamera da CONSERVARE durante la migrazione!**

- Per aiutarvi a fare questa modifica, la prima volta apparirà un piccolo aiuto nella configurazione del plugin SE il demone è avviato e SE avete delle telecamere e SE non l'avete ancora confermato.

![ProcedureMigrationCameras](../images/migrationCameras.png){:height="300px"}

>**_ATTENZIONE_: se avete problemi di stream dopo la migrazione, cambiate il nome della telecamera nelle piattaforme aggiuntive e riavviate il demone**



30-07-2020
----------
- Preparazione di jeedom per l'upgrade (questo non significa che arriverà il 1° agosto ;) restano cose da correggere)

11&12-05-2020
-------------
- Preparazione del supporto dell'FFMPEG integrato se homebridge-camera-ffmpeg >= 0.1.17 (se non indicato in videoProcessor nella piattaforma aggiuntiva)
- Aggiunto audio:true, se è il caso, nella proposta di configurazione della telecamera nella stanza.
- Modifica delle priorità della custom config per allarme e termostato (preconfigurazione nei plugin di allarme).
- Mostrate di nuovo le modalità per verisure per permettere agli utenti di riconfigurare la preconfigurazione.
- **_ATTENZIONE_: dopo il 30-06-2020 il plugin non sarà più compatibile con Debian Jessie (8). In parte è già così, ma per chi non aggiorna da molto tempo il plugin poteva ancora funzionare...**

> https://community.jeedom.com/t/homebridge-et-tous-mes-plugins-utilisant-nodejs-fin-de-support-de-debian-8-jessie-le-30-juin/26999

- **_ATTENZIONE_: i sistemi x86 a 32 bit non sono più supportati da un po' in NodeJS12, quindi in questo caso l'installazione delle dipendenze diventa impossibile, con un messaggio chiaro.**

27&28-04-2020
-------------
- Aggirato un problema del repo jeedom

19-04-2020
-------------
- Correzione delle stime di framerate e dimensione delle telecamere nella proposta di JSON mostrata
- Correzione se non c'è un URL di cattura immagine ma solo uno stream rtsp delle telecamere nella proposta di JSON mostrata
- Correzione del rilevamento RPi per proporre OMX come codec delle telecamere nella proposta di JSON mostrata
- Preset delle modalità di allarme e termostato per i plugin di terze parti (Verisure, per esempio)
- Correzione dell'installazione delle dipendenze su vecchi sistemi e smart

30-03-2020
-------------

- Corretto il branch in DebugInfo
- Correzione dei colori arancioni nei select per Finestre motorizzate + CO
- Cambiato il font dei log in monospaced
- Nuovo sistema di log delle dipendenze, più chiaro: si vede subito se c'è un problema o no


13-02-2020
-------------

- Uso del metodo di filtraggio (tramite la cache homebridge::event) degli eventi del core (event::changes) per non ricevere più gli eventi su comandi senza tipo generico (meno carico di elaborazione e log più semplici, soprattutto per chi ha blea e unifi o qualsiasi plugin che fa molti aggiornamenti)
- Mostrato il branch nelle dipendenze
- Riga di info del sistema all'inizio dell'installazione delle dipendenze
- corretto il "copia tutto" in debugInfo

28-01-2020
-------------

- Log più chiari nel demone
- Architettura in DebugInfo
- Mostrate info di debug all'inizio dell'installazione delle dipendenze
- Verifica che npm esista prima di installare/disinstallare un plugin per homebridge

17-01-2020
-------------

- Corretto un errore se $eqLogicToSave è vuoto
- Mostrati tutti i tipi generici (anche Allarme, Telecamera, Modalità, Meteo, ecc.)
- Mostrata la config delle modalità di allarme anche senza plugin di allarme (serve un refresh dopo aver definito Action/Alarme mode e salvato)
- Riclassificato il tipo generico "Qualità dell'aria (indice AQI) (Homebridge)" in Ambiente
- Ricolorati di arancione i tipi generici specifici di Homebridge (funzionava in V3) per la V4

09-01-2020
-------------

- Corretto l'errore 500 all'installazione di un plugin per homebridge
- Avvio del demone in Insecure se c'è una config per google-smarthome (come alexa)

02-01-2020
-------------

- Migliore calcolo della risoluzione della telecamera (meno 0) per il JSON e "UNKNOWN PLEASE SEE CAM DOCUMENTATION" se non si riesce a trovare l'info.
- Installazione di nodejs v12 anche su i686 32 bit. (annullato il 03-01-2020)
- Correzione per un bug del core se object_id = -1.
- Aggiunto il tag V4 in info.json per mostrarlo nel market.
- Installazione migliorata (rimosso package-lock.json e ripristinati i diritti www-data:www-data sulla cartella node_modules).
- Disattivato avahi all'avvio del sistema solo su smart (per il bug per cui si avvia nel 1970) e non più sugli altri sistemi.
- Piattaforme aggiuntive: se un campo di una piattaforma contiene | nel suo valore, non funziona (a causa del separatore di piattaforme); si aggira lasciando la possibilità di mettere [pipe] nel campo. In questo caso funziona! (per homebridge-nest).
- Correzione per le luci che usano Info/Lumière Etat (binaire) e Info/Lumière Etat e il caso particolare in cui Info/Lumière Etat (binaire) si trova dopo Info/Lumière Etat nell'ordine dei comandi
- Correzione per i pulsanti (l'interruttore torna automaticamente su spento dopo l'accensione)
- Aggiunti i tipi generici Info/Valvola generica Durata e Info/Valvola generica Durata residua per le valvole in Eve


30-12-2019
-------------

- Nessuna modifica, versione per allineare un ritorno a capo con la beta


10-12-2019
-------------

- aggirata una modifica del plugin mode

15-10-2019
-------------

- aggiornamenti compatibilità V4 (design)

09-09-2019
-------------

- versione minima di jeedom: 3.3.24 (per compatibilità V4)

06-09-2019
-------------

- correzione per i386 (i686) 32 bit (installa la versione 8)

v1.4.9 (28&29-08-2019) (e i giorni seguenti...)
-------------

- cambio del limite a 149 dispositivi
- rilevamento dell'hub HomeKit + avviso se assente (per indicare che l'accesso a distanza è impossibile)
- compatibilità buster e nodejs12 (+ su smart)


v1.4.8 (22&23-03-2019) + (29&30-03-2019)
-------------

- BugFix: rimuovere un tipo generico (homebridge)
- BugFix: --allow-unauthenticated per il pacchetto non firmato su repo.jeedom su smart

v1.4.7 (28&29-01-2019)
-------------

- Aggiunto il tipo generico CO (monossido di carbonio)
- Migliore rimozione dell'homebridge-alexa globale per non avere conflitti con l'esistente
- Aggiornamento di Homebridge a 0.4.46


v1.4.6 (09&10-01-2019)
-------------

- Trasferimento della doc in una doc centralizzata
- Correzioni nella doc

v1.4.5 (23&24-11-2018)
-------------

- Rimosso il tipo Umidità per il nuovo elemento del plugin Thermostat (inutile perché collegato a un altro elemento)
- Corretto un bug sul tipo generico Info/Batteria in carica
- Aggiunto un rilevatore di CO2 nell'accessorio di qualità dell'aria per CO2 che scatta a >=1400ppm
- Rilevamento di Raspberry e delle condizioni per usare h264_omx se c'è una telecamera
- Corretto un bug sul tipo generico Info/Generico di tipo Altro: ora viene mostrato in Eve (per UPSAPC)
- Correzione Nuki: l'incontro elettrico non è più obbligatoriamente un interruttore + correzione dello stato
- Correzione delle soglie di CO2 per allinearsi a Netatmo
- Gestione del tipo generico info/Rumore (dB) + valutazione del rumore (in base alle soglie Netatmo)
- Corretto un bug di installazione delle dipendenze per vecchie architetture (arm6l)
- Aggiornamento di Homebridge a 0.4.45

v1.4.4 (18&19-10-2018)
-------------

- Nuovi tipi:
	- Sirena (configurata come un allarme senza modalità)
	- Finestra motorizzata
- Nascoste le modalità di termostato o allarme non configurate.
- Migliore integrazione di Jeelink per allarme e termostato.
- Configurazione automatica della serratura Nuki

v1.4.3 (05&06-09-2018)
-------------

- Nuovi tipi di valvole:
	- Rubinetto
	- Irrigazione
	- Valvola generica (appare come un rubinetto in Casa ma diversa in Eve)
- Nuovo tipo Ventilatore (On/Off oppure con un variatore di velocità in percentuale)
- Migliore visualizzazione degli Info/Generico
- Aggiunto www-data al gruppo video (accesso all'accelerazione hardware)
- Possibilità di forzare il videoProcessor delle telecamere (ffmpeg o avconv)
- Piccola interfaccia per gestire i moduli npm homebridge-* installati sul sistema (tranne Alexa e camera-ffmpeg che sono già installati)
- Aggiornamento della doc + traduzioni inglesi (il giorno dopo) + traduzioni spagnole (gracias a Bull!)
- Possibilità di rinominare un accessorio direttamente in Jeedom (nickname)
- Modifiche cosmetiche nelle stanze del plugin, la checkbox "Invia a Homebridge" si trova davanti al nome del dispositivo.

v1.4.2 (02&03-07-2018)
-------------

- Installazione delle dipendenze più rapida.

- Aggiornamento della versione di Homebridge, meno compilazione, niente più caratteri speciali all'inizio dei log

- Corretto il riconoscimento di docker con gli ultimi Core (Docker -> docker)

- preparazione per la configurazione automatica delle telecamere in base al plugin camera, visualizzazione della config.

- preparazione per la gestione delle liste per i termostati

- homebridge-alexa preinstallato, non resta che aggiungere la config nelle piattaforme aggiuntive.

- integrazione del plugin Mode: creazione di un interruttore per modalità (si escludono a vicenda). Permette: "Ehi Siri, attiva la modalità vacanza". Se si disattiva un interruttore attivo, viene eseguita l'azione jeedom "Mode Précédent" (modalità precedente).

v1.4.1 (24&25-04-2018)
-------------

- Plugin Meteo, Darksky, METAR in parte compatibili (temperatura e umidità in Casa) (più informazioni in Elgato Eve! (pressione, velocità e direzione del vento, indice UV, ecc.))

- Compatibilità Smart su Stretch

- Tipo generico CO2 con grafico della qualità dell'aria su Eve

- Corretto un bug se Jeedom restituisce "" in un comando info di tipo numerico.

- Aggiornamento per compatibilità Jeedom Core 3.2.x

> Attenzione: l'aggiornamento va fatto DOPO l'aggiornamento a Jeedom Core 3.2.x perché i dati esistenti siano migrati al nuovo sistema di tipi generici del Core.

v1.4.0 (22&23-03-2018)
-------------

- Documentazione nel nuovo formato + aggiornamento di @BPhoque

- Migliore codice di generazione per il codice QR (in php).

- Cambiate diverse etichette nella configurazione del plugin.

- Nuovo tipo specifico homebridge: "Occupazione", leggermente diverso da "movimento" in Casa e in Eve; è più chiaro per mostrare per esempio una presenza (piuttosto che un movimento).

- Nuovo tipo specifico homebridge: "Online", che permette di mettere il componente in "Nessuna risposta" in Casa se ha il valore 0.

- Nuovo tipo specifico homebridge: "Pulsante", che in realtà è un interruttore che si spegne da solo. Permette di associare qualsiasi comando azione di tipo "altro".

- Supporto del tipo generico Azione/Generico solo per i comandi azione di tipo "Predefinito". (Come un pulsante).

- Supporto dei comandi della telecamera come pulsanti (Su, Giù, Sinistra, Destra, Zoom avanti, Zoom indietro, Preset) e della registrazione come interruttore.

- Migliore gestione del tipo Altoparlante (se non c'è Mute).

- Gestione automatica della serratura TheKeys.

- Separazione dei tipi "Presa" e "Interruttore".

- Le prese in Jeedom sono ora vere prese in Homebridge.

- Gli scenari Jeedom sono aggiunti come interruttori in Homebridge (se selezionati nella configurazione).

- Componente "Pressione" modificato per apparire meglio in Eve.

- Gli interruttori programmabili fanno la loro comparsa in HomeKit.

    - Interruttore programmabile (multivalore) (Homebridge):
        - Si tratta di un interruttore con un comando di tipo info che conterrà più valori in funzione del tipo di clic effettuato. ("click", "double_click", "long_click"

    - Interruttore programmabile binario (Clic singolo) (Homebridge):
        - Si tratta di un interruttore in cui il comando di tipo info è binario e corrisponde a un clic singolo sul pulsante.
    - Interruttore programmabile binario (Doppio clic) (Homebridge):
        - Si tratta di un interruttore in cui il comando di tipo info è binario e corrisponde a un doppio clic sul pulsante.
    - Interruttore programmabile binario (Clic lungo) (Homebridge):
        - Si tratta di un interruttore in cui il comando di tipo info è binario e corrisponde a un clic lungo sul pulsante.
 
- Compatibilità (Alpha) con Docker: (ancora nessun supporto) ma sono state fatte alcune modifiche per facilitare l'uso del plugin nel Docker ufficiale Jeedom in modalità di rete "Host".

- Grafici nell'app Eve (supporto Alpha). Funziona per i seguenti tipi:

    - Temperatura (ogni punto è una media dei 10 min precedenti)
    - Umidità (ogni punto è una media dei 10 min precedenti)
    - Pressione (ogni punto è una media dei 10 min precedenti)
    - Porta o Finestra
    - Movimento
    - Potenza elettrica (ogni punto è una media dei 10 min precedenti)

> È un supporto Alpha, giusto perché è divertente :) I grafici sono stati sviluppati tramite reverse engineering dei componenti Elgato Eve e possono esserci delle incongruenze. I dati dei grafici sono quelli raccolti mentre il demone Homebridge è in funzione, quindi possono mancare delle informazioni. I grafici sono solo a titolo informativo. A parte i primi tre tipi che possono stare nello stesso dispositivo, gli altri non possono essere combinati (bisogna attenersi ai prodotti Elgato).

> Per far apparire i grafici servono dei dati e se la prima volta non vedete nulla, bisogna chiudere completamente l'app Eve e poi riaprirla perché aggiorni i componenti.

v1.3.5 (12-12-2017)
------------------
- Non serve più selezionare l'utente
- Non serve più che le azioni facciano riferimento allo stato a cui sono collegate, tranne che per multiprese o multirelè (vengono suddivisi)
- Codice QR per configurare il bridge (attenzione: per le telecamere e le piattaforme aggiuntive bisogna sempre scansionare il PIN)
- Config più bella
- Mostrare un errore se l'indirizzo interno è in https
- Aggiornamento di Homebridge a 0.4.32 e HAP-Nodejs a 0.4.36

v1.3.4 (29-11-2017)
-------------------
- Riscritto il modo di funzionamento dei termostati, più logico :)
- Accessorio aggiuntivo per installare i plugin Homebridge che pubblicano solo un accessorio
- Aggiornamento della documentazione.
- Correzioni di bug

v1.3.3 (13-11-2017)
-------------------
- Modifica della documentazione
- Gestione delle azioni Apri e Chiudi per le porte dei garage.
- DebugInfo mostra ora il log di creazione degli accessori (se non è ancora troncato)

v1.3.2 (09, 10 e 12-11-2017)
---------------------
- File unificato per la doc
- Corretto un altro bug sull'inversione
- Corretto il bug di Siri "Apri tutte le tapparelle del soggiorno"
- Migliore riparazione e reinstallazione
- Documentazione corretta

v1.3.1 (31-10-2017)
---------------
- Bug invertBinary su presenza senza inversione
- Aggiornamento della documentazione
- Compatibilità con la serratura Nuki

v1.3 (30-10-2017)
------------------
- Plugin separato dal plugin App Mobile.
- Recupero della configurazione del plugin App Mobile se è installato.
- Migliore riparazione e installazione più approfondita per evitare problemi vari.
- Documentazione completamente riscritta e adattata da @bphoque, quasi 60 pagine A4!!!
- Tipo "Info/Generico" supportato per le info Jeedom di tipo Numerico, Binario, Altro solo nell'app Eve (non ancora disponibile in "Casa").

>Non modificare questo tipo in Jeedom mentre Homebridge è in funzione

- I tipi generici "Info/Urto", "Info/Vento (direzione)", "Info/Vento (velocità)", "Info/Pioggia (mm/h)", "Info/Pioggia (accumulo)", "Info/Pressione", "Info/Suono (dB)" sono gestiti come "Info/Generico" e mostrati in Eve.
- Luci: il funzionamento è corretto per alcuni plugin (vedi annuncio sul forum)
> Se avevate un bridge Philips Hue v1, ora avete accesso a HomeKit.
- Allarme: le modalità si possono associare a quelle imposte da HomeKit: Assente, Notte, Presente, Disattivato. Funziona in consultazione E in azione.
- Termostato: (funziona meglio in Eve): la temperatura di setpoint funziona, le modalità si possono associare a quelle imposte da HomeKit: Riscalda, Raffredda. Dato che la regolazione avviene in Jeedom, la modalità auto non serve a nulla in HomeKit. Lo stato è in un campo generico (visibile in Eve) (questo modo di fare permette di associare le modalità e di avere una funzionalità in più invece di mostrarvi semplicemente che il riscaldamento riscalda). Anche il blocco appare in Eve.
- Nuovo design del plugin, semplificazione, non serve più scegliere i plugin da inviare a Homebridge, la scelta è ora per dispositivo.
- Finestra "DebugInfo" (a livello di log "info" o "debug") per fornire elementi importanti della vostra configurazione in caso di richiesta di aiuto sul forum (su richiesta).
- I dispositivi invisibili vengono aggiunti a Homebridge finché "Invia a Homebridge" è selezionato.
- Temporizzazione degli slider delle luci, delle tapparelle e dei volumi, altrimenti tutti i valori vengono inviati a Jeedom; ora lo sono solo se lo slider in Casa non si muove più da 500 ms.
- Tipo generico ufficiale Manomissione supportato (binario).
- Possibilità di personalizzare gli stati delle porte del garage (Aperta (255), In apertura (254), Ferma (253), In chiusura (252), Chiusa (0)) con altri valori.
- I tipi specifici di Homebridge: ora ho la possibilità di creare tipi specifici per Homebridge; non fanno parte del core (come i tipi generici) ma li completano. Bisogna però definirli manualmente nel plugin (i tipi generici restano quelli principalmente usati, questi tipi sono un'aggiunta per i tipi generici che non esistono).
- Nuovi tipi specifici di Homebridge:
    - Stato Difettoso (binario: 0:no/ 1:sì -> può essere associato a un binario che rappresenta per esempio un nodo morto in Z-Wave).
    - Stato Attivo (binario: 0:no/ 1:sì -> può essere associato allo stato "online" di una Xiaomi Yeelight per esempio).
- Altoparlanti, dovrebbe funzionare automaticamente con il plugin Sonos per esempio (da testare), i tipi sono:
    - Info/Altoparlante Muto (binario)
    - Info/Altoparlante Volume (percentuale)
    - Action/Altoparlante Muto
    - Action/Altoparlante Riattiva audio
    - Action/Altoparlante Alterna muto (o Toggle o Mute/Unmute, le due scelte sono possibili separatamente)
    - Action/Altoparlante Volume (tipicamente uno slider)

>Info/Altoparlante Muto è obbligatorio, è strano ma è un obbligo di HomeKit.

v1.2.1
--------
- Bugfix: sensori Finestre
- Bugfix: tapparelle Somfy
- Bugfix: consumo elettrico che dà problemi su componenti Z-Wave
- Bugfix: In carica per dispositivi con batteria

v1.2.0
-------
- Release stabile

v1.1.4
----
- Bugfix: unregister Accessories in caso di errore
- Aggiornamento di Homebridge e HAP-NodeJS
- Bugfix: Temperature isNaN -> 0
- pre-supporto Manomissione
- Bugfix: vietato inviare a HomeKit un valore Null o Undefined
    
v1.1.2
----
- Supporto di base per l'allarme: serve una config nel plugin per associare le modalità NOTTE, ASSENTE, PRESENTE a ALARM_SET_MODE Jeedom
    
v1.1.1
--------
- Bugfix: ripristino dei valori in cache al riavvio
- Bugfix: limitazione dei valori del sensore di luce

v1.1.0
--------
- Supporto delle Piattaforme Homebridge in modalità esperto (Telecamere, altro...)
- Documentazione del codice
- Freeze delle funzionalità, debugging da fare in vista di una versione stabile

v1.0.27
---------
- Semplificata l'aggiunta/eliminazione dei servizi
- Iniziato a risolvere i problemi LightBulbs ma non finito

v1.0.26
----------
- Gestione della percentuale di batteria tramite il tipo generico "BATTERY"
- Se < 20% si imposta un flag "LowBattery" in HomeKit da mostrare in Casa/Eve/...
- Gestione di "in carica" impostata su "non ricaricabile" per ora perché bisogna vedere come si gestisce in Jeedom

v1.0.25
--------
- Pulizia del codice e semplificazione
- Migliore gestione dei servizi in caso di loro modifica (modifica dei tipi generici)

v1.0.24
----------
- Ottimizzazione (i cicli si interrompono se si è trovato l'elemento, più veloce sulle grandi installazioni)

v1.0.23
--------
- se una tapparella è aperta al 95% mostrare 100% in Casa (usura meccanica, ricalibrazione)

v1.0.22
--------
- Preparazione dei Campanelli in previsione del supporto in HomeKit da parte di Apple

v1.0.21
----------
- Corretta la gestione delle Serrature, funzionano
*!!! se usate un iPad come hub HomeKit, ricordatevi di disattivare Siri per evitare che qualcuno gridi "Siri, apri la porta d'ingresso" dalla cassetta delle lettere (è successo!) !!!*

v1.0.20
-------
- Log più chiari e più dettagliati sulla creazione delle Characteristics

v1.0.19
---------
- Supporto per le porte del garage/barriere. Usare solo BARRIER_STATE o GARAGE_STATE (stesso trattamento, stati 255,254,253,252,0) e GB_TOGGLE

v1.0.18
--------
- Combinati i tipi OPENING e OPENING_WINDOW perché sono uno stesso tipo in Homebridge.
- Aggiunti il Model (nome del tipo dell'eqLogic) e il Serial Number (id dell'oggetto + id logico) in Homebridge.

v1.0.17
--------
- Considerato il livello di debug del plugin App Mobile (bisogna salvare il livello e riavviare il demone perché sia applicato)
- Semplificazione del codice (tolte cose inutili come la creazione di un server http)

v1.0.16
--------
- attivazione di una modalità debug nella piattaforma, sarà collegata allo stato del plugin.
- Messaggi del log in francese, più dettagli e più chiarezza per aiutarvi ancora meglio in caso di problemi.
- Modifica dei parametri di composizione degli UUID: solo l'id Jeedom e il nome del dispositivo (prima si considerava la stanza Jeedom).

>Questo significa che all'installazione di questa versione i vostri dispositivi in Casa spariranno per riapparire nella stanza predefinita (e rompere le vostre scene e automazioni).

    - Punto positivo: ora potete cambiare stanza ai dispositivi in Jeedom senza perderli in Casa. Purtroppo non cambieranno in Casa (non implementato in Homebridge).
    - per ora ho mantenuto il nome del dispositivo nell'identificativo perché rinominare un dispositivo in Jeedom romperebbe comunque tutto in Casa (per ora).
- Modifica dell'intervallo di long polling per ottimizzare i sistemi con meno cambi di stato.
- Modifica del modello di funzionamento. Ora si prende lo stato dei dispositivi all'avvio del plugin e lo si aggiorna in tempo reale a ogni cambiamento in Jeedom o in Casa. Meno richieste all'API Jeedom, tempi di risposta più brevi in Casa.
- Aggiunta una pulizia alla fine dell'aggiunta a Homebridge dei dispositivi presenti in Jeedom: tutto ciò che non è stato aggiunto/modificato viene eliminato da Homebridge (se avete reso invisibile un dispositivo o l'avete eliminato in Jeedom per esempio).
- Rimosso il pulsante Rigenera il file di configurazione: non serve più, quando si salva la configurazione si rigenera automaticamente il file e si riavvia il daemon.
- Rimosso il pulsante Cancella la cache: non serve più, si gestisce l'eliminazione individuale dei dispositivi.

>Se nonostante tutto avete un problema con un dispositivo: deselezionate "Invia a Homebridge" | riavviate il daemon | riselezionate "Invia a Homebridge" | riavviate il daemon: sarà ricreato in modo pulito (e nella stanza predefinita di Casa).

- Aggiunti avvisi e messaggi di attenzione se ci si avvicina al fatidico numero di 100 accessori inviati a Homebridge (HomeKit non supporta più di 100 accessori).
- All'avvio del daemon si verifica che avahi-daemon e dbus siano avviati, altrimenti si avviano.
- All'installazione delle dipendenze, avahi-daemon e dbus vengono messi su enabled se non lo sono.
- Correzioni varie, semplificazioni e ottimizzazioni.
    

