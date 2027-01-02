---
layout: default
lang: de_DE
title: Homebridge-Plugin - Changelog
description: Changelog des Homebridge-Plugins
---
Wenn nichts angegeben ist, handelt es sich wahrscheinlich um ein kleines Update für Rechtschreibung, Übersetzung, Sicherheit, ein Homebridge-Paket, eine Bibliothek oder die Kompatibilität mit Jeedom V4

Änderungsprotokoll
=========

In der Beta
----------

**Neu:**

- Räume in der Listenansicht: eine Zeile pro Raum, mit der Anzahl der gesendeten Geräte und Szenarien, den Geräten mit Fehlern oder zum Überprüfen und Filtern (zu überprüfen, aktiviert, deaktiviert).
- Räume in der Kartenansicht: Die Anzahl der gesendeten Geräte und Szenarien ist ausgeschrieben, die Markierungen zeigen, wie viele Geräte Fehler haben oder zu überprüfen sind, und deaktivierte Räume sind grau. Die Filter gibt es in beiden Ansichten.
- Diagramme in Eve: Sie sind jetzt stabil, die Option ist nicht mehr im Alpha-Stadium.
- Diagramme in Eve: Ein Gerät mit mehreren Sensoren (Bewegung und Helligkeit, Tür und Temperatur, Schalter und Leistung...) zeigt alle seine Diagramme an, und nicht mehr nur das des ersten Sensors.
- Diagramme in Eve: Türen und Fenster zeigen an, wie lange sie insgesamt geöffnet und geschlossen waren.
- Diagramme in Eve: Lampen, Schalter und Szenarien zeigen an, wie lange sie schon eingeschaltet sind oder, wenn sie ausgeschaltet sind, wann sie zuletzt verwendet wurden.
- Diagramme in Eve: Einfache Thermostate zeigen an, wann sie in Betrieb sind. Eve nennt das „Ventilposition“: 100 % in Betrieb, 0 % aus.

**Korrekturen:**

- Räume in der Listenansicht: Die Warnungen und Fehler des letzten Starts sind wieder sichtbar.
- Die Anzahl der gesendeten Geräte und Szenarien pro Raum zählt die in Jeedom deaktivierten nicht mehr mit.
- **Szenarien: Die eines für Homebridge deaktivierten Raums werden nicht mehr gesendet**, genau wie die Geräte. Sie verschwinden also aus „Home“, zusammen mit ihren Automationen. Um sie zu behalten, aktivieren Sie ihren Raum vor der Aktualisierung.
- Die Batterie eines Geräts, das offline ist, behält in „Home“ ihren letzten bekannten Stand, statt 0 % anzuzeigen.
- Diagramme in Eve: Der Verbrauch ist genauer, und ein fehlender, negativer oder sehr hoher Wert führt nicht mehr zu einem falschen Messwert.
- Diagramme in Eve: Die letzte Öffnung und die Anzahl der Öffnungen einer Tür oder eines Fensters ändern sich nicht mehr, wenn der Sensor denselben Zustand erneut sendet. Ein bereits gespeichertes falsches Datum wird korrigiert, wenn Jeedom das richtige kennt, die Anzahl der Öffnungen jedoch nicht.
- Diagramme in Eve: Der Verlauf ist lesbar, sobald Homebridge startet. Manchmal musste man 10 Minuten warten.
- Diagramme in Eve: Beim Umbenennen eines Geräts geht sein Verlauf nicht mehr verloren, und zwei Geräte mit demselben Namen haben jeweils ihren eigenen. Wenn mehrere Ihrer Geräte denselben Namen haben, war ihr Verlauf vermischt: Er beginnt wieder bei null.
- Das Protokoll wird beim Start nicht mehr mit „Configured Name“-Warnungen für Tasten, Türklingeln und Modi gefüllt.
- Homebridge benötigt etwa 100 MB weniger Arbeitsspeicher, und die Diagramme in Eve schreiben viel seltener auf die Festplatte. Die Abhängigkeiten müssen nach dem Update des Plugins neu installiert werden.

28-12-2026
----------

**Neu:**

- Bei jedem Start hält ein Verlauf fest, was sich geändert hat und sich auf Homebridge auswirken kann: in „Home“ hinzugefügtes, entferntes oder neu erstelltes Zubehör, generische Typen, Einstellungen, Konfiguration und Versionen. Er steht in DebugInfo und im Log *homebridge_historique*.
- Aktualisierung von Homebridge (2.6.0): Die Abhängigkeiten müssen nach der Aktualisierung des Plugins neu installiert werden.

**Korrekturen:**

- Ein Gerät, das beim Start einen Fehler verursacht, hindert die anderen nicht mehr am Funktionieren. Es wird beiseitegelassen und sein Fehler erscheint rot im Fenster seines Raums. War es bereits in „Home“, bleibt es dort mit „Keine Antwort“, bis der Fehler behoben ist: Es behält seinen Raum und seine Automationen.
- Rollläden mit binärem Zustand (offen / geschlossen): „Home“ folgt wieder der Position, wenn der Rollladen von Jeedom aus bewegt wird.
- Programmierbare Schalter: Doppelte und lange Klicks werden nicht mehr als einfache Klicks gewertet. Eine nie eingestellte „Multi-Wert“-Taste verwendet die Standardwerte (0 einfach, 1 doppelt, 2 lang).
- Türklingel: Sie klingelt nicht mehr ein zweites Mal, wenn ihr Zustand auf 0 zurückgeht.
- Ventile: Die in „Home“ eingestellte Dauer wird jetzt an Jeedom gesendet (*Action/Generisches Ventil Dauer*).
- Lautsprecher: Die Stummschaltung folgt dem Zustand in Jeedom, und Stummschalten verändert die Lautstärke nicht mehr, wenn es dafür einen Befehl gibt.
- HC-Thermostate: Wenn eine Szene beide Sollwerte gleichzeitig einstellt, erhält Jeedom jetzt beide.
- Lampen: Wenn eine Szene Helligkeit und Farbtemperatur gleichzeitig einstellt, erhält Jeedom jetzt beides. Das gilt auch für die beiden Neigungen eines Rollladens.
- Lampen: Nach einer Helligkeitsänderung in „Home“ kommen spätere Änderungen aus Jeedom wieder in „Home“ an. Eine einzige Lampe mit adaptiver Beleuchtung reichte aus, um sie für alle Lampen zu blockieren.
- Die Warnung „Name geändert“ erscheint nicht mehr irrtümlich, wenn ein Szenario dieselbe Nummer hat wie ein umbenanntes Gerät.

**Sprachen:**

- Die Dokumentation und das Changelog gibt es jetzt auf Englisch, Deutsch, Spanisch, Italienisch und Portugiesisch, und sie öffnen sich in der Sprache von Jeedom.
- Übersetzungen des Plugins in diesen fünf Sprachen korrigiert. Auf Italienisch funktionieren die Konfigurationsseite und das Raumfenster wieder.

23-12-2026
----------

- Jeedom-Seite Gesundheit: Eine einfache Warnung (Zubehör nahe am Limit, zu übernehmende Änderungen…) setzt das Plugin nicht mehr auf NOK. Das geschieht nur noch bei echten Problemen (Daemon gestoppt, mehr als 149 Zubehörteile, fehlgeschlagene Abhängigkeiten…).
- Nach dem Speichern eines Raums verlangt das Plugin bei einem Gerät ohne Pseudonym keinen Neustart des Daemons mehr.
- Das Plugin verlangt keinen Neustart des Daemons mehr, wenn sich nur der Wert eines Befehls geändert hat (z. B. eine Sonnenaufgangszeit).
- Plugin-Log im Debug-Modus: Die Details der Synchronisierung wiederholen sich nicht mehr jedes Mal, wenn Homebridge ein Gerät erneut liest.

22-12-2026
----------

**Sicherheit:**

- **WICHTIG**: Die Authentifizierung der Oberfläche Config-UI-X ist jetzt immer aktiv (die Option zum Abschalten wurde entfernt). Hatten Sie sie deaktiviert, verlangt die Oberfläche eine Anmeldung: standardmäßig admin / admin, falls Sie nie ein Konto angelegt haben. **Ändern Sie dieses Passwort** (Config-UI-X > Drei-Punkte-Menü oben rechts > Benutzerkonten).
- Der kleine Homebridge-Server, der die Einstellungen von Jeedom empfängt (Log-Level), akzeptiert nur noch Anfragen von Jeedom, vom selben Rechner (127.0.0.1) und mit dem API-Schlüssel des Plugins. Vorher konnte jedes Gerät im Netzwerk das Log-Level von Homebridge ändern.
- Der von Homebridge verwendete API-Schlüssel erscheint nicht mehr im Log, wenn Jeedom nicht erreichbar ist, und auch nicht auf der Informationsseite des Plugins (Schlüssel der hkControl-Geräte).
- Der Name eines zu installierenden Plugins wird jetzt geprüft, bevor er an npm übergeben wird.

**Verbindung zwischen Homebridge und Jeedom:**

- Homebridge erreicht Jeedom jetzt über 127.0.0.1 (selber Rechner) statt über seine Netzwerkadresse: Keine Probleme mehr, wenn sich die IP-Adresse von Jeedom ändert. Haben Sie die IP-Whitelist von Jeedom geändert (Einstellungen > System > Konfiguration > Sicherheit), prüfen Sie, ob 127.0.0.1 noch enthalten ist (standardmäßig der Fall).
- Kann Homebridge Jeedom nicht über 127.0.0.1 erreichen, erklärt das Log den Grund: 127.0.0.1 fehlt in der IP-Whitelist, oder der interne Zugriff von Jeedom nutzt https (nicht unterstützt: wieder auf http stellen).
- Wird der API-Schlüssel des Plugins in Jeedom neu erzeugt, starten Sie den Daemon neu (eine Meldung im Log weist darauf hin).

**Konfigurationsseite des Plugins:**

