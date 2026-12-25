---
layout: default
lang: it_IT
title: Plugin Homebridge - Changelog
description: Changelog del plugin Homebridge
---

Registro delle modifiche
=========

25-02-2022
----------

* Correzione di apt-get update per i vecchi sistemi. Promemoria: la V3 non è più aggiornata! passate almeno a jeedom v4 per approfittare delle novità!

10-02-2022
----------

* Congelata la versione del plugin per Jeedom V3 alla stable del 17-12-2021. La V3 non avrà più aggiornamenti del plugin. Fine del supporto per la V3. Se avete ricevuto questo aggiornamento, siete ancora in V3: aggiornate almeno a V4 al più presto!

17-12-2021
----------

* Se una tapparella non ha stato e ha solo i pulsanti Su e/o Giù e/o Stop, verranno creati degli interruttori per questi pulsanti.
* Correzione delle immagini in 4.2 + copia e incolla in debugInfo
* Compatibilità GenType con 4.2
* Il tipo generico "Perdita d'acqua" passa come il tipo generico "Allagamento" (è un doppione ma vabbè...)
* Aggiunta la modalità 0 se non è stata trovata alcuna modalità per l'allarme (Casa si comporta meglio in caso di uso non normale dei tipi generici di allarme)
* Non restituire alcun valore per l'allarme se ALARM_ENABLE_STATE = 1 (Casa si comporta meglio in caso di uso non normale dei tipi generici di allarme)
* Lo stato della tapparella può ora essere binario (e anche lo stato di chiusura) e in questo caso è supportato anche invertBinary.

08-12-2021
----------
* Homebridge 1.3.8
* Homebridge-gsh 2.2.0
* aggiunto --allow-releaseinfo-change ad apt update per evitare errori se debian cambia release

16-09-2021
----------
* Homebridge-gsh 2.1.0

18-08-2021
----------
* Compatibilità Debian 11 (uso di node al posto di nodejs)

17-08-2021
----------
* Homebridge 1.3.4 (usando 'bonjour-hap' al posto di 'ciao' finché 'ciao' non è a punto)
* Supporto di un nuovo tipo generico specifico di homebridge "Info/Pannello di stato di chiusura (homebridge)" che gestisce le tapparelle con una percentuale di chiusura (100% = chiusa / 0% = aperta) al posto di apertura
* Codice QR mostrato più rapidamente (messa in cache)
* Semplificazione del codice se jeedom >3.2.1 (cosa sempre vera dato che il plugin richiede 3.3.24)
* Gestione di più interfacce di rete: in tal caso (diverse da tun), la configurazione del plugin permetterà di selezionare l'interfaccia su cui pubblicare l'mDNS di homebridge (attenzione ai loop!!! da usare solo se il sistema fa da ponte tra due reti!!!)
* Corretto un piccolo bug di visualizzazione dei termostati nella configurazione delle modalità
* Migliore visualizzazione in caso di errore del codice PIN nel plugin
* Aumento del tempo di attesa da 3 a 7 secondi durante il controllo di github

16-03-2021
----------
* Correzione per accessories vuoto

20-02-2021
----------
* Correzione della validazione JSON in caso di piattaforme e accessori vuoti
* Disattivazione della correzione ortografica nelle textarea delle piattaforme e degli accessori
* Cambio della modalità di installazione del plugin homebridge-jeedom per la compatibilità con npm 7
* Bloccare homebridge alla 1.1.7 finché la 1.3.x non è stata testata in beta

08-02-2021
-----------
* Correzione per tornare a Nessun tipo generico se il tipo generico è un tipo (homebridge) su safari.
* Validatore JSON nelle piattaforme e accessori aggiuntivi (obbligatorio per salvare).
* Messaggio in config.json per evitare che gli utenti lo modifichino direttamente e che venga sovrascritto.
* Nascosto l'"heartbeat" nella configurazione del plugin, perché non ha senso dato che non ci sono eqLogic.
* Correzione: un termostato con solo un setpoint (info+azione) resta attivo

20-01-2021
-------------
* Aggiornamento homebridge 1.1.7
* Nuovi tipi generici per gestire l'inclinazione delle tapparelle, orizzontale o verticale. (uno stato e un'azione)
	* Finestra di stato dell'inclinazione orizzontale (Homebridge)
	* Cursore di inclinazione orizzontale (Homebridge)
	* Otturatore di stato a inclinazione verticale (Homebridge)
	* Cursore Inclinazione verticale (Homebridge)
