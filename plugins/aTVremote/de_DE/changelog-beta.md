---
layout: default
lang: de_DE
title: aTVRemote-Plugin – Änderungsprotokoll (Beta)
description: Änderungsprotokoll zur Beta-Version des aTVRemote-Plugins
---
Sofern nichts angegeben ist, handelt es sich wahrscheinlich um ein kleines Update zur Rechtschreibung oder zur Kompatibilität mit Jeedom V4.x

# Änderungsprotokoll

## 22.12.2026 – Beta
- Heimkino eines Apple TV: Es geht nicht mehr verloren, während das Apple TV Musik per AirPlay von einem iPhone oder Mac empfängt. Bisher tauchten die zugehörigen HomePods während der Wiedergabe wieder auf (Widgets, Audioausgänge, Lautstärke)

## 18.12.2026 – Beta
- homepTalk-Ankündigungen: Am Ende einer Ankündigung wird nur die zuvor abgespielte Musik (oder das Video) wieder fortgesetzt. Eine Ankündigung oder ein Ton, der unmittelbar zuvor abgespielt wurde (z. B. von einem anderen Jeedom gesendet oder eine Benachrichtigung von wenigen Sekunden), führt nicht dazu, dass die Musik vom HomePod erneut gestartet wird.
- Mehrere Jeedom-Geräte auf denselben HomePods: Eine Ansage, die durch den Ton eines anderen Jeedom-Geräts (oder eines iPhones, eines Macs…) unterbrochen wird, wird von vorne abgespielt, sobald der HomePod wieder frei ist, und zwar für maximal 30 Sekunden. Was vor der Ansage lief, wird fortgesetzt, sobald die andere Ansage beendet ist, ohne dass sie unterbrochen wird. Ein Radiosender, der durch eine Ansage eines anderen Jeedom-Geräts unterbrochen wurde, läuft anschließend weiter
- Die vom Plugin abgespielten Töne (Ansagen, Radiosendungen) tragen den Namen des Jeedom, zum Beispiel „Jeedom Ferienhaus“: Dieser wird im Widget angezeigt, wenn ein anderes Jeedom die Wiedergabe übernimmt.
- Aufeinanderfolgende homepTalk-Ansagen auf demselben HomePod: Sie folgen direkt aufeinander, das vorherige Radio oder die vorherige Musik wird erst nach der letzten Ansage fortgesetzt (keine Radioausschnitte und keine Wartezeit zwischen zwei Ansagen mehr)

## 16.12.2026 – Beta
- Ein Gerät, das ausgeschaltet, vom Stromnetz getrennt oder neu gestartet wird (z. B. bei einem Update eines HomePods oder eines Apple TV…), gilt nicht mehr als verloren, wenn es nicht sofort wiedergefunden wird: Das Plugin stellt die Verbindung automatisch wieder her, sobald das Gerät wieder im Netzwerk verfügbar ist. Früher musste man den Daemon neu starten.

## 13.12.2026 – Beta
- Hintereinander gesendete homepTalk-Meldungen: Die zweite Meldung startet am Ende nicht mehr die Musik, die zuvor pausiert war
- Dämon: Etwas geringere Priorität auf dem Rechner (Nice-Wert 10 statt 19), um auch beim Laden von Jeedom reaktionsfähig zu bleiben (Befehle, Ansagen)
- Aktualisierte Übersetzungen (Englisch, Deutsch, Spanisch, Italienisch, Portugiesisch)

## 08.12.2026 – Beta
- Sicherheit: Der Daemon akzeptiert nun nur noch Anfragen von Jeedom, die vom selben Rechner (127.0.0.1) stammen und den API-Schlüssel des Plugins enthalten. Zuvor konnte jedes Gerät im Netzwerk ihn steuern (einen Befehl auf Ihrem Apple TV und HomePod auslösen, eine Ansage abspielen, eine Kopplung durchführen oder ihn stoppen).
- Wenn der API-Schlüssel des Plugins in Jeedom neu generiert wird, starten Sie den Daemon neu (eine entsprechende Meldung wird im Log angezeigt)

