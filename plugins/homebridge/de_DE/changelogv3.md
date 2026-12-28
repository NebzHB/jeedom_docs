---
layout: default
lang: de_DE
title: Homebridge-Plugin - Changelog
description: Changelog des Homebridge-Plugins
---

Änderungsprotokoll
=========

25-02-2022
----------

* Korrektur von apt-get update für alte Systeme. Zur Erinnerung: V3 wird nicht mehr aktualisiert! Wechseln Sie mindestens zu jeedom v4, um die Neuerungen zu nutzen!

10-02-2022
----------

* Die Plugin-Version für Jeedom V3 ist auf dem Stable vom 17-12-2021 eingefroren. Für V3 gibt es keine Plugin-Updates mehr. Ende des Supports für V3. Wenn Sie dieses Update erhalten haben, nutzen Sie noch V3: Aktualisieren Sie so schnell wie möglich mindestens auf V4!

17-12-2021
----------

* Hat ein Rollladen keinen Zustand, sondern nur die Tasten Auf und/oder Ab und/oder Stopp, werden für diese Tasten Schalter erstellt.
* Korrektur der Bilder in 4.2 + Kopieren und Einfügen in debugInfo
* GenType-Kompatibilität mit 4.2
* Der generische Typ "Wasserleck" wird wie "Überschwemmung" behandelt (ein Duplikat, aber gut...)
* Modus 0 hinzugefügt, wenn für den Alarm kein Modus gefunden wurde („Home“ verhält sich bei ungewöhnlicher Verwendung der generischen Alarmtypen besser)
* Kein Wert für den Alarm, wenn ALARM_ENABLE_STATE = 1 („Home“ verhält sich bei ungewöhnlicher Verwendung der generischen Alarmtypen besser)
* Der Rollladen-Zustand kann jetzt binär sein (der Schließzustand ebenfalls), und invertBinary wird dabei auch unterstützt.

08-12-2021
----------
* Homebridge 1.3.8
* Homebridge-gsh 2.2.0
* --allow-releaseinfo-change bei apt update hinzugefügt, um Fehler bei einem Release-Wechsel von debian zu vermeiden

16-09-2021
----------
* Homebridge-gsh 2.1.0

18-08-2021
----------
* Kompatibilität mit Debian 11 (Verwendung von node statt nodejs)

17-08-2021
----------
* Homebridge 1.3.4 (mit 'bonjour-hap' statt 'ciao', solange 'ciao' nicht ausgereift ist)
* Unterstützung eines neuen homebridge-eigenen generischen Typs "Info/Rollladen Status Geschlossen (homebridge)" für Rollläden mit Schließgrad (100 % = geschlossen / 0 % = offen) statt Öffnungsgrad
* QR-Code wird schneller angezeigt (Cache)
* Vereinfachung des Codes bei jeedom >3.2.1 (immer der Fall, da das Plugin 3.3.24 verlangt)
* Verwaltung mehrerer Netzwerkschnittstellen: Gibt es mehrere (außer tun), kann in der Plugin-Konfiguration die Schnittstelle gewählt werden, auf der homebridge sein mDNS veröffentlicht (Achtung vor Schleifen!!! nur verwenden, wenn das System zwei Netzwerke verbindet!!!)
* Kleiner Anzeigefehler bei Thermostaten in der Konfiguration der Modi behoben
* Bessere Anzeige bei falschem PIN-Code im Plugin
* Wartezeit bei der Prüfung von github von 3 auf 7 Sekunden erhöht

16-03-2021
----------
* Korrektur bei leerem accessories

20-02-2021
----------
* Korrektur der JSON-Prüfung bei leeren Plattformen und leerem Zubehör
* Rechtschreibprüfung in den Textfeldern für Plattformen und Zubehör deaktiviert
* Geänderte Installationsart des Plugins homebridge-jeedom für die Kompatibilität mit npm 7
* homebridge auf 1.1.7 festgelegt, bis 1.3.x in der Beta getestet ist

08-02-2021
-----------
* Korrektur: In Safari lässt sich ein (homebridge)-Typ wieder auf Kein generischer Typ zurückstellen.
* JSON-Prüfung in den zusätzlichen Plattformen und im zusätzlichen Zubehör (Pflicht zum Speichern).
* Hinweis in config.json, damit Benutzer die Datei nicht direkt ändern und ihre Änderungen überschrieben werden.
* "heartbeat" in der Plugin-Konfiguration ausgeblendet, da ohne eqLogic sinnlos.
* Korrektur: Ein Thermostat mit nur einem Sollwert (Info+Aktion) bleibt aktiviert

20-01-2021
-------------
* homebridge-Update 1.1.7
* Neue generische Typen für die Neigung der Rollläden, entweder horizontal oder vertikal. (ein Zustand und eine Aktion)
	* Rollladen Status Horizontale Neigung (Homebridge)
	* Rollladen Slider Horizontale Neigung (Homebridge)
	* Rollladen Status Vertikale Neigung (Homebridge)
	* Rollladen Slider Vertikale Neigung (Homebridge)