* "scheduledBackupDisable" in config-ui-x: del backup si occupa jeedom, non serve.
* Migliore correzione per i problemi di prefix di NodeJS.
* Correzione di un problema di ordine dei comandi per le Tapparelle e le Finestre automatiche.
* Aggiunto l'HomePod mini all'elenco degli hub HomeKit riconosciuti.
* Correzione di un messaggio di errore se google non risponde per la creazione del codice QR.
* Homebridge non riceverà più gli eventi jeedom dei comandi appartenenti a dispositivi non inviati a homebridge.
* Migliore indicazione dell'utilità del dispositivo telecamera nella sua stanza. Il JSON non viene più mostrato lì (usare l'importazione).
* Miglioramento di DebugInfo per la cache.
* Correzione se il consumo totale (elettrico) è in Wh -> convertire in kWh e se la potenza è in kW -> convertire in W
* Correzione del colore delle luci, dovrebbe essere molto più preciso (e non più rosso quando era bianco)
* Gestione dell'autenticazione di Config-UI-X: una volta attivata nella configurazione di homebridge, potete modificarla in Config-UI-X > tre puntini in alto a destra > Gestione utenti. È possibile che il cookie resti valido: disconnettetevi da Config-UI-X (menu a tre puntini) per verificare.
* Aggiunto (?) nella configurazione, oltre al tooltip, per dare più informazioni su alcune funzioni.
* Migliore arresto del demone, più rispettoso, per lasciare a homebridge il tempo di scrivere la sua cache se il sistema è troppo lento.

18-01-2021
----------
* Messaggio di errore nel log "homebridge" quando aggiungete una piattaforma aggiuntiva con un JSON non valido.
* La piattaforma viene aggiunta nonostante l'errore di JSON non valido -> crash del demone, ma almeno avrete un messaggio di errore.
* Verifica che NodeJS sia installato per dependances_info.

07-01-2021
----------
* Nuova immagine nel market
* Icona senza il nome del plugin (nuova norma)

23-12-2020
----------
* Corretta la descrizione (multilingue) e le schermate sul market

23&24-11-2020
-------------
* Correzione dell'npm prefix solo se npm è presente sulla macchina

16&17-11-2020
----------
* Aggiornamento della documentazione su vari punti
* Correzioni ortografiche.
* Aggiornamento dell'installazione di nodejs 12.19.0 su arm6l (Mini+, raspberry 1, 2 o 0). non supportato ma best effort.
* Correzione per problemi di prefix sulla vostra installazione (dovuti a un altro plugin o a una manipolazione manuale)
* Log di comando vuoto come errore (bug quando si clicca su Prova sul comando di un altro plugin) nel log "homebridge"
* Bloccata l'installazione su i386 32 bit buster.

06&07-11-2020
-------------
* Fusione automatica di più piattaforme camera-ffmpeg in una sola piattaforma contenente più telecamere.
* Aggiunta la possibilità di non integrare automaticamente un dispositivo in homebridge per impostazione predefinita (vedi configurazione del plugin).
* Importazione tramite un pulsante delle telecamere del plugin camera (**se hanno un "URL dello stream"**, verificare poi l'importazione nelle piattaforme aggiuntive! **Non modificare in seguito il serialNumber, altrimenti alla prossima importazione avrete un doppione**).
* Importazione tramite un pulsante delle telecamere del plugin Hikvision.
* Importazione tramite un pulsante delle telecamere del plugin Synology Surveillance Station.
* L'installazione delle dipendenze corregge automaticamente alcuni errori Linux del gestore di pacchetti.
* Separazione dei log di debug nativi di homebridge e dei suoi plugin in un pulsante nella configurazione del plugin. Così il log è più semplice e leggibile per gli utenti anche in modalità debug, e il supporto è più semplice con log più concisi.
* Installazione di homebridge-config-ui-x tramite le dipendenze + pulsante per accedervi. (installare/disinstallare/aggiornare plugin + riavviare homebridge + vedere se gli accessori funzionano (pratico per chi usa homebridge-alexa o homebridge-gsh e non ha un iDevice)!)

>**_ATTENZIONE_: le modifiche alla config fatte in questa interfaccia non saranno (ancora) considerate, per ora è solo a titolo di test!**

* Rimossa la possibilità di migrare da **homebridge del plugin mobile** a **homebridge indipendente** (la separazione è avvenuta 3 anni fa)
* Fine ufficiale del supporto per Debian 8 Jessie.
* Aggiornamento di Homebridge a 1.1.6 e HAP-NodeJS a 0.7.9 (le versioni successive danno problemi ad alcuni...)
* Aggiornamento di homebridge-alexa all'ultima versione
* Aggiornamento di homebridge-camera-ffmpeg all'ultima versione (ffmpeg integrato che supporta l'audio con codec nativo)
* Installazione di homebridge-config-ui-x nell'ultima versione
* Installazione di homebridge-gsh nell'ultima versione