## 06.12.2026 – Beta
- Cover: Bei Musik, die über AirPlay von der Musik-App eines iPhones, iPads oder Macs gestreamt wird, wird nun das Cover angezeigt (der HomePod zeigt es nicht an: Es wird von Apple entsprechend dem Titel abgerufen), anstatt nach etwa zwanzig Sekunden das Standardbild anzuzeigen.

## 02.12.2026 – Beta
Webradios (HomePod):
- Plugin-Konfiguration: Neuer Abschnitt **Radios**, um **eine eigene Radioliste** zusammenzustellen, indem man im freien Verzeichnis Radio Browser nach Ländern (zunächst französischsprachige, dann nach Sprache, dann alle anderen) und nach Namen sucht und die Sender in beliebiger Reihenfolge anordnet (per Drag & Drop). Jeder Radiosender wird beim Hinzufügen **getestet, ohne abgespielt zu werden**: Der Stream antwortet, es handelt sich um echtes MP3-, OGG- oder FLAC-Format (kein AAC), und die Daten kommen an. Adressen, Namen und Logos werden jede Nacht aktualisiert.
- Die automatische Liste der meistgehörten Radiosender nach Land aus der vorherigen Beta-Version wurde ersetzt: Nach dem Update ist die Liste leer und muss in den Einstellungen neu zusammengestellt werden.
- Neuer Befehl **Radio** (Auswahlliste) für Szenarien; er akzeptiert auch den Namen eines Senders
- HomePod-Widget: Schaltfläche **Radios** oben rechts im Cover (die Schaltfläche *i* befindet sich nun unten links), mit einer Liste der Radiosender und deren Logos, einer Suchfunktion, dem aktuell laufenden Radiosender im Vordergrund und einer Schaltfläche zum Beenden
- Während der Wiedergabe eines Radiosenders wird dessen Logo zum Cover des Widgets
- Ein mit `stream_file` gestarteter Stream (benutzerdefinierter Befehl oder Radio) wird nicht mehr nach 10 Sekunden mit der Meldung „Keine Antwort vom Gerät“ unterbrochen: Er läuft so lange, bis die **Stopp-Taste** gedrückt wird, ein anderes Radio oder ein anderer Ton auf dem Gerät abgespielt wird.
- Das Wechseln des Radiosenders, während ein anderer gerade läuft, funktioniert (zuvor: „Gerätefehler“)
- Der Name des Radiosenders wird auf dem Gerät und im Widget angezeigt, anstelle von „Streaming with pyatv“
- **Pause** schaltet das Radio aus, genau wie „Stop“ (der HomePod hat keine „Stop“-Taste)
- Während eines Radiosenders wechseln **Weiter** / **Zurück** zum nächsten bzw. vorherigen Radiosender in der Liste
- Radiosuche: Ein Radio, das als MP3 verfügbar ist, zeigt seine anderen Feeds im AAC-Format nicht mehr an; ein Radio, das nur im AAC-Format verfügbar ist, wird einmal angezeigt und ist dann ausgegraut
- Im Widget-Bereich „Radios“ wird „Meine Radiosender“ korrekt angezeigt, ohne dass die Seite neu geladen werden muss
- Suche nach Radiosendern auf allen Radiosendern des Landes, ohne Berücksichtigung von Groß- und Kleinschreibung, Akzenten, Leerzeichen oder Bindestrichen, auch nach Stil oder Region; der Rest der Liste wird beim Scrollen geladen (keine Schaltfläche „Weitere Radiosender“ mehr)
- Radios nur auf HomePods: Der Befehl **Radio** und die Schaltfläche **Radios** wurden von Apple TV entfernt (wurde an ein Apple TV gesendet, das auf HomePods ausgegeben wurde, wurde der Radiosender dort angehalten)
- Das Radio wird nur auf dem HomePod abgespielt, an den es gesendet wird (weder auf den übrigen Geräten einer Multiroom-Gruppe noch auf dem anderen HomePod eines Stereopaars): Während der Radiowiedergabe ist das Fenster **Ausgänge** gesperrt und die Steuerung der Ausgänge wird nicht zugelassen
- Ein HomePod, der die erste Audioverbindung (Stereopaar, Standby) ablehnt, wird einmal erneut versucht
- Wenn das Radio ausgeschaltet wird, erscheint wieder das vorherige Cover (das Logo blieb bis zum nächsten Titel sichtbar)
- Das Wechseln des Radiosenders, während ein anderer gerade startet, führt nicht mehr zu der Fehlermeldung „Kommunikationsproblem mit dem Daemon“
- Die Wiedergabeanzeige des Widgets bleibt sichtbar, solange das Radio spielt, auch wenn der HomePod keinen Status anzeigt
- Das Logo des Radiosenders wird angezeigt, sobald der HomePod den Sender abspielt (bisher: 5 Sekunden später)

