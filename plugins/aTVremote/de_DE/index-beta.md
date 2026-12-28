---
layout: default
lang: de_DE
title: aTVRemote-Plugin (Beta)
description: Dokumentation zur Beta-Version des aTVRemote-Plugins
---

Mit diesem Plugin können Sie Ihre **Apple TV**-Geräte und **HomePods** über Jeedom überwachen und steuern: aktuelle Wiedergabe (Titel, Interpret, Cover, Fortschrittsanzeige), Wiedergabe / Pause / Vorheriger Titel / Nächster Titel, Lautstärke, Zufallswiedergabe, Wiederholung, **Webradios** auf den HomePods sowie beim Apple TV die Fernbedienung, den Standby-Modus und das Starten von Apps.

Es basiert auf der Bibliothek [pyatv](https://pyatv.dev/) (AirPlay- und Companion-Protokolle).

Unterstützte Geräte
========================

| Gerät | Modelle |
|---|---|
| Apple TV | Apple TV 3 (eingeschränkte Funktionen), Apple TV HD, Apple TV 4K (1. bis 4. Generation, einschließlich der Generation von 2026) |
| HomePod | HomePod (1. und 2. Generation), HomePod mini, HomePod mini 2 (alle Farben) |

Modelle, die für pyatv zu neu sind (das dann nur die Apple-ID angibt, zum Beispiel `AppleTV18,1`), werden trotzdem erkannt.

Voraussetzungen
=========

- Mindestens **Jeedom 4.4** und mindestens **Debian 12**.
- Nicht unterstützt: Debian 11 und älter, Docker, Jeedom Mini+, Raspberry Pi 1 und 2, Raspberry Zero (armv6), 32-Bit-Systeme (i386).
- Das Gerät muss sich **im selben Netzwerk wie Jeedom befinden** (ohne Routing: Es wird über Bonjour / mDNS erkannt).
- Eine **feste IP-Adresse** für Ihre Apple TV-Geräte und HomePods wird weiterhin empfohlen (DHCP-Reservierung). Sollte sich diese ändern, passt sich das Plugin automatisch an und stellt die Verbindung zur neuen Adresse wieder her.
- Ein ausgeschaltetes oder neu gestartetes Gerät (Update…) wird automatisch wieder verbunden, sobald es wieder im Netzwerk verfügbar ist, ohne dass der Daemon neu gestartet werden muss.
- Ein unterstütztes Gerät (Apple TV 3 und höher, HomePod), das im Netzwerk erkannt, aber noch nicht hinzugefügt wurde, wird einmalig im Benachrichtigungscenter angezeigt: Fügen Sie es über die Gerätesuche des Plugins hinzu.
- Auf dem Apple TV: **Einstellungen > AirPlay und HomeKit > AirPlay: Ja** und **Zugriff zulassen: „Jeder“ oder „Jeder im selben Netzwerk“**.

Was nicht möglich ist
-------------------------

- Die Taste „Mikrofon“ (Siri) auf der Fernbedienung.
- Auf Apple TV 3: Standby-Modus, langes Drücken, feststellen, ob es sich im Standby-Modus befindet. Die Wiedergabeinformationen werden nur dann erneut ausgelesen, wenn die Wiedergabe über Jeedom gestartet wurde (andernfalls würde eine Abfrage das Gerät aus dem Standby-Modus holen). Tipp: Aktivieren Sie den automatischen Standby-Modus.
- Zufall und Wiederholung können nur verwendet werden, wenn die Quelle dies zulässt (siehe Abschnitt „Zufall und Wiederholung“).

Einrichtung des Plugins
=======================

Aktivieren Sie nach der Installation das Plugin und starten Sie anschließend die **Abhängigkeiten**. Jeedom startet sie automatisch neu, falls eine fehlt; starten Sie sie auch nach einem Update neu, wenn dies im Changelog angegeben ist (z. B. bei einer neuen Version von pyatv).

Dämon
-----

Das Plugin verwendet einen Python-Daemon, der eine Verbindung zu jedem Gerät aufrechterhält:
- Der Status (Wiedergabe, Lautstärke, Standby, verfügbare Funktionen) wird **in Echtzeit** empfangen, ohne dass Jeedom die Geräte abfragen muss;
- Das **Cover** wird beim Wechseln des Titels abgerufen. Wenn das Gerät es nicht bereitstellt, wird es an anderer Stelle gesucht: bei Spotify für einen Spotify-Titel, bei Apple für einen Apple-Music-Titel, der per AirPlay aus der Musik-App eines iPhones, iPads oder Macs gesendet wird. Eine per AirPlay gesendete eigene Datei behält das Standardbild bei;
- Jeder Befehl gibt sein **tatsächliches Ergebnis** zurück (siehe Abschnitt „Benachrichtigungen“);
- Geringer Ressourcenbedarf: ein einziger Prozess, etwa 72 MB pro Gerät und einige MB zusätzlich pro Gerät (etwa 100 MB für 13 Geräte) sowie weniger als ein halbes Prozent der Prozessorleistung. Er läuft mit etwas reduzierter Priorität: Jeedom hat Vorrang, dennoch bleibt er auch bei hoher Auslastung des Rechners reaktionsschnell.

Sein Log ist **aTVremote_daemon**. Beim Start zeigt er das Datum seiner Datei und die Version von pyatv an, gefolgt von „Erfolgreich verbunden!“ für jedes Gerät.

Anpassung des Widgets
--------------------------

**Anzeigemodus für die Felder „Titel“, „Interpret“ und „Album“**: *Abwechselnd* (der Text wechselt hin und her) oder *Durchlauf* (der Text läuft in einer Schleife durch), wenn er für das Widget zu lang ist. Funktioniert auch in Safari (iPhone, iPad, Mac).

**Land des Apple Music-Stores**: Land des Stores, der über den Apple Music-Link in den Widgets geöffnet wird (standardmäßig Frankreich).

Radios
------

Sie erstellen Ihre Liste mit Radiosendern, die im Menüpunkt **Radio** und im Bereich **Radios** der HomePod-Widgets angeboten werden, indem Sie diese aus dem frei zugänglichen Verzeichnis [Radio Browser](https://www.radio-browser.info/) auswählen:

- **Meine Radiosender**: Ihre Radiosender, in der Reihenfolge, in der sie angezeigt werden. Ändern Sie die Reihenfolge, indem Sie einen Radiosender verschieben (Griff links) oder die Pfeile verwenden, und entfernen Sie einen Sender mit dem Kreuz. Die Liste wird **sofort gespeichert**, ohne dass Sie auf „Speichern“ klicken müssen.
- **Radiosender hinzufügen**: Wählen Sie ein Land aus (zunächst wird Ihr eigenes Land vorgeschlagen, dann folgen die französisch-, spanisch-, englisch-, deutsch-, italienisch- und portugiesischsprachigen Länder sowie alle anderen oder „Alle Länder“) und geben Sie bei Bedarf den Namen eines Radiosenders ein. Es werden alle Radiosender des Landes angezeigt, wobei die meistgehörten zuerst erscheinen: Der Rest wird beim Scrollen durch die Liste geladen. Bei der Suche werden weder Groß- und Kleinschreibung noch Akzente, Leerzeichen oder Bindestriche berücksichtigt („franceinter“, „France-Inter“ oder „FRANCE INTER“ führen zu „France Inter“); sie durchsucht zunächst den Namen, dann den Stil und die Region des Radiosenders („Rock“, „Brüssel“). Ein Radiosender, der in einem abspielbaren Format verfügbar ist, zeigt seine anderen AAC-Streams nicht an. Ein Radiosender in einem Format, das das Plugin nicht abspielen kann (AAC…), ist ausgegraut.
- **+** fügt den Radiosender hinzu, nachdem er **getestet, aber nicht abgespielt** wurde: Jeedom liest einige Sekunden lang den Stream ein und überprüft, ob er reagiert, ob es sich tatsächlich um **MP3, OGG oder FLAC** handelt (einige im Verzeichnis als MP3 angegebene Radiosender senden in Wirklichkeit AAC) und ob die Daten ankommen. Der Test dauert 2 bis 4 Sekunden. Wenn er fehlschlägt, wird der Grund angezeigt (AAC-Stream, Fehler, Webseite statt Stream, blockierter Stream …) und die Schaltfläche ändert sich zu **Trotzdem hinzufügen**.

Jede Nacht liest das Plugin die Adresse, den Namen und das Logo Ihrer Radiosender erneut aus dem Verzeichnis aus (ein Sender, dessen Adresse sich ändert, funktioniert weiterhin). Ein Radiosender, der nicht mehr im Verzeichnis aufgeführt ist oder als ausgefallen gemeldet wurde, behält seine Informationen bei.

Geräte hinzufügen
=====================

Starten Sie eine **Erkennung** über die Plugin-Seite (Plugins > Multimedia > aTV Remote). Jedes gefundene Gerät wird **deaktiviert und unsichtbar** hinzugefügt: Öffnen Sie es, aktivieren Sie es, machen Sie es sichtbar, ordnen Sie es einem Raum zu und speichern Sie die Einstellungen. Ein Apple TV wird automatisch aktiviert und sichtbar gemacht, sobald die Kopplung abgeschlossen ist (siehe unten). Eine neue Erkennung aktualisiert die vorhandenen Geräte (IP, Modell, Betriebssystemversion).

Die HomePods heißen „… (AirPlay)“.

Registerkarte „Ausstattung“
-----------------

- **Name**, **Übergeordnetes Objekt**, **Aktivieren**, **Sichtbar**: wie bei jedem Jeedom-Gerät.
- **Gerät, Version, Betriebssystem, Betriebssystemversion**: werden automatisch erkannt.
- **IP**, **MAC**: Geräteadresse (schreibgeschützt).
- **Farbe** (HomePod der 1. Generation, HomePod mini und mini 2): Farbe des HomePods im Widget. HomePod: Schwarz, Weiß; HomePod mini: Schwarz, Weiß, Rot, Gelb, Blau; HomePod mini 2: Schwarz, Weiß, Grün, Rosa, Blau.
- **Lautstärke + / Lautstärke -** (Apple TV): Jeedom-Befehle zur Einstellung der Lautstärke des Fernsehers (über ein Infrarot-Gerät, Harmony …), wenn das Apple TV dies nicht selbst tun kann.
- **Kopplung** (Apple TV): siehe unten.

**Mit einem Apple TV verbundene HomePods**: In Jeedom muss nichts eingestellt werden, das Plugin erkennt sie automatisch und verfolgt in Echtzeit die in der „Home“-App vorgenommenen Änderungen.

- **Heimkino** (Apple TV 4K, 4. Generation): Die HomePods sind im Apple TV auf „Heimkino“ eingestellt.
- **Standard-Audioausgang**: Die HomePods (oder das Stereopaar), die als Standardlautsprecher für ein Apple TV ohne Heimkino ausgewählt wurden. Sie werden erkannt, wenn das Apple TV in den Standby-Modus wechselt (eine einmalige AirPlay-Übertragung vom Apple TV reicht also nicht aus, um sie zu verknüpfen).

In beiden Fällen werden ihre Widgets ausgeblendet (das Widget des Apple TV ersetzt sie), sie übernehmen die Lautstärke des Apple TV und zeigen „Wiedergabe über“ an, wenn sie dessen Ton wiedergeben. Werden sie in der „Home“-App vom Apple TV entfernt oder wird das Apple TV aus Jeedom gelöscht, sind sie wieder wie zuvor sichtbar.

Auf einem HomePod im Heimkino-System ist das Kontrollkästchen **Sichtbar** gesperrt:

![Das Feld „Sichtbar“ ist auf einem HomePod des Heimkinos gesperrt](../images/homepod-home-cinema-visible.png)

Koppeln von Apple TV-Geräten
======================

Apple TV-Geräte müssen einmalig gekoppelt werden, um Jeedom zu autorisieren:

- **AirPlay**: Fernbedienung, Wiedergabe, Status, Cover;
- **Companion** (Apple TV 4 und höher): Apps starten, ein- und ausschalten, Tastatur.

HomePods müssen nicht gekoppelt werden.

Die Zeile **Kopplung** des Geräts gibt den Gesamtstatus an: **Gekoppelt** nur, wenn alle vom Apple TV angeforderten Protokolle gekoppelt sind, andernfalls **Zu koppeln**, mit den Details (z. B. „AirPlay ✓ · Companion ✗“).

1. Schalten Sie den Fernseher und das Apple TV ein (nicht im Standby-Modus) und bleiben Sie vor dem Bildschirm sitzen.
2. Klicken Sie auf **Koppeln**: Der Assistent erklärt die einzelnen Schritte und listet die zu koppelnden Protokolle auf.
3. Für jedes Protokoll zeigt das Apple TV einen **vierstelligen Code** an: Geben Sie diesen in Jeedom ein (auf dem Smartphone öffnet sich die Zifferntastatur, und der Code wird nach Eingabe der vierten Ziffer bestätigt).
4. Die Schlüssel werden gespeichert und die Verbindung wird automatisch wiederhergestellt, ohne den Daemon neu zu starten. Sollte das Apple TV noch deaktiviert sein (unmittelbar nach der Erkennung), wird es aktiviert und sichtbar gemacht.

![Kopplungsassistent, Schritt „AirPlay“](../images/appairage-airplay.png)
![Kopplungsassistent, Schritt „Companion“](../images/appairage-companion.png)

Falls der Code nicht angezeigt wird: Überprüfen Sie, ob der Fernseher das Apple TV erkennt und ob die AirPlay-Einstellungen des Apple TV korrekt sind (siehe Abschnitt „Voraussetzungen“). Der Code ist etwa 3 Minuten lang gültig; über die Schaltfläche **Neuer Code** können Sie einen neuen Code anfordern. Sobald die Kopplung abgeschlossen ist, ändert sich die Schaltfläche zu **Kopplung wiederholen**.

**Kopplung aufheben**: Löschen Sie das Gerät in Jeedom (die Kopplungsschlüssel werden dabei ebenfalls gelöscht), wählen Sie anschließend auf dem Apple TV unter **Einstellungen > Fernbedienungen und Geräte > App Remote und Geräte** die Option „Jeedom AirPlay“ aus und klicken Sie auf **Dieses Gerät vergessen**. Verfahren Sie ebenso mit „Jeedom Companion “ („Jeedom“ bei einer Kopplung, die vor dieser Version vorgenommen wurde).

Das HomePod-Widget
=================

![HomePod-Widget bei der Wiedergabe](../images/homepod-widget.png)
![Info-Fenster des HomePod-Widgets mit „Wiedergabe über“](../images/homepod-info.png)

- **Cover** des Titels vor einem unscharfen Hintergrund. Es bleibt sichtbar, wenn die Wiedergabe angehalten wird (bei erneuter Wiedergabe dieses Titels).
- **Fortschrittsbalken** unter dem Cover; beim Darüberfahren mit der Maus: Position, Dauer, Prozentsatz und verbleibende Zeit.
- **Anzeige** neben dem Cover: Equalizer während der Wiedergabe, Ladeanimation nach „Zurück“/„Weiter“ oder beim Laden des Geräts (maximal 20 Sekunden) sowie Anzeige, wenn der Dämon gestoppt ist.
- **Zurück / Weiter** bleiben ausgegraut, bis der Titel wechselt.
- **Lautstärke**: Drehregler und Tasten + / -.
- **Info-Fenster** (Schaltfläche *i* unten links auf dem Cover): große Hülle, Titel, Interpret und Album (Scrollen, falls zu lang), Wiedergabestatus, ein Link **„In Apple Music öffnen“**, wenn der Titel aus Apple Music stammt, oder **„In Spotify öffnen“**, wenn er aus Spotify stammt (kein Link bei einem Radiosender oder einem anderen AirPlay-Stream) sowie „Wiedergabe über …“, wenn der HomePod den Ton von einem Apple TV oder einem anderen HomePod empfängt. Lässt sich mit dem Kreuz oder der Esc-Taste schließen (die Texte bleiben zum Kopieren markierbar).
- **Ausgangsfeld** (Schaltfläche oben links auf der Hülle): siehe „Audioausgänge (Multiroom)“ weiter unten.
- **Radio-Panel** (Radio-Schaltfläche oben rechts auf der Startseite): siehe „Webradios“ weiter unten.
- **Über die Tastatur und mit einem Bildschirmleseprogramm** bedienbar; Texte in Englisch, Deutsch, Spanisch, Italienisch und Portugiesisch übersetzt.
- Das gleiche Widget auf dem Dashboard und auf dem Handy; auf dem Touchscreen bleiben die Schaltflächen nicht mehr „gedrückt“.

Das Apple TV-Widget
==================

![Apple TV-Widget bei der Wiedergabe](../images/atv-widget.png)
![Apps-Leiste des Apple TV](../images/atv-apps.png)

- So hoch wie **zwei HomePod-Widgets** übereinander, damit sie auf dem Dashboard bündig liegen.
- **Cover** des Titels auf einem unscharfen Hintergrund, darüber die **Fernbedienung** (Pfeile beim Darüberfahren mit der Maus, Auswahl in der Mitte). Unten rechts auf dem Cover öffnet das **Apple-Symbol** den Titel in Apple Music (nur bei Titeln aus Apple Music, nicht bei Filmen oder Serien), und das **Spotify-Symbol** öffnet ihn in Spotify, wenn es sich um einen Titel aus Spotify handelt.
- Unter dem Cover: ein **Fortschrittsbalken**, der sich während der Wiedergabe bewegt (beim Darüberfahren mit der Maus oder beim Berühren: Position, Dauer und verbleibende Zeit), gefolgt von Titel, Interpret und Album (Scrollen, falls zu lang) sowie dem Medientyp.
- **Anzeige**: Equalizer während der Wiedergabe, Ladeanimation nach „Zurück“/„Weiter“ oder beim Laden des Geräts (maximal 20 Sekunden) sowie Anzeige, wenn der Dämon angehalten wird.
- Tasten „Menü“, „Startseite“, „Wiedergabe“, „Zurück/Weiter“ (auf dem Touchscreen deaktiviert, bis ein Titel gewechselt wird), „Kanal +/–“, „Lautstärke +/–“.
- Wenn das Apple TV den Ton an **HomePods** sendet (standardmäßiger Audioausgang oder AirPlay über das Kontrollzentrum oder die Musik-App), entspricht die Lautstärke der Lautstärke dieser HomePods: Mit „+“ und „-“ wird die Lautstärke jedes HomePods um denselben Wert erhöht oder verringert, der **Lautstärkeregler** stellt alle auf denselben Pegel ein, und die angezeigte Lautstärke entspricht ihrem Durchschnittswert. Im **Heimkino**-Modus (Apple TV 4K der 4. Generation, in der „Home“-App eingestellt) entspricht die Lautstärke des Apple TV der Lautstärke seiner HomePods; wird ein weiterer HomePod hinzugefügt, wird dieser im Durchschnitt als zusätzlicher Lautsprecher berücksichtigt. Siehe auch die Einstellung **Heimkino** des Apple TV.
- Oben links auf der Hülle: Schaltfläche auf dem Bedienfeld **Ausgänge**, siehe „Audioausgänge (Multiroom)“ weiter unten.
- Oben: Einschalten/Standby, aktuell geöffnete App und die Schaltfläche des **Apps**-Fensters: aktuell geöffnete App, Liste zum Starten einer App, Schaltfläche **Liste aktualisieren** (Kopplung mit Companion erforderlich). Das Fenster wird über den oberen Teil des Widgets ausgeblendet (alle Schaltflächen bleiben sichtbar) und schließt sich nach dem Starten einer App oder mit der Esc-Taste.
- Kann **über die Tastatur** und mit einem Bildschirmleseprogramm bedient werden; Texte sind übersetzt.
- Auf Apple TV 3: kein Standby-Modus, keine Kanäle, kein Starten von Apps, kein Apple Music-Link und keine zufällige Wiedergabe/Wiederholung, dafür aber eine Schaltfläche „Aktualisieren“.

Webradios
=========

HomePods können ein Webradio wiedergeben, das vom Daemon per AirPlay Audio gesendet wird. Radiosendungen werden auf Apple TV nicht angeboten: Wird eine Radiosendung an ein Apple TV gesendet, das den Ton an HomePods weiterleitet, wird die Wiedergabe dort angehalten (der vom Apple TV weitergeleitete AirPlay-Ton wird nicht fortgesetzt).

- **Radio-Panel** des HomePod-Widgets (Radio-Schaltfläche oben rechts im Widget): Ihre Radiosender, die Sie in den Plugin-Einstellungen ausgewählt haben, in der von Ihnen festgelegten Reihenfolge, mit ihren Logos und einem Suchfeld, wenn die Liste lang ist. Ein Fingertipp startet den Radiosender. Der aktuell abgespielte Sender wird hervorgehoben und verfügt über eine Schaltfläche zum Stoppen. Das Panel wird mit dem Kreuz oder der Esc-Taste geschlossen.
- Während der Wiedergabe wird das **Radio-Logo** zum Cover des Widgets, und der Name des Radiosenders wird auf dem Widget ebenso wie auf dem HomePod angezeigt. Wenn das Radio ausgeschaltet wird, erscheint wieder das vorherige Cover, und das Widget zeigt erneut an, was gerade auf dem HomePod abgespielt wird.
- Das Radio wird **nur auf dem HomePod abgespielt, an den es gesendet wird**: weder auf den anderen HomePods einer Multiroom-Gruppe noch auf dem anderen HomePod eines Stereopaars (die HomePods leiten diesen Ton nicht an die anderen Lautsprecher weiter). Während des Radiohörens ist das Fenster **Ausgänge** gesperrt und die Steuerung der Ausgänge wird unterbunden, damit keine Lautsprecher angezeigt werden, die den Anschein erwecken könnten, sie würden spielen, obwohl nichts übertragen wird.
- Während der Wiedergabe eines Radiosenders wechseln **Weiter** und **Zurück** zum nächsten bzw. vorherigen Radiosender in der Liste (nach dem letzten springt man zum ersten zurück), sowohl über das Widget als auch über ein Szenario.
- Das Radio spielt **ohne zeitliche Begrenzung**. Es wird mit **Pause** oder **Stopp-Taste**, der Schaltfläche im Radio-Panel, einem anderen Radiosender oder wenn das Gerät etwas anderes abspielt (AirPlay vom iPhone, Siri…), gestoppt. **Wiedergabe** sendet anschließend einen einfachen Wiedergabebefehl an das Gerät, das entscheidet, was als Nächstes abgespielt wird.
- In einem Szenario: **Radio** steuern, indem man den Sender aus der Liste auswählt. Man kann auch den **Namen** eines Senders angeben.
- Eine Stream-Adresse, die nicht in der Liste enthalten ist, wird mit dem **benutzerdefinierten Befehl** gestartet: `stream_file=https://icecast.radiofrance.fr/franceinter-midfi.mp3`. Handelt es sich bei der Adresse um einen Radiosender aus der Liste, wird auch dessen Logo angezeigt.

Die Logos werden einmalig von Jeedom heruntergeladen und von Jeedom bereitgestellt (es erfolgt kein Aufruf von Drittanbieter-Websites bei jeder Anzeige). Ein Radio ohne Logo zeigt ein Radio-Symbol an.

Ansagen mit homepTalk
=======================

Mit dem Plugin **homepTalk** werden seine Ansagen auf den HomePods (Befehl **Sprich**, Töne) automatisch über aTVremote weitergeleitet, sofern dieses installiert ist und der Daemon läuft. Es sind keine Einstellungen erforderlich.

- **Schneller**: Die Anzeige erscheint 1 bis 3 Sekunden nach der Aktion.
- Während der Ansage zeigt das Widget **Durchsage** als Medientyp, den angesagten Text als Titel und das **homepTalk-Symbol** als Miniaturbild an.
- Nach der Ansage kehrt die Lautstärke zurück und **die Wiedergabe wird fortgesetzt**: Musik, Radio, Tonübertragung über Apple TV, Film aus dem Heimkino. Ein HomePod, der Teil einer Multiroom-Gruppe war, wird wieder in diese integriert.
- **Stereopaar**: Die Ansage kommt vom HomePod, der das Paar anführt. **Heimkino**: Die Ansage kommt von einem vorderen HomePod, und die Lautstärke gilt für das gesamte Heimkino, solange die Ansage läuft; der Film wird angehalten und anschließend fortgesetzt.
- **Mehrere aufeinanderfolgende Ansagen** werden nacheinander abgespielt, und das, was vor der ersten Ansage lief, wird nach der letzten wieder fortgesetzt (eine angehaltene Musik bleibt angehalten).
- **Mehrere Jeedom auf denselben HomePods**: Eine Ansage, die von einem anderen Jeedom (oder von einem iPhone, einem Mac…) unterbrochen wird, wird von vorne abgespielt, sobald der HomePod frei ist, höchstens 30 Sekunden lang. Wenn ein anderes Jeedom spielt, erscheint dessen Name im Widget: Geben Sie jedem einen anderen Namen (**Einstellungen → System → Konfiguration**, „Name Ihres Jeedom“).
- **Pause** oder **Stopp-Taste** unterbrechen die Ansage.
- Ankündigung zum einzigen HomePod, der eine Multiroom-Gruppe bei der Wiedergabe von Apple Music-Musik anführt: Die Musikwiedergabe kann mit einem anderen Titel fortgesetzt werden.

Zufall und Wiederholung
=======================

Sie sind nur nutzbar, wenn die Quelle sie akzeptiert. Beispielsweise akzeptiert Apple Music, das direkt auf einem HomePod abgespielt wird, diese nicht: Der HomePod antwortet mit „ok“, nimmt jedoch keine Änderungen vor. Das Plugin liest die verfügbaren Funktionen nach jedem Titel- oder App-Wechsel erneut ein und **graut** die Schaltflächen aus, wenn sie nicht verfügbar sind (sie bleiben anklickbar: Ein Klick führt eine erneute Überprüfung durch).

Benachrichtigungen
=============

- Ein für die aktuelle Quelle nicht verfügbarer Befehl (ausgegraute Schaltfläche) führt zu einer **Benachrichtigung** auf dem Dashboard, ohne dass ein Fehler im Protokoll vermerkt wird; ein echter Fehler (Gerät lehnt ab, keine Antwort, ungültiger Parameter) ist ein Befehlsfehler, der auch im Nachrichtencenter und im Szenario-Protokoll sichtbar ist.
- Ein Befehl, der ausgeführt wird, während der Daemon **beendet** ist, zeigt die Meldung „aTVremote-Daemon beendet, Befehl nicht gesendet“ an.

Registerkarte „Befehle“
================

Standardmäßig werden nicht alle Befehle angezeigt: Sie können sie umbenennen, ein- oder ausblenden und neu anordnen.

Infos
-----

- **Status**: Klartext-Anzeige: Wird gerade abgespielt, Auf Pause, Gestoppt, Wird geladen, Schnellvorlauf/Rücklauf, Inaktiv, Keine Medien.
- **Aktuelle Wiedergabe**: Binärwert, 1, wenn das Gerät spielt.
- **Nicht im Standby-Modus** (Apple TV 4 und höher): Binärwert, 1, wenn das Apple TV eingeschaltet ist.
- **Titel**, **Interpret**, **Album**, **Genre**, **Medientyp**: Informationen zur aktuell wiedergegebenen Datei, sofern verfügbar. **Medientyp** kann „Musik“, „Video“, „TV“ oder „Durchsage“ lauten.
- **Position**: Position und Dauer, zum Beispiel `5s/03:50 (2%)`.
- **URL Artwork**: Pfad zum Cover.
- **Wiederholung** / **Wiederholung durch den Benutzer**, **Zufällig** / **Zufällig durch den Benutzer**: Status der Modi.
- **Aktive App**: ID der aktuell ausgeführten App (z. B. `com.apple.Music`).
- **Lautstärke-Info**: Lautstärke von 0 bis 100.
- **Hash** (verschlüsselt): Identifikationsnummer des Titels.
- Verborgen, werden vom Widget verwendet und können in Szenarien genutzt werden:
  - **Zufallswiedergabe verfügbar**, **Wiederholung verfügbar** (HomePod, Apple TV 4 und höher): 1, sofern die aktuelle Quelle diese Funktionen unterstützt;
  - **iTunes-ID** (HomePod, Apple TV 4 und höher): iTunes Store-ID des Titels (`-` für andere Quellen);
  - **Audioausgänge** (HomePod, Apple TV 4 und höher): Geräte, die den Ton dieses Geräts wiedergeben, durch Kommas getrennt, mit ihrem Namen in Jeedom (z. B. `Wohnzimmer TV, Wohnzimmer (Airplay), Wohnzimmer (2) (Airplay)`);
  - **Wiedergabe über** (HomePod): Name des Apple TV oder HomePods, der den Ton an diesen HomePod sendet; andernfalls leer;
  - **Audioausgänge (Details)** (HomePod, Apple TV 4 und höher): Status des Panels „Ausgänge“ im JSON-Format (gesteuertes Gerät, mögliche Ausgänge, aktuelle Ausgänge mit ihrer Lautstärke).

Diese beiden Einträge werden beim Speichern des Geräts erstellt (die Aktualisierung des Plugins erledigt dies für alle Geräte). Die Verknüpfung zwischen einem Audioausgang und einem Jeedom-Gerät erfolgt über die Ausgangs-ID des Geräts, die bei dessen Verbindung gespeichert wird: Ein noch nicht verbundenes Gerät wird unter dem vom Apple TV vergebenen Namen angezeigt.

Audioausgänge (Multiroom)
-------------------------

Im Bereich **Ausgänge** der Apple TV- (4 und höher) und HomePod-Widgets werden die HomePods ausgewählt, über die der Ton des Geräts wiedergegeben wird, ähnlich wie beim AirPlay-Wahlschalter des iPhones:

- eine Zeile für das Gerät selbst (**Fernseher (HDMI)** für ein Apple TV, **Heimkino** oder **Standardausgang** für ein Apple TV mit verbundenen HomePods oder den Namen des HomePods), dann eine Zeile pro HomePod, der Jeedom bekannt ist;
- Das Kontrollkästchen fügt den Lautsprecher zum Ausgang hinzu oder entfernt ihn daraus; der Schieberegler regelt dessen Lautstärke, wenn er Teil des Ausgangs ist;
- Ein HomePod bleibt immer an seinem eigenen Ausgang (sein Eintrag ist immer markiert, nur die Lautstärke lässt sich einstellen); bei einem Apple TV kann der letzte Ausgang nicht entfernt werden;
- Das Bedienfeld passt sich den an anderer Stelle vorgenommenen Änderungen an (iPhone, Fernbedienung, Szenario);
- **Stereopaar** aus HomePods: Es spielt wie ein einzelner Lautsprecher; beide HomePods werden gemeinsam aktiviert oder deaktiviert, und das Hinzufügen oder Entfernen eines Geräts führt zum Hinzufügen oder Entfernen des Paares. Ein Paar lehnt das erste Hinzufügen oft ab: Das Plugin versucht es einmal erneut. Das Widget eines HomePods in einem Paar zeigt unten rechts eine **Kette** an, wobei der andere HomePod des Paares als Tooltip erscheint, und beide Widgets zeigen denselben Titel an. Ein in der „Home“-App erstelltes oder aufgelöstes Paar wird sofort angezeigt;
- Ein HomePod, der den Ton von einem anderen Gerät empfängt („Wiedergabe über …“), kann keine eigene Gruppe erstellen: Sein Bedienfeld zeigt die Ausgabe dieses Geräts an und regelt sie (z. B. „Apple TV Test · Fernseher (HDMI)“ ganz oben), genau wie auf dem iPhone. Das Gleiche gilt für seine Ausgabesteuerung.

![Ausgangsbildschirm eines Apple TV: zwei HomePods mit angekreuzter Lautstärke](../images/atv-sorties.png)
![Ausgangsbildschirm eines Apple TV mit Heimkino: Zeile „Heimkino“ weiterhin angekreuzt](../images/atv-sorties-home-cinema.png)

HomePods, die mit einem Apple TV verbunden sind (Heimkino, Standard-Audioausgang), werden nicht separat angeboten: Sie bilden die Reihe **Heimkino** oder **Standardausgang**, die immer angekreuzt ist. Sie können auch nicht über Szenariobefehle entfernt werden. Sie sind ihrem jeweiligen Apple TV vorbehalten: Das Heimkino fungiert nur als ein einziges Ziel, seine HomePods erscheinen weder in den Ausgabebereichen noch in den Befehlen anderer Geräte. Ein HomePod erscheint in den Listen, sobald das Plugin zum ersten Mal eine Verbindung zu ihm hergestellt hat. Die gleichen Aktionen sind als Befehle für Szenarien verfügbar (siehe „Multiroom in Szenarien“ weiter unten).

Maßnahmen
-------

- **Aktualisieren**: Liest den Status des Geräts erneut ein.
- **Wiedergabetaste**, **Pausetaste**, **Stopp-Taste**, **Zurück-Taste**, **Weiter-Taste**.
- **Zufallswiedergabe-Taste EIN/AUS**, **Wiederholungs-Taste „Alle“/„Titel“/„AUS“**.
- **Lautstärketaste + / -**, **Lautstärkeregler** (HomePod).
- Apple TV 4 und höher:
  - **Ein-/Aus-Taste**: aus dem Standby-Modus aktivieren, in den Standby-Modus versetzen;
  - **Tasten „Auf“ / „Ab“ / „Links“ / „Rechts“ / „Auswahl“**, **Menü-Taste**, **Home-Taste**: Fernbedienung;
  - **Taste „Kanal nach oben/unten“**;
  - **Aktualisierung der App-Liste** und **App starten**: Liste der installierten Apps und Starten einer davon (Kopplung mit Companion erforderlich).
- **Radio** (HomePod, ausgeblendet): Startet einen Radiosender aus der Liste, siehe „Webradios“.
- Audioausgänge (HomePod, Apple TV 4 und höher), ausgeblendet, für Szenarien:
  - **Ausgang hinzufügen** / **Ausgang entfernen**: HomePod aus der Liste auswählen;
  - **Ausgänge definieren**: Namen der Geräte, durch Kommas getrennt (z. B. `Wohnzimmer TV, Küche (Airplay)`), einschließlich des Gerätenamens selbst, wenn die Wiedergabe fortgesetzt werden soll;
  - **Lautstärke eines Ausgangs**: `Gerät:Lautstärke` (z. B. `Küche (Airplay):30`).
- **Benutzerdefinierter Befehl** (ausgeblendet): Sendet einen oder mehrere rohe Pyatv-Befehle, getrennt durch `|` (z. B. `features`, `set_volume=30|volume` oder `stream_file=<Adresse eines Streams>` für ein Webradio).

Multiroom in den Szenarien
----------------------------

Die Steuerelemente für die Ausgänge sind im Widget ausgeblendet, stehen jedoch wie alle ausgeblendeten Steuerelemente in den Szenarien zur Verfügung. Sie werden auf dem Gerät ausgelöst, das den Ton ausgibt (Apple TV oder der HomePod, der gerade spielt); werden sie auf einem HomePod ausgelöst, der den Ton von einem anderen Gerät empfängt („Wiedergabe über …“), wirken sie sich auf den Ausgang dieses Geräts aus, genau wie dessen Bedienfeld „Ausgänge“.

Ein Lautsprecher wird in Jeedom durch den **Namen seines Geräts** (ohne das Objekt: `Küche (Airplay)`, nicht `[Küche][Küche (Airplay)]`, Groß- und Kleinschreibung spielt keine Rolle) oder durch seine Geräte-ID bezeichnet. Der Name des Geräts selbst bezeichnet dessen eigenen Ausgang: den Fernseher (HDMI) bei einem Apple TV oder dessen Heimkino, falls vorhanden.

Beispiele mit einem Apple TV „Wohnzimmer“ und HomePods „Küche (AirPlay)“, „Schlafzimmer (AirPlay)“, „Büro (AirPlay)“:

- **Musik auch in die Küche übertragen**: Aktion `#[Wohnzimmer][TV-Raum][Ausgang hinzufügen]#`, wähle `Küche (Airplay)` aus der Liste aus.
- **Entfernen**: Aktion `#[Wohnzimmer][TV-Raum][Ausgang entfernen]#`, wähle `Küche (Airplay)`.
- **Die gesamte Gruppe auf einmal festlegen**: Aktion `#[Wohnzimmer][TV-Zimmer][Ausgänge festlegen]#` mit der Meldung `TV-Zimmer, Küche (AirPlay), Schlafzimmer (AirPlay)` (Fernseher und zwei HomePods). Ohne `Wohnzimmer-TV` spielt der Fernseher nicht mehr ab und es werden nur die angegebenen HomePods wiedergegeben: `Küche (AirPlay), Schlafzimmer (AirPlay)`. Die in der Liste nicht aufgeführten Lautsprecher werden entfernt, mit Ausnahme derjenigen, die immer im Ausgang verbleiben (der gerade spielende HomePod, das Heimkino über ein Apple TV).
- **Lautstärke eines einzelnen Lautsprechers der Gruppe einstellen**: Aktion `#[Wohnzimmer][TV-Wohnzimmer][Lautstärke eines Ausgangs]#` mit der Meldung `Küche (Airplay):25`. Der **Lautstärkeregler** des Apple TV stellt hingegen alle Lautsprecher auf denselben Pegel ein, und mit **Lautstärke + / -** werden alle Lautsprecher um denselben Wert erhöht oder verringert.
- **Zwei HomePods ohne Apple TV gruppieren**: Die Musik wird vom gerade spielenden HomePod wiedergegeben; Aktion `#[Büro][Büro (AirPlay)][Ausgang hinzufügen]#`, wähle `Schlafzimmer (AirPlay)`. Der gerade spielende HomePod bleibt immer in seinem eigenen Ausgang.

Um herauszufinden, wohin der Ton kommt, unter einer bestimmten Voraussetzung:

- `#[Wohnzimmer][TV-Raum][Audioausgänge]# entspricht „/Küche/“`: Die Küche ist Teil des Apple TV-Ausgangs;
- `#[Küche][Küche (AirPlay)][Wiedergabe über]# == „Wohnzimmer TV“`: Der HomePod in der Küche gibt den Ton vom Apple TV wieder (leer, wenn er seinen eigenen Ton wiedergibt).

Diese beiden Informationen dienen ebenfalls als Auslöser: Ein über **Audioausgänge** gestartetes Szenario reagiert auf Änderungen, die über Jeedom, das iPhone oder die Fernbedienung vorgenommen wurden.

Bei Problemen wird der Befehl mit einer Meldung im Szenario abgebrochen: unbekannter Lautsprecher (falsch geschriebener Name oder HomePod wurde vom Daemon nie verbunden), HomePod des Home-Cinema-Systems eines Apple TV (er spielt nur mit diesem zusammen) oder Ausgang, der nicht entfernt werden kann (der HomePod selbst, das Home-Cinema-System).

Häufig gestellte Fragen
===

**Der Daemon startet nicht oder es werden keine Daten gemeldet.**
Starten Sie die Dienste neu, starten Sie den Daemon im Debug-Modus neu und sehen Sie sich das Protokoll von **aTVremote_daemon** an. Die Startzeile gibt das Datum der Datei und die Version von pyatv an, anschließend sollte für jedes Gerät „Erfolgreich verbunden!“ angezeigt werden.

**Zufallswiedergabe und Wiederholung haben keine Funktion.**
Die Quelle unterstützt diese Funktionen nicht (z. B. Apple Music, das direkt auf dem HomePod abgespielt wird): Die Schaltflächen sind ausgegraut. Siehe Abschnitt „Zufallswiedergabe und Wiederholung“.

**Mein neues Apple TV wird mit einem unbekannten Betriebssystem oder ohne Steuerelemente angezeigt.**
Führen Sie nach der Aktualisierung des Plugins eine erneute Erkennung durch: Modelle, die für pyatv zu neu sind, werden nun erkannt.

**Ein Radiosender fehlt in der Liste.**
Suchen Sie den Sender nach seinem Namen unter **Radiosender hinzufügen**, nach seinem Land (die Suche umfasst dort alle Radiosender) oder mit „Alle Länder“. Wenn er ausgegraut ist oder der Test „AAC“ anzeigt, sendet er nur in diesem Format, das das Plugin nicht abspielen kann. Wenn Sie die Adresse eines MP3-Streams kennen, starten Sie ihn mit dem **benutzerdefinierten Befehl** (`stream_file=…`).

**Das Radio schaltet sich von selbst aus.**
Ein anderer Ton hat auf dem HomePod die Wiedergabe übernommen (AirPlay von einem iPhone, Siri, Apple Music oder ein Apple TV, das diesen HomePod als Audioausgang nutzt und die Wiedergabe übernimmt), oder der Radio-Stream wurde unterbrochen: Das Protokoll **aTVremote_daemon** zeigt „Stream unterbrochen“ mit dem Grund an.

**„App starten“ führt zu keiner Reaktion oder zeigt eine Fehlermeldung an.**
Zum Starten ist eine Kopplung mit dem Companion erforderlich. Wenn die App **entladen** wurde (tvOS-Einstellung „Nicht verwendete Apps entladen“) oder nicht installiert ist, lässt sich die App auf dem Apple TV nicht öffnen: Auf dem Gerät wird dann eine Fehlermeldung angezeigt. Installieren Sie die App erneut über das Apple TV und versuchen Sie es dann erneut.