* "scheduledBackupDisable" in config-ui-x: jeedom kümmert sich um das Backup, nicht nötig.
* Bessere Korrektur der Probleme mit dem NodeJS-Prefix.
* Korrektur eines Problems mit der Reihenfolge der Befehle bei automatischen Rollläden und Fenstern.
* HomePod mini zur Liste der erkannten HomeKit-Steuerzentralen hinzugefügt.
* Korrektur einer Fehlermeldung, wenn google bei der Erstellung des QR-Codes nicht antwortet.
* Homebridge erhält keine jeedom-Ereignisse mehr von Befehlen, deren Geräte nicht an homebridge gesendet werden.
* Besserer Hinweis zum Nutzen des Kamerageräts in seinem Raum. Das JSON wird dort nicht mehr angezeigt (Import verwenden).
* Verbesserte DebugInfo für den Cache.
* Korrektur, wenn der Gesamtverbrauch (Strom) in Wh ist -> Umrechnung in kWh, und wenn die Leistung in kW ist -> Umrechnung in W
* Korrektur der Leuchtenfarbe, sollte viel genauer sein (und nicht mehr rot, wenn sie weiß war)
* Verwaltung der Authentifizierung von Config-UI-X: Nach der Aktivierung in der homebridge-Konfiguration können Sie sie in Config-UI-X > drei Punkte oben rechts > Benutzerverwaltung ändern. Ihr Cookie kann noch gültig sein; melden Sie sich zur Prüfung von Config-UI-X ab (Drei-Punkte-Menü).
* (?) in der Konfiguration zusätzlich zum Tooltip hinzugefügt, mit mehr Informationen zu einigen Funktionen.
* Besseres, schonenderes Stoppen des Daemons, damit homebridge auf langsamen Systemen Zeit hat, seinen Cache zu schreiben.

18-01-2021
----------
* Fehlermeldung im Log "homebridge", wenn Sie eine zusätzliche Plattform mit ungültigem JSON hinzufügen.
* Die Plattform wird trotz des JSON-Fehlers hinzugefügt -> Absturz des Daemons, aber wenigstens mit Fehlermeldung.
* Prüfung für dependances_info, ob NodeJS installiert ist.

07-01-2021
----------
* Neues Bild im Market
* Symbol ohne Namen des Plugins (neue Vorgabe)

23-12-2020
----------
* Korrektur der Beschreibung (mehrsprachig) und der Screenshots im Market

23&24-11-2020
-------------
* Korrektur des npm-Prefix nur, wenn npm auf dem Rechner vorhanden ist

16&17-11-2020
----------
* Update der Dokumentation zu verschiedenen Punkten
* Rechtschreibkorrekturen.
* Installation von nodejs 12.19.0 auf arm6l (Mini+, raspberry 1, 2 oder 0) aktualisiert. Nicht unterstützt, aber best effort.
* Korrektur bei Prefix-Problemen auf Ihrer Installation (durch ein anderes Plugin oder einen manuellen Eingriff)
* Log bei leerem Befehl als Fehler (Fehler beim Klick auf Testen am Befehl eines anderen Plugins) im Log "homebridge"
* Installation unter i386 32-Bit buster gesperrt.

06&07-11-2020
-------------
* Automatische Zusammenführung mehrerer camera-ffmpeg-Plattformen zu einer einzigen Plattform mit mehreren Kameras.
* Neue Möglichkeit, Geräte standardmäßig nicht automatisch in homebridge einzubinden (siehe Plugin-Konfiguration).
* Import der Kameras aus dem Plugin camera per Schaltfläche (**wenn sie eine "Stream-URL" haben**; den Import danach in den zusätzlichen Plattformen prüfen! **Die serialNumber später nicht ändern, sonst entsteht beim nächsten Import ein Duplikat**).
* Import der Kameras aus dem Plugin Hikvision per Schaltfläche.
* Import der Kameras aus dem Plugin Synology Surveillance Station per Schaltfläche.
* Die Installation der Abhängigkeiten behebt bestimmte Linux-Fehler der Paketverwaltung automatisch.
* Eigene Schaltfläche in der Plugin-Konfiguration für die nativen Debug-Logs von homebridge und seinen Plugins. So ist das Log auch im Debug-Modus einfacher und besser lesbar, und kürzere Logs erleichtern den Support.
* Installation von homebridge-config-ui-x über die Abhängigkeiten + Schaltfläche zum Öffnen. (Plugins installieren/deinstallieren/aktualisieren + homebridge neu starten + prüfen, ob das Zubehör funktioniert (praktisch für alle, die homebridge-alexa oder homebridge-gsh nutzen und kein iDevice haben)!)

>**_ACHTUNG_: Änderungen an der Konfiguration in dieser Oberfläche werden (noch) nicht übernommen, sie dient vorerst nur zum Testen!**