>**_ATTENZIONE_: dalla versione 2.0.0 di homebridge-camera-ffmpeg, le telecamere fanno parte del bridge Jeedom!!! Dopo il riavvio del demone con questo aggiornamento, vi ritroverete con le telecamere doppie in Casa: dovrete eliminare la vecchia e tenere quella collegata al bridge Jeedom. Per vedere la differenza, toccate l'ingranaggio della telecamera: sotto "Includi nei preferiti" vedrete "Bridge >"**

![Exemple](https://raw.githubusercontent.com/NebzHB/jeedom_docs/master/plugins/homebridge/images/exemple.jpg){:width="300px"}
**Esempio di telecamera da CONSERVARE durante la migrazione!**

* Per aiutarvi a fare questa modifica, la prima volta apparirà un piccolo aiuto nella configurazione del plugin SE il demone è avviato e SE avete delle telecamere e SE non l'avete ancora confermato.

![ProcedureMigrationCameras](../images/migrationCameras.png){:height="300px"}

>**_ATTENZIONE_: se avete problemi di stream dopo la migrazione, cambiate il nome della telecamera nelle piattaforme aggiuntive e riavviate il demone**



30-07-2020
----------
* Preparazione di jeedom per l'upgrade (questo non significa che arriverà il 1° agosto ;) restano cose da correggere)

11&12-05-2020
-------------
* Preparazione del supporto dell'FFMPEG integrato se homebridge-camera-ffmpeg >= 0.1.17 (se non indicato in videoProcessor nella piattaforma aggiuntiva)
* Aggiunto audio:true, se è il caso, nella proposta di configurazione della telecamera nella stanza.
* Modifica delle priorità della custom config per allarme e termostato (preconfigurazione nei plugin di allarme).
* Mostrate di nuovo le modalità per verisure per permettere agli utenti di riconfigurare la preconfigurazione.
* **_ATTENZIONE_: dopo il 30-06-2020 il plugin non sarà più compatibile con Debian Jessie (8). In parte è già così, ma per chi non aggiorna da molto tempo il plugin poteva ancora funzionare...**

> https://community.jeedom.com/t/homebridge-et-tous-mes-plugins-utilisant-nodejs-fin-de-support-de-debian-8-jessie-le-30-juin/26999

* **_ATTENZIONE_: i sistemi x86 a 32 bit non sono più supportati da un po' in NodeJS12, quindi in questo caso l'installazione delle dipendenze diventa impossibile, con un messaggio chiaro.**

27&28-04-2020
-------------
* Aggirato un problema del repo jeedom

19-04-2020
-------------
* Correzione delle stime di framerate e dimensione delle telecamere nella proposta di JSON mostrata
* Correzione se non c'è un URL di cattura immagine ma solo uno stream rtsp delle telecamere nella proposta di JSON mostrata
* Correzione del rilevamento RPi per proporre OMX come codec delle telecamere nella proposta di JSON mostrata
* Preset delle modalità di allarme e termostato per i plugin di terze parti (Verisure, per esempio)
* Correzione dell'installazione delle dipendenze su vecchi sistemi e smart

30-03-2020
-------------

* Corretto il branch in DebugInfo
* Correzione dei colori arancioni nei select per Finestre motorizzate + CO
* Cambiato il font dei log in monospaced
* Nuovo sistema di log delle dipendenze, più chiaro: si vede subito se c'è un problema o no


13-02-2020
-------------

* Uso del metodo di filtraggio (tramite la cache homebridge::event) degli eventi del core (event::changes) per non ricevere più gli eventi su comandi senza tipo generico (meno carico di elaborazione e log più semplici, soprattutto per chi ha blea e unifi o qualsiasi plugin che fa molti aggiornamenti)
* Mostrato il branch nelle dipendenze
* Riga di info del sistema all'inizio dell'installazione delle dipendenze
* corretto il "copia tutto" in debugInfo

28-01-2020
-------------

* Log più chiari nel demone
* Architettura in DebugInfo
* Mostrate info di debug all'inizio dell'installazione delle dipendenze
* Verifica che npm esista prima di installare/disinstallare un plugin per homebridge

17-01-2020
-------------

* Corretto un errore se $eqLogicToSave è vuoto
* Mostrati tutti i tipi generici (anche Allarme, Telecamera, Modalità, Meteo, ecc.)
* Mostrata la config delle modalità di allarme anche senza plugin di allarme (serve un refresh dopo aver definito Action/Alarme mode e salvato)
* Riclassificato il tipo generico "Qualità dell'aria (indice AQI) (Homebridge)" in Ambiente
* Ricolorati di arancione i tipi generici specifici di Homebridge (funzionava in V3) per la V4

09-01-2020
-------------

* Corretto l'errore 500 all'installazione di un plugin per homebridge
* Avvio del demone in Insecure se c'è una config per google-smarthome (come alexa)

02-01-2020
-------------

* Migliore calcolo della risoluzione della telecamera (meno 0) per il JSON e "UNKNOWN PLEASE SEE CAM DOCUMENTATION" se non si riesce a trovare l'info.
* Installazione di nodejs v12 anche su i686 32 bit. (annullato il 03-01-2020)
* Correzione per un bug del core se object_id = -1.
* Aggiunto il tag V4 in info.json per mostrarlo nel market.
* Installazione migliorata (rimosso package-lock.json e ripristinati i diritti www-data:www-data sulla cartella node_modules).
* Disattivato avahi all'avvio del sistema solo su smart (per il bug per cui si avvia nel 1970) e non più sugli altri sistemi.
* Piattaforme aggiuntive: se un campo di una piattaforma contiene | nel suo valore, non funziona (a causa del separatore di piattaforme); si aggira lasciando la possibilità di mettere [pipe] nel campo. In questo caso funziona! (per homebridge-nest).
* Correzione per le luci che usano Info/Lumière Etat (binaire) e Info/Lumière Etat e il caso particolare in cui Info/Lumière Etat (binaire) si trova dopo Info/Lumière Etat nell'ordine dei comandi
* Correzione per i pulsanti (l'interruttore torna automaticamente su spento dopo l'accensione)
* Aggiunti i tipi generici Info/Durata generica delle valvole e Info/Valvola generica Tempo residuo per le valvole in Eve


30-12-2019
-------------

* Nessuna modifica, versione per allineare un ritorno a capo con la beta


10-12-2019
-------------

* aggirata una modifica del plugin mode

15-10-2019
-------------

* aggiornamenti compatibilità V4 (design)

09-09-2019
-------------

* versione minima di jeedom: 3.3.24 (per compatibilità V4)

06-09-2019
-------------

* correzione per i386 (i686) 32 bit (installa la versione 8)

v1.4.9 (28&29-08-2019) (e i giorni seguenti...)
-------------

* cambio del limite a 149 dispositivi
* rilevamento dell'hub HomeKit + avviso se assente (per indicare che l'accesso a distanza è impossibile)
* compatibilità buster e nodejs12 (+ su smart)