Anzeigen auf homepTalk:
- Mit dem Plugin **homepTalk** werden die Ansagen auf den HomePods über aTVremote übertragen, ohne dass irgendetwas eingestellt werden muss: Das geht schneller, und Musik, Radio, der Ton vom Apple TV oder der Film aus dem Heimkino werden anschließend mit derselben Lautstärke fortgesetzt.
- Während einer Anzeige: Medientyp **Anzeige** und das homepTalk-Symbol als Titelbild
- Mit Edge-TTS wird die Stimme von homepTalk bereits während der Generierung wiedergegeben: Die Ansage beginnt innerhalb von ein bis zwei Sekunden, selbst bei einem langen Text.
- Stereo- und Heimkino-Paar: Die Ansage kommt von einem einzigen HomePod (entweder dem führenden des Paares oder dem, der Radio spielt; ein HomePod an der Vorderseite des Heimkinos)
- Ansage auf mehreren HomePods: Ein HomePod, der die Lautstärke nur langsam anpasst, verzögert die Ansage nun nicht mehr im Vergleich zu den anderen

Multiroom:
- **Stereopaare** von HomePod: Das Paar wird als ein einziger Ausgang angezeigt; beide HomePods bleiben in den **Ausgänge**-Fenstern gemeinsam markiert (früher wurde das Kontrollkästchen deaktiviert), und wenn man einen entfernt, wird das Paar aufgelöst
- Ein Lautsprecher, der unmittelbar nach dem Hinzufügen aus der Wiedergabe verschwindet (was bei einem Paar häufig vorkommt), wird erneut hinzugefügt
- HomePod-Widget: Ein **Kettenzeichen** unten rechts zeigt an, dass ein HomePod im Stereomodus gekoppelt ist, wobei der andere HomePod in einem Tooltip angezeigt wird
- Ein in der „Zuhause“-App gekoppeltes oder getrenntes Paar ist sofort sichtbar, und beide Widgets eines Paares zeigen denselben Titel an
- Die im Gerät angezeigte **IP-Adresse** passt sich den Änderungen im Netzwerk an, und das Plugin stellt sofort wieder eine Verbindung her, wenn ein Gerät eine neue Adresse erhält
- Neue Abhängigkeit: **Starten Sie die Abhängigkeiten neu** nach dem Update (der Daemon startet erst, wenn sie vollständig sind)
- Ein unterstütztes Apple TV oder ein HomePod, das im Netzwerk erkannt, aber noch nicht hinzugefügt wurde, wird **einmal** im Benachrichtigungscenter angezeigt („Neues Gerät erkannt… Starten Sie einen Scan im Plugin, um es hinzuzufügen“). Keine automatische Hinzufügung