* Möglichkeit entfernt, von **homebridge des Plugins mobile** zu **eigenständigem homebridge** zu migrieren (die Trennung liegt 3 Jahre zurück)
* Offizielles Ende des Supports für Debian 8 Jessie.
* Homebridge auf 1.1.6 und HAP-NodeJS auf 0.7.9 aktualisiert (die folgenden Versionen machen bei manchen Probleme...)
* homebridge-alexa auf die neueste Version aktualisiert
* homebridge-camera-ffmpeg auf die neueste Version aktualisiert (integriertes ffmpeg mit Audio über nativen Codec)
* Installation von homebridge-config-ui-x in der neuesten Version
* Installation von homebridge-gsh in der neuesten Version

>**_ACHTUNG_: Seit Version 2.0.0 von homebridge-camera-ffmpeg gehören die Kameras zur Jeedom-Bridge!!! Nach dem Neustart des Daemons bei diesem Update erscheinen Ihre Kameras in „Home“ doppelt. Löschen Sie die alte und behalten Sie die mit der Jeedom-Bridge verbundene. Zur Unterscheidung tippen Sie bei der Kamera auf das Zahnrad: Unter "Zu Favoriten hinzufügen" steht "Bridge >"**

![Exemple](https://raw.githubusercontent.com/NebzHB/jeedom_docs/master/plugins/homebridge/images/exemple.jpg){:width="300px"}
**Beispiel einer Kamera, die bei der Migration zu BEHALTEN ist!**

* Zur Unterstützung erscheint beim ersten Mal eine kleine Hilfe in der Plugin-Konfiguration, WENN der Daemon läuft, WENN Sie Kameras haben und WENN Sie sie noch nicht bestätigt haben.

![ProcedureMigrationCameras](../images/migrationCameras.png){:height="300px"}

>**_ACHTUNG_: Bei Problemen mit dem Stream nach der Migration ändern Sie den Namen der Kamera in den zusätzlichen Plattformen und starten den Daemon neu**



30-07-2020
----------
* Vorbereitung von jeedom auf das Upgrade (das heißt nicht, dass es am 1. August kommt ;) es gibt noch einiges zu debuggen)

11&12-05-2020
-------------
* Vorbereitung der Unterstützung des integrierten FFMPEG bei homebridge-camera-ffmpeg >= 0.1.17 (wenn nicht unter videoProcessor in der zusätzlichen Plattform angegeben)
* audio:true gegebenenfalls im Konfigurationsvorschlag der Kamera im Raum hinzugefügt.
* Änderung der Prioritäten der angepassten Konfiguration für Alarm und Thermostat (Vorkonfiguration in den Alarm-Plugins).
* Modi für verisure wieder angezeigt, damit Benutzer die Vorkonfiguration ändern können.
* **_ACHTUNG_: Nach dem 30-06-2020 ist das Plugin nicht mehr mit Debian Jessie (8) kompatibel. Das ist teilweise schon jetzt der Fall, aber bei denen, die lange nicht aktualisiert haben, konnte das Plugin noch funktionieren...**

> https://community.jeedom.com/t/homebridge-et-tous-mes-plugins-utilisant-nodejs-fin-de-support-de-debian-8-jessie-le-30-juin/26999

* **_ACHTUNG_: x86-Systeme mit 32 Bit werden von NodeJS12 seit einiger Zeit nicht mehr unterstützt; die Installation der Abhängigkeiten ist in diesem Fall also nicht mehr möglich, mit klarer Meldung.**

27&28-04-2020
-------------
* Umgehung eines Problems mit dem jeedom-Repo

19-04-2020
-------------
* Korrektur der Schätzung von Bildrate und Größe der Kameras im angezeigten JSON-Vorschlag
* Korrektur im angezeigten JSON-Vorschlag, wenn Kameras keine URL für Standbilder, sondern nur einen rtsp-Stream haben
* Korrektur der RPi-Erkennung, um OMX als Kamera-Codec im angezeigten JSON-Vorschlag anzubieten
* Voreinstellung der Alarm- und Thermostatmodi für Drittanbieter-Plugins (z. B. Verisure)
* Korrektur der Installation der Abhängigkeiten auf alten Systemen und auf smart

30-03-2020
-------------

* Korrektur des Branch in DebugInfo
* Korrektur der orangefarbenen Einträge in den Auswahllisten für motorisierte Fenster + CO
* Schriftart der Logs auf Monospace geändert
* Neues, klareres Log-System für die Abhängigkeiten: Man sieht sofort, ob es ein Problem gibt oder nicht


13-02-2020
-------------

* Verwendung der Filtermethode (über den Cache homebridge::event) für Core-Ereignisse (event::changes), um keine Ereignisse mehr von Befehlen ohne generischen Typ zu erhalten (weniger Verarbeitungslast und einfachere Logs, vor allem bei blea, unifi oder anderen Plugins mit vielen Aktualisierungen)
* Anzeige des Branch in den Abhängigkeiten
* Zeile mit Systeminformationen zu Beginn der Installation der Abhängigkeiten
* Korrektur von "Alles kopieren" in debugInfo

28-01-2020
-------------

* Klarere Logs im Daemon
* Architektur in DebugInfo
* Anzeige von Debug-Informationen zu Beginn der Installation der Abhängigkeiten
* Prüfung vor der Installation/Deinstallation eines Plugins für homebridge, ob npm vorhanden ist