v1.4.8 (22&23-03-2019) + (29&30-03-2019)
-------------

* BugFix: rimuovere un tipo generico (homebridge)
* BugFix: --allow-unauthenticated per il pacchetto non firmato su repo.jeedom su smart

v1.4.7 (28&29-01-2019)
-------------

* Aggiunto il tipo generico CO (monossido di carbonio)
* Migliore rimozione dell'homebridge-alexa globale per non avere conflitti con l'esistente
* Aggiornamento di Homebridge a 0.4.46


v1.4.6 (09&10-01-2019)
-------------

* Trasferimento della doc in una doc centralizzata
* Correzioni nella doc

v1.4.5 (23&24-11-2018)
-------------

* Rimosso il tipo Umidità per il nuovo elemento del plugin Thermostat (inutile perché collegato a un altro elemento)
* Corretto un bug sul tipo generico Info/Batteria in carica
* Aggiunto un rilevatore di CO2 nell'accessorio di qualità dell'aria per CO2 che scatta a >=1400ppm
* Rilevamento di Raspberry e delle condizioni per usare h264_omx se c'è una telecamera
* Corretto un bug sul tipo generico Info/Generico di tipo Altro: ora viene mostrato in Eve (per UPSAPC)
* Correzione Nuki: l'incontro elettrico non è più obbligatoriamente un interruttore + correzione dello stato
* Correzione delle soglie di CO2 per allinearsi a Netatmo
* Gestione del tipo generico info/Rumore (dB) + valutazione del rumore (in base alle soglie Netatmo)
* Corretto un bug di installazione delle dipendenze per vecchie architetture (arm6l)
* Aggiornamento di Homebridge a 0.4.45