Heimkino:
- Die HomePods des **Heimkinos** eines Apple TV werden automatisch erkannt und in der „Home“-App in Echtzeit verfolgt, wenn sich der Status ändert. Die Option zum Aktivieren in den Apple TV-Einstellungen wurde entfernt.
- HomePods werden als **Standard-Audioausgang** eines Apple TV ohne Heimkino (Apple TV HD…) behandelt (ausgeblendete Widgets, Lautstärke des Apple TV, „Wiedergabe über“), sobald das Apple TV in den Standby-Modus wechselt

Multiroom-Korrekturen:
- Lautstärke eines Stereopaars im Bereich „Ausgänge“ und der Durchschnittswert eines daran angeschlossenen Apple TV
- „Wiedergabe über“ eines HomePods als Standardausgang für ein Apple TV: nur wenn der HomePod den Ton tatsächlich wiedergibt
- Registerkarte „Ausgänge eines HomePod-Paares“: Der andere HomePod des Paares bleibt markiert und kann nicht einzeln entfernt werden
- Apple TV mit einem Standardausgang: Die Zeile „Standardausgang“ und „Ausgänge festlegen“ stellen den Ton des Fernsehers nicht mehr wieder her
- Ausgangs- und Funkmodule werden nach einem Plugin-Update aktualisiert, ohne dass die Seite neu geladen werden muss

Apple TV-Widgets:
- Titel, dann Interpret, dann Album, wie beim HomePod-Widget; das Musikgenre wird nicht mehr angezeigt
- Medientyp auf Französisch: Der Befehl **Type Media** lautet nun „Musique“, „Vidéo“ oder „TV“ (zuvor: „Music“, „Video“, „TV“); **bitte in Ihren Szenarien anpassen**, die diesen Wert prüfen

Schnelligkeit:
- Schnellere Befehlsübermittlung: Die vor jedem Befehl durchgeführte Überprüfung, ob der Daemon läuft, erfolgt nun nahezu sofort

Hüllen:
- Das Cover wird auch angezeigt, wenn es erst nach dem Titel erscheint (Spotify oder eine andere App, die per AirPlay vom Smartphone gesendet wird)
- Spotify vom Smartphone aus abgespielt: Das Cover des Titels wird angezeigt (wird von Spotify abgerufen, wenn das Gerät es nicht bereitstellt)
- Link **In Spotify öffnen** in den Widgets für einen Titel aus Spotify anstelle des Apple-Music-Links
- Der Link **In Apple Music öffnen** öffnet den Store des Landes, das in den Plugin-Einstellungen ausgewählt wurde; standardmäßig ist dies Frankreich (zuvor: immer der US-Store)
- Spotify-Werbung: Standardbild sofort (bisher: etwa 20 Sekunden Wartezeit)

Bilder:
- Seite „Geräte“: Die HomePods der 2. Generation (HomePod 2 und HomePod mini 2) sind mit einer „2“ gekennzeichnet (gleiche Bilder wie bei homepTalk), und bei den Apple TVs wird das Modell unter dem Logo angezeigt (3, HD, 4K, 4K (Gen 2), 4K (Gen 3), 4K (Gen 4)). Die bereits hinzugefügten HomePod 2 werden bei der Aktualisierung des Plugins erkannt
- Plugin-Symbol: ein HomePod und ein HomePod mini neben dem Apple TV

Seite „Gesundheit“:
- Sortieren und Suchen nach Spalten
- Lesbares Modell mit Systemversion („HomePod mini 2 (26.1)“, „Apple TV 4K (Gen 3) (26.1)“)
- Geräte-ID beim Bewegen des Mauszeigers über den Namen

Seite „Ausstattung“:
- Schaltfläche **Community**, um eine Supportanfrage im Forum zu erstellen

## 29.11.2026 – Beta
Neuer Python-Daemon, nun der einzige Daemon des Plugins (starten Sie die Abhängigkeiten nach dem Update neu):
- Ein einziges Programm, das mit jedem Gerät in Verbindung bleibt: deutlich weniger Speicher- und Rechenleistung. Messungen an einer Anlage mit 13 Geräten:

| | Neuer Dämon | Alter Dämon | Gewinn |
|---|---|---|---|
| Prozess | 1 | 29 | |
| Speicher | ≈ 103 MB | ≈ 1,9 bis 2 GB | ≈ 19-mal weniger |
| Prozessorauslastung beim Lesen | 0,34 % | 2,40 % | ≈ 7× weniger |
| Prozessor im Ruhezustand | 0,36 % | 1,92 % | ≈ 5× weniger |

- Leichtere und schneller zu installierende Abhängigkeiten; die Dateien des alten Daemons werden beim Update gelöscht und seine Prozesse beendet
- Vereinfachte Plugin-Konfiguration: keine Auswahl des Daemons und keine Reparaturschaltfläche mehr
- Apple TV 3: Der Daemon spielt die aktuell laufende Wiedergabe erneut ab, ohne jedes Mal ein neues Programm zu starten
- Lautstärke, Standby-Modus und verfügbare Funktionen werden in Echtzeit empfangen: Jeedom fragt die Geräte nicht mehr jede Minute ab
- Die Hülle wird vom Daemon beim Wechsel des Titels abgerufen, eine pro Gerät
- Die Lautstärke des HomePods lässt sich auch bei nicht laufender Wiedergabe einstellen
- Echte Befehlsfehler: Benachrichtigung, wenn eine Funktion mit der aktuellen Quelle nicht verfügbar ist (z. B. Zufallswiedergabe mit Apple Music auf dem HomePod), Fehlermeldung, wenn das Gerät den Befehl ablehnt
- Geräteerkennung durch den Daemon
- Kopplung von Apple TVs über Jeedom mit einer Schritt-für-Schritt-Anleitung (auch auf Mobilgeräten, Ziffernblock standardmäßig aktiviert), kein SSH mehr erforderlich; eine einzige Schaltfläche und ein Gesamtstatus „Gekoppelt / Zu koppeln“; das Apple TV wird nach der Kopplung aktiviert und sichtbar gemacht
- Erkennung von Apple TV-Geräten, die für pyatv zu neu sind, darunter das neue Apple TV 4K (Gen 4) aus dem Jahr 2026 (Betriebssystem unbekannt und bisher keine Befehle erstellt)
- Benachrichtigung, wenn auf eine Schaltfläche geklickt wird, während der Daemon angehalten ist
- Apple TV: Es wird eine Fehlermeldung angezeigt, wenn eine App nicht gestartet werden kann (App wurde gelöscht oder ist nicht installiert), anstatt nichts zu tun
- Die Pairing-Schlüssel werden zusammen mit dem Gerät gelöscht
- Auf dem Apple TV heißen die Kopplungen „Jeedom AirPlay“ und „Jeedom Companion“ (anstelle von zwei „Jeedom“).
- Apple TV: Die Pairing-Schlüssel werden bei der Verbindung immer geladen (früher konnte sich ein noch nicht erkanntes Apple TV oder ein Apple TV HD ohne diese Schlüssel verbinden, was zu der Meldung „app_list nicht unterstützt“ und dem unbekannten Standby-Modus führte), und die App-Liste wird bei jeder Verbindung gesendet
- **Mindestens Debian 12**