17-01-2020
-------------

* Korrektur eines Fehlers bei leerem $eqLogicToSave
* Anzeige aller generischen Typen (auch Alarm, Kamera, Modus, Wetter usw.)
* Konfiguration der Alarmmodi auch ohne Alarm-Plugin angezeigt (nach dem Setzen von Action/Modusalarm und dem Speichern neu laden)
* Generischer Typ "Luftqualität (AQI-Index) (Homebridge)" jetzt unter Umwelt eingeordnet
* Homebridge-eigene generische Typen in V4 wieder orange eingefärbt (funktionierte in V3)

09-01-2020
-------------

* Korrektur des Fehlers 500 bei der Installation eines Plugins für homebridge
* Start des Daemons im Modus Insecure bei Konfiguration für google-smarthome (wie bei alexa)

02-01-2020
-------------

* Bessere Berechnung der Kameraauflösung (weniger 0) für das Kamera-JSON und "UNKNOWN PLEASE SEE CAM DOCUMENTATION", wenn die Information nicht ermittelbar ist.
* Installation von nodejs v12 auch auf i686 32 Bit. (am 03-01-2020 zurückgenommen)
* Korrektur wegen eines Core-Fehlers bei object_id = -1.
* Tag V4 in info.json für die Anzeige im Market hinzugefügt.
* Verbesserte Installation (package-lock.json entfernt und Rechte www-data:www-data für den Ordner node_modules wiederhergestellt).
* avahi wird beim Systemstart nur noch auf smart deaktiviert (wegen des Fehlers, dass es im Jahr 1970 startet), nicht mehr auf anderen Systemen.
* Zusätzliche Plattformen: Enthält ein Feld einer Plattform | in seinem Wert, funktioniert das nicht (wegen des Trennzeichens der Plattformen). Als Ausweg kann man [pipe] in das Feld schreiben. Dann funktioniert es! (für homebridge-nest).
* Korrektur für Leuchten mit Info/Lumière Etat (binaire) und Info/Lumière Etat im Sonderfall, dass Info/Lumière Etat (binaire) in der Reihenfolge der Befehle nach Info/Lumière Etat steht
* Korrektur für Taster (der Schalter springt nach dem Einschalten automatisch auf Aus zurück)
* Generische Typen Info/Generisches Ventil Dauer und Info/Generisches Ventil Verbleibende Zeit für Ventile in Eve hinzugefügt


30-12-2019
-------------

* Keine Änderung, Version zum Angleichen eines Zeilenumbruchs an die Beta


10-12-2019
-------------

* Umgehung wegen einer Änderung am Plugin mode

15-10-2019
-------------

* Updates für die Kompatibilität mit V4 (Design)

09-09-2019
-------------

* Mindestversion von jeedom: 3.3.24 (für die Kompatibilität mit V4)

06-09-2019
-------------

* Korrektur für i386 (i686) 32 Bit (installiert Version 8)

v1.4.9 (28&29-08-2019) (und die folgenden Tage...)
-------------

* Limit auf 149 Geräte geändert
* Erkennung der HomeKit-Steuerzentrale + Warnung, wenn keine vorhanden ist (Fernzugriff nicht möglich)
* Kompatibilität mit buster und nodejs12 (+ auf smart)


v1.4.8 (22&23-03-2019) + (29&30-03-2019)
-------------

* BugFix: Entfernen eines generischen Typs (homebridge)
* BugFix: --allow-unauthenticated für das unsignierte Paket auf repo.jeedom auf smart

v1.4.7 (28&29-01-2019)
-------------

* Generischer Typ CO (Kohlenmonoxid) hinzugefügt
* Bessere Entfernung des globalen homebridge-alexa, um Konflikte mit dem vorhandenen zu vermeiden
* Homebridge auf 0.4.46 aktualisiert


v1.4.6 (09&10-01-2019)
-------------

* Umzug der Dokumentation in eine zentrale Dokumentation
* Korrekturen in der Dokumentation

v1.4.5 (23&24-11-2018)
-------------

* Typ Luftfeuchtigkeit beim neuen Element des Plugins Thermostat entfernt (unnötig, da Link auf ein anderes Element)
* Korrektur eines Fehlers beim generischen Typ Info/Akkuladung
* CO2-Melder im Zubehör Luftqualität für CO2 hinzugefügt, löst bei >=1400ppm aus
* Erkennung von Raspberry und der Bedingungen für die Verwendung von h264_omx, wenn eine Kamera vorhanden ist
* Korrektur eines Fehlers beim generischen Typ Info/Generisch vom Typ Andere: wird jetzt in Eve angezeigt (für UPSAPC)
* Nuki-Korrektur: Türöffner nicht mehr zwingend als Schalter + Korrektur des Status
* Korrektur der CO2-Schwellenwerte passend zu Netatmo
* Unterstützung des generischen Typs Info/Geräusch (dB) + Bewertung des Geräuschpegels (nach den Netatmo-Schwellenwerten)
* Korrektur eines Fehlers bei der Installation der Abhängigkeiten auf alten Architekturen (arm6l)
* Homebridge auf 0.4.45 aktualisiert