v1.4.4 (18&19-10-2018)
-------------

* Nuovi tipi:
	* Sirena (configurata come un allarme senza modalità)
	* Finestra motorizzata
* Nascoste le modalità di termostato o allarme non configurate.
* Migliore integrazione di Jeelink per allarme e termostato.
* Configurazione automatica della serratura Nuki

v1.4.3 (05&06-09-2018)
-------------

* Nuovi tipi di valvole:
	* Rubinetto
	* Irrigazione
	* Valvola generica (appare come un rubinetto in Casa ma diversa in Eve)
* Nuovo tipo Ventilatore (On/Off oppure con un variatore di velocità in percentuale)
* Migliore visualizzazione degli Info/Generico
* Aggiunto www-data al gruppo video (accesso all'accelerazione hardware)
* Possibilità di forzare il videoProcessor delle telecamere (ffmpeg o avconv)
* Piccola interfaccia per gestire i moduli npm homebridge-* installati sul sistema (tranne Alexa e camera-ffmpeg che sono già installati)
* Aggiornamento della doc + traduzioni inglesi (il giorno dopo) + traduzioni spagnole (gracias a Bull!)
* Possibilità di rinominare un accessorio direttamente in Jeedom (nickname)
* Modifiche cosmetiche nelle stanze del plugin, la checkbox "Invia a Homebridge" si trova davanti al nome del dispositivo.

v1.4.2 (02&03-07-2018)
-------------

* Installazione delle dipendenze più rapida.

* Aggiornamento della versione di Homebridge, meno compilazione, niente più caratteri speciali all'inizio dei log

* Corretto il riconoscimento di docker con gli ultimi Core (Docker -> docker)

* preparazione per la configurazione automatica delle telecamere in base al plugin camera, visualizzazione della config.

* preparazione per la gestione delle liste per i termostati

* homebridge-alexa preinstallato, non resta che aggiungere la config nelle piattaforme aggiuntive.

* integrazione del plugin Mode: creazione di un interruttore per modalità (si escludono a vicenda). Permette: "Ehi Siri, attiva la modalità vacanza". Se si disattiva un interruttore attivo, viene eseguita l'azione jeedom "Mode Précédent" (modalità precedente).

v1.4.1 (24&25-04-2018)
-------------

* Plugin Meteo, Darksky, METAR in parte compatibili (temperatura e umidità in Casa) (più informazioni in Elgato Eve! (pressione, velocità e direzione del vento, indice UV, ecc.))

* Compatibilità Smart su Stretch

* Tipo generico CO2 con grafico della qualità dell'aria su Eve

* Corretto un bug se Jeedom restituisce "" in un comando info di tipo numerico.

* Aggiornamento per compatibilità Jeedom Core 3.2.x

> Attenzione: l'aggiornamento va fatto DOPO l'aggiornamento a Jeedom Core 3.2.x perché i dati esistenti siano migrati al nuovo sistema di tipi generici del Core.

v1.4.0 (22&23-03-2018)
-------------

* Documentazione nel nuovo formato + aggiornamento di @BPhoque

* Migliore codice di generazione per il codice QR (in php).

* Cambiate diverse etichette nella configurazione del plugin.

* Nuovo tipo specifico homebridge: "Occupazione", leggermente diverso da "movimento" in Casa e in Eve; è più chiaro per mostrare per esempio una presenza (piuttosto che un movimento).

* Nuovo tipo specifico homebridge: "Online", che permette di mettere il componente in "Nessuna risposta" in Casa se ha il valore 0.

* Nuovo tipo specifico homebridge: "Pulsante", che in realtà è un interruttore che si spegne da solo. Permette di associare qualsiasi comando azione di tipo "altro".

* Supporto del tipo generico Azione/Generico solo per i comandi azione di tipo "Predefinito". (Come un pulsante).

* Supporto dei comandi della telecamera come pulsanti (Su, Giù, Sinistra, Destra, Zoom avanti, Zoom indietro, Preset) e della registrazione come interruttore.

* Migliore gestione del tipo Altoparlante (se non c'è Mute).

* Gestione automatica della serratura TheKeys.

* Separazione dei tipi "Presa" e "Interruttore".

* Le prese in Jeedom sono ora vere prese in Homebridge.

* Gli scenari Jeedom sono aggiunti come interruttori in Homebridge (se selezionati nella configurazione).

* Componente "Pressione" modificato per apparire meglio in Eve.

* Gli interruttori programmabili fanno la loro comparsa in HomeKit.

    * Interruttore programmabile (multivalore) (Homebridge):
        * Si tratta di un interruttore con un comando di tipo info che conterrà più valori in funzione del tipo di clic effettuato. ("click", "double_click", "long_click"

    * Interruttore programmabile binario (Clic singolo) (Homebridge):
        * Si tratta di un interruttore in cui il comando di tipo info è binario e corrisponde a un clic singolo sul pulsante.
    * Interruttore programmabile binario (Doppio clic) (Homebridge):
        * Si tratta di un interruttore in cui il comando di tipo info è binario e corrisponde a un doppio clic sul pulsante.
    * Interruttore programmabile binario (Clic lungo) (Homebridge):
        * Si tratta di un interruttore in cui il comando di tipo info è binario e corrisponde a un clic lungo sul pulsante.
 
* Compatibilità (Alpha) con Docker: (ancora nessun supporto) ma sono state fatte alcune modifiche per facilitare l'uso del plugin nel Docker ufficiale Jeedom in modalità di rete "Host".

* Grafici nell'app Eve (supporto Alpha). Funziona per i seguenti tipi:

    * Temperatura (ogni punto è una media dei 10 min precedenti)
    * Umidità (ogni punto è una media dei 10 min precedenti)
    * Pressione (ogni punto è una media dei 10 min precedenti)
    * Porta o Finestra
    * Movimento
    * Potenza elettrica (ogni punto è una media dei 10 min precedenti)

> È un supporto Alpha, giusto perché è divertente :) I grafici sono stati sviluppati tramite reverse engineering dei componenti Elgato Eve e possono esserci delle incongruenze. I dati dei grafici sono quelli raccolti mentre il demone Homebridge è in funzione, quindi possono mancare delle informazioni. I grafici sono solo a titolo informativo. A parte i primi tre tipi che possono stare nello stesso dispositivo, gli altri non possono essere combinati (bisogna attenersi ai prodotti Elgato).

> Per far apparire i grafici servono dei dati e se la prima volta non vedete nulla, bisogna chiudere completamente l'app Eve e poi riaprirla perché aggiorni i componenti.

v1.3.5 (12-12-2017)
------------------
* Non serve più selezionare l'utente
* Non serve più che le azioni facciano riferimento allo stato a cui sono collegate, tranne che per multiprese o multirelè (vengono suddivisi)
* Codice QR per configurare il bridge (attenzione: per le telecamere e le piattaforme aggiuntive bisogna sempre scansionare il PIN)
* Config più bella
* Mostrare un errore se l'indirizzo interno è in https
* Aggiornamento di Homebridge a 0.4.32 e HAP-Nodejs a 0.4.36

v1.3.4 (29-11-2017)
-------------------
* Riscritto il modo di funzionamento dei termostati, più logico :)
* Accessorio aggiuntivo per installare i plugin Homebridge che pubblicano solo un accessorio
* Aggiornamento della documentazione.
* Correzioni di bug

v1.3.3 (13-11-2017)
-------------------
* Modifica della documentazione
* Gestione delle azioni Apri e Chiudi per le porte dei garage.
* DebugInfo mostra ora il log di creazione degli accessori (se non è ancora troncato)

v1.3.2 (09, 10 e 12-11-2017)
---------------------
* File unificato per la doc
* Corretto un altro bug sull'inversione
* Corretto il bug di Siri "Apri tutte le tapparelle del soggiorno"
* Migliore riparazione e reinstallazione
* Documentazione corretta

v1.3.1 (31-10-2017)
---------------
* Bug invertBinary su presenza senza inversione
* Aggiornamento della documentazione
* Compatibilità con la serratura Nuki

v1.3 (30-10-2017)
------------------
* Plugin separato dal plugin App Mobile.
* Recupero della configurazione del plugin App Mobile se è installato.
* Migliore riparazione e installazione più approfondita per evitare problemi vari.
* Documentazione completamente riscritta e adattata da @bphoque, quasi 60 pagine A4!!!
* Tipo "Info/Generico" supportato per le info Jeedom di tipo Numerico, Binario, Altro solo nell'app Eve (non ancora disponibile in "Casa").

>Non modificare questo tipo in Jeedom mentre Homebridge è in funzione

* I tipi generici "Info/Urto", "Info/Vento (direzione)", "Info/Vento (velocità)", "Info/Pioggia (mm/h)", "Info/Pioggia (accumulo)", "Info/Pressione", "Info/Suono (dB)" sono gestiti come "Info/Generico" e mostrati in Eve.
* Luci: il funzionamento è corretto per alcuni plugin (vedi annuncio sul forum)
> Se avevate un bridge Philips Hue v1, ora avete accesso a HomeKit.
* Allarme: le modalità si possono associare a quelle imposte da HomeKit: Assente, Notte, Presente, Disattivato. Funziona in consultazione E in azione.
* Termostato: (funziona meglio in Eve): la temperatura di setpoint funziona, le modalità si possono associare a quelle imposte da HomeKit: Riscalda, Raffredda. Dato che la regolazione avviene in Jeedom, la modalità auto non serve a nulla in HomeKit. Lo stato è in un campo generico (visibile in Eve) (questo modo di fare permette di associare le modalità e di avere una funzionalità in più invece di mostrarvi semplicemente che il riscaldamento riscalda). Anche il blocco appare in Eve.
* Nuovo design del plugin, semplificazione, non serve più scegliere i plugin da inviare a Homebridge, la scelta è ora per dispositivo.
* Finestra "DebugInfo" (a livello di log "info" o "debug") per fornire elementi importanti della vostra configurazione in caso di richiesta di aiuto sul forum (su richiesta).
* I dispositivi invisibili vengono aggiunti a Homebridge finché "Invia a Homebridge" è selezionato.
* Temporizzazione degli slider delle luci, delle tapparelle e dei volumi, altrimenti tutti i valori vengono inviati a Jeedom; ora lo sono solo se lo slider in Casa non si muove più da 500 ms.
* Tipo generico ufficiale Manomissione supportato (binario).
* Possibilità di personalizzare gli stati delle porte del garage (Aperta (255), In apertura (254), Ferma (253), In chiusura (252), Chiusa (0)) con altri valori.
* I tipi specifici di Homebridge: ora ho la possibilità di creare tipi specifici per Homebridge; non fanno parte del core (come i tipi generici) ma li completano. Bisogna però definirli manualmente nel plugin (i tipi generici restano quelli principalmente usati, questi tipi sono un'aggiunta per i tipi generici che non esistono).
* Nuovi tipi specifici di Homebridge:
    * Stato Difettoso (binario: 0:no/ 1:sì -> può essere associato a un binario che rappresenta per esempio un nodo morto in Z-Wave).
    * Stato Attivo (binario: 0:no/ 1:sì -> può essere associato allo stato "online" di una Xiaomi Yeelight per esempio).
* Altoparlanti, dovrebbe funzionare automaticamente con il plugin Sonos per esempio (da testare), i tipi sono:
    * Info/Silenziamento degli altoparlanti (binario)
    * Info/Diffusore di volume (percentuale)
    * Action/Silenziamento degli altoparlanti
    * Action/Disattivazione dell'altoparlante
    * Action/Disattivazione dell'altoparlante (o Toggle o Mute/Unmute, le due scelte sono possibili separatamente)
    * Action/Diffusore di volume (tipicamente uno slider)

>Info/Silenziamento degli altoparlanti è obbligatorio, è strano ma è un obbligo di HomeKit.

v1.2.1
--------
* Bugfix: sensori Finestre
* Bugfix: tapparelle Somfy
* Bugfix: consumo elettrico che dà problemi su componenti Z-Wave
* Bugfix: In carica per dispositivi con batteria

v1.2.0
-------
* Release stabile

v1.1.4
----
* Bugfix: unregister Accessories in caso di errore
* Aggiornamento di Homebridge e HAP-NodeJS
* Bugfix: Temperature isNaN -> 0
* pre-supporto Manomissione
* Bugfix: vietato inviare a HomeKit un valore Null o Undefined
    
v1.1.2
----
* Supporto di base per l'allarme: serve una config nel plugin per associare le modalità NOTTE, ASSENTE, PRESENTE a ALARM_SET_MODE Jeedom
    
v1.1.1
--------
* Bugfix: ripristino dei valori in cache al riavvio
* Bugfix: limitazione dei valori del sensore di luce

v1.1.0
--------
* Supporto delle Piattaforme Homebridge in modalità esperto (Telecamere, altro...)
* Documentazione del codice
* Freeze delle funzionalità, debugging da fare in vista di una versione stabile

v1.0.27
---------
* Semplificata l'aggiunta/eliminazione dei servizi
* Iniziato a risolvere i problemi LightBulbs ma non finito

v1.0.26
----------
* Gestione della percentuale di batteria tramite il tipo generico "BATTERY"
* Se < 20% si imposta un flag "LowBattery" in HomeKit da mostrare in Casa/Eve/...
* Gestione di "in carica" impostata su "non ricaricabile" per ora perché bisogna vedere come si gestisce in Jeedom

v1.0.25
--------
* Pulizia del codice e semplificazione
* Migliore gestione dei servizi in caso di loro modifica (modifica dei tipi generici)

v1.0.24
----------
* Ottimizzazione (i cicli si interrompono se si è trovato l'elemento, più veloce sulle grandi installazioni)

v1.0.23
--------
* se una tapparella è aperta al 95% mostrare 100% in Casa (usura meccanica, ricalibrazione)

v1.0.22
--------
* Preparazione dei Campanelli in previsione del supporto in HomeKit da parte di Apple

v1.0.21
----------
* Corretta la gestione delle Serrature, funzionano
*!!! se usate un iPad come hub HomeKit, ricordatevi di disattivare Siri per evitare che qualcuno gridi "Siri, apri la porta d'ingresso" dalla cassetta delle lettere (è successo!) !!!*

v1.0.20
-------
* Log più chiari e più dettagliati sulla creazione delle Characteristics

v1.0.19
---------
* Supporto per le porte del garage/barriere. Usare solo BARRIER_STATE o GARAGE_STATE (stesso trattamento, stati 255,254,253,252,0) e GB_TOGGLE

v1.0.18
--------
* Combinati i tipi OPENING e OPENING_WINDOW perché sono uno stesso tipo in Homebridge.
* Aggiunti il Model (nome del tipo dell'eqLogic) e il Serial Number (id dell'oggetto + id logico) in Homebridge.

v1.0.17
--------
* Considerato il livello di debug del plugin App Mobile (bisogna salvare il livello e riavviare il demone perché sia applicato)
* Semplificazione del codice (tolte cose inutili come la creazione di un server http)

v1.0.16
--------
* attivazione di una modalità debug nella piattaforma, sarà collegata allo stato del plugin.
* Messaggi del log in francese, più dettagli e più chiarezza per aiutarvi ancora meglio in caso di problemi.
* Modifica dei parametri di composizione degli UUID: solo l'id Jeedom e il nome del dispositivo (prima si considerava la stanza Jeedom).

>Questo significa che all'installazione di questa versione i vostri dispositivi in Casa spariranno per riapparire nella stanza predefinita (e rompere le vostre scene e automazioni).

    * Punto positivo: ora potete cambiare stanza ai dispositivi in Jeedom senza perderli in Casa. Purtroppo non cambieranno in Casa (non implementato in Homebridge).
    * per ora ho mantenuto il nome del dispositivo nell'identificativo perché rinominare un dispositivo in Jeedom romperebbe comunque tutto in Casa (per ora).
* Modifica dell'intervallo di long polling per ottimizzare i sistemi con meno cambi di stato.
* Modifica del modello di funzionamento. Ora si prende lo stato dei dispositivi all'avvio del plugin e lo si aggiorna in tempo reale a ogni cambiamento in Jeedom o in Casa. Meno richieste all'API Jeedom, tempi di risposta più brevi in Casa.
* Aggiunta una pulizia alla fine dell'aggiunta a Homebridge dei dispositivi presenti in Jeedom: tutto ciò che non è stato aggiunto/modificato viene eliminato da Homebridge (se avete reso invisibile un dispositivo o l'avete eliminato in Jeedom per esempio).
* Rimosso il pulsante Rigenera il file di configurazione: non serve più, quando si salva la configurazione si rigenera automaticamente il file e si riavvia il daemon.
* Rimosso il pulsante Cancella la cache: non serve più, si gestisce l'eliminazione individuale dei dispositivi.

>Se nonostante tutto avete un problema con un dispositivo: deselezionate "Invia a Homebridge" | riavviate il daemon | riselezionate "Invia a Homebridge" | riavviate il daemon: sarà ricreato in modo pulito (e nella stanza predefinita di Casa).

* Aggiunti avvisi e messaggi di attenzione se ci si avvicina al fatidico numero di 100 accessori inviati a Homebridge (HomeKit non supporta più di 100 accessori).
* All'avvio del daemon si verifica che avahi-daemon e dbus siano avviati, altrimenti si avviano.
* All'installazione delle dipendenze, avahi-daemon e dbus vengono messi su enabled se non lo sono.
* Correzioni varie, semplificazioni e ottimizzazioni.
    