Apple TV-Widgets, dieselben Verbesserungen wie beim HomePod-Widget und mehr:
- Titel, Interpret und Album werden in CSS umgebrochen, wenn sie zu lang sind (funktioniert auch in Safari)
- Ladeanimation nach „Zurück“/„Weiter“ oder während das Gerät lädt, sowie Anzeige, wenn der Daemon beendet wurde
- Die Position wird während der Wiedergabe in Echtzeit aktualisiert
- „Zufällig“ und „Wiederholung“ sind ausgegraut, wenn die Quelle diese Funktionen nicht unterstützt (2 neue Informationen: „Zufällig“ und „Wiederholung“ sind nun auch auf Apple TV 4 und neuer verfügbar)
- Übersetzte Texte, Widget über die Tastatur und mit einem Bildschirmleseprogramm bedienbar
- Widget mit der Höhe von zwei HomePod-Widgets; das Album wird unter dem Titel angezeigt; Fortschrittsanzeige unter dem Cover (Position und verbleibende Zeit beim Darüberfahren mit der Maus oder beim Antippen, zusätzlich in der Laufleiste)
- Info-Fenster entfernt (es zeigte nichts weiter als das Widget an): Die Schaltfläche „i“ wird zum Apple-Symbol „In Apple Music öffnen“, das angezeigt wird, wenn der Titel aus Apple Music stammt (neue Information zur iTunes-ID auf Apple TV 4 und höher)
- Überarbeitetes Apps-Fenster: Es wird von oben bis über die Schaltflächen „Menü“ und „Startseite“ angezeigt (alle Schaltflächen bleiben sichtbar), ist undurchsichtig und enthält die aktuell geöffnete App, eine übersichtliche Startliste sowie eine Schaltfläche „Liste aktualisieren“
- SVG-Symbole, scharf auf Retina-Bildschirmen

Weniger aufdringliche Tooltips bei den HomePod- und Apple TV-Widgets: Keine Tooltips mehr bei den offensichtlichen Schaltflächen; die verbleibenden (Modell, Zufallswiedergabe/Wiederholung nicht verfügbar, Wiedergabestatus, Position, Apple Music) sind die unauffälligen des Browsers.
Multiroom:
- Neue Informationen zu **Audioausgängen** (HomePod, Apple TV 4 und mehr) und **Wiedergabe über** (HomePod): Welche Geräte geben den Ton wieder und woher kommt der Ton eines HomePods?
- HomePod-Widget: „Wiedergabe über …“ im Info-Fenster
- Apple TV, das seinen Ton an HomePods sendet: Mit den Tasten „+“ und „-“ sowie dem Dimmer lässt sich die Lautstärke dieser HomePods regeln (nicht für jeden einzeln oder auf denselben Pegel), die angezeigte Lautstärke entspricht ihrem Durchschnittswert (früher hatten die Tasten „+“ und „-“ keine Funktion)
- Heimkino (Apple TV 4K, 4. Generation): neue Einstellung **Heimkino** auf dem Apple TV, um die HomePods zu aktivieren; diese übernehmen die Lautstärke und zeigen „Wiedergabe über“ an, wenn sie den Ton wiedergeben
- Lautstärke beim Start des Daemons: Auf einem Apple TV wird fälschlicherweise „über 50“ angezeigt, auf den HomePods eines Heimkinos hingegen „0“
- Registerkarte **Ausgänge** in den Apple TV- und HomePod-Widgets: Auswahl der HomePods, über die der Ton wiedergegeben werden soll (Kontrollkästchen), und Einstellung der Lautstärke für jeden einzelnen; Befehle **Ausgang hinzufügen**, **Ausgang entfernen**, **Ausgänge festlegen** und **Lautstärke eines Ausgangs** für Szenarien
- Ein HomePod, der den Ton von einem anderen Gerät empfängt, steuert die Ausgabe dieses Geräts über sein Ausgabemenü; der HomePod selbst und das Heimkino bleiben immer als Ausgabe ausgewählt; die HomePods eines Heimkinos sind für ihr Apple TV reserviert
- Heimkino-Einstellung: Wird nur gespeichert, wenn alle 4 HomePods markiert sind (oder keiner); ihre Widgets werden ausgeblendet und das Kontrollkästchen „Sichtbar“ ist gesperrt, solange sie Teil der Einstellung sind