v1.4.4 (18&19-10-2018)
-------------

* Neue Typen:
	* Sirene (als Alarm ohne Modus konfiguriert)
	* Motorisiertes Fenster
* Nicht konfigurierte Thermostat- oder Alarmmodi werden ausgeblendet.
* Bessere Jeelink-Integration für Alarm und Thermostat.
* Automatische Konfiguration des Nuki-Schlosses

v1.4.3 (05&06-09-2018)
-------------

* Neue Ventiltypen:
	* Wasserhahn
	* Bewässerung
	* Generisches Ventil (in „Home“ als Wasserhahn angezeigt, in Eve anders)
* Neuer Typ Ventilator (On/Off oder mit Drehzahlregelung in Prozent)
* Bessere Anzeige von Info/Generisch
* www-data zur Gruppe video hinzugefügt (Zugriff auf Hardwarebeschleunigung)
* videoProcessor der Kameras kann festgelegt werden (ffmpeg oder avconv)
* Kleine Oberfläche zur Verwaltung der auf dem System installierten npm-Module homebridge-* (außer Alexa und camera-ffmpeg, die bereits installiert sind)
* Update der Dokumentation + englische Übersetzungen (T+1) + spanische Übersetzungen (gracias a Bull!)
* Zubehör kann direkt in Jeedom umbenannt werden (Pseudonym)
* Kosmetische Änderungen in den Räumen des Plugins; das Kästchen "An Homebridge senden" steht jetzt vor dem Gerätenamen.

v1.4.2 (02&03-07-2018)
-------------

* Schnellere Installation der Abhängigkeiten.

* Update der Homebridge-Version, weniger Kompilierung, keine Sonderzeichen mehr am Anfang der Logs

* Korrektur der Docker-Erkennung mit den neuesten Cores (Docker -> docker)

* Vorbereitung der automatischen Kamerakonfiguration auf Basis des Plugins camera, Anzeige der Konfiguration.

* Vorbereitung der Listenverwaltung für Thermostate

* homebridge-alexa ist vorinstalliert, es muss nur noch die Konfiguration in den zusätzlichen Plattformen eingetragen werden.

* Integration des Plugins Mode: ein Schalter pro Modus (sie schließen sich gegenseitig aus). Ermöglicht: "Hey Siri, aktiviere den Urlaubsmodus". Beim Ausschalten eines aktiven Schalters wird die jeedom-Aktion "Mode Précédent" (vorheriger Modus) ausgeführt.

v1.4.1 (24&25-04-2018)
-------------

* Plugins Wetter, Darksky und METAR teilweise kompatibel (Temperatur und Luftfeuchtigkeit in „Home“) (mehr Informationen in Elgato Eve! (Druck, Windgeschwindigkeit und -richtung, UV-Index usw.))

* Kompatibilität von Smart unter Stretch

* Generischer Typ CO2 mit Luftqualitätsdiagramm in Eve

* Korrektur eines Fehlers, wenn Jeedom in einem numerischen Info-Befehl "" zurückgibt.

* Update für die Kompatibilität mit Jeedom Core 3.2.x

> Achtung: Dieses Update muss NACH dem Update auf Jeedom Core 3.2.x erfolgen, damit die vorhandenen Daten in das neue System der generischen Typen des Core migriert werden.

v1.4.0 (22&23-03-2018)
-------------

* Dokumentation im neuen Format + Update durch @BPhoque

* Besserer Code zur Erzeugung des QR-Codes (in php).

* Mehrere Bezeichnungen in der Plugin-Konfiguration geändert.

* Neuer homebridge-eigener Typ: "Belegung", etwas anders als "Bewegung" in „Home“ und Eve; klarer, um z. B. eine Anwesenheit (statt einer Bewegung) anzuzeigen.

* Neuer homebridge-eigener Typ: "Online", zeigt die Komponente in „Home“ als "Keine Antwort", wenn der Wert 0 ist.

* Neuer homebridge-eigener Typ: "Taster", eigentlich ein Schalter, der sich von selbst ausschaltet. Damit lässt sich jeder Aktionsbefehl vom Typ "Andere" zuordnen.

* Unterstützung des generischen Typs Aktion/Generisch nur für Aktionsbefehle vom Typ "Standard". (Wie ein Taster).

* Unterstützung der Kamerabefehle als Taster (Auf, Ab, Links, Rechts, Zoom vor, Zoom zurück, Preset) und der Aufnahme als Schalter.

* Bessere Verwaltung des Typs Lautsprecher (ohne Mute).

* Automatische Verwaltung des Schlosses TheKeys.

* Typen "Steckdose" und "Schalter" getrennt.

* Steckdosen in Jeedom sind jetzt echte Steckdosen in Homebridge.

* Jeedom-Szenarien werden in Homebridge als Schalter hinzugefügt (wenn in der Konfiguration ausgewählt).

* Komponente "Druck" für eine bessere Anzeige in Eve geändert.