- Neu gegliederte Seite: Verbindungsstatus oben, Kopplung, Optionen, Werkzeuge und die Aktionen zur Fehlerbehebung in einem einklappbaren Abschnitt.
- Man sieht, ob die Bridge in der App „Home“ hinzugefügt ist, und der Status oben auf der Seite aktualisiert sich von selbst (kein Neuladen mehr nötig).
- Das Banner oben zeigt alle erkannten Probleme, wenn möglich mit einer Schaltfläche zur Behebung: zu viel Zubehör für HomeKit (höchstens 149), Daemon in einer Neustartschleife, noch nicht übernommene Änderungen (der Daemon muss neu gestartet werden), avahi gestoppt, aktuelle Fehler in den Logs… Plaketten fassen den Zustand zusammen (Antwortzeit, Anzahl des Zubehörs mit Anzeige) sowie die Versionen von Homebridge, Config-UI-X, Node.js und homebridge-jeedom.
- Diese Prüfungen erscheinen auch auf der Jeedom-Seite Gesundheit (mit einer neuen Zeile „Interner Zugriff auf Jeedom“) und in DebugInfo.
- Umbenanntes Gerät: Das Banner warnt vor dem Neustart des Daemons, dass das Zubehör in „Home“ neu erstellt wird (wieder in seinen Raum legen, Automationen prüfen), und bietet an, den alten Namen als Pseudonym einzutragen, um das zu vermeiden. Auch das Erstellungsprotokoll weist darauf hin.
- Schaltflächen zur Fehlerbehebung (Reparieren, Neu installieren…): Die Bestätigung erklärt, was passieren wird und was vorher und nachher zu tun ist. Behalten Sie nach einer Reparatur den neuen Namen der Bridge („… Repaired xx“): So verwechselt das iPhone die neue Bridge nicht mit der alten.
- Zusätzliche Plattformen und zusätzliches Zubehör: eine einzige Schaltfläche *Plattformen und Zubehör* und ein Fenster mit zwei Reitern, jede Konfiguration in einem eigenen Block, der bei der Eingabe geprüft wird (kein Trennen mit „&#124;“ mehr nötig, und ein „&#124;“ in einem Passwort oder einer Adresse ist kein Problem mehr). Ihre bestehenden Konfigurationen werden automatisch übernommen.
- Plugins für Homebridge: neues Fenster. Man sucht ein Plugin, bevor man es installiert (Version, Beschreibung, Links zu npm und GitHub, Kompatibilität mit Ihrer Installation), installierte Plugins erscheinen als Karten mit *Update* und *Deinstallieren*, und verfügbare Updates werden beim Öffnen geprüft. Bei der Deinstallation kann die zugehörige Konfiguration gleich mit gelöscht werden. Plugins mit Formular werden direkt in Config-UI-X konfiguriert (Schaltfläche *Konfigurieren*).
- DebugInfo: Übersicht oben, aufklappbare farbige Kategorien, Filter nach Gerät und Schaltfläche „Für das Forum kopieren“. Passwörter, PIN und Schlüssel werden nicht mehr angezeigt.

**Räume und Geräte:**

- Neu gestaltetes Raumfenster: eine Karte pro Gerät mit seinen Familien generischer Typen und den Warnungen des letzten Starts, Suche und Filter, eine einzige Schaltfläche Speichern und danach *Den Daemon neu starten*, um die neuen Warnungen zu sehen.
- In diesem Fenster schlägt das Menü der generischen Typen die zum Befehl passenden aus den Familien des Geräts vor, Aktionen zeigen den Namen des verknüpften Zustands, und das Pseudonym wird direkt in der Kopfzeile der Karte geändert (der Hinweis zur Neuerstellung erscheint nur, wenn man den Namen wirklich ändert).
- Ein Hinweis erscheint, wenn eine Aktion und ihr Zustand nicht zur selben Typenfamilie gehören oder wenn in einem Gerät mit mehreren Schaltern eine Aktion On oder Off mit keinem Zustand verknüpft ist (auch die Warnung beim Start sagt das jetzt klar, statt „Pas de type générique“).
- Plugin-Seite: eine rote (Fehler) oder orange (Warnung) Plakette auf den Räumen mit Geräten, die nach dem letzten Start des Daemons zu prüfen sind. Im Raumfenster sind fehlerhafte Geräte rot.
- Korrektur: Beim Öffnen eines zweiten Raums im Plugin funktionierte dessen Konfigurationsfenster nicht mehr richtig (JavaScript-Fehler).

**Zubehör:**

- Elektrische Leistung (Eve): Eine negative Leistung (Solareinspeisung) oder eine über 65 kW wird jetzt richtig angezeigt. Der Geräuschpegel (dB) ist nicht mehr auf 255 begrenzt.
- Das Identifizieren eines Zubehörs löst keine zwei Benachrichtigungen mehr aus, wenn die Identifizierung früher endet.
- Thermostat: Die im Raumfenster automatisch vorgeschlagenen Modi Aus und Auto gelten auch ohne Speichern.
- Alarm und Thermostat: Ein auf „Keiner“ belassener Modus (Zuhause, Nacht, Kühlen…) wird nicht mehr als Warnung gemeldet, er wird in „Home“ einfach nicht angeboten.
- Luftqualität (anpassbarer Index): Die Schwellenwerte gelten auch, wenn der Befehl ein Text mit einer Zahl ist, und die Warnung beim Start erklärt besser, was fehlt.

**Installation:**

- Wurde das Homebridge-Paket bereits von Hand auf eine neuere Version aktualisiert, behält die Installation der Abhängigkeiten es bei, statt zu scheitern.
- Jeedom im Docker-Container ohne systemd (vor allem NAS): Die Abhängigkeiten lassen sich wieder installieren, und der Daemon startet, stoppt und zeigt seinen Status richtig an.

19-12-2026
----------

- Homebridge-Paket auf 2.0.30 aktualisiert

04-12-2026
----------
- Homebridge-Update (2.5.1): Stabilitätskorrekturen.
- Update des Homebridge-Pakets (2.0.28): NodeJS 26.14 (nur von Homebridge verwendet) und Homebridge-Oberfläche (Config-UI-X 5.30.2). Das Paket löscht die Liste der Homebridge-Plugins nicht mehr, wenn deren Datei beschädigt ist (z. B. Stromausfall während eines Updates).

17-11-2026 (Nur die Abhängigkeiten)
-------
- **Tore / Garagen mit Toggle-Taste**: kein Impuls mehr, wenn das Tor bereits im gewünschten Zustand ist. „Hey Siri, schließe alle Tore“ öffnet zum Beispiel kein bereits geschlossenes Tor mehr.

15-11-2026
----------
- Update von Config-ui-x über das apt-Paket homebridge

13-11-2026
----------
- Update des apt-Pakets homebridge (aktualisiert das von Homebridge verwendete NodeJS)
- Fehlermeldung beim Update von nodejs entfernt

10-11-2026
----------
- **Thermostate**: neue Zeile „Auto“ in der Modus-Anpassung: Sollwert erneut senden (wie bisher, Standard), Auto in „Home“ ausblenden oder einen Befehl ausführen (z. B. den Auto-Modus einer Klimaanlage, den auch Siri bei „schalte die Klimaanlage ein“ verwendet).
- **Thermostate**: neue Zeile „Aus“ in der Modus-Anpassung (Thermostat und HC-Thermostat) zur Auswahl des Ausschaltbefehls. Er wird automatisch anhand seines Namens vorgeschlagen (Arrêt, Éteint, Stop, Off…, mit oder ohne Akzente und Großbuchstaben). Für bereits konfigurierte Thermostate ändert sich nichts: Bewirkte „Aus“ in „Home“ nichts, öffnen Sie die Anpassung erneut und speichern Sie.
- **Thermostate**: Im Log homebridge erscheint eine Warnung, wenn kein Ausschaltbefehl konfiguriert ist („Aus“ in „Home“ bewirkt dann nichts).
- **Thermostate**: „Home“ zeigt jetzt auch ohne Befehl „Etat (HUMAIN)“, ob das Thermostat heizt oder kühlt (aus Zustand und Modus abgeleitet).
- **HC-Thermostate**: „Home“ zeigt jetzt, ob das Thermostat eingeschaltet ist und ob es heizt oder kühlt (die Kachel blieb auf „Aus“).
- **HC-Thermostate**: Korrektur der Modi Heizen, Kühlen und Aus, die nichts bewirkten.
- **HC-Thermostate**: Beim Einschalten eines Modus in „Home“ (z. B. Heizen aus dem Zustand Aus) wird einige Sekunden später nicht mehr in einen anderen Modus (Kühlen) gewechselt.
- **Thermostate**: „Home“ zeigte „Auto“ an, wenn der Modus des Thermostats den Namen des Ausschaltbefehls (z. B. „Éteint“) oder einen Namen mit Akzent trug: Jetzt wird der richtige Modus angezeigt.
- **Thermostate**: Die Kachel springt bei einem Moduswechsel nicht mehr kurz auf „Auto“ (bei virtuellen Thermostaten).
- **Identifizieren**: Das Identifizieren eines Zubehörs in „Home“ (oder beim Hinzufügen) zeigt auf der Konfigurationsseite des Plugins eine Benachrichtigung mit seinem Namen.
- Die Konfigurationsseite des Plugins ist Administratoren vorbehalten.
- Homebridge-Update (2.5.0).
- Update des Homebridge-Pakets (2.0.24).
- NodeJS-Paket auf Version 26 aktualisiert (nur von Homebridge verwendet).
- Update der Bibliothek axios.

30-10-2026
----------
- **Leuchten**: automatische Migration (einmalig, beim Update) auf binären Info/Staatslicht + Info/Lichthelligkeit: Der alte Info/Lumière Etat (Binaire) wird zu Info/Staatslicht, der alte numerische Info/Lumière Etat zu Info/Lichthelligkeit. Geräte mit einem binären und einem numerischen Info/Lumière Etat (die als zwei Leuchten erschienen) werden ebenfalls migriert. Geräte mit mehreren Leuchten werden nicht migriert. Details stehen im Log homebridge.
- **CO**: neuer generischer Typ „CO-Alarm (Homebridge)“ für binäre Melder (0 = normal, 1 = CO erkannt). Der generische Core-Typ „CO (ppm)“ wird jetzt als Wert in ppm gelesen (in „Home“ angezeigt), mit Alarm ab 50 ppm, wenn das Gerät keinen CO-Alarm hat. Binäre Befehle mit dem Typ CO wurden beim Update automatisch auf CO-Alarm umgestellt.
- **Mehrfachsteckdosen**: Leistung, Verbrauch und die Anzeige „in Verwendung“ sind jetzt jeder Steckdose zugeordnet (in der Reihenfolge der Befehle), wenn es davon so viele gibt wie Steckdosen.
- **Mehrfachleuchten**: Helligkeit, Farbe und Farbtemperatur (und ihre Befehle) sind jetzt jeder Leuchte zugeordnet (in der Reihenfolge der Befehle), wenn es davon so viele gibt wie Leuchten.
- Neuer generischer Typ „**Luftqualität (PM2.5) (Homebridge)**“, zusammen mit dem Luftqualitätsindex angezeigt. Ohne Index am Gerät wird die Luftqualität aus PM2.5 berechnet (europäische Norm).
- **Leuchten**: Korrektur der angezeigten Farbe und Farbtemperatur, wenn das Gerät mehrere hat.
- **Leuchten**: Korrektur einer ungültigen Farbtemperatur, wenn der Wert leer oder 0 ist.
- **Leuchten**: Ohne Minimum/Maximum bei der Farbtemperatur-Aktion wird der Standardbereich von HomeKit verwendet.
- **Plugin-Konfiguration**: Die Auswahl bleibt sichtbar, wenn eine Schnittstelle gespeichert ist (auch wenn es nur noch eine gibt), eine ausgewählte, aber fehlende Schnittstelle wird gemeldet und ignoriert, Vorauswahl korrigiert (genaue interne IP).
- **DebugInfo**: Anzeige der von Homebridge verwendeten Schnittstelle(n).
- **Speicherprüfung**: funktioniert jetzt auch im Container (LXC, Docker), und kein „dmesg“-Fehler mehr im Log http.error.
- Verbesserte Eve-Diagramme.
- Refactoring und Vereinfachung des Codes.
- Update der Bibliothek express.
- Update des Homebridge-Pakets (2.0.22).
- **Aufgeteilte Geräte** (Mehrfachsteckdosen, -leuchten, -relais…): Name „Gerät - Befehl“ (statt „/“, in HomeKit nicht erlaubt) und Berücksichtigung des Pseudonyms.

> Aufgeteilte Geräte (Mehrfachsteckdosen, -leuchten, -relais) ändern ihren Namen („Gerät - Befehl“ statt „Gerät / Befehl“). Sie kehren daher in den Standardraum von „Home“ zurück: Ordnen Sie sie wieder ein und prüfen Sie die Automationen, die sie verwenden.

22-10-2026
----------
- NodeJS auf 24.22.1 aktualisiert

28-09-2026
----------
- Neuer generischer Typ „DOORBELL_STATE“ „Türklingel Status (Homebridge)“ für einen binären Info-Befehl. Wechselt diese Info auf 1 (bei Bedarf müssen Sie sie in Jeedom selbst wieder auf 0 setzen), löst sie in HomeKit ein Klingelereignis aus => in der App „Home“ zu konfigurieren. Sie können die HomePods im Haus klingeln lassen und erhalten eine Mitteilung wie „Jemand hat geklingelt“ in dem Raum, in dem sich das Gerät befindet (es erscheint in „Home“ als „Nicht unterstützt“, das ist normal). Das behebt die Verzögerung beim Start von Tönen seit AirPlay 2 für das Plugin homePTalk, wenn Sie es als Türklingel verwenden!
- Korrektur, wenn der generische Typ Energie gesetzt ist, aber nicht Verbrauch
- Korrektur der Toleranz bei den generischen Typen Rollläden/invertierte Rollläden und motorisierte Fenster auf 1 %
- Korrektur eines vergessenen currentValue beim generischen Typ „Motorisierte Fenster“ und eines Echtzeitzustands bei den Rollläden
- Korrektur der Einheiten beim generischen Typ Sichtweite
- Korrektur: HTTPS wird nur noch für das Plugin homebridge-jeedom deaktiviert, nicht mehr für die anderen Plugins für Homebridge
- Korrektur der unnötigen doppelten Zuweisung von Diensten, der Daemon startet schneller

27-09-2026
----------
- Korrektur beim Ausschluss aus dem Backup (etwa 80 MB kleineres Backup)

25-09-2026
----------
- Update des Homebridge-Pakets

16-09-2026
----------
- Korrektur des videoProcessor, falls Sie einen konfiguriert hatten

11-09-2026
--------
- **Erfordert Jeedom 4.6 und Debian 12**
- Umstieg auf Homebridge 2.4.0 (feste Version) im APT-Modus
- Umstieg auf den Dienst-Modus (hb-service)
- Umstieg auf Homebridge-Config-UI-X 5.28.0 (latest)
- Verwendung eines eigenen NodeJS und NPM, getrennt von dem von Jeedom: NodeJS 24
- Bei "Neu installieren" oder "Reparieren & Neuinstallation" wird das NodeJS des Core nicht mehr neu installiert
- homebridge-camera-ffmpeg v4 wird automatisch installiert, wenn keine Kamera vorhanden ist; haben Sie Kameras, wird eine Migration angeboten (für Homebridge 2 nötig).
- Eine alte Migration von homebridge-camera-ffmpeg entfernt, die manchmal noch erscheinen konnte...
- Umstieg auf den Advertiser AVAHI statt Bonjour-HAP.
- Bessere Verwaltung von Plugins mit Scope @repo/homebridge-beispiel (aber noch nicht über "Plugins für Homebridge verwalten" installier-/deinstallierbar, nur über Config-ui-x)
- Prüfung vor dem Start des Daemons, ob homebridge-jeedom vorhanden ist, damit andernfalls nicht alle Geräte in den Standardraum zurückgesetzt werden.
- Update der Bibliotheken clipboard.js und zur Erzeugung des QR-Codes.
- Die homebridge-Binärdateien und Plugins sind nicht mehr im Jeedom-Backup (die Konfigurationen bleiben enthalten)

> Hatten Sie zusätzliche Plugins in homebridge, bleiben ihre Konfigurationen bei der Migration erhalten, **ABER** wenn sie sich nicht als kompatibel mit Homebridge 2 ausweisen, müssen Sie sie selbst neu installieren (über Config-UI-X oder "Plugins für homebridge verwalten"); sie landen dann möglicherweise im Standardraum oder funktionieren nicht... Weisen sie sich als kompatibel mit Homebridge 2 aus, migriert das Plugin sie für Sie.

> ES WIRD NOCH NICHT EMPFOHLEN, MATTER IN CONFIG-UI-X ZU AKTIVIEREN!!! (Sie hätten vorerst nur die Bridge in Matter, ohne Jeedom-Zubehör...)

21-08-2026
----------
> Dies ist die letzte Version, die mit Debian 11 (ab 30-08-2026 ohne Support) und Jeedom < 4.6 kompatibel ist
- Neue Spalten "Typ des Befehls", "Min./Max. des Befehls" und "Beispielwert" neben der Zuordnung der generischen Typen, um den Wert des Info-Befehls besser einzuschätzen und den passenden generischen Typ leichter zu finden.
- nodejs auf 22 und homebridge auf 1.11.2 angehoben

31-10-2025
----------
- Homebridge-Update 1.11.1
- Nach einer Reparatur enthält der neue Name kein "_" mehr, da davon in den neuesten iOS-Versionen abgeraten wird
- Bereinigung der Logs: Einträge zur Oberfläche config-ui-x im sehr ausführlichen Modus entfernt
- Verschiedene Vorbereitungen für Homebridge v2

15-07-2025
----------
- homebridge-config-ui-x auf Version 4.80.0 festgelegt, da Version 5.0.0 ohne klare Fehlermeldung zu versagen scheint

07-04-2025 (nur Abhängigkeiten)
----------
- Korrektur eines Problems mit ExpressJS 5. (Breaking change, changing "query parser" to "extended")
- Korrektur eines Absturzes, wenn eine Farbe keine Zeichenkette ist (falscher generischer Typ)

24-03-2025
----------
- Analyse von gpu_mem in /boot/config.txt für RPi 4+ entfernt
- Korrektur zur Vorbereitung auf Homebridge V2

26-02-2025
----------
- Warnung entfernt, ob jsonRPC in Jeedom aktiviert ist, da dieser Schlüssel nicht mehr existiert (keine Auswirkung auf den Rest des Plugins)

21-02-2025
----------
- Homebridge 1.9.0
- Homebridge-camera-ffmpeg in v4, WENN Sie das Fenster akzeptiert haben, das sich in der Konfiguration von homebridge öffnet (und damit das Nötige im JSON und in „Home“ erledigt haben) (Änderung der Installationsquelle)
- Bessere Übersetzungen

27-01-2025
----------
- Dringende neue Version. Homebridge-camera-ffmpeg hat heute Nacht eine Version 4 veröffentlicht, die Kameras in den Modus "unbridged" zwingt (d. h. Kameras müssen einzeln von Hand in „Home“ hinzugefügt werden).
- Diese Version behält die Version 3.1.4 von Homebridge-camera-ffmpeg bei, bis Sie das Fenster akzeptieren, das sich in der Konfiguration von homebridge öffnet (und damit das Nötige im JSON und in „Home“ erledigt haben)

22-11-2024 - Nur Abhängigkeiten
----------
- Korrektur des generischen Typs "Wasserleck", damit er wie "Überschwemmung" funktioniert

06-11-2024
----------
- Homebridge 1.8.5: keine nennenswerte Änderung

25-09-2024
----------
- OMX entfernt, da veraltet, es gibt nur noch V4L (auf RPi)
- Korrektur eines Fehlers, der die Aktualisierung der Liste installierter Plugins für homebridge verhinderte, wenn ein npm-Update aussteht

24-09-2024
--------
- Mehr Informationen über das System bei Verwendung des Symbols "Community"
- Wird kein geeigneter Benutzer für homebridge gefunden, wird einer erstellt
- Update der Übersetzungen
- Andere Plugins, die dieselben generischen Typen verwenden könnten, stehen jetzt im Plugin in Klammern (z. B. Jeemate, FreeboxOS usw.)
- Installation von ffmpeg-for-homebridge getrennt von homebridge-camera-ffmpeg (sonst installiert es seltsamerweise seine spezielle ffmpeg-Version nicht?!)
- ffmpeg-for-homebridge wird zwingend als videoProcessor von homebridge-camera-ffmpeg verwendet

12-09-2024
-------------
- Umstellung auf NodeJS 20

10/11-09-2024
----------
- Update, um Updates in Debian > 12.0 zu ermöglichen

29-08-2024
----------
- Korrektur eines Absturzes mit dem Plugin Weather (Météo)
- Jeedom 4.4 erforderlich
- Debian 11 erforderlich

27-08-2024
----------
- Man kann auf Support verzichten, indem man "AucunSupport" in das versteckte magische Feld unten in der Plugin-Konfiguration einträgt (erlaubt es, die Abhängigkeiten unter Debian 10 neu zu starten)
- **ABER ACHTUNG: AB ENDE SEPTEMBER WECHSELT JEEDOM AUF NODEJS 20, DAS UNTER DEBIAN 10 NICHT FUNKTIONIERT. SIE WERDEN ALSO TROTZDEM BLOCKIERT SEIN: MIGRIEREN SIE!**

12-08-2024
-------
- Korrektur beim Level Warning für die farbige Anzeige in Jeedom 4.4
- Angleichung der Log-Level für das Erstellungsprotokoll (homebridge_start)
- Hat eine Leuchte keine ON/OFF-Aktion, sondern nur einen Dimmer, setzt ON/OFF in HomeKit die Helligkeit nun auf 0 oder Maximum.
- Korrekturen für die Kompatibilität mit HAP-NodeJS v1 und Homebridge v2
- Homebridge-Update 1.8.4
- Übersetzungen und Aktualisierung der Übersetzungen ins Englische, Deutsche, Spanische, Italienische und Portugiesische

04-07-2024
----------
- Korrektur bei leerem Raum mit nur einem Alarm unter Debian 12 PHP 8
  
03-07-2024
----------
- Homebridge 1.8.3
- Keine weitere Änderung, nur ein Update, um im Market anzugeben, dass Debian 10 Buster nicht mehr unterstützt wird.

12-06-2024
----------
- Zeigt eine Warnung, wenn Sie noch Debian 10 Buster verwenden: Ab dem 1. Juli 2024 wird Ihr System nicht mehr unterstützt. Sie können dann für dieses Plugin keinen Support mehr erhalten. Aktualisieren Sie auf Debian 11.
- Neue Warnung in DebugInfo bei Speicherproblemen Ihres Systems.
- Neue Warnung in der Plugin-Konfiguration bei Speicherproblemen Ihres Systems.

28-05-2024
----------
- Nach dem 30. Juni 2024 (Ende des Supports für buster) wird die Installation der Abhängigkeiten unter buster nicht mehr erzwungen. So läuft der Daemon weiter wie bisher, auch wenn Bibliotheken aktualisiert werden. Ab diesem Datum wird buster vom Plugin nicht mehr unterstützt, sollte dank dieser Änderung aber weiter funktionieren. Außer bei Neuinstallationen unter buster, was aber nicht vorkommen sollte.
- Korrektur beim Senden der Informationen an die Community per Klick auf das Symbol: Die Debug-Informationen stehen jetzt zwischen ''', damit sie als Code angezeigt werden.

20-05-2024
----------
- Homebridge 1.8.2
- Bessere Umrechnung der Werte bei Rollläden 0-99 und 0-255.
- Besseres Stoppen des Daemons.

14-04-2024
----------
- Bessere Verwaltung der NodeJS- und NPM-Version und der Überwachung der Abhängigkeiten für diese Versionen.
- Update von NPM bei Bedarf.
- Korrektur eines Log-Fehlers im Restore-Befehl des Plugins.
- Andere Website zur Erzeugung des QR-Codes, Google hat seinen Dienst eingestellt.

11-03-2024
----------
- Schaltfläche zur Neuinstallation in der Plugin-Konfiguration: bessere Deinstallation vor der Neuinstallation.
- Warnung zur Inkompatibilität mit Debian Stretch (9) bei der Installation. Aufforderung zum Update (es wird Zeit!).

18-02-2024
----------
- Änderung der Parameter der Abhängigkeiten.
- Korrektur beim Stoppen des Daemons, das eventuell nicht wartete, bis er gestoppt war

15-02-2024
----------
- Änderung beim Aufruf des Skripts der Abhängigkeiten: Die Argumente sind jetzt benannt statt von ihrer Reihenfolge abhängig. Für die meisten Benutzer ändert sich nichts.

14-02-2024
-------
- Refactoring des Codes und verschiedene Optimierungen.
- Verwendung von axios statt des veralteten request.
- Homebridge 1.7.0 (keine Änderung).
- Unterstützung des Plugins Boiler.
- Einfärbung entfernt, Core 4.4 übernimmt das.
- Korrektur von Aktionswerten mit Komma, die nicht mehr durchkamen (Thermostat usw.).
- Verbesserte Logs im Fehlerfall.
- Beim Ändern des Log-Levels in der Plugin-Konfiguration ist kein Neustart des Daemons mehr nötig, die Information wird direkt an ihn gesendet.
- 5 Minuten nach dem Jeedom-Cron Daily wird geprüft, ob er den Schlüssel des Administrators neu erzeugt hat; wenn ja, wird der Daemon neu gestartet, um "Vous n'êtes pas autorisé à effectuer cette action" (Sie sind zu dieser Aktion nicht berechtigt) zu vermeiden.
- In diesem Zusammenhang geänderte Auswahl des Administrators für die Aufrufe an den Core:
	- Gibt es einen Administrator mit aktiviertem Kästchen "Schlüssel nicht neu erzeugen", wird dieser verwendet. (Eben um diese Neustarts des Daemons alle 3 Monate zu vermeiden).
	- Gibt es einen lokalen Administrator, wird dieser verwendet.
	- Andernfalls wird ein Administrator verwendet, bei dem nur die API aktiviert ist (wie bisher).
	- Gibt es keinen Administrator, steht eine klare Meldung im Log.
- Der Daemon lauscht auf einem zufälligen Port, außer unter Docker (8582) **zu öffnen, wenn Ihr Docker außerhalb von Jeedom läuft**!
- Einführung einer Warteschlange für die Aktionen an Jeedom: Sie werden einzeln, nacheinander und chronologisch gesendet. So wird Jeedom nicht überlastet, wenn man z. B. "Hey Siri, schalte alle Lichter aus" sagt oder eine große Szene startet.
- Verbesserte Verwaltung von Rollläden und motorisierten Fenstern.
- Community-Symbol für Jeedom 4.4.
- Bessere Überwachung des homebridge-Prozesses.
- Besseres Stoppen des homebridge-Prozesses.
- Bessere Verwaltung der Schnittstellen bei der Wiederherstellung von Jeedom auf einem anderen System.
- Bessere Überwachung der Abhängigkeiten mit mehr geprüften Parametern, um festzustellen, ob sie OK sind.
- Mehr Informationen auf der Jeedom-Seite Gesundheit.
- Verbesserte Erzeugung der Befehle und eqLogic für das Plugin: schnellerer Start des Daemons.
- Abhängigkeiten auf IPv4 festgelegt

>Bekanntes Problem: Die generischen Typen "Programmierbarer Schalter (mehrere Werte)" und "Programmierbarer Schalter, binär" machen weiterhin Probleme.

05-01-2024
----------
- Mindestens NodeJS 18.15 vorgeschrieben im Hinblick auf Homebridge 1.7.0 (sonst Neustart der Abhängigkeiten)
- mqtt aus den Abhängigkeiten entfernt, nicht nötig und durch eine andere Abhängigkeit geladen.

31-10-2023
----------
- Nur Abhängigkeiten: Änderung, damit es keinen Fehler gibt, wenn das Plugin nicht auf jeedom läuft.

30-09-2023
--------
- NodeJS 18

23-08-2023
----------
- Rückkehr bei den binären Invertierungen, da nicht klar ist, welche Werte angezeigt werden sollen (das Core-Widget Presence scheint gegenüber dem Core-Widget Default invertiert)

22-08-2023
--------
- Migration sendToApp -> sendToHomebridge entfernt (alte, nicht mehr nötige Migration)
- Die binäre Invertierung wird bei *Anwesenheit Belegung (Homebridge)* und *Präsenz* berücksichtigt (schien vorher nicht nötig, aber manche mit IPX brauchen es...)

17-07-2023
----------
- Homebridge 1.6.1 für alle (nicht nur für die, die die Abhängigkeiten neu starten)

05-05-2023 - Nur Abhängigkeiten
----------
- Homebridge 1.6.1 (keine Änderung (Update für die, die homebridge ohne jeedom nutzen + für Plugin-Entwickler (nicht betroffen)))
- Besserer Vergleich der Alarmmodi (in Kleinbuchstaben)
- Umbenennung mehrerer Bewegungsmelder in einem Gerät: Es wird der Name des Befehls in Jeedom verwendet (um z. B. den Aqara FP2 besser weiterzugeben)

21-04-2023
----------

- Besserer Vergleich der Konfigurationsdateien, um zu erkennen, ob eine Änderung von config-ui-x oder jeedom stammt (manche Systeme fügen am Dateiende ein Sonderzeichen ein und behandeln / anders)

03-04-2023
----------

- Kleine Korrektur für Ajax-Fehler in Jeedom 4.4

24-02-2023
------

- **Große Neuerung**: Plattformen und Zubehör lassen sich direkt über config-ui-x ändern, ohne sie wie bisher empfohlen danach in die zusätzlichen Plattformen und das zusätzliche Zubehör zu kopieren! ACHTUNG: Die Bridge und die Plattformen homebridge-jeedom oder homebridge-config-ui-x können nicht geändert werden!!! nur die zusätzlichen (Plattformen und Zubehör).
- Neues Log homebridge_start mit dem Anfang des Logs homebridge_daemon (Erstellung der Geräte), auch wenn jeedom den Anfang des Logs gelöscht hat.
- Korrektur einer Fehlermeldung in den Logs ohne Auswirkung (bei Namen von Modi usw.).
- Anzahl der für "An Homebridge senden" aktivierten Geräte und Szenarien pro Raum direkt in der Raumliste.
- Die Oberfläche config-ui-x hat jetzt dieselbe Sprache wie der Browser, nicht mehr zwangsweise Französisch.
- Änderung am Kameraimport aus dem Plugin Surveillance Station (Synology), da das Plugin geändert wurde

01-01-2023
----------------

- Unterstützung des generischen Typs "Info/Lichthelligkeit" und Update der Dokumentation + Beispiele für Leuchten
- Korrektur eines Fehlers ohne Error-Stack
- Unterstützung von Garagentoren aus hkControl
- Zeitlimit für die Installation der Abhängigkeiten auf 60 min erhöht
- Plugin Diagral_eOne: im Einvernehmen mit @mguyard die Konfiguration der Modi entfernt, da sein Plugin das bereits erledigt und keine Änderung nötig ist
- Korrektur der Aktivierung programmierbarer Schalter in der Plugin-Oberfläche.
- Korrektur für iOS 16+: Bei mehreren Schaltern in einem Gerät (Plugin Mode, Auf/Ab/Stopp bei manchen Rollläden, Kameraaufnahme, mehrere Schalter im selben Gerät usw.) übernahmen sie seit iOS 16 den Namen des Geräts statt den des Zustandsbefehls, da Apple ein Verhalten geändert hatte. Ich verwende jetzt ConfiguredName, womit sich dieser Name direkt ändern lässt! Allerdings überschreibt es einen Namen, den Sie eventuell vergeben haben!
- Warnung zu den HomeKit-Steuerzentralen ausgeblendet, da diese nach dem Umstieg auf die neue HomeKit-Architektur in iOS 16.2 nicht mehr im Netzwerk bekannt gegeben werden
- Homebridge 1.6.0

**Bekannter Fehler**

- Der generische Typ "Info/Programmierbare Schalter (mehrere Werte)" -*nur wenn Sie mehrere Tasten verwenden!*- (wenn die Werte ; enthalten) macht seit iOS 16.2 offenbar Probleme. Ich suche eine Lösung.

24-08-2022
----------------

- Bei jedem Update wird die vorherige Version gespeichert, für Benutzer, die "seit dem letzten Update" sagen, ohne genau zu wissen, von welcher Version sie kommen (steht oben im Log der Abhängigkeiten)
- Bessere Überwachung des Daemons


03-08-2022
----------------

- Authentifizierung in homebridge-config-ui-x standardmäßig aktiviert (dort wurde das geändert und zur Pflicht gemacht)
- Automatische Konfiguration der Leuchten in zigbee2mqtt entfernt, im Hinblick auf eine kommende Änderung am Daemon
- Zigbee2mqtt: generischer Typ Temperatur bei device_temperature entfernt (ergibt keinen Sinn...)


27-07-2022
----------------

- Homebridge 1.5.0
- Nach der Wiederherstellung eines jeedom-Backups wird geprüft, ob sich die Liste der Netzwerkschnittstellen geändert hat (Wiederherstellung auf einem anderen System). Haben sich die Namen geändert, werden sie aus der Auswahl entfernt. Bleibt keine Schnittstelle übrig, wird die Auswahl zurückgesetzt.
- Neue Schaltfläche zur Neuinstallation, um nur Homebridge und NodeJS neu zu installieren (ohne Reparatur, Bestehendes bleibt also erhalten).
- Plugin "conso" ausgeschlossen, da seine Geräte mehr als 100 Befehle haben und homebridge das nicht mag.
- Kompatibilität mit v4l2m2m in DebugInfo hinzugefügt (Videocodec für Raspberry als Ersatz für omx)
- Überarbeitete Hinweistexte bei Reparatur, Reparatur & Neuinstallation und Neuinstallation. Bessere Verwaltung der Ladeanzeige während der Reparatur und Aktualisierung des neuen homebridge-Namens.
- Löschen der Konfigurationen des Plugins, wenn es aus jeedom entfernt wird
- Neue Schaltfläche neben dem Gerätenamen zum Exportieren der DebugInfo eines einzelnen Geräts, wenn das Log-Level Debug oder Info ist
- Besseres daemon_stop
- Die Installation der Abhängigkeiten bricht bei bestimmten Fehlern ab, ohne den Rest auszuführen (so sieht man den Fehler schneller, statt nutzlos weiterzumachen)

01-06-2022
--------------------

- Ignoriert die Geräte des Plugins mobile, die Probleme machen können
- Rechtschreibkorrekturen
- homebridge 1.4.1
- Auf Raspberry Pi Unterstützung des Codecs h264_v4l2m2m, der bessere Leistung verspricht; vor allem aber ist omx veraltet (und nicht 64-Bit-kompatibel). (Die Kamera muss neu importiert oder der vcodec in der Plattform geändert werden.)
- Mehr Details während der Installation der Abhängigkeiten zwischen 70 und 80 %
- Korrektur bei Thermostaten mit negativer Temperatur
- Verwendet NodeJS 16

14-04-2022
-------------------------------

**Neue Funktionen:**

- Vollständige Übersetzung auf ES (gracias @Bull)
- Migration der Custom-Befehle direkt in die Gerätekonfiguration (große Änderung!!)
- Migration der generischen homebridge-Typen direkt in den Typ des Befehls (besser für jeedom >4.2.5; bei anderen kann der generische Typ im Befehlsfenster des Core leer erscheinen)
- Im Test: Nutzt jeedom im lokalen Netzwerk https (vorher: nicht unterstützt, jetzt: weiterhin nicht empfohlen), ignoriert der Daemon eventuelle Zertifikatsprobleme (und zeigt eine Warnung an)
- Unterstützung von "Wetter Regen (homebridge)", "Wetter Schnee (homebridge)" und "Wetter Mindesttemperatur" nur in Eve!
- Neuer generischer Typ "Luftqualität (anpassbarer Index)(homebridge)" zur Festlegung der Stufen der Luftqualität. MUSS die Einheit µg/m3 oder ppb verwenden.
- Die Einstellungen für Alarme, Thermostate, Luftqualität (anpassbarer Index), programmierbare Tasten und Garagen/Tore erscheinen jetzt dynamisch bei der Wahl des generischen Typs! Das Fenster muss nicht mehr neu geladen werden!
- Im Debug-Modus: Deaktivierte Geräte erscheinen in der Raumkonfiguration rot durchgestrichen (mit dem Hinweis, dass sie nicht an homebridge gesendet werden)
- Deaktivierte Räume werden rot angezeigt
- Anzeige des Links zur Gerätekonfiguration (in einem neuen Fenster)
- Raumname vor dem Gerät entfernt (doppelt) und Geräte in den Räumen nach Namen sortiert
- Anzeige der Räume wie in 4.2 mit Farben und Tabellenmodus
- Vereinfachung des Codes

>**Achtung:** Standardmäßig wird ein neuer Raum nicht mehr direkt an Homebridge gesendet, er muss aktiviert werden (Ihre bisherige Auswahl bleibt normalerweise erhalten)

**Korrekturen:**

- Die Docker-Schnittstelle erscheint nicht mehr in der Auswahl der Schnittstellen, auf denen homebridge sendet/lauscht.
- Korrektur für die Zigbee2MQTT-Lampen des Plugins ZigbeeLinker. (generische Typen "Info/Lumière Etat (Binaire)" auf dem Befehl Etat und "Lumière Etat" auf dem Befehl Luminosité (Wert))
- Korrektur: Bei einer Reparatur auf einem System ohne Namen wird die Bridge trotzdem Jeedom_... genannt
- Verwaltung und Korrekturen der generischen Typen für das Plugin MeteoFull.
- Kosmetische Änderungen und Ausrichtung.

11-04-2022
----------
- Es hat sich absolut nichts geändert, ich habe nur versehentlich noch einmal auf "im Market veröffentlichen" geklickt...

20-03-2022
----------
- Korrektur der Migration von Räumen, die nie als automatisch zu homebridge hinzugefügt gespeichert wurden. (für die, die noch nicht migriert hatten; alle anderen müssen ihre Räume erneut aktivieren)

28-02-2022
----------
- Korrektur für Jeedom 4.2.13 (Aktivierung der API erzwingen)

16-02-2022
----------
- Jeedom-Version MINDESTENS 4.0!!! Das Plugin erhält auf einer V3 keine Updates mehr und wird nicht mehr unterstützt!

**Neue Funktionen:**

- Adaptive Beleuchtung (bei Lampen mit Farbtemperatur): vorerst im Test (Beta-Funktion, um zu prüfen, ob alle Fälle abgedeckt sind, gebt mir Rückmeldungen!), integrierter Test, ob die Lampe die richtigen Befehle hat, zwei Fälle:
	- entweder geht die Lampe an, wenn die Farbtemperatur geändert wird: Dann muss die adaptive Beleuchtung bei jedem Ausschalten entfernt werden, sonst geht sie von selbst wieder an!
	- oder die Lampe geht beim Ändern der Farbtemperatur nicht an: die ideale Situation! Die adaptive Beleuchtung kann dauerhaft aktiv bleiben!
- Integrierter Test, um zu sehen, welcher Fall auf die Lampe zutrifft! Dieser Test ändert die Farbtemperatur und prüft dann, ob die Lampe angegangen ist.
- Die Liste der HomeKit-Steuerzentralen wird zwischengespeichert, da für die adaptive Beleuchtung **mindestens eine** nötig ist.
- "Raum aktivieren" ist jetzt unabhängig von der mobilen App: Ein in homebridge aktivierter Raum gilt nur für homebridge!
- Der generische Typ "Action/Sperrtaste Schließen" ist bei Schlössern nicht mehr erforderlich (z. B. bei Türöffnern)
- Man kann jetzt mehrere normale Typen "Schalter" in einem Gerät verwenden! (der Verweis auf den Zustand in den Befehlen ist Pflicht, siehe Dokumentation, Fehlerbehebung > Wichtig)
- Die für ein Garagentor/Tor festgelegten Zustände können jetzt eine Zeichenkette sein.
- Hat ein Garagen-/Torzustand einen Wert, der nicht zu den konfigurierbaren Werten gehört, ist der Zustand "Beim Öffnen gestoppt". (Für Garagen mit Öffnung in Prozent)
- Homebridge 1.4.0
- Zurück auf "latest" bei homebridge-gsh statt 2.2.0 (das war schon die letzte Version, aber so erhält man auch die nächste neue)
- Übersetzungen hinzugefügt: en_US (100 % übersetzt), pt_PT (100 % übersetzt, danke @BLRPERES!), es_ES (56 % übersetzt) und de_DE (40 % übersetzt)

**Korrekturen:**

- Bessere Verwaltung bei einem Alarm ohne Modi.
- Korrektur für das Wetter-Plugin, im offiziellen Plugin gab es doppelte generische Typen.
- Korrektur des Zustands von Thermostaten bei Verwendung von es_ES, pt_PT oder de_DE
- Kosmetische Korrektur bei der Anzeige der installierten Plugins für homebridge in 4.2
- Kosmetische Korrektur bei der Anzeige der JSON-Warnungen für zusätzliche Plattformen und zusätzliches Zubehör in 4.2
- Korrektur einer Warnung im Daemon-Log, wenn alle Logs angezeigt wurden
- Korrektur der Eve-Diagramme, wenn die Seriennummer des Geräts ein "/" enthielt (z. B. jMQTT oder zigbee2mqtt): Die Diagramme wurden nicht angezeigt (in diesem Fall abwählen/Daemon neu starten/wieder anwählen und Daemon neu starten)
- Korrektur für die Alarm-Plugins (offiziell + verisure + diagralOne) beim Wechsel von Deaktiviert zu einem anderen als dem zuvor gewählten Modus.


10-02-2022
----------

- Die Plugin-Version für Jeedom V3 ist auf dem Stable vom 17-12-2021 eingefroren. Für V3 gibt es keine Plugin-Updates mehr. Ende des Supports für V3. Wenn Sie dieses Update erhalten haben, nutzen Sie noch V3: Aktualisieren Sie so schnell wie möglich mindestens auf V4!

17-12-2021
----------

- Hat ein Rollladen keinen Zustand, sondern nur die Tasten Auf und/oder Ab und/oder Stopp, werden für diese Tasten Schalter erstellt.
- Korrektur der Bilder in 4.2 + Kopieren und Einfügen in debugInfo
- GenType-Kompatibilität mit 4.2
- Der generische Typ "Wasserleck" wird wie "Überschwemmung" behandelt (ein Duplikat, aber gut...)
- Modus 0 hinzugefügt, wenn für den Alarm kein Modus gefunden wurde („Home“ verhält sich bei ungewöhnlicher Verwendung der generischen Alarmtypen besser)
- Kein Wert für den Alarm, wenn ALARM_ENABLE_STATE = 1 („Home“ verhält sich bei ungewöhnlicher Verwendung der generischen Alarmtypen besser)
- Der Rollladen-Zustand kann jetzt binär sein (der Schließzustand ebenfalls), und invertBinary wird dabei auch unterstützt.

08-12-2021
----------
- Homebridge 1.3.8
- Homebridge-gsh 2.2.0
- --allow-releaseinfo-change bei apt update hinzugefügt, um Fehler bei einem Release-Wechsel von debian zu vermeiden

16-09-2021
----------
- Homebridge-gsh 2.1.0

18-08-2021
----------
- Kompatibilität mit Debian 11 (Verwendung von node statt nodejs)

17-08-2021
----------
- Homebridge 1.3.4 (mit 'bonjour-hap' statt 'ciao', solange 'ciao' nicht ausgereift ist)
- Unterstützung eines neuen homebridge-eigenen generischen Typs "Info/Rollladen Status Geschlossen (homebridge)" für Rollläden mit Schließgrad (100 % = geschlossen / 0 % = offen) statt Öffnungsgrad
- QR-Code wird schneller angezeigt (Cache)
- Vereinfachung des Codes bei jeedom >3.2.1 (immer der Fall, da das Plugin 3.3.24 verlangt)
- Verwaltung mehrerer Netzwerkschnittstellen: Gibt es mehrere (außer tun), kann in der Plugin-Konfiguration die Schnittstelle gewählt werden, auf der homebridge sein mDNS veröffentlicht (Achtung vor Schleifen!!! nur verwenden, wenn das System zwei Netzwerke verbindet!!!)
- Kleiner Anzeigefehler bei Thermostaten in der Konfiguration der Modi behoben
- Bessere Anzeige bei falschem PIN-Code im Plugin
- Wartezeit bei der Prüfung von github von 3 auf 7 Sekunden erhöht

16-03-2021
----------
- Korrektur bei leerem accessories

20-02-2021
----------
- Korrektur der JSON-Prüfung bei leeren Plattformen und leerem Zubehör
- Rechtschreibprüfung in den Textfeldern für Plattformen und Zubehör deaktiviert
- Geänderte Installationsart des Plugins homebridge-jeedom für die Kompatibilität mit npm 7
- homebridge auf 1.1.7 festgelegt, bis 1.3.x in der Beta getestet ist

08-02-2021
-----------
- Korrektur: In Safari lässt sich ein (homebridge)-Typ wieder auf Kein generischer Typ zurückstellen.
- JSON-Prüfung in den zusätzlichen Plattformen und im zusätzlichen Zubehör (Pflicht zum Speichern).
- Hinweis in config.json, damit Benutzer die Datei nicht direkt ändern und ihre Änderungen überschrieben werden.
- "heartbeat" in der Plugin-Konfiguration ausgeblendet, da ohne eqLogic sinnlos.
- Korrektur: Ein Thermostat mit nur einem Sollwert (Info+Aktion) bleibt aktiviert

20-01-2021
-------------
- homebridge-Update 1.1.7
- Neue generische Typen für die Neigung der Rollläden, entweder horizontal oder vertikal. (ein Zustand und eine Aktion)
	- Rollladen Status Horizontale Neigung (Homebridge)
	- Rollladen Slider Horizontale Neigung (Homebridge)
	- Rollladen Status Vertikale Neigung (Homebridge)
	- Rollladen Slider Vertikale Neigung (Homebridge)
- "scheduledBackupDisable" in config-ui-x: jeedom kümmert sich um das Backup, nicht nötig.
- Bessere Korrektur der Probleme mit dem NodeJS-Prefix.
- Korrektur eines Problems mit der Reihenfolge der Befehle bei automatischen Rollläden und Fenstern.
- HomePod mini zur Liste der erkannten HomeKit-Steuerzentralen hinzugefügt.
- Korrektur einer Fehlermeldung, wenn google bei der Erstellung des QR-Codes nicht antwortet.
- Homebridge erhält keine jeedom-Ereignisse mehr von Befehlen, deren Geräte nicht an homebridge gesendet werden.
- Besserer Hinweis zum Nutzen des Kamerageräts in seinem Raum. Das JSON wird dort nicht mehr angezeigt (Import verwenden).
- Verbesserte DebugInfo für den Cache.
- Korrektur, wenn der Gesamtverbrauch (Strom) in Wh ist -> Umrechnung in kWh, und wenn die Leistung in kW ist -> Umrechnung in W
- Korrektur der Leuchtenfarbe, sollte viel genauer sein (und nicht mehr rot, wenn sie weiß war)
- Verwaltung der Authentifizierung von Config-UI-X: Nach der Aktivierung in der homebridge-Konfiguration können Sie sie in Config-UI-X > drei Punkte oben rechts > Benutzerverwaltung ändern. Ihr Cookie kann noch gültig sein; melden Sie sich zur Prüfung von Config-UI-X ab (Drei-Punkte-Menü).
- (?) in der Konfiguration zusätzlich zum Tooltip hinzugefügt, mit mehr Informationen zu einigen Funktionen.
- Besseres, schonenderes Stoppen des Daemons, damit homebridge auf langsamen Systemen Zeit hat, seinen Cache zu schreiben.

18-01-2021
----------
- Fehlermeldung im Log "homebridge", wenn Sie eine zusätzliche Plattform mit ungültigem JSON hinzufügen.
- Die Plattform wird trotz des JSON-Fehlers hinzugefügt -> Absturz des Daemons, aber wenigstens mit Fehlermeldung.
- Prüfung für dependances_info, ob NodeJS installiert ist.

07-01-2021
----------
- Neues Bild im Market
- Symbol ohne Namen des Plugins (neue Vorgabe)

23-12-2020
----------
- Korrektur der Beschreibung (mehrsprachig) und der Screenshots im Market

23&24-11-2020
-------------
- Korrektur des npm-Prefix nur, wenn npm auf dem Rechner vorhanden ist

16&17-11-2020
----------
- Update der Dokumentation zu verschiedenen Punkten
- Rechtschreibkorrekturen.
- Installation von nodejs 12.19.0 auf arm6l (Mini+, raspberry 1, 2 oder 0) aktualisiert. Nicht unterstützt, aber best effort.
- Korrektur bei Prefix-Problemen auf Ihrer Installation (durch ein anderes Plugin oder einen manuellen Eingriff)
- Log bei leerem Befehl als Fehler (Fehler beim Klick auf Testen am Befehl eines anderen Plugins) im Log "homebridge"
- Installation unter i386 32-Bit buster gesperrt.

06&07-11-2020
-------------
- Automatische Zusammenführung mehrerer camera-ffmpeg-Plattformen zu einer einzigen Plattform mit mehreren Kameras.
- Neue Möglichkeit, Geräte standardmäßig nicht automatisch in homebridge einzubinden (siehe Plugin-Konfiguration).
- Import der Kameras aus dem Plugin camera per Schaltfläche (**wenn sie eine "Stream-URL" haben**; den Import danach in den zusätzlichen Plattformen prüfen! **Die serialNumber später nicht ändern, sonst entsteht beim nächsten Import ein Duplikat**).
- Import der Kameras aus dem Plugin Hikvision per Schaltfläche.
- Import der Kameras aus dem Plugin Synology Surveillance Station per Schaltfläche.
- Die Installation der Abhängigkeiten behebt bestimmte Linux-Fehler der Paketverwaltung automatisch.
- Eigene Schaltfläche in der Plugin-Konfiguration für die nativen Debug-Logs von homebridge und seinen Plugins. So ist das Log auch im Debug-Modus einfacher und besser lesbar, und kürzere Logs erleichtern den Support.
- Installation von homebridge-config-ui-x über die Abhängigkeiten + Schaltfläche zum Öffnen. (Plugins installieren/deinstallieren/aktualisieren + homebridge neu starten + prüfen, ob das Zubehör funktioniert (praktisch für alle, die homebridge-alexa oder homebridge-gsh nutzen und kein iDevice haben)!)

>**_ACHTUNG_: Änderungen an der Konfiguration in dieser Oberfläche werden (noch) nicht übernommen, sie dient vorerst nur zum Testen!**

- Möglichkeit entfernt, von **homebridge des Plugins mobile** zu **eigenständigem homebridge** zu migrieren (die Trennung liegt 3 Jahre zurück)
- Offizielles Ende des Supports für Debian 8 Jessie.
- Homebridge auf 1.1.6 und HAP-NodeJS auf 0.7.9 aktualisiert (die folgenden Versionen machen bei manchen Probleme...)
- homebridge-alexa auf die neueste Version aktualisiert
- homebridge-camera-ffmpeg auf die neueste Version aktualisiert (integriertes ffmpeg mit Audio über nativen Codec)
- Installation von homebridge-config-ui-x in der neuesten Version
- Installation von homebridge-gsh in der neuesten Version

>**_ACHTUNG_: Seit Version 2.0.0 von homebridge-camera-ffmpeg gehören die Kameras zur Jeedom-Bridge!!! Nach dem Neustart des Daemons bei diesem Update erscheinen Ihre Kameras in „Home“ doppelt. Löschen Sie die alte und behalten Sie die mit der Jeedom-Bridge verbundene. Zur Unterscheidung tippen Sie bei der Kamera auf das Zahnrad: Unter "Zu Favoriten hinzufügen" steht "Bridge >"**

![Exemple](https://raw.githubusercontent.com/NebzHB/jeedom_docs/master/plugins/homebridge/images/exemple.jpg){:width="300px"}
**Beispiel einer Kamera, die bei der Migration zu BEHALTEN ist!**

- Zur Unterstützung erscheint beim ersten Mal eine kleine Hilfe in der Plugin-Konfiguration, WENN der Daemon läuft, WENN Sie Kameras haben und WENN Sie sie noch nicht bestätigt haben.

![ProcedureMigrationCameras](../images/migrationCameras.png){:height="300px"}

>**_ACHTUNG_: Bei Problemen mit dem Stream nach der Migration ändern Sie den Namen der Kamera in den zusätzlichen Plattformen und starten den Daemon neu**



30-07-2020
----------
- Vorbereitung von jeedom auf das Upgrade (das heißt nicht, dass es am 1. August kommt ;) es gibt noch einiges zu debuggen)

11&12-05-2020
-------------
- Vorbereitung der Unterstützung des integrierten FFMPEG bei homebridge-camera-ffmpeg >= 0.1.17 (wenn nicht unter videoProcessor in der zusätzlichen Plattform angegeben)
- audio:true gegebenenfalls im Konfigurationsvorschlag der Kamera im Raum hinzugefügt.
- Änderung der Prioritäten der angepassten Konfiguration für Alarm und Thermostat (Vorkonfiguration in den Alarm-Plugins).
- Modi für verisure wieder angezeigt, damit Benutzer die Vorkonfiguration ändern können.
- **_ACHTUNG_: Nach dem 30-06-2020 ist das Plugin nicht mehr mit Debian Jessie (8) kompatibel. Das ist teilweise schon jetzt der Fall, aber bei denen, die lange nicht aktualisiert haben, konnte das Plugin noch funktionieren...**

> https://community.jeedom.com/t/homebridge-et-tous-mes-plugins-utilisant-nodejs-fin-de-support-de-debian-8-jessie-le-30-juin/26999

- **_ACHTUNG_: x86-Systeme mit 32 Bit werden von NodeJS12 seit einiger Zeit nicht mehr unterstützt; die Installation der Abhängigkeiten ist in diesem Fall also nicht mehr möglich, mit klarer Meldung.**

27&28-04-2020
-------------
- Umgehung eines Problems mit dem jeedom-Repo

19-04-2020
-------------
- Korrektur der Schätzung von Bildrate und Größe der Kameras im angezeigten JSON-Vorschlag
- Korrektur im angezeigten JSON-Vorschlag, wenn Kameras keine URL für Standbilder, sondern nur einen rtsp-Stream haben
- Korrektur der RPi-Erkennung, um OMX als Kamera-Codec im angezeigten JSON-Vorschlag anzubieten
- Voreinstellung der Alarm- und Thermostatmodi für Drittanbieter-Plugins (z. B. Verisure)
- Korrektur der Installation der Abhängigkeiten auf alten Systemen und auf smart

30-03-2020
-------------

- Korrektur des Branch in DebugInfo
- Korrektur der orangefarbenen Einträge in den Auswahllisten für motorisierte Fenster + CO
- Schriftart der Logs auf Monospace geändert
- Neues, klareres Log-System für die Abhängigkeiten: Man sieht sofort, ob es ein Problem gibt oder nicht


13-02-2020
-------------

- Verwendung der Filtermethode (über den Cache homebridge::event) für Core-Ereignisse (event::changes), um keine Ereignisse mehr von Befehlen ohne generischen Typ zu erhalten (weniger Verarbeitungslast und einfachere Logs, vor allem bei blea, unifi oder anderen Plugins mit vielen Aktualisierungen)
- Anzeige des Branch in den Abhängigkeiten
- Zeile mit Systeminformationen zu Beginn der Installation der Abhängigkeiten
- Korrektur von "Alles kopieren" in debugInfo

28-01-2020
-------------

- Klarere Logs im Daemon
- Architektur in DebugInfo
- Anzeige von Debug-Informationen zu Beginn der Installation der Abhängigkeiten
- Prüfung vor der Installation/Deinstallation eines Plugins für homebridge, ob npm vorhanden ist

17-01-2020
-------------

- Korrektur eines Fehlers bei leerem $eqLogicToSave
- Anzeige aller generischen Typen (auch Alarm, Kamera, Modus, Wetter usw.)
- Konfiguration der Alarmmodi auch ohne Alarm-Plugin angezeigt (nach dem Setzen von Action/Modusalarm und dem Speichern neu laden)
- Generischer Typ "Luftqualität (AQI-Index) (Homebridge)" jetzt unter Umwelt eingeordnet
- Homebridge-eigene generische Typen in V4 wieder orange eingefärbt (funktionierte in V3)

09-01-2020
-------------

- Korrektur des Fehlers 500 bei der Installation eines Plugins für homebridge
- Start des Daemons im Modus Insecure bei Konfiguration für google-smarthome (wie bei alexa)

02-01-2020
-------------

- Bessere Berechnung der Kameraauflösung (weniger 0) für das Kamera-JSON und "UNKNOWN PLEASE SEE CAM DOCUMENTATION", wenn die Information nicht ermittelbar ist.
- Installation von nodejs v12 auch auf i686 32 Bit. (am 03-01-2020 zurückgenommen)
- Korrektur wegen eines Core-Fehlers bei object_id = -1.
- Tag V4 in info.json für die Anzeige im Market hinzugefügt.
- Verbesserte Installation (package-lock.json entfernt und Rechte www-data:www-data für den Ordner node_modules wiederhergestellt).
- avahi wird beim Systemstart nur noch auf smart deaktiviert (wegen des Fehlers, dass es im Jahr 1970 startet), nicht mehr auf anderen Systemen.
- Zusätzliche Plattformen: Enthält ein Feld einer Plattform | in seinem Wert, funktioniert das nicht (wegen des Trennzeichens der Plattformen). Als Ausweg kann man [pipe] in das Feld schreiben. Dann funktioniert es! (für homebridge-nest).
- Korrektur für Leuchten mit Info/Lumière Etat (binaire) und Info/Lumière Etat im Sonderfall, dass Info/Lumière Etat (binaire) in der Reihenfolge der Befehle nach Info/Lumière Etat steht
- Korrektur für Taster (der Schalter springt nach dem Einschalten automatisch auf Aus zurück)
- Generische Typen Info/Generisches Ventil Dauer und Info/Generisches Ventil Verbleibende Zeit für Ventile in Eve hinzugefügt


30-12-2019
-------------

- Keine Änderung, Version zum Angleichen eines Zeilenumbruchs an die Beta


10-12-2019
-------------

- Umgehung wegen einer Änderung am Plugin mode

15-10-2019
-------------

- Updates für die Kompatibilität mit V4 (Design)

09-09-2019
-------------

- Mindestversion von jeedom: 3.3.24 (für die Kompatibilität mit V4)

06-09-2019
-------------

- Korrektur für i386 (i686) 32 Bit (installiert Version 8)

v1.4.9 (28&29-08-2019) (und die folgenden Tage...)
-------------

- Limit auf 149 Geräte geändert
- Erkennung der HomeKit-Steuerzentrale + Warnung, wenn keine vorhanden ist (Fernzugriff nicht möglich)
- Kompatibilität mit buster und nodejs12 (+ auf smart)


v1.4.8 (22&23-03-2019) + (29&30-03-2019)
-------------

- BugFix: Entfernen eines generischen Typs (homebridge)
- BugFix: --allow-unauthenticated für das unsignierte Paket auf repo.jeedom auf smart

v1.4.7 (28&29-01-2019)
-------------

- Generischer Typ CO (Kohlenmonoxid) hinzugefügt
- Bessere Entfernung des globalen homebridge-alexa, um Konflikte mit dem vorhandenen zu vermeiden
- Homebridge auf 0.4.46 aktualisiert


v1.4.6 (09&10-01-2019)
-------------

- Umzug der Dokumentation in eine zentrale Dokumentation
- Korrekturen in der Dokumentation

v1.4.5 (23&24-11-2018)
-------------

- Typ Luftfeuchtigkeit beim neuen Element des Plugins Thermostat entfernt (unnötig, da Link auf ein anderes Element)
- Korrektur eines Fehlers beim generischen Typ Info/Akkuladung
- CO2-Melder im Zubehör Luftqualität für CO2 hinzugefügt, löst bei >=1400ppm aus
- Erkennung von Raspberry und der Bedingungen für die Verwendung von h264_omx, wenn eine Kamera vorhanden ist
- Korrektur eines Fehlers beim generischen Typ Info/Generisch vom Typ Andere: wird jetzt in Eve angezeigt (für UPSAPC)
- Nuki-Korrektur: Türöffner nicht mehr zwingend als Schalter + Korrektur des Status
- Korrektur der CO2-Schwellenwerte passend zu Netatmo
- Unterstützung des generischen Typs Info/Geräusch (dB) + Bewertung des Geräuschpegels (nach den Netatmo-Schwellenwerten)
- Korrektur eines Fehlers bei der Installation der Abhängigkeiten auf alten Architekturen (arm6l)
- Homebridge auf 0.4.45 aktualisiert

v1.4.4 (18&19-10-2018)
-------------

- Neue Typen:
	- Sirene (als Alarm ohne Modus konfiguriert)
	- Motorisiertes Fenster
- Nicht konfigurierte Thermostat- oder Alarmmodi werden ausgeblendet.
- Bessere Jeelink-Integration für Alarm und Thermostat.
- Automatische Konfiguration des Nuki-Schlosses

v1.4.3 (05&06-09-2018)
-------------

- Neue Ventiltypen:
	- Wasserhahn
	- Bewässerung
	- Generisches Ventil (in „Home“ als Wasserhahn angezeigt, in Eve anders)
- Neuer Typ Ventilator (On/Off oder mit Drehzahlregelung in Prozent)
- Bessere Anzeige von Info/Generisch
- www-data zur Gruppe video hinzugefügt (Zugriff auf Hardwarebeschleunigung)
- videoProcessor der Kameras kann festgelegt werden (ffmpeg oder avconv)
- Kleine Oberfläche zur Verwaltung der auf dem System installierten npm-Module homebridge-* (außer Alexa und camera-ffmpeg, die bereits installiert sind)
- Update der Dokumentation + englische Übersetzungen (T+1) + spanische Übersetzungen (gracias a Bull!)
- Zubehör kann direkt in Jeedom umbenannt werden (Pseudonym)
- Kosmetische Änderungen in den Räumen des Plugins; das Kästchen "An Homebridge senden" steht jetzt vor dem Gerätenamen.

v1.4.2 (02&03-07-2018)
-------------

- Schnellere Installation der Abhängigkeiten.

- Update der Homebridge-Version, weniger Kompilierung, keine Sonderzeichen mehr am Anfang der Logs

- Korrektur der Docker-Erkennung mit den neuesten Cores (Docker -> docker)

- Vorbereitung der automatischen Kamerakonfiguration auf Basis des Plugins camera, Anzeige der Konfiguration.

- Vorbereitung der Listenverwaltung für Thermostate

- homebridge-alexa ist vorinstalliert, es muss nur noch die Konfiguration in den zusätzlichen Plattformen eingetragen werden.

- Integration des Plugins Mode: ein Schalter pro Modus (sie schließen sich gegenseitig aus). Ermöglicht: "Hey Siri, aktiviere den Urlaubsmodus". Beim Ausschalten eines aktiven Schalters wird die jeedom-Aktion "Mode Précédent" (vorheriger Modus) ausgeführt.

v1.4.1 (24&25-04-2018)
-------------

- Plugins Wetter, Darksky und METAR teilweise kompatibel (Temperatur und Luftfeuchtigkeit in „Home“) (mehr Informationen in Elgato Eve! (Druck, Windgeschwindigkeit und -richtung, UV-Index usw.))

- Kompatibilität von Smart unter Stretch

- Generischer Typ CO2 mit Luftqualitätsdiagramm in Eve

- Korrektur eines Fehlers, wenn Jeedom in einem numerischen Info-Befehl "" zurückgibt.

- Update für die Kompatibilität mit Jeedom Core 3.2.x

> Achtung: Dieses Update muss NACH dem Update auf Jeedom Core 3.2.x erfolgen, damit die vorhandenen Daten in das neue System der generischen Typen des Core migriert werden.

v1.4.0 (22&23-03-2018)
-------------

- Dokumentation im neuen Format + Update durch @BPhoque

- Besserer Code zur Erzeugung des QR-Codes (in php).

- Mehrere Bezeichnungen in der Plugin-Konfiguration geändert.

- Neuer homebridge-eigener Typ: "Belegung", etwas anders als "Bewegung" in „Home“ und Eve; klarer, um z. B. eine Anwesenheit (statt einer Bewegung) anzuzeigen.

- Neuer homebridge-eigener Typ: "Online", zeigt die Komponente in „Home“ als "Keine Antwort", wenn der Wert 0 ist.

- Neuer homebridge-eigener Typ: "Taster", eigentlich ein Schalter, der sich von selbst ausschaltet. Damit lässt sich jeder Aktionsbefehl vom Typ "Andere" zuordnen.

- Unterstützung des generischen Typs Aktion/Generisch nur für Aktionsbefehle vom Typ "Standard". (Wie ein Taster).

- Unterstützung der Kamerabefehle als Taster (Auf, Ab, Links, Rechts, Zoom vor, Zoom zurück, Preset) und der Aufnahme als Schalter.

- Bessere Verwaltung des Typs Lautsprecher (ohne Mute).

- Automatische Verwaltung des Schlosses TheKeys.

- Typen "Steckdose" und "Schalter" getrennt.

- Steckdosen in Jeedom sind jetzt echte Steckdosen in Homebridge.

- Jeedom-Szenarien werden in Homebridge als Schalter hinzugefügt (wenn in der Konfiguration ausgewählt).

- Komponente "Druck" für eine bessere Anzeige in Eve geändert.

- Programmierbare Schalter sind jetzt in HomeKit verfügbar.

    - Programmierbarer Schalter (mehrere Werte) (Homebridge):
        - Ein Schalter mit einem Info-Befehl, der je nach Art des Klicks verschiedene Werte enthält. ("click", "double_click", "long_click"

    - Programmierbarer Schalter, binär (Einfacher Klick) (Homebridge):
        - Ein Schalter, dessen Info-Befehl binär ist und einem einfachen Klick auf die Taste entspricht.
    - Programmierbarer Schalter, binär (Doppelklick) (Homebridge):
        - Ein Schalter, dessen Info-Befehl binär ist und einem Doppelklick auf die Taste entspricht.
    - Programmierbarer Schalter, binär (Langer Klick) (Homebridge):
        - Ein Schalter, dessen Info-Befehl binär ist und einem langen Klick auf die Taste entspricht.
 
- Kompatibilität mit Docker (Alpha): (weiterhin kein Support), aber einige Änderungen erleichtern die Nutzung des Plugins im offiziellen Jeedom-Docker im Netzwerkmodus "Host".

- Anzeige von Diagrammen in der App Eve (Alpha). Funktioniert für folgende Typen:

    - Temperatur (jeder Datenpunkt ist der Mittelwert der letzten 10 Minuten)
    - Luftfeuchtigkeit (jeder Datenpunkt ist der Mittelwert der letzten 10 Minuten)
    - Druck (jeder Datenpunkt ist der Mittelwert der letzten 10 Minuten)
    - Tür oder Fenster
    - Bewegung
    - Elektrische Leistung (jeder Datenpunkt ist der Mittelwert der letzten 10 Minuten)

> Das ist eine Alpha, einfach weil es Spaß macht :) Die Diagramme wurden durch Reverse Engineering der Elgato-Eve-Komponenten entwickelt, es kann zu Unstimmigkeiten kommen. Es werden nur Daten erfasst, während der Homebridge-Daemon läuft; einzelne Werte können also fehlen. Die Diagramme dienen nur zur Information. Außer den ersten drei Typen, die im selben Gerät sein können, lassen sich die anderen nicht kombinieren (man muss sich an die Elgato-Produkte halten).

> Für die Diagramme sind Daten nötig. Sehen Sie beim ersten Mal nichts, schließen Sie die App Eve vollständig und öffnen Sie sie wieder, damit sie die Komponenten aktualisiert.

v1.3.5 (12-12-2017)
------------------
- Die Auswahl des Benutzers ist nicht mehr nötig
- Aktionen müssen nicht mehr auf ihren Zustand verweisen, außer bei Mehrfachsteckdosen oder Mehrfachrelais (werden aufgeteilt)
- QR-Code zur Einrichtung der Bridge (Achtung: Für Kameras und zusätzliche Plattformen ist weiterhin die PIN zu scannen)
- Schönere Konfiguration
- Fehler angezeigt, wenn die interne Adresse https verwendet
- Homebridge auf 0.4.32 und HAP-Nodejs auf 0.4.36 aktualisiert

v1.3.4 (29-11-2017)
-------------------
- Funktionsweise der Thermostate neu geschrieben, logischer :)
- Zusätzliches Zubehör, um Homebridge-Plugins zu installieren, die nur ein Zubehör veröffentlichen
- Update der Dokumentation.
- Fehlerkorrekturen

v1.3.3 (13-11-2017)
-------------------
- Änderung der Dokumentation
- Unterstützung der Aktionen Öffnen und Schließen für Garagentore.
- DebugInfo zeigt jetzt das Erstellungsprotokoll des Zubehörs (wenn es noch nicht gekürzt wurde)

v1.3.2 (09, 10 und 12-11-2017)
---------------------
- Zusammengeführte Datei für die Dokumentation
- Weiterer Fehler bei der Invertierung behoben
- Siri-Fehler bei "Öffne alle Rollläden im Wohnzimmer" behoben
- Bessere Reparatur und Neuinstallation
- Dokumentation korrigiert

v1.3.1 (31-10-2017)
---------------
- invertBinary-Fehler bei Anwesenheit ohne Invertierung
- Update der Dokumentation
- Kompatibilität mit dem Nuki-Schloss

v1.3 (30-10-2017)
------------------
- Plugin vom Plugin App Mobile getrennt.
- Übernahme der Konfiguration des Plugins App Mobile, falls installiert.
- Bessere Reparatur und gründlichere Installation, um verschiedene Probleme zu vermeiden.
- Dokumentation von @bphoque komplett neu geschrieben und angepasst, fast 60 A4-Seiten!!!
- Typ "Info/Generisch" für Jeedom-Infos vom Typ Numerisch, Binär und Andere unterstützt, nur in der App Eve (in "Home" noch nicht verfügbar).

>Diesen Typ in Jeedom nicht ändern, während Homebridge läuft

- Die generischen Typen "Info/Erschütterung", "Info/Wind (Richtung)", "Info/Wind (Geschwindigkeit)", "Info/Regen (mm/h)", "Info/Regen (Menge)", "Info/Druck" und "Info/Ton (dB)" werden wie "Info/Generisch" behandelt und in Eve angezeigt.
- Leuchten: Funktion für bestimmte Plugins korrigiert (siehe Ankündigung im Forum)
> Wenn Sie eine Philips Hue Bridge v1 hatten, haben Sie jetzt Zugang zu HomeKit.
- Alarm: Die Modi lassen sich den vorgegebenen HomeKit-Modi zuordnen: Abwesend, Nacht, Anwesend, Deaktiviert. Funktioniert zum Ablesen UND Steuern.
- Thermostat: (funktioniert besser in Eve): Die Solltemperatur funktioniert, die Modi lassen sich den vorgegebenen HomeKit-Modi zuordnen: Heizen, Kühlen. Da die Regelung in Jeedom erfolgt, ist der Auto-Modus in HomeKit nutzlos. Der Status steht in einem generischen Feld (in Eve sichtbar) (so lassen sich die Modi zuordnen, und man hat eine zusätzliche Funktion, statt nur zu sehen, dass die Heizung heizt). Auch die Sperre erscheint in Eve.
- Neues Design des Plugins, einfacher: Die an Homebridge zu sendenden Plugins müssen nicht mehr gewählt werden, die Auswahl erfolgt jetzt pro Gerät.
- Fenster "DebugInfo" (bei Log-Level "info" oder "debug"), um bei Hilfeanfragen im Forum (auf Anfrage) wichtige Angaben zu Ihrer Konfiguration zu machen.
- Unsichtbare Geräte werden zu Homebridge hinzugefügt, solange "An Homebridge senden" aktiviert ist.
- Verzögerung bei den Schiebereglern von Leuchten, Rollläden und Lautstärke: Bisher wurden alle Werte an Jeedom gesendet, jetzt nur noch, wenn der Regler in „Home“ seit 500 ms nicht mehr bewegt wurde.
- Offizieller generischer Typ Sabotage unterstützt (binär).
- Die Zustände der Garagentore (Offen (255), Öffnet (254), Gestoppt (253), Schließt (252), Geschlossen (0)) können mit anderen Werten belegt werden.
- Homebridge-eigene Typen: Ich kann jetzt eigene Typen für Homebridge erstellen; sie gehören nicht zum Core (wie die generischen Typen), ergänzen diese aber. Sie müssen im Plugin allerdings von Hand gesetzt werden (die generischen Typen bleiben die Hauptsache, diese Typen ergänzen nur fehlende).
- Neue Homebridge-eigene Typen:
    - Status Defekt (binär: 0:nein/ 1:ja -> kann z. B. einem binären Wert für einen toten Knoten bei Z-Wave zugeordnet werden).
    - Status Aktiv (binär: 0:nein/ 1:ja -> kann z. B. dem Status "online" einer Xiaomi Yeelight zugeordnet werden).
- Lautsprecher: Sollte z. B. mit dem Plugin Sonos automatisch funktionieren (zu testen), die Typen sind:
    - Info/Lautsprecher Stummschalten (binär)
    - Info/Lautsprecher Lautstärke (Prozentwert)
    - Action/Lautsprecher Stummschalten
    - Action/Lautsprecher Stummschaltung aufheben
    - Action/Lautsprecher Stumm umschalten (entweder Toggle oder Mute/Unmute, beides ist getrennt möglich)
    - Action/Lautsprecher Lautstärke (typischerweise ein Schieberegler)

>Info/Lautsprecher Stummschalten ist Pflicht, das ist seltsam, aber von HomeKit vorgeschrieben.

v1.2.1
--------
- Bugfix: Fenstersensoren
- Bugfix: Somfy-Rollläden
- Bugfix: Fehler beim Stromverbrauch von Z-Wave-Komponenten
- Bugfix: Ladezustand bei Geräten mit Batterie

v1.2.0
-------
- Stabile Version

v1.1.4
----
- Bugfix: unregister Accessories im Fehlerfall
- Update von Homebridge & HAP-NodeJS
- Bugfix: Temperature isNaN -> 0
- Vorab-Unterstützung von Sabotage
- Bugfix: Werte Null oder Undefined werden nicht mehr an HomeKit gesendet
    
v1.1.2
----
- Grundlegende Unterstützung von Alarmen: Konfiguration im Plugin nötig, um die Modi NACHT, ABWESEND, ANWESEND den ALARM_SET_MODE von Jeedom zuzuordnen
    
v1.1.1
--------
- Bugfix: Wiederherstellung der Cache-Werte beim Neustart
- Bugfix: Begrenzung der Werte des Lichtsensors

v1.1.0
--------
- Unterstützung von Homebridge-Plattformen im Expertenmodus (Kameras, andere...)
- Dokumentation des Codes
- Einfrieren der Funktionen, Debugging im Hinblick auf eine stabile Version

v1.0.27
---------
- Hinzufügen/Entfernen von Diensten vereinfacht
- Begonnen, die LightBulbs-Probleme zu lösen, noch nicht fertig

v1.0.26
----------
- Batterieprozentsatz über den generischen Typ "BATTERY"
- Bei < 20 % wird in HomeKit das Flag "LowBattery" zur Anzeige in Home/Eve/... gesetzt
- "Wird geladen" ist vorerst auf "nicht aufladbar" gesetzt, da noch zu klären ist, wie das in Jeedom gehandhabt wird

v1.0.25
--------
- Bereinigung und Vereinfachung des Codes
- Bessere Verwaltung der Dienste bei Änderungen (Änderung der generischen Typen)

v1.0.24
----------
- Optimierung (Schleifen enden, sobald das Element gefunden ist, schneller bei großen Installationen)

v1.0.23
--------
- ist ein Rollladen zu 95 % offen, in „Home“ 100 % anzeigen (mechanischer Verschleiß, Neukalibrierung)

v1.0.22
--------
- Vorbereitung der Türklingeln im Hinblick auf die Unterstützung in HomeKit durch Apple

v1.0.21
----------
- Verwaltung der Schlösser korrigiert, sie funktionieren
*!!! wenn Sie ein iPad als HomeKit-Steuerzentrale verwenden, denken Sie daran, Siri zu deaktivieren, damit niemand "Siri, öffne die Haustür" durch den Briefschlitz ruft (ist schon passiert!) !!!*

v1.0.20
-------
- Klarere und ausführlichere Logs bei der Erstellung der Characteristics

v1.0.19
---------
- Unterstützung von Garagentoren/Schranken. Nur BARRIER_STATE oder GARAGE_STATE (gleiche Verarbeitung, Zustände 255,254,253,252,0) und GB_TOGGLE verwenden

v1.0.18
--------
- Typen OPENING und OPENING_WINDOW zusammengefasst, da sie in Homebridge derselbe Typ sind.
- Model (Name des eqLogic-Typs) und Serial Number (ID des Objekts + logische ID) in Homebridge hinzugefügt.

v1.0.17
--------
- Debug-Level des Plugins App Mobile wird berücksichtigt (Level speichern und Daemon neu starten)
- Vereinfachung des Codes (Unnötiges wie das Erstellen eines http-Servers entfernt)

v1.0.16
--------
- Aktivierung eines Debug-Modus in der Plattform, er wird mit dem Status des Plugins verknüpft.
- Log-Meldungen auf Französisch, ausführlicher, klarer und detaillierter, um Ihnen bei Problemen noch besser helfen zu können.
- Änderung der Zusammensetzung der UUID: nur noch Jeedom-ID und Name des Geräts (der Jeedom-Raum floss bisher mit ein).

>Das bedeutet, dass bei der Installation dieser Version Ihre Geräte in „Home“ verschwinden und im Standardraum wieder erscheinen (und Szenen und Automationen nicht mehr funktionieren).

    - Positiv: Sie können Geräte in Jeedom jetzt in einen anderen Raum verschieben, ohne sie in „Home“ zu verlieren. Leider wechseln sie dort nicht mit (in Homebridge nicht implementiert).
    - ich habe den Gerätenamen vorerst in der Kennung behalten, da das Umbenennen eines Geräts in Jeedom in „Home“ (vorerst) ohnehin alles kaputt machen würde.
- Änderung des Intervalls beim Long-Polling zur Optimierung von Systemen mit weniger Zustandsänderungen.
- Änderung der Funktionsweise. Der Zustand der Geräte wird jetzt beim Start des Plugins erfasst und bei jeder Änderung in Jeedom oder „Home“ in Echtzeit aktualisiert. Weniger Anfragen an die Jeedom-API, kürzere Antwortzeiten in „Home“.
- Aufräumschritt nach dem Hinzufügen der Jeedom-Geräte zu Homebridge: Alles, was nicht hinzugefügt/geändert wurde, wird aus Homebridge gelöscht (z. B. wenn Sie ein Gerät in Jeedom unsichtbar gemacht oder gelöscht haben).
- Schaltfläche Konfigurationsdatei neu erzeugen entfernt: nicht mehr nötig, beim Speichern der Konfiguration wird die Datei automatisch neu erzeugt und der Daemon neu gestartet.
- Schaltfläche Cache löschen entfernt: nicht mehr nötig, Geräte werden einzeln gelöscht.

>Haben Sie dennoch ein Problem mit einem Gerät: "An Homebridge senden" abwählen | Daemon neu starten | "An Homebridge senden" wieder anwählen | Daemon neu starten: Es wird sauber neu erstellt (und zwar im Standardraum von „Home“).

- Warnungen und Hinweise hinzugefügt, wenn man sich der kritischen Zahl von 100 an Homebridge gesendeten Zubehörteilen nähert (HomeKit unterstützt nicht mehr als 100).
- Beim Start des Daemons wird geprüft, ob avahi-daemon und dbus laufen, andernfalls werden sie gestartet.
- Bei der Installation der Abhängigkeiten werden avahi-daemon und dbus auf enabled gesetzt, falls nötig.
- Verschiedene Korrekturen, Vereinfachungen und Optimierungen.
    