Widgets:
- Fortschrittsanzeige des HomePod: Position beim Überfliegen wird in Echtzeit aktualisiert
- Info-Fenster (HomePod) und Apps (Apple TV): kein Zurückprallen mehr beim Öffnen; das Info-Fenster lässt sich nur noch mit dem Kreuz schließen (Text markierbar)
- Der Mauszeiger bewegt sich nur über anklickbare Elemente; keine Bildlaufleiste mehr im Info-Fenster unter Firefox
- Sonderzeichen (Apostroph…) werden in den Titeln korrekt angezeigt; die Lautstärke des Apple TV ist zwischen + und - zentriert

- Aktualisierte Dokumentation

## 27.11.2026 – Beta
Umfangreiche Arbeit an den Widgets, insbesondere am HomePod-Widget:
- Mobil: Das mobile Widget übernimmt nun das des Dashboards (es wurde zuvor nichts mehr angezeigt)
- Sauberer, unscharfer Hintergrund auf iPhone/iPad: keine scharfen Ränder mehr beim Laden oder beim Wechseln des Songs
- Das Design der Widgets wird nach einem Update von Safari nicht mehr im Cache gespeichert
- Touchscreen: Keine ausgegrauten Schaltflächen mehr, die nach dem Antippen „hängen bleiben“; „Zurück“ und „Weiter“ bleiben ausgegraut, bis ein anderer Titel ausgewählt wird
- Neues Info-Fenster (i-Schaltfläche): Unscharfes Cover im Hintergrund, Titel / Interpret / Album in einer Zeile mit Bildlauf, falls der Text zu lang ist (die Bildlauf-Option funktioniert nun auch in Safari)
- Neben dem Cover: Ladeanimation nach „Zurück“/„Weiter“ oder während das Gerät lädt (maximal 20 Sekunden) sowie Anzeige, wenn der Dämon angehalten wird
- Fortschrittsbalken unter dem Cover und im Info-Fenster (beim Darüberfahren mit der Maus: Position, Dauer, Prozentsatz und verbleibende Zeit)
- SVG-Symbole, gestochen scharf auf Retina-Bildschirmen
- Übersetzte Widget-Texte (Englisch, Deutsch, Spanisch, Italienisch, Portugiesisch) und Widget, das über die Tastatur und mit einem Bildschirmleseprogramm bedienbar ist
- „Zufällig“ und „Wiederholen“ sind ausgegraut, wenn die Quelle diese Funktionen nicht unterstützt (z. B. Apple Music, das direkt auf dem HomePod abgespielt wird), mit zwei neuen Angaben: „Zufällig verfügbar“ / „Wiederholen verfügbar“
- Link „In Apple Music öffnen“ im Infofenster, wenn der Titel aus Apple Music stammt (neue iTunes-ID-Information)
- Standardmäßig schwarzes Design, wenn das konfigurierte Design nicht mehr vorhanden ist
- Aufräumaktion: Alte mobile Vorlagen, Bilder und nicht mehr benötigter Code wurden gelöscht
- Aktualisierung der Übersetzungen und der Axios-Abhängigkeit

## 11-11-2026
- Entfernung der Artworks aus den Backups, nicht zu vernachlässigende Platzersparnis

## 30-10-2026
- Seit 2024 gab es zahlreiche Updates, aber das heutige Update ermöglicht die Unterstützung der neuen HomePods Mini 2, die heute auf den Markt gekommen sind, und es werden sogar deren neue Farben unterstützt :)

## 05-11-2024
- Aktualisierung der pyatv-Bibliothek

## 06-10-2024
- Erzwingen der Neuinstallation der venv wegen des Chacha-Problems
- Eine Warnung in PHP 8 entfernt

## 12-09-2024
- Umstellung auf NodeJS 20

## 10.09.2024 – Beta
- Update, um Updates in Debian > 12.0 zu ermöglichen

## 29.08.2024 – Beta
- Jeedom 4.4 erforderlich
- Debian 11 erforderlich

## 12.08.2024 – Beta
- Übersetzungen und Aktualisierung der Übersetzungen ins Englische, Deutsche, Spanische, Italienische und Portugiesische