* Programmierbare Schalter sind jetzt in HomeKit verfügbar.

    * Programmierbarer Schalter (mehrere Werte) (Homebridge):
        * Ein Schalter mit einem Info-Befehl, der je nach Art des Klicks verschiedene Werte enthält. ("click", "double_click", "long_click"

    * Programmierbarer Schalter, binär (Einfacher Klick) (Homebridge):
        * Ein Schalter, dessen Info-Befehl binär ist und einem einfachen Klick auf die Taste entspricht.
    * Programmierbarer Schalter, binär (Doppelklick) (Homebridge):
        * Ein Schalter, dessen Info-Befehl binär ist und einem Doppelklick auf die Taste entspricht.
    * Programmierbarer Schalter, binär (Langer Klick) (Homebridge):
        * Ein Schalter, dessen Info-Befehl binär ist und einem langen Klick auf die Taste entspricht.
 
* Kompatibilität mit Docker (Alpha): (weiterhin kein Support), aber einige Änderungen erleichtern die Nutzung des Plugins im offiziellen Jeedom-Docker im Netzwerkmodus "Host".

* Anzeige von Diagrammen in der App Eve (Alpha). Funktioniert für folgende Typen:

    * Temperatur (jeder Datenpunkt ist der Mittelwert der letzten 10 Minuten)
    * Luftfeuchtigkeit (jeder Datenpunkt ist der Mittelwert der letzten 10 Minuten)
    * Druck (jeder Datenpunkt ist der Mittelwert der letzten 10 Minuten)
    * Tür oder Fenster
    * Bewegung
    * Elektrische Leistung (jeder Datenpunkt ist der Mittelwert der letzten 10 Minuten)

> Das ist eine Alpha, einfach weil es Spaß macht :) Die Diagramme wurden durch Reverse Engineering der Elgato-Eve-Komponenten entwickelt, es kann zu Unstimmigkeiten kommen. Es werden nur Daten erfasst, während der Homebridge-Daemon läuft; einzelne Werte können also fehlen. Die Diagramme dienen nur zur Information. Außer den ersten drei Typen, die im selben Gerät sein können, lassen sich die anderen nicht kombinieren (man muss sich an die Elgato-Produkte halten).

> Für die Diagramme sind Daten nötig. Sehen Sie beim ersten Mal nichts, schließen Sie die App Eve vollständig und öffnen Sie sie wieder, damit sie die Komponenten aktualisiert.

v1.3.5 (12-12-2017)
------------------
* Die Auswahl des Benutzers ist nicht mehr nötig
* Aktionen müssen nicht mehr auf ihren Zustand verweisen, außer bei Mehrfachsteckdosen oder Mehrfachrelais (werden aufgeteilt)
* QR-Code zur Einrichtung der Bridge (Achtung: Für Kameras und zusätzliche Plattformen ist weiterhin die PIN zu scannen)
* Schönere Konfiguration
* Fehler angezeigt, wenn die interne Adresse https verwendet
* Homebridge auf 0.4.32 und HAP-Nodejs auf 0.4.36 aktualisiert

v1.3.4 (29-11-2017)
-------------------
* Funktionsweise der Thermostate neu geschrieben, logischer :)
* Zusätzliches Zubehör, um Homebridge-Plugins zu installieren, die nur ein Zubehör veröffentlichen
* Update der Dokumentation.
* Fehlerkorrekturen

v1.3.3 (13-11-2017)
-------------------
* Änderung der Dokumentation
* Unterstützung der Aktionen Öffnen und Schließen für Garagentore.
* DebugInfo zeigt jetzt das Erstellungsprotokoll des Zubehörs (wenn es noch nicht gekürzt wurde)

v1.3.2 (09, 10 und 12-11-2017)
---------------------
* Zusammengeführte Datei für die Dokumentation
* Weiterer Fehler bei der Invertierung behoben
* Siri-Fehler bei "Öffne alle Rollläden im Wohnzimmer" behoben
* Bessere Reparatur und Neuinstallation
* Dokumentation korrigiert

v1.3.1 (31-10-2017)
---------------
* invertBinary-Fehler bei Anwesenheit ohne Invertierung
* Update der Dokumentation
* Kompatibilität mit dem Nuki-Schloss

v1.3 (30-10-2017)
------------------
* Plugin vom Plugin App Mobile getrennt.
* Übernahme der Konfiguration des Plugins App Mobile, falls installiert.
* Bessere Reparatur und gründlichere Installation, um verschiedene Probleme zu vermeiden.
* Dokumentation von @bphoque komplett neu geschrieben und angepasst, fast 60 A4-Seiten!!!
* Typ "Info/Generisch" für Jeedom-Infos vom Typ Numerisch, Binär und Andere unterstützt, nur in der App Eve (in "Home" noch nicht verfügbar).

>Diesen Typ in Jeedom nicht ändern, während Homebridge läuft

* Die generischen Typen "Info/Erschütterung", "Info/Wind (Richtung)", "Info/Wind (Geschwindigkeit)", "Info/Regen (mm/h)", "Info/Regen (Menge)", "Info/Druck" und "Info/Ton (dB)" werden wie "Info/Generisch" behandelt und in Eve angezeigt.
* Leuchten: Funktion für bestimmte Plugins korrigiert (siehe Ankündigung im Forum)
> Wenn Sie eine Philips Hue Bridge v1 hatten, haben Sie jetzt Zugang zu HomeKit.
* Alarm: Die Modi lassen sich den vorgegebenen HomeKit-Modi zuordnen: Abwesend, Nacht, Anwesend, Deaktiviert. Funktioniert zum Ablesen UND Steuern.
* Thermostat: (funktioniert besser in Eve): Die Solltemperatur funktioniert, die Modi lassen sich den vorgegebenen HomeKit-Modi zuordnen: Heizen, Kühlen. Da die Regelung in Jeedom erfolgt, ist der Auto-Modus in HomeKit nutzlos. Der Status steht in einem generischen Feld (in Eve sichtbar) (so lassen sich die Modi zuordnen, und man hat eine zusätzliche Funktion, statt nur zu sehen, dass die Heizung heizt). Auch die Sperre erscheint in Eve.
* Neues Design des Plugins, einfacher: Die an Homebridge zu sendenden Plugins müssen nicht mehr gewählt werden, die Auswahl erfolgt jetzt pro Gerät.
* Fenster "DebugInfo" (bei Log-Level "info" oder "debug"), um bei Hilfeanfragen im Forum (auf Anfrage) wichtige Angaben zu Ihrer Konfiguration zu machen.
* Unsichtbare Geräte werden zu Homebridge hinzugefügt, solange "An Homebridge senden" aktiviert ist.
* Verzögerung bei den Schiebereglern von Leuchten, Rollläden und Lautstärke: Bisher wurden alle Werte an Jeedom gesendet, jetzt nur noch, wenn der Regler in „Home“ seit 500 ms nicht mehr bewegt wurde.
* Offizieller generischer Typ Sabotage unterstützt (binär).
* Die Zustände der Garagentore (Offen (255), Öffnet (254), Gestoppt (253), Schließt (252), Geschlossen (0)) können mit anderen Werten belegt werden.
* Homebridge-eigene Typen: Ich kann jetzt eigene Typen für Homebridge erstellen; sie gehören nicht zum Core (wie die generischen Typen), ergänzen diese aber. Sie müssen im Plugin allerdings von Hand gesetzt werden (die generischen Typen bleiben die Hauptsache, diese Typen ergänzen nur fehlende).
* Neue Homebridge-eigene Typen:
    * Status Defekt (binär: 0:nein/ 1:ja -> kann z. B. einem binären Wert für einen toten Knoten bei Z-Wave zugeordnet werden).
    * Status Aktiv (binär: 0:nein/ 1:ja -> kann z. B. dem Status "online" einer Xiaomi Yeelight zugeordnet werden).
* Lautsprecher: Sollte z. B. mit dem Plugin Sonos automatisch funktionieren (zu testen), die Typen sind:
    * Info/Lautsprecher Stummschalten (binär)
    * Info/Lautsprecher Lautstärke (Prozentwert)
    * Action/Lautsprecher Stummschalten
    * Action/Lautsprecher Stummschaltung aufheben
    * Action/Lautsprecher Stumm umschalten (entweder Toggle oder Mute/Unmute, beides ist getrennt möglich)
    * Action/Lautsprecher Lautstärke (typischerweise ein Schieberegler)

>Info/Lautsprecher Stummschalten ist Pflicht, das ist seltsam, aber von HomeKit vorgeschrieben.

v1.2.1
--------
* Bugfix: Fenstersensoren
* Bugfix: Somfy-Rollläden
* Bugfix: Fehler beim Stromverbrauch von Z-Wave-Komponenten
* Bugfix: Ladezustand bei Geräten mit Batterie

v1.2.0
-------
* Stabile Version

v1.1.4
----
* Bugfix: unregister Accessories im Fehlerfall
* Update von Homebridge & HAP-NodeJS
* Bugfix: Temperature isNaN -> 0
* Vorab-Unterstützung von Sabotage
* Bugfix: Werte Null oder Undefined werden nicht mehr an HomeKit gesendet
    
v1.1.2
----
* Grundlegende Unterstützung von Alarmen: Konfiguration im Plugin nötig, um die Modi NACHT, ABWESEND, ANWESEND den ALARM_SET_MODE von Jeedom zuzuordnen
    
v1.1.1
--------
* Bugfix: Wiederherstellung der Cache-Werte beim Neustart
* Bugfix: Begrenzung der Werte des Lichtsensors

v1.1.0
--------
* Unterstützung von Homebridge-Plattformen im Expertenmodus (Kameras, andere...)
* Dokumentation des Codes
* Einfrieren der Funktionen, Debugging im Hinblick auf eine stabile Version

v1.0.27
---------
* Hinzufügen/Entfernen von Diensten vereinfacht
* Begonnen, die LightBulbs-Probleme zu lösen, noch nicht fertig