## 03.07.2024 – Beta
- Ausschluss von venv für die Datensicherung
- Hinweis im Market, dass Debian Buster (10) nicht mehr unterstützt wird

## 05.04.2024 – Beta
- Korrektur für Version 4.4 beim Widget

## 14.09.2023 – Beta
- ACHTUNG: NodeJS 18-Update am 30. September: Führen Sie dieses Update nicht vor diesem Datum durch, wenn Sie andere NodeJS-Plugins verwenden. Es ist vorgesehen, dass alle Plugins am 30. September migriert werden. Wenn Sie das Update jedoch vorher durchführen, besteht die Gefahr, dass sie bis dahin nicht mehr funktionieren!!!

## 02.06.2023 – Beta
- Hinzufügen des Wheel-Updates vor der Installation des Plugins
- Auslassungen in früheren Changelogs: neue Version der Bibliothek zur Unterstützung von Echtzeit-Lautstärke

## 03.02.2023 – Beta
- Unterstützung für den HomePod 2 hinzugefügt :)

## 16.08.2022 – Beta

- 321 Aktualisierungen – zu viele, um sie hier alle aufzulisten. Es handelt sich ja um eine Beta-Version, also...

## 08.07.2022 – Beta
- Wichtiges Update (ja, ich weiß, es ist schon eine Weile her) :)
- Nur kompatibel mit Apple TV 4 und höher (die ersten drei habe ich nicht mehr, daher kann ich das nicht überprüfen, und es hat auch keine Priorität!)
- Nur kompatibel mit Jeedom 4.2 und höher
- Nur kompatibel mit Debian Buster und höher (10+)
- Sie MÜSSEN Ihre bestehenden Apple TVs löschen und neu einrichten!
- Sie MÜSSEN Ihre Abhängigkeiten neu installieren
- Die Funktionsweise hat sich geändert. Es müssen zwei Kopplungen (bei Apple TV 3 nur eine) des Apple TV über SSH vorgenommen werden (eine für AirPlay und die andere für erweiterte Befehle (tatsächliches Ausschalten und keine Tastenkombination + spätere Möglichkeit, bestimmte Apps zu starten)) (Der einzugebende Befehl ist im Gerät sichtbar; kopieren Sie ihn und fügen Sie ihn in SSH ein. Anschließend wird auf Ihrem Apple TV ein Code angezeigt, den Sie in die Befehlszeile eingeben. Kopieren Sie dann die lange Zeichenfolge, die nach „You may now use these credentials:“ angezeigt wird, fügen Sie sie in das Gerät ein und speichern Sie die Einstellungen.)
- **Es ist nicht nötig, uns mitzuteilen, ob dies oder jenes funktioniert oder nicht. Wir wissen bereits, was alles nicht funktioniert. Diese Version soll euch lediglich ein „unverzichtbares“ Minimum bieten.**
- Auf aTV4 und darüber hinaus: Erstellung der Befehle „App xxxxx starten“, mit denen die entsprechenden Apps auf dem Apple TV gestartet werden können (Kopplung mit Companion-App erforderlich!)

## 01.06.2022 – Beta
- verwendet Node.js 16

## 21.05.2020 – Beta
Das Projekt wurde komplett überarbeitet!!
- Neues Widget! (Danke an @Wators)
- Quasi-Echtzeit-Daemon auf aTV4+
- Panel (Danke an @Wators)
- Viele kleine Neuerungen hier und da und eine allgemeine Stabilisierung (Danke an @Wators)

Bekannte Fehler:
- Bei der Funktion „Repeat“ treten Probleme auf; wenn sie auf „OFF“ gestellt ist, wird die Wiedergabe unterbrochen.
- Die Repeat-Zustände stimmen nicht mit den tatsächlichen Zuständen überein (Versatz).

## 19.04.2020 – Beta

- Neuinterpretation mit @Wators


## 23.08.2018 – Beta

- Initialisierung