v1.0.26
----------
* Batterieprozentsatz über den generischen Typ "BATTERY"
* Bei < 20 % wird in HomeKit das Flag "LowBattery" zur Anzeige in Home/Eve/... gesetzt
* "Wird geladen" ist vorerst auf "nicht aufladbar" gesetzt, da noch zu klären ist, wie das in Jeedom gehandhabt wird

v1.0.25
--------
* Bereinigung und Vereinfachung des Codes
* Bessere Verwaltung der Dienste bei Änderungen (Änderung der generischen Typen)

v1.0.24
----------
* Optimierung (Schleifen enden, sobald das Element gefunden ist, schneller bei großen Installationen)

v1.0.23
--------
* ist ein Rollladen zu 95 % offen, in „Home“ 100 % anzeigen (mechanischer Verschleiß, Neukalibrierung)

v1.0.22
--------
* Vorbereitung der Türklingeln im Hinblick auf die Unterstützung in HomeKit durch Apple

v1.0.21
----------
* Verwaltung der Schlösser korrigiert, sie funktionieren
*!!! wenn Sie ein iPad als HomeKit-Steuerzentrale verwenden, denken Sie daran, Siri zu deaktivieren, damit niemand "Siri, öffne die Haustür" durch den Briefschlitz ruft (ist schon passiert!) !!!*

v1.0.20
-------
* Klarere und ausführlichere Logs bei der Erstellung der Characteristics

v1.0.19
---------
* Unterstützung von Garagentoren/Schranken. Nur BARRIER_STATE oder GARAGE_STATE (gleiche Verarbeitung, Zustände 255,254,253,252,0) und GB_TOGGLE verwenden

v1.0.18
--------
* Typen OPENING und OPENING_WINDOW zusammengefasst, da sie in Homebridge derselbe Typ sind.
* Model (Name des eqLogic-Typs) und Serial Number (ID des Objekts + logische ID) in Homebridge hinzugefügt.

v1.0.17
--------
* Debug-Level des Plugins App Mobile wird berücksichtigt (Level speichern und Daemon neu starten)
* Vereinfachung des Codes (Unnötiges wie das Erstellen eines http-Servers entfernt)

v1.0.16
--------
* Aktivierung eines Debug-Modus in der Plattform, er wird mit dem Status des Plugins verknüpft.
* Log-Meldungen auf Französisch, ausführlicher, klarer und detaillierter, um Ihnen bei Problemen noch besser helfen zu können.
* Änderung der Zusammensetzung der UUID: nur noch Jeedom-ID und Name des Geräts (der Jeedom-Raum floss bisher mit ein).

>Das bedeutet, dass bei der Installation dieser Version Ihre Geräte in „Home“ verschwinden und im Standardraum wieder erscheinen (und Szenen und Automationen nicht mehr funktionieren).

    * Positiv: Sie können Geräte in Jeedom jetzt in einen anderen Raum verschieben, ohne sie in „Home“ zu verlieren. Leider wechseln sie dort nicht mit (in Homebridge nicht implementiert).
    * ich habe den Gerätenamen vorerst in der Kennung behalten, da das Umbenennen eines Geräts in Jeedom in „Home“ (vorerst) ohnehin alles kaputt machen würde.
* Änderung des Intervalls beim Long-Polling zur Optimierung von Systemen mit weniger Zustandsänderungen.
* Änderung der Funktionsweise. Der Zustand der Geräte wird jetzt beim Start des Plugins erfasst und bei jeder Änderung in Jeedom oder „Home“ in Echtzeit aktualisiert. Weniger Anfragen an die Jeedom-API, kürzere Antwortzeiten in „Home“.
* Aufräumschritt nach dem Hinzufügen der Jeedom-Geräte zu Homebridge: Alles, was nicht hinzugefügt/geändert wurde, wird aus Homebridge gelöscht (z. B. wenn Sie ein Gerät in Jeedom unsichtbar gemacht oder gelöscht haben).
* Schaltfläche Konfigurationsdatei neu erzeugen entfernt: nicht mehr nötig, beim Speichern der Konfiguration wird die Datei automatisch neu erzeugt und der Daemon neu gestartet.
* Schaltfläche Cache löschen entfernt: nicht mehr nötig, Geräte werden einzeln gelöscht.

>Haben Sie dennoch ein Problem mit einem Gerät: "An Homebridge senden" abwählen | Daemon neu starten | "An Homebridge senden" wieder anwählen | Daemon neu starten: Es wird sauber neu erstellt (und zwar im Standardraum von „Home“).

* Warnungen und Hinweise hinzugefügt, wenn man sich der kritischen Zahl von 100 an Homebridge gesendeten Zubehörteilen nähert (HomeKit unterstützt nicht mehr als 100).
* Beim Start des Daemons wird geprüft, ob avahi-daemon und dbus laufen, andernfalls werden sie gestartet.
* Bei der Installation der Abhängigkeiten werden avahi-daemon und dbus auf enabled gesetzt, falls nötig.
* Verschiedene Korrekturen, Vereinfachungen und Optimierungen.
    

