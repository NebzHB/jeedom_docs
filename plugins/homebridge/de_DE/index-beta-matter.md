---
layout: default
lang: de_DE
title: Homebridge-Plugin
description: Dokumentation des Homebridge-Plugins
---

>**Wenn Sie HomeKit-Geräte aus dem Netzwerk in Jeedom einbinden möchten, ist dies nicht das richtige Plugin: Verwenden Sie in diesem Fall [#plugin-hkControl](https://nebzhb.github.io/jeedom_docs/plugins/hkControl/fr_FR/){:target="_blank" rel="noopener"}!!**

Vorstellung von Homebridge
=======================

*Das Homebridge-Plugin* ist ein Daemon, mit dem Sie ein Hausautomationssystem über den Sprachassistenten Siri unter iOS steuern können. HomeKit gibt es seit iOS 8, wirklich nutzbar ist es aber erst seit iOS 10 mit der App „Home“.

![homekit-logo](../images/homekit-logo.jpg)

Das Homebridge-Plugin von Jeedom stellt also Jeedom-Geräte bereit, die als mit dem *HomeKit*-Protokoll kompatibles Zubehör erscheinen.

Es kann sie auch in *Matter* bereitstellen, dem gemeinsamen Standard von Apple, Google, Amazon und Samsung: Ihre Jeedom-Geräte lassen sich dann auch über **Google Home**, **Amazon Alexa**, **Samsung SmartThings** oder jede andere kompatible App steuern. Siehe [Jeedom zu Matter hinzufügen](#jeedom-zu-matter-hinzufügen).

>Homebridge wird von Apple nicht offiziell unterstützt. Apple kann dieses Protokoll jederzeit sperren.

Was kann man mit Homebridge machen?
---------------------------------

![schemaHomebrdige](https://market.jeedom.com/filestore/market/plugin/images/homebridge_screenshot1.png)

Homebridge lässt sich mit einer HomeKit-kompatiblen App (Home oder Eve) oder mit dem Sprachassistenten Siri verwenden.

Seit iOS 10 lassen sich HomeKit-kompatible Geräte mit der App „Home“ steuern (standardmäßig in iOS enthalten). Es gibt auch die App Eve, die deutlich mehr generische Typen anzeigt und für einige davon auch Diagramme (wenn die Option in der Plugin-Konfiguration aktiviert ist)

![cuisine-homekit](../images/cuisine-01.png) ![cuisine-homekit](../images/salon-01.png) ![cuisine-homekit](../images/salle-de-bain-01.png)

Die Geräte lassen sich nach Räumen ordnen. Zubehör kann auch als Favorit auf der Startseite angezeigt werden. Eine eigene Seite zeigt den Zustand des gesamten Zubehörs.

![piece-homekit](../images/piece-homekit.jpg) ![piece-homekit](../images/accueil-01.png) ![etat](../images/etat.png)

Viele Zubehörarten werden unterstützt.

![garage-homekit](../images/acchb.png)

Auch Siri kann genutzt werden: Siri beantwortet Fragen und führt Aktionen aus.  

![siri-01](../images/siri-01.jpg) ![siri-02](../images/siri-02.jpg)

Das Plugin unterstützt Szenarien. Sie können direkt in der App „Home“ von Apple ausgeführt werden.

HomeKit hat den Vorteil, dass es auch von unterwegs funktioniert. Einzige Voraussetzung: Sie benötigen eine Steuerzentrale.
Apple TV und HomePod können als Steuerzentrale dienen (das iPad seit der neuen HomeKit-Architektur von 16.2 nicht mehr). Dazu müssen sie mit demselben iCloud-Account angemeldet sein.
>Für einen optimalen Betrieb empfiehlt sich ein Apple TV oder HomePod als Steuerzentrale. Da diese Geräte am Stromnetz hängen, sind sie deutlich zuverlässiger.

>HomeKit ist der offizielle Name des von Apple entwickelten Protokolls. Homebridge ist sein Open-Source-Gegenstück, entwickelt von nfarina. Er hat das Projekt HAP-NodeJS erweitert, den Motor von Homebridge.

Installation und Aktivierung des Homebridge-Plugins
==============================================

Das Homebridge-Plugin wird über den Jeedom Market installiert.

![pluginHB](../images/pluginHB.png) ![pluginHB](../images/pluginHB2.png)

Nach der Installation aktivieren Sie das Plugin mit einem Klick auf "Aktivieren".

![activationHB](../images/activationHB.png)

Installation der Abhängigkeiten
----------------------------

Jeedom installiert die Abhängigkeiten automatisch innerhalb von 5 Minuten. Bei Bedarf werden sie auch bei einem Plugin-Update neu installiert.

![installationDep](../images/installationDep.png)

*Die Installationsdauer der Abhängigkeiten hängt von der verwendeten Hardware ab.*

Sobald die Abhängigkeiten installiert sind, startet der Daemon (innerhalb von 5 Minuten). Ist der Status nicht "OK", klicken Sie auf "(Re) Anfang".

>**Jeedom im Docker-Container**: Der Container muss das Netzwerk *host* verwenden, sonst findet die App „Home“ die Bridge nicht (für Matter eignet sich auch ein *macvlan*-Netzwerk mit aktiviertem IPv6). Läuft im Container kein systemd, startet und überwacht das Plugin Homebridge selbst (ebenso D-Bus und avahi): Es muss nichts konfiguriert werden.

![demon-homebridge](../images/demon-homebridge.png)

Abhängigkeiten manuell aktualisieren
------------------------------------

Um die Abhängigkeiten manuell zu aktualisieren, klicken Sie auf "Beleben".

![dependances-homebridge](../images/dependances-homebridge.png)

LOG-Dateien
------------

Mit den Log-Dateien lassen sich die internen Abläufe des Prozesses und sein Zusammenspiel mit der Umgebung Schritt für Schritt nachvollziehen.

Diese Dateien können bei einer Fehlfunktion des Plugins nötig sein.

![log](../images/log.png)

* Homebridge: zeichnet die gesamte Kommunikation mit dem Homebridge-Daemon auf.

* Homebridge_daemon: zeichnet die Aktionen von Homebridge auf (wenn ein Zubehör z. B. an Homebridge gesendet wird, aber nicht in der App „Home“ erscheint, ist hier nachzusehen).

* Homebridge_dep: zeichnet alle Schritte der Installation der Abhängigkeiten auf (ein Blick hilft z. B., wenn der Daemon nicht startet).

* Homebridge_start: enthält das Protokoll der Geräteerstellung in HomeKit und kann zeigen, warum ein Gerät in HomeKit nicht oder nicht richtig erscheint

* Homebridge_historique: hält von einem Start des Daemons zum nächsten das Datum der Änderungen fest, die sich auf Homebridge auswirken können. So lässt sich nachvollziehen, warum ein Zubehör seinen Raum verlassen hat oder nicht mehr wie vorher funktioniert. Er wird auch in DebugInfo angezeigt, das Neueste zuerst.
  * In „Home“ hinzugefügtes, entferntes oder neu erstelltes Zubehör, mit dem Grund (abgewählt, deaktiviert, Name geändert…).
  * Generische Typen, Einstellungen der Befehle (Invertierung, Minimum, Maximum…) und Einstellungen im Fenster des Raums (Garage, Luftqualität, Tasten, Modi…).
  * Konfiguration des Plugins (ohne Codes und Passwörter) und installierte Versionen.
  * Er dient nur zur Information: Räume und Automationen werden von Apple gespeichert, das Plugin kann sie nicht wiederherstellen. Die Werte der Befehle stehen nicht darin, sie sind im Verlauf von Jeedom.

* DebugInfo: Das ist eigentlich kein Log, sondern Debug-Informationen, die bei der Diagnose Ihres Problems helfen können. Stellen Sie dazu die Daemon-Logs auf "Debug" oder "Info" und aktualisieren Sie das Fenster (F5). Neben "Konfiguration" erscheint dann im Homebridge-Plugin das Symbol DebugInfo. Klicken Sie einfach darauf.
  * Oben fasst eine Übersicht den Stand des Banners der Konfigurationsseite zusammen (Probleme, Versionen, Anzahl des Zubehörs).
  * Jede Kategorie lässt sich per Klick aufklappen und hat eine eigene Schaltfläche zum Kopieren; die langsamsten (Avahi, Homebridge-Cache…) füllen sich einige Sekunden nach dem Öffnen.
  * Das Feld *Geräte filtern* (Name oder ID) zeigt nur das betreffende Gerät, seine Befehle, seinen Raum und sein Zubehör im Homebridge-Cache.
  * Der *Homebridge-Cache* wird zusammengefasst (eine Zeile pro Zubehör); filtern Sie, um ein Zubehör vollständig zu sehen, oder nutzen Sie *Download* für die ganze Datei.
  * *Für das Forum kopieren* bereitet eine Nachricht vor, die Sie unverändert im Forum einfügen können, eine Kategorie pro aufklappbarem Block; mit einem Filter werden nur die Daten des gefilterten Geräts kopiert.
  * Passwörter, Tokens, Schlüssel und die PIN werden maskiert, und die Kopplungscodes (letzter Abschnitt) werden nie für das Forum kopiert.

![ExempleDebugInfo](../images/debugInfo.png)

Konfiguration des Homebridge-Plugins
=================================

Erstellen der Homebridge-Bridge
--------------------------

Um die Homebridge-Bridge zu erstellen, gehen Sie in den Bereich "Management" und klicken auf "Konfiguration".

![gestion](../images/gestion.png)

Die Konfigurationsseite ist in Abschnitte gegliedert: oben das Statusbanner, dann **Kopplung**, **Optionen**, **Werkzeuge** und **Fehlerbehebung** (eingeklappt, zum Öffnen auf den Titel klicken).

![page-configuration](../images/hb2-matter-page-configuration.png)

### Statusbanner

Oben auf der Seite zeigt das Banner, ob Homebridge funktionieren kann. Seine Farbe richtet sich nach dem schwerwiegendsten Problem:

* grün, *Alles ist in Ordnung*;
* orange, *Zu überprüfen*;
* rot, *Problem* (oder *Probleme*, wenn es mehrere gibt).

Alle gefundenen Probleme sind darunter aufgelistet, vom schwerwiegendsten zum geringsten, mit rotem oder orangefarbenem Symbol. Wo möglich, lässt sich das Problem direkt per Schaltfläche beheben (*Den Daemon neu starten*, *Avahi neu starten*). Ist der Daemon gestoppt, starten Sie ihn mit der Schaltfläche im Jeedom-Bereich **Dämon** direkt darüber. Das Banner prüft unter anderem:

* die interne Adresse von Jeedom (ungültig oder https) und ob Jeedom Homebridge antwortet (IP-Whitelist);
* ob der Daemon läuft, nicht in einer Schleife neu startet und Homebridge nicht abstürzt;
* ob homebridge-jeedom antwortet, und wie schnell;
* die **Anzahl des Zubehörs** der Bridge: HomeKit akzeptiert höchstens 149, darüber wird die Bridge abgelehnt;
* **noch nicht übernommene Änderungen** (Optionen, Plattformen, Geräte, generische Typen, Räume, an Homebridge gesendete oder nicht gesendete Geräte…): Starten Sie den Daemon neu, um sie zu übernehmen;
* ob avahi und D-Bus laufen: Ohne sie wird die Bridge nicht im Netzwerk bekannt gegeben und die App „Home“ findet sie nicht;
* Fehler der letzten Stunde in den Logs homebridge und homebridge_daemon sowie ein eventuelles Scheitern der letzten Installation der Abhängigkeiten (Log homebridge_dep);
* ob Config-UI-X antwortet;
* für **Matter**: IPv6 auf der Netzwerkschnittstelle von Jeedom aktiv, Netzwerk des Docker-Containers, Steuerzentralen (HomePod, Apple TV) über IPv6 erreichbar, Systemzeit synchronisiert und Matter-Bridge gestartet (siehe [Das Netzwerk](#das-netzwerk));
* neue verfügbare Abhängigkeiten, GMP, Speicher;
* zur Information: ob das integrierte Debugging von Homebridge, das Terminal von Config-UI-X oder das Debug-Log des Plugins noch aktiviert ist.

Unter den Meldungen fassen kleine Plaketten den Zustand zusammen (Details beim Überfahren mit der Maus):

* die Adresse, über die Homebridge Jeedom erreicht (127.0.0.1, auf demselben Rechner), die Antwortzeit von homebridge-jeedom und die Anzahl des Zubehörs der Bridge mit einer Anzeige (grün, orange kurz vor 149, darüber rot);
* die Versionen von Homebridge, Config-UI-X, Node.js (das in Homebridge integrierte) und homebridge-jeedom, letztere orange, wenn eine neue Version verfügbar ist.

Reine Informationen (Log im Debug-Modus, aktives Config-UI-X-Terminal…) erscheinen als blaue Plaketten rechts vom Titel.

Banner und Kopplungsstatus aktualisieren sich alle 5 Sekunden von selbst (die aufwendigsten Prüfungen jede Minute): Nach einer Korrektur oder einer Kopplung vom iPhone aus muss die Seite nicht neu geladen werden.

Diese Prüfungen erscheinen auch auf der Jeedom-Seite **Gesundheit** (Zeilen *Interner Zugriff auf Jeedom*, *Zubehör auf der HomeKit-Bridge* und *Homebridge-Steuerung*, ohne die reinen Informationen) und in den Debug-Informationen (Infoseite des Plugins und die von der Schaltfläche *Community* vorbereitete Nachricht).

### Kopplung

Um die Bridge zu erstellen, genügen ein Name und ein "PIN"-Code. Die Matter-Bridge wird gleichzeitig mit eigenen Codes erstellt.

![homekit-non-appaire](../images/hb2-homekit-non-appaire.png)

* *Name Homebridge*: der Name der Homebridge-Bridge (HomeKit und Matter). Er muss im Netzwerk eindeutig sein.


>Eine Änderung des Homebridge-Namens kann dazu führen, dass die Bridge in der App „Home“ entfernt und neu hinzugefügt werden muss (Räume, Szenen und Automationen sind neu anzulegen), ebenso in Ihren Matter-Apps: Ist die Bridge bereits gekoppelt, weist beim Ändern des Namens eine Bestätigung darauf hin.

* Der Block **HomeKit** zeigt die *Homebridge PIN* und den *QR-Code* der Bridge: Beides lässt sich mit dem iPhone in der App „Home“ scannen (+ > Gerät hinzufügen).

* *Homebridge PIN*: Hier lässt sich der PIN-Code von Homebridge anpassen (Format XXX-XX-XXX). Eine Änderung ist nicht nötig und erhöht die Sicherheit nicht.

* Neben dem Titel HomeKit zeigt ein Etikett, ob die Bridge schon in der App „Home“ hinzugefügt wurde: grün *Gekoppelt* oder grau *Noch nicht gekoppelt*. Nach der Kopplung erscheint unter PIN und QR-Code ein Hinweis: Zusätzliche Kameras, Plattformen und Zubehör werden mit der PIN hinzugefügt, nicht mit dem QR-Code.

![homekit-appaire](../images/hb2-homekit-appaire.png)

* Der Block **Matter** daneben zeigt den *Code für die manuelle Kopplung* und den *QR-Code* der Matter-Bridge, zur Verwendung in Google Home, Amazon Alexa, Samsung SmartThings… Diese Codes erstellt Homebridge, sie lassen sich nicht ändern. Das Etikett zeigt, ob die Bridge bereits gekoppelt ist und mit wie vielen Controllern, und Plaketten unter den Codes zeigen, mit welchen. Siehe [Jeedom zu Matter hinzufügen](#jeedom-zu-matter-hinzufügen).

![matter-appaire](../images/hb2-matter-appaire.png)


>Für HomeKit akzeptiert Apple folgende PINs nicht: 000-00-000, 111-11-111 -> 999-99-999, 123-45-678, 876-54-321. Nach einer Änderung müssen die HomeKit-Apps neu eingerichtet werden.

### Optionen

* *Homebridge-Schnittstelle(n)*: Wird angezeigt, wenn Jeedom mehrere Netzwerkschnittstellen hat (oder bereits eine ausgewählt war), eine pro Zeile mit ihrer IP-Adresse: die Schnittstelle(n), auf denen Homebridge lauscht. Wählen Sie keine aus, entscheidet Homebridge für Sie. Bei mehreren Achtung vor Schleifen. Eine ausgewählte Schnittstelle, die nicht mehr existiert, wird rot angezeigt (*fehlt*), damit Sie sie abwählen können.

* *Neue Jeedom-Geräte standardmäßig in Homebridge senden*: Ist dieses Kästchen nicht aktiviert, wird ein neu in Jeedom angelegtes Gerät beim nächsten Neustart des Daemons nicht zu Homebridge hinzugefügt. Sie müssen dann das Kästchen vor dem Gerätenamen selbst aktivieren (siehe nächstes Kapitel). Standardmäßig aktiviert, wie im bisherigen Verhalten.

* *Diagramme in Eve aktivieren*: Zeichnet Daten auf, damit sie in Eve als Diagramme angezeigt werden können. (Keine Unterstützung) Funktioniert für: Temperatur, Luftfeuchtigkeit, Luftdruck, Helligkeit, Luftqualität, Bewegung, Tür/Fenster, Licht, Schalter, Szenario, Leistung und Thermostat. Ein Gerät mit mehreren Sensoren zeigt alle seine Diagramme an. Die Diagramme wurden durch Reverse Engineering der Elgato-Eve-Komponenten entwickelt, es kann zu Unstimmigkeiten kommen. Es werden nur Daten erfasst, während der Homebridge-Daemon läuft; einzelne Werte können also fehlen. Die Diagramme dienen nur zur Information.

* *Das integrierte Debugging von Homebridge und seinen Plugins aktivieren*: sehr ausführlich, nur zur Diagnose aktivieren. Schaltet den vollständigen Debug-Modus von Homebridge und den anderen Plugins ein (Modus DEBUG=* von Homebridge, ein Neustart des Daemons ist nötig). Er ist vom Log-Level des Plugins getrennt, damit das Log auch im Debug-Modus lesbar bleibt.

* *Interne Matter-Protokolle anzeigen*: Fügt dem Log homebridge_daemon die internen Meldungen der Matter-Engine von Homebridge hinzu (Zeilen `[Matter/...]`). Sehr ausführlich, nur zur Diagnose aktivieren. Ist es deaktiviert, werden nur Fehler angezeigt. Ein Neustart des Daemons ist nötig.

* *Terminal in Config-UI-X aktivieren*: gibt über die Oberfläche von Config-UI-X Zugriff auf ein Terminal (Shell). Sicherheitsrisiko: nur bei Bedarf aktivieren.

### Werkzeuge

* *Config-UI-X öffnen*: Öffnet die (vorinstallierte und konfigurierte) Oberfläche homebridge-config-ui-x in einem neuen Tab, nach einem Hinweis, was übernommen wird und was nicht. Dort vorgenommene Änderungen werden beim nächsten Neustart von Homebridge übernommen, außer:
  * die Homebridge-Bridge (Name, PIN, Matter…): auf der Konfigurationsseite des Plugins zu ändern;
  * das Plugin homebridge-jeedom, das vom Jeedom-Plugin verwaltet wird;
  * das Plugin Config-UI-X selbst;
  * das Update von Homebridge, von dem dringend abgeraten wird (es installiert ein zweites Homebridge auf Ihrem System): Installieren Sie stattdessen die Abhängigkeiten des Plugins neu; falls Sie es doch getan haben, bringen sie alles wieder in Ordnung;
  * wenn Sie das Plugin hkControl verwenden, die Bridges der über Homebridge bereitgestellten Geräte (Plattform HkControl): Sie werden bei jedem Neustart neu erstellt, ändern Sie sie in hkControl (*Exposer via Homebridge*).

  Config-UI-X ist nur aus Ihrem lokalen Netzwerk erreichbar (Port 33221). Wenn die Oberfläche nicht erscheint, versuchen Sie es mit http://IhreIP:33221/

> **WICHTIG**: Die Oberfläche von Config-UI-X verlangt immer eine Anmeldung (die Option zum Deaktivieren der Authentifizierung wurde entfernt: Diese Oberfläche ist aus Ihrem gesamten Netzwerk erreichbar und kann Homebridge verändern). Wenn Sie sich noch nie angemeldet haben, gilt standardmäßig: Benutzer admin und Passwort admin. **Ändern Sie dieses Passwort** in Config-UI-X, Drei-Punkte-Menü oben rechts > Benutzerkonten. Waren Sie bereits angemeldet, bleibt Ihr Cookie gültig, bis Sie sich abmelden.

* *Plugins für Homebridge*: Hier installieren und verwalten Sie weitere Homebridge-Plugins (npm-Module homebridge-xxx). Lesen Sie vor dem Hinzufügen die Dokumentation des jeweiligen Plugins. Das Fenster zeigt die verwendeten Versionen von Node.js und Homebridge, dann:
  * *Ein Plugin installieren*: Geben Sie den Namen ein (`xxx`, `homebridge-xxx` oder `@autor/homebridge-xxx`) und klicken Sie auf *Suchen*. Eine Karte zeigt die neueste Version, die Beschreibung, Links zur npm-Seite und zu GitHub und ob es sich als kompatibel mit Ihrem Node.js und Homebridge ausweist. Klicken Sie dann auf *Installieren*;
  * *Installierte Plugins*: eine Karte pro Plugin mit Version, npm-/GitHub-Links, Beschreibung und der Schaltfläche *Deinstallieren*. Updates werden beim Öffnen automatisch geprüft („Überprüfung…“ neben der Version, npm ist langsam): Der Kartenrand wird grün, wenn das Plugin aktuell ist, orange, wenn es eine neue Version gibt; nur dann erscheint die Schaltfläche *Update*. *Nach Updates suchen* startet die Prüfung erneut;
  * *Konfigurieren* (bei Plugins, die ein Formular anbieten, also den meisten): Öffnet die Seite Plugins von Config-UI-X, wo das Plugin per Formular konfiguriert wird, einfacher als JSON einzufügen (nur im lokalen Netzwerk). Nach der Installation eines solchen Plugins bietet das Fenster direkt an, Config-UI-X zu öffnen; starten Sie nach der Konfiguration den Daemon neu. Das Einfügen der Konfiguration unter *Plattformen und Zubehör* bleibt möglich;
  * während einer Installation, Aktualisierung oder Deinstallation weist ein Kasten „Installation von …“ darauf hin: Schließen Sie das Fenster nicht, das kann mehrere Minuten dauern;
  * wird das Plugin bei der Deinstallation von einer zusätzlichen Plattform oder einem Zubehör verwendet, weist die Bestätigung darauf hin und bietet an, auch dessen Konfiguration zu löschen (ohne das Plugin ignoriert Homebridge sie oder startet nicht);
  * unten in kleiner Schrift: die vom Jeedom-Plugin verwalteten Plugins (homebridge-jeedom, Config-UI-X…), die mit den Abhängigkeiten aktualisiert werden.

  Nach einer Installation oder Deinstallation bietet das Fenster an, den Daemon neu zu starten.

* *Plattformen und Zubehör*: Öffnet ein Fenster mit zwei Reitern, *Plattformen* und *Zubehör*. Jede Konfiguration (aus der Dokumentation des jeweiligen Plugins: z. B. homebridge-camera-ffmpeg oder homebridge-nest für eine Plattform, homebridge-freemote für ein Zubehör) steht in einem eigenen Block:
  * der Titel des Blocks zeigt seinen Namen und das zuständige Plugin, wenn es erkannt wird („wahrscheinlich“, wenn es nur anhand des Namens vermutet wird);
  * jeder Block wird bei der Eingabe geprüft: ungültiges JSON, ganzes Array `"platforms"` statt des darin enthaltenen Objekts eingefügt, Plattform im Reiter Zubehör eingefügt (oder umgekehrt)…;
  * *Formatieren* rückt das JSON neu ein, der Pfeil klappt den Block ein oder aus, der Papierkorb löscht ihn;
  * *Plattform hinzufügen* (oder *Zubehör hinzufügen*) erstellt einen neuen leeren Block;
  * bietet das Plugin ein Formular an, öffnet es die Schaltfläche *In Config-UI-X konfigurieren* des Blocks: Das ist oft einfacher. In Config-UI-X Gespeichertes wird hier beim Neustart des Daemons übernommen.

  *Speichern* sichert beide Reiter (nicht möglich, solange ein Block fehlerhaft ist) und bietet dann an, den Daemon neu zu starten.

>Diese beiden Werkzeuge sind fortgeschrittene Funktionen ohne Support: Vor dem Öffnen wird eine Bestätigung verlangt.

* *Kameras importieren* (nur sichtbar, wenn eines dieser Plugins installiert ist): Importiert die Kameras automatisch in die zusätzlichen Plattformen (BETA, bitte prüfen):
  * *Aus dem Plugin Camera*: Bei der Kamera muss das Feld "Stream-URL" ausgefüllt sein;
  * *Aus dem Plugin Hikvision*;
  * *Von Synology Surveillance Station*.

>Der Import kann ein Duplikat erzeugen, wenn Sie die Kamera schon zuvor eingebunden haben; eine einmal importierte Kamera wird durch diesen Import nicht mehr verändert (dank der "serialNumber").

>Nur für erfahrene Benutzer. Für diese zusätzlichen Plugin-Konfigurationen und Importe gibt es keinen Support.

### Fehlerbehebung

Die Reparatur-Schaltflächen sind nicht sofort sichtbar: Der Abschnitt ist unten auf der Seite eingeklappt; **klicken Sie auf *Fehlerbehebung*, um ihn aufzuklappen** und die Schaltflächen anzuzeigen (siehe unten im Screenshot der Konfigurationsseite am Anfang dieses Kapitels).

* *Reparieren*: Erstellt die HomeKit-Bridge neu: neue Kennung, neuer Name („Jeedom Repaired xx“), Zubehör-Cache gelöscht. Die PIN ändert sich nicht. Auch die Matter-Bridge wird neu erstellt, mit einem neuen QR-Code. Eine Bestätigung erklärt, was passieren wird.


>Entfernen Sie zuerst die Bridge aus der App „Home“ (Einstellungen des Zuhauses > Bridges) und die Matter-Bridge aus jeder App, in der sie hinzugefügt wurde. Fügen Sie sie nach der Reparatur wieder hinzu (QR-Code oder PIN) und ordnen Sie Ihr Zubehör wieder den Räumen zu: Die HomeKit-Szenen und -Automationen, die es verwendeten, müssen neu angelegt werden.

>**Behalten Sie den neuen Namen der Bridge** nach der Reparatur bei und tragen Sie unter *Name Homebridge* nicht den alten Namen ein. Im Netzwerk meldet sich die Bridge mit ihrem Namen (Bonjour/mDNS), und das iPhone merkt sich diese Meldung eine Zeit lang. Übernimmt die neue Bridge den alten Namen, kann die App „Home“ sie mit der alten verwechseln: Das Hinzufügen schlägt fehl oder die Bridge wird nicht gefunden. Ein neuer Name zwingt alle Geräte, die neue Meldung zu übernehmen. In der App „Home“ können Sie die Bridge danach gefahrlos umbenennen: Im Netzwerk ändert das nichts.

* *Reparieren & neu installieren*: Repariert wie *Reparieren* (neue Kennung, neuer beizubehaltender Name, Cache gelöscht) und installiert dann Homebridge und seine Abhängigkeiten vollständig neu.

>Nur auf Empfehlung eines Forumsmitglieds durchführen; die Bridge muss aus der App "Home" entfernt werden.

* *Neu installieren*: Installiert Homebridge vollständig neu, OHNE die Bridge anzutasten (Kennungen und Cache bleiben erhalten).

>Nur auf Empfehlung eines Forumsmitglieds durchführen

* *Matter reparieren*: Erstellt nur die Matter-Bridge neu (Matter-Cache gelöscht, neuer QR-Code). Die HomeKit-Bridge bleibt unberührt. Der Daemon startet innerhalb von 5 Minuten neu, oder Sie starten ihn von Hand.

>Entfernen Sie zuerst die Matter-Bridge aus jeder App, in der sie hinzugefügt wurde (Google Home, Alexa, Home…), und auf dem iPhone unter Einstellungen > Allgemein > Matter-Zubehör. Fügen Sie sie danach mit dem neuen QR-Code wieder hinzu.


Sind die Felder *Name Homebridge* und *Homebridge PIN* richtig ausgefüllt, schließen Sie die Konfiguration mit **Speichern** ab. Der Daemon startet neu.


>Ein QR-Code wird automatisch erzeugt. Er erleichtert die Einbindung der Jeedom-Bridge in HomeKit. Siehe den Abschnitt "Jeedom zu HomeKit hinzufügen".

Zubehör und Szenarien zu Homebridge hinzufügen
------------------------------------

Die Geräte müssen manuell hinzugefügt werden: Klicken Sie auf der Plugin-Seite auf einen Raum.

Zu jedem Raum zeigt die Seite die Anzahl der an Homebridge **gesendeten** Geräte und Szenarien, nicht die Gesamtzahl im Raum. Was in Jeedom deaktiviert ist, wird nicht gesendet und daher nicht gezählt. Ein deaktivierter Raum ist grau und sendet nichts, weder Geräte noch Szenarien. Die Filter über den Räumen zeigen nur die zu überprüfenden, aktivierten oder deaktivierten an.

Die Markierungen eines Raums zeigen, wie viele Geräte beim letzten Start des Daemons betroffen waren: in **Rot** die mit Fehlern, in **Orange** die zu überprüfenden. Die Einzelheiten stehen im Raum. Während der Daemon startet, wird neben dem Titel ein Hinweis auf den laufenden Start angezeigt, und die Markierungen erscheinen am Ende.

Die Schaltfläche rechts neben der Suche wechselt zur Listenansicht: eine Zeile pro Raum, mit denselben Informationen in Spalten.

Oben im Fenster muss der Schalter **Raum an Homebridge gesendet** aktiviert sein. Daneben zeigt eine Übersicht die Anzahl der Geräte, die an Homebridge gesendeten, die mit Warnungen und die ohne generischen Typ. Das Suchfeld (Gerätename, Pseudonym oder Befehlsname) und der Filter (*Alle*, *Gesendet*, *Nicht gesendet*, *Mit Warnmeldungen*, *Ohne generischen Typ*) helfen, sich in einem großen Raum zurechtzufinden.

Jedes Gerät hat seine eigene Karte. Eingeklappt zeigt sie das Wesentliche:

* den Schalter **An Homebridge senden** (gilt für HomeKit und Matter);
* die Familien der gewählten generischen Typen (Licht, Rollladen, Steckdose…) und die Anzahl der Befehle mit generischem Typ;
* die Warnungen von Homebridge beim letzten Start des Daemons, zum Beispiel « Pas de type générique "Info/Lumière Etat" » (diese Meldungen sind auf Französisch: hier fehlt der generische Typ Info/Staatslicht): Die Karte wird dann orange (rot bei einem Fehler). Beim Überfahren der Warnplakette erscheint das Datum dieses Starts. Haben Sie das Gerät seitdem geändert, starten Sie den Daemon neu, um zu prüfen, ob die Warnung verschwunden ist.

Der Rand der Karte ist grün, wenn das Gerät gesendet wird, orange bei Warnungen, rot bei einem Fehler, grau ohne generischen Typ und blau, wenn es von hkControl verwaltet wird oder aus reverseHomebridge stammt. Solange eine Karte nicht gespeicherte Änderungen hat, ist ihr ganzer Rahmen orange. Die Familien, die Anzahl der typisierten Befehle und der Hinweis *Nicht gesendet* folgen Ihrer Auswahl, ohne auf das Speichern zu warten.

Über das Menü **⋮** der Karte können Sie **das Gerät in „Home“ umbenennen** (Pseudonym: Der Name wird direkt in der Kopfzeile der Karte bearbeitbar, Enter zum Bestätigen, Esc zum Abbrechen; Sie können auch auf das neben dem Namen angezeigte Pseudonym klicken), das Gerät in Jeedom öffnen oder seine Debug-Informationen kopieren. Ist das Gerät unter dem alten Namen schon in „Home“, wird es dort gelöscht und neu erstellt: Es erscheint dann in dem Raum, in dem sich die Bridge befindet. Dasselbe gilt, wenn das Gerät in Jeedom umbenannt wird und kein Pseudonym hat. In diesem Fall weist das Banner oben in der Plugin-Konfiguration vor dem Neustart des Daemons darauf hin (tragen Sie einfach den alten Namen als Pseudonym ein, um das Zubehör unverändert zu behalten), und das Erstellungsprotokoll zeigt es beim Start an.

Die Szenarien stehen unten im Fenster, jedes mit eigenem Schalter. In „Home“ werden sie zu Schaltern: Beim Einschalten starten Sie das Szenario, beim Ausschalten stoppen Sie es (falls es noch läuft). Der Schalter bleibt an, solange das Szenario läuft. Jedes Szenario zählt als ein Zubehör (höchstens 149 pro Bridge). In Matter erscheinen sie als Steckdosen.

Die Schaltfläche **Speichern** ist unten im Fenster immer sichtbar, mit der Anzahl der ausstehenden Änderungen. Schließen Sie das Fenster mit nicht gespeicherten Änderungen, weist eine Bestätigung darauf hin. Nach dem Speichern übernimmt die Schaltfläche **Den Daemon neu starten** Ihre Änderungen: Sobald Homebridge gestartet ist, lädt sich das Fenster von selbst neu, mit den Warnungen dieses neuen Starts.

>Wenn Sie etwas geändert haben, etwa einen generischen Typ, einen Parameter oder ein neues Zubehör, muss der Daemon unbedingt neu gestartet werden, damit Homebridge es übernimmt.

Konfiguration der generischen Typen
=================================

Allgemeines
----------

Wenn Sie auf die Karte eines Geräts klicken, erscheinen seine Befehle mit ihrem aktuellen Wert und ihrem generischen Typ, der für die Kommunikation zwischen Ihrem Jeedom und Homebridge verwendet wird. Bei einem Aktionsbefehl, der mit einem Zustand verknüpft ist (Feld *Wert* der Aktion in Jeedom), zeigt die Wertspalte den Namen dieses Zustands mit einer kleinen Kette davor.

Das Menü der generischen Typen zeigt unter **Empfehlungen** die zum Befehl passenden Typen (Info oder Aktion, binär, numerisch…) aus den am Gerät bereits gewählten Familien, jeweils mit ihrer Familie als Etikett. Danach folgen alle Typen nach Familie sortiert, die des Geräts zuerst; in jeder Familie stehen die passenden Typen oben, die anderen sind ausgegraut (aber weiterhin wählbar). Geben Sie einige Buchstaben ein, um einen Typ zu suchen. Homebridge-eigene Typen tragen das Etikett *Homebridge*.

Ist ein Aktionsbefehl mit seinem Zustand verknüpft (Feld *Wert* der Aktion in Jeedom) und gehören ihre generischen Typen nicht zur selben Familie (z. B. eine Aktion *Schalter* auf einen Zustand *Steckdose*), erscheint unter der Tabelle ein Hinweis. Jede Aktion wird nur mit ihrem eigenen Zustand verglichen: Ein Mehrfachrelais mit einer Leuchte und einer Steckdose bleibt stimmig.

Hat ein Gerät mehrere *Schalter Status*, muss jede Aktion *Schalter Taste Ein/Aus* ihren Zustand im Feld *Wert* haben: So weiß Homebridge, welchen Schalter sie steuert (die Reihenfolge der Befehle spielt keine Rolle). Eine Aktion ohne verknüpften Zustand zeigt in Orange „Kein verknüpfter Status“, und ein Hinweis unter der Tabelle erinnert daran.

Einige generische Typen haben zusätzliche Einstellungen (Alarm- oder Thermostatmodi, Zustände eines Tors oder einer Garage, Schwellenwerte der Luftqualität, Tasten eines programmierbaren Schalters, adaptive Beleuchtung): Sie erscheinen unter der Tabelle, sobald der betreffende Typ gewählt ist.

Die meisten generischen Typen sind bereits eingetragen. In manchen Fällen ist eine manuelle Konfiguration nötig (für das Plugin Virtuel oder wenn der Plugin-Entwickler sie nicht eingetragen hat).

Hier sind die verfügbaren generischen Typen:

Licht
----------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:---------:|-------------|
|Info/Staatslicht|`JA`|Binär<br/>0 = Aus<br/>1 = Ein<br/>oder, wenn ein einziger Befehl Zustand und Helligkeit liefert, die Helligkeit:<br/>0-100 oder 0-99 oder 0-255<br/>(je nach Maximum von Action/Lichtschieber)<br/>0 = Aus<br/>ungleich 0 = Ein|
|Info/Lichthelligkeit|`NEIN`|Helligkeit<br/>0-100 oder 0-99 oder 0-255<br/>(je nach Maximum von Action/Lichtschieber)<br/>Mit Info/Staatslicht auf dem binären Befehl|
|Action/Lichtschieber|`Wenn dimmbar`|Verweis auf Info/Lichthelligkeit<br/>(oder Info/Staatslicht, wenn ein einziger Befehl Zustand und Helligkeit liefert)|
|Action/Lichtknopf an|`JA`|Verweis auf Info/Staatslicht|
|Action/Lichtknopf aus|`JA`|Verweis auf Info/Staatslicht|
|Info/Helle Farbe|`NEIN`|Format #RRGGBB|
|Action/Helle Farbe|`Wenn Info/Helle Farbe`|Verweis auf Info/Helle Farbe|
|Info/Lichttemperatur Farbe|`NEIN`|Mired (<=500) oder Kelvin (>500)|
|Action/Lichttemperatur Farbe|`Wenn Info/Lichttemperatur Farbe`|Verweis auf<br/>- Info/Lichttemperatur Farbe<br/>Min. & Max. erforderlich|
|Action/Licht umschalten|`NICHT verwendet`|N/A|
|Action/Lichtmodus|`NICHT verwendet`|N/A|

`(Erklärung siehe Beispiele in 9.1)`

Steckdosen
----------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|----------------|:-----------:|------------|
|Info/Zustandsstecker|`JA`|0 = Aus<br/>1 = Ein|
|Action/Taste an der Buchse|`JA`|Verweis auf Info/Zustandsstecker|
|Action/Button Off-Buchse|`JA`|Verweis auf Info/Zustandsstecker|
|Info/Steckdose In Verwendung|`NEIN`|0 = Nicht in Verwendung<br/>1 = In Verwendung<br/>Falls nicht vorhanden: aus Info/Elektrische Energie abgeleitet (> 1 W)|
|Action/Schiebebuchse|`NICHT verwendet`|N/A|

Ventilator
----------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|----------------|:-----------:|------------|
|Info/Ventilator Status|`JA`|0 = Aus<br/>1 = Ein<br/>oder Prozentwert bei Drehzahlregelung|
|Action/Ventilator Taste Ein|`JA`|Verweis auf Info/Ventilator Status|
|Action/Ventilator Taste Aus|`JA`|Verweis auf Info/Ventilator Status|
|Action/Ventilator Drehgeschwindigkeit|`NEIN`|0-100<br/>Verweis auf Info/Ventilator Status|

Ventile
----------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|----------------|:-----------:|------------|
|Info/Wasserhahn Status|`JA`|0 = Aus<br/>1 = Ein|
|Action/Wasserhahn Taste Ein|`JA`|Verweis auf Info/Wasserhahn Status|
|Action/Wasserhahn Taste Aus|`JA`|Verweis auf Info/Wasserhahn Status|

|Generischer Typ  | Erforderlich | Mögliche Werte |
|----------------|:-----------:|------------|
|Info/Bewässerung Status|`JA`|0 = Aus<br/>1 = Ein|
|Action/Bewässerung Taste Ein|`JA`|Verweis auf Info/Bewässerung Status|
|Action/Bewässerung Taste Aus|`JA`|Verweis auf Info/Bewässerung Status|

|Generischer Typ  | Erforderlich | Mögliche Werte |
|----------------|:-----------:|------------|
|Info/Generisches Ventil Status|`JA`|0 = Aus<br/>1 = Ein|
|Action/Generisches Ventil Taste Ein|`JA`|Verweis auf Info/Generisches Ventil Status|
|Action/Generisches Ventil Taste Aus|`JA`|Verweis auf Info/Generisches Ventil Status|
|Action/Generisches Ventil Dauer|`NEIN`|0-3600 Sekunden|
|Info/Generisches Ventil Verbleibende Zeit|`NEIN`|0-3600 Sekunden|

Schalter
----------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|----------------|:-----------:|------------|
|Info/Schalter Status|`JA`|0 = Aus<br/>1 = Ein|
|Action/Schalter Taste Ein|`JA`|Verweis auf Info/Schalter Status|
|Action/Schalter Taste Aus|`JA`|Verweis auf Info/Schalter Status|

Taster
----------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|----------------|:-----------:|------------|
|Action/Druckknopf|`NEIN`|Typ = "Standard" in Jeedom|

Rollläden
--------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Statusfenster|`NEIN, aber nur ein Zustand`|Wenn binär:<br/>0 = Geschlossen<br/>1 = Offen<br/>Wenn binär invertiert:<br/>1 = Geschlossen<br/>0 = Offen<br/>Wenn numerisch:<br/>Min. des Schiebereglers (sonst 0) = Geschlossen <br/>Max. des Schiebereglers (sonst 100) = Offen|
|Info/Rollladen Status Geschlossen|`NEIN, aber nur ein Zustand`|Wenn binär:<br/>1 = Geschlossen<br/>0 = Offen<br/>Wenn binär invertiert:<br/>0 = Geschlossen<br/>1 = Offen<br/>Wenn numerisch:<br/>Min. des Schiebereglers (sonst 0) = Offen<br/>Max. des Schiebereglers (sonst 100) = Geschlossen|
|Action/Up Button-Bereich|`Wenn Ab`|Ohne Zustand -> Schalter<br/>Mit Zustand: Verweis auf Info/Statusfenster|
|Action/Unteres Schaltflächenfenster|`Wenn Auf`|Ohne Zustand -> Schalter<br/>Mit Zustand: Verweis auf Info/Statusfenster|
|Action/Stop Button Pane|`NEIN`|Ohne Zustand -> Schalter<br/>Mit Zustand: Stopptaste, nur in Matter verwendet|
|Action/Schieberegler|`Wenn allein`|Verweis auf Info/Statusfenster|
|Info/Rollladen Status Horizontale Neigung|`NEIN`|Winkel 0->90°|
|Action/Rollladen Slider Horizontale Neigung|`Wenn H-Neigungszustand`|Winkel 0->90°<br/>über Min./Max. des Schiebereglers änderbar|
|Info/Rollladen Status Vertikale Neigung|`NEIN`|Winkel 0->90°|
|Action/Rollladen Slider Vertikale Neigung|`Wenn V-Neigungszustand`|Winkel 0->90°<br/>über Min./Max. des Schiebereglers änderbar|

Außenjalousien (BSO)
----------

Noch nicht unterstützt (aber mit normalen Rollläden und den Neigungen möglich)

Motorisierte Fenster
-------------------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Motorisiertes Fenster Status|`JA`|0 = Geschlossen<br/>100 = Offen|
|Action/Motorisiertes Fenster Auf|`Wenn Ab`|Verweis auf Info/Motorisiertes Fenster Status|
|Action/Motorisiertes Fenster Ab|`Wenn Auf`|Verweis auf Info/Motorisiertes Fenster Status|
|Action/Motorisiertes Fenster Slider|`Wenn allein`|Verweis auf Info/Motorisiertes Fenster Status|

Heizung mit Steuerleitung (Pilotdraht)
---------------------

Verwenden Sie das Plugin Thermostat.

Schlösser
--------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Staatssperre|`JA`|0 = Nicht gesichert (entriegelt)<br/>1 = Gesichert (verriegelt)|
|Action/Sperrtaste offen|`JA`|Verweis auf Info/Staatssperre|
|Action/Sperrtaste Schließen|`NEIN`|Verweis auf Info/Staatssperre|

Alarm
------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Zustandsalarm|`JA`|1 = Ausgelöst<br/>(hat Vorrang vor dem Aktivstatus und den Modi)|
|Info/Statusalarm aktiviert|`JA`|0 = Unscharf<br/>(hat Vorrang vor den Modi)|
|Info/Modusalarm|`JA, wenn einem HomeKit-Modus zugeordnet`<br/>`sonst NEIN`|Exakt der Name eines Action/Modusalarm<br/> zuzuordnen zu Nacht, Anwesend oder Abwesend|
|Action/Bewaffneter Alarm|`JA`|Schaltet den Alarm scharf|
|Action/Alarm ausgelöst|`JA`|Schaltet den Alarm unscharf|
|Action/Modusalarm|`NEIN`|Einem HomeKit-Modus zuzuordnender Modus (max. 3)|

Sirenen
-------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Staatssirene|`JA`|Nicht 1 = Klingelt nicht<br/>1 = Klingelt|

Türklingel
-------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Türklingel Status|`JA`|Nicht 1 = Klingelt nicht<br/>1 = Klingelt|

> Die Türklingel erscheint in „Home“ als "Nicht unterstützt", das ist normal. Wenn Sie HomePods haben, klingeln diese beim Auslösen. Bei mehreren können Sie in der App „Home“ wählen, welche klingeln: am HomePod unter "Türklingelton" oder unter "Einstellungen des Zuhauses" > "Kameras & Türklingeln" > "Türklingel" > "Türklingelton".

> In Matter ist die Türklingel eine Taste mit einfachem Druck, die in Automationen verwendet werden kann.

Thermostate
-------------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Thermostatstatus (BINÄR)|`NEIN`|0 = Aus<br/>1 = In Betrieb (heizt oder kühlt je nach Modus)<br/>Nur ohne Status (MENSCH) verwendet|
|Info/Thermostatstatus (MENSCH)|`NEIN`|'heat' oder 'chauffage'<br/>'cool' oder 'climatisation'<br/>anderer Wert ('off', 'arrêté'…) = aus<br/>Ohne Status (MENSCH) und (BINÄR) wird der angezeigte Zustand aus dem Modus abgeleitet|
|Info/Thermostatmodus|`JA, wenn einem HomeKit-Modus zugeordnet`|'Off' oder 'Arret' = OFF<br/>'Aucun' oder 'Thermostat' = AUTO<br/>Exakt der Name eines Action/Thermostatmodus<br/> zuzuordnen zu HEAT oder COOL|
|Action/Thermostatmodus|`NEIN`|Einem HomeKit-Modus zuzuordnender Modus: Heizen, Kühlen, Aus und Auto (siehe die Anpassung der Modi in der Gerätekonfiguration)|
|Info/Außentemperaturthermostat|`NICHT verwendet`|N/A|
|Info/Thermostat Raumtemperatur|`NEIN`|-50 → 100|
|Info/Thermostat einstellen|`JA`|10 → 38|
|Action/Thermostat einstellen|`JA`|10 → 38<br/>(oder Min./Max. des Aktionsbefehls, falls angegeben)|
|Info/Thermostat sperren|`NEIN`|0 = Nicht gesperrt<br/>1 = Gesperrt|
|Action/Thermostat sperren|`JA, wenn Info/Sperre`|N/A|
|Action/Thermostat entsperren|`JA, wenn Info/Sperre`|N/A|

HC-Thermostate
-------------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Thermostat HC Status (BINÄR)|`NEIN`|0 = Aus<br/>1 = Ein<br/>Ohne ihn wird der Zustand Ein / Aus aus dem Modus abgeleitet (Aus oder nicht)|
|Info/Thermostat HC Status (MENSCH)|`NEIN`|'heat' oder 'chauffage'<br/>'cool' oder 'climatisation'<br/>anderer Wert = im Leerlauf<br/>Ohne ihn wird der angezeigte Zustand (heizt / kühlt) aus dem Modus abgeleitet|
|Info/Thermostat HC Mode|`JA, wenn einem HomeKit-Modus zugeordnet`|'Aucun' oder 'Thermostat' = AUTO<br/>Exakt der Name eines Action/Thermostat HC Mode<br/> zuzuordnen zu HEAT oder COOL|
|Action/Thermostat HC Mode|`NEIN`|Einem HomeKit-Modus zuzuordnender Modus: Heizen, Kühlen, Aus und Auto (siehe die Anpassung der Modi in der Gerätekonfiguration)|
|Info/Thermostat HC Raumtemperatur|`NEIN`|-50 → 100|
|Info/Thermostat HC Sollwert Warm|`JA`|10 → 38|
|Info/Thermostat HC Sollwert Kalt|`JA`|10 → 38|
|Action/Thermostat HC Sollwert Warm|`JA`|10 → 38<br/>(oder Min./Max. des Aktionsbefehls, falls angegeben)|
|Action/Thermostat HC Sollwert Kalt|`JA`|10 → 38<br/>(oder Min./Max. des Aktionsbefehls, falls angegeben)|
|Info/Thermostat HC Verriegelung|`NEIN`|0 = Nicht gesperrt<br/>1 = Gesperrt|
|Action/Thermostat HC Verriegelung|`JA, wenn Info/Sperre`|N/A|
|Action/Thermostat HC Entsperren|`JA, wenn Info/Sperre`|N/A|

Tore oder Garagen
--------------------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Portal (Öffnen) Status<br/>Info/Garage (Eröffnung) Zustand<br/>(gleiche Verarbeitung)|`JA`|0 = Geschlossen<br/>252 = Schließt<br/>253 = Gestoppt<br/>254 = Öffnet<br/>255 = Offen<br/>(als Zahl oder Text konfigurierbar)|
|Action/Tor oder Garagenknopf umschalten|`Wenn allein`|Verweis auf Info/Portal (Öffnen) Status<br/>oder<br/>Verweis auf Info/Garage (Eröffnung) Zustand|
|Action/Tor- oder Garagenöffnungsknopf|`Wenn kein Toggle`|Verweis auf Info/Portal (Öffnen) Status<br/>oder<br/>Verweis auf Info/Garage (Eröffnung) Zustand|
|Action/Tor- oder Garagenschließknopf|`Wenn kein Toggle`|Verweis auf Info/Portal (Öffnen) Status<br/>oder<br/>Verweis auf Info/Garage (Eröffnung) Zustand|

Mit der Toggle-Taste wird der Impuls nicht gesendet, wenn das Tor bereits im gewünschten Zustand ist (offen oder öffnend für „Öffnen“, geschlossen oder schließend für „Schließen“), laut Info/Portal (Öffnen) Status oder Info/Garage (Eröffnung) Zustand. Das ist bei Gruppenbefehlen wie „Hey Siri, schließe alle Tore“ nützlich: Ein bereits geschlossenes Tor öffnet sich nicht mehr. Ist es gestoppt oder in einem unbekannten Zustand, wird der Impuls wie bisher gesendet.

Lautsprecher (Eve und Matter)
-----------------------------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Lautsprecher Stummschalten|`NEIN`|1 = Stumm<br/>0 = Ton an|
|Action/Lautsprecher Stummschalten|`Wenn kein Toggle`|Verweis auf Info/Lautsprecher Stummschalten|
|Action/Lautsprecher Stummschaltung aufheben|`Wenn kein Toggle`|Verweis auf Info/Lautsprecher Stummschalten|
|Action/Lautsprecher Stumm umschalten|`Wenn allein`|Verweis auf Info/Lautsprecher Stummschalten|
|Info/Lautsprecher Lautstärke|`JA`|%|
|Action/Lautsprecher Lautstärke|`JA`|Verweis auf Info/Lautsprecher Lautstärke|

Multimedia (Eve und Matter)
-----------------------------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Lautstärke|`JA`|Wie Info/Lautsprecher Lautstärke|
|Action/Lautstärke|`JA`|Verweis auf Info/Lautstärke<br/>Wie Action/Lautsprecher Lautstärke|

Programmierbarer Schalter mit mehreren Werten
--------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Programmierbarer Schalter (Multi-Wert)|`NEIN`|Entsprechende Werte<br/>(eine Spalte pro Taste)<br/>Mit ; trennen|

Programmierbare Schalter, binär
--------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Programmierbarer Schalter "binär"<br/>(Doppelklick)|`NEIN`|Tastennummer<br/>zur Gruppierung|
|Info/Programmierbarer Schalter "binär"<br/>(Langer Klick)|`NEIN`|Tastennummer<br/>zur Gruppierung|
|Info/Programmierbarer Schalter "binär"<br/>(Einfacher Klick)|`NEIN`|Tastennummer<br/>zur Gruppierung|

Generisch/Umwelt/Wetter
-------------

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Anwesenheit Belegung|`NEIN`|0 = Niemand<br/>1 = Jemand|
|Info/Luftqualität (AQI-Index)|`NEIN`|AQI-Index|
|Info/Luftqualität (Anpassbarer Index)|`NEIN`|ppb oder µg/m3<br/>Die Schwellenwerte (Ausgezeichnet, Gut, Mittel, Mäßig, Schlecht) werden unter den Befehlen des Geräts eingestellt. Der Befehl kann numerisch sein oder ein Text, der eine Zahl enthält (wie MQTTDiscovery ihn manchmal anlegt)|
|Info/Luftqualität (PM2.5)|`NEIN`|µg/m3 (0 → 1000)<br/>Mit Info/Luftqualität (AQI-Index) auf dem Gerät: zusammen mit dem Index angezeigt<br/>Ohne Index: Die Luftqualität wird aus PM2.5 nach dem europäischen Index (EAQI) berechnet, feste Schwellenwerte 5, 15, 50 und 90 µg/m3 (von Ausgezeichnet bis Schlecht)|
|Info/CO-Alarm|`NEIN`|0 = CO normal<br/>1 = CO anormal<br/>(binäre Befehle mit dem Typ CO wurden beim Plugin-Update auf CO-Alarm umgestellt)|
|Info/CO (ppm)|`NEIN`|CO-Gehalt in ppm (0 → 100 in HomeKit)<br/>Ohne Info/CO-Alarm auf dem Gerät: Alarm ab 50 ppm|
|Info/Helligkeit|`NEIN`|0 → 100000 Lux|
|Info/Präsenz|`NEIN`|0 = Keine Bewegung<br/>1 = Bewegung|
|Info/Luftfeuchtigkeit|`NEIN`|%|
|Info/CO2 (ppm)|`NEIN`|PPM|
|Info/Wetter UV-Index|`NEIN`|Generisch (nur Eve)|
|Info/UV|`NEIN`|UV-Index (nur Eve)|
|Info/Wetter Regen|`NEIN`|0 = Kein Regen<br/>1 = Regen<br/>(nur Eve)|
|Info/Wetter Schnee|`NEIN`|0 = Kein Schnee<br/>1 = Schnee<br/>(nur Eve)|
|Info/Wetter Sichtweite|`NEIN`|Generisch (nur Eve)|
|Info/Elektrische Energie|`NEIN`|Watt (Eve und Matter), negativer Wert zulässig (Solareinspeisung)<br/><br/>*einem vorhandenen Gerät hinzuzufügen*<br/>*Nicht als einziger Befehl eines Geräts*|
|Info/Stromverbrauch|`NEIN`|kWh (Eve und Matter)<br/><br/>*einem vorhandenen Gerät hinzuzufügen*<br/>*Nicht als einziger Befehl eines Geräts*|
|Info/Stromerzeugung|`NEIN`|kWh (nur Matter)<br/><br/>*einem vorhandenen Gerät hinzuzufügen*<br/>*Nicht als einziger Befehl eines Geräts*|
|Info/Temperatur|`NEIN`|-270 → 100 °C (HomeKit-Grenzwerte)|
|Info/Batterie|`NEIN`|%|
|Info/Akkuladung|`NEIN`|0 = NEIN<br/>Nicht 0 = JA<br/>Nicht vorhanden = Nicht wiederaufladbar|
|Info/Raucherkennung|`NEIN`|0 = Kein Rauch<br/>1 = Rauch erkannt|
|Info/Hochwasser<br/>Info/Wasserleck|`NEIN`|0 = Kein Leck erkannt<br/>1 = Leck erkannt|
|Info/Tür<br/>Info/Fenster<br/>(gleiche Verarbeitung)|`NEIN`|**Wenn nicht invertiert:**<br/>0 = Kein Kontakt (offen)<br/>1 = Kontakt (geschlossen)<br/>**Wenn invertiert:**<br/>0 = Kontakt (geschlossen)<br/>1 = Kein Kontakt (offen)|
|Info/Sabotage|`NEIN`|**Wenn nicht invertiert:**<br/>1 = Keine Sabotage<br/>0 = Sabotage<br/>**Wenn invertiert:**<br/>0 = Keine Sabotage<br/>1 = Sabotage<br/><br/>*einem vorhandenen Gerät hinzuzufügen*<br/>*Nicht als einziger Befehl eines Geräts*|
|Info/Schock|`NEIN`|Generisch (nur Eve)|
|Info/Druck|`NEIN`|Generisch (nur Eve)|
|Info/Ton (dB)|`NEIN`|Generisch (nur Eve)|
|Info/Regen (mm / h)|`NEIN`|Generisch (nur Eve)|
|Info/Regen (Ansammlung)|`NEIN`|Generisch (nur Eve)|
|Info/Wind (Richtung)|`NEIN`|Generisch (nur Eve)|
|Info/Wind (Geschwindigkeit)|`NEIN`|Generisch (nur Eve)|
|Info/Generisch|`NEIN`|Wert < 64 Zeichen<br/>mit oder ohne Einheit<br/>(nur Eve)|
|Action/Generisch|`NEIN`|Typ "Standard"<br/>ausschließlich<br/><br/>Wie ein Taster|

Gerätestatus
----------
Diese generischen Typen werden einem Gerät hinzugefügt; sie können in einem Gerät nicht allein stehen.

|Generischer Typ  | Erforderlich | Mögliche Werte |
|---------------|:----------------:|----------------|
|Info/Status Aktiv|`NEIN`|0 = inaktiv<br/>1 = aktiv|
|Info/Online-Konnektivität|`NEIN`|0 = offline<br/>1 = online|
|Info/Status Defekt|`NEIN`|0 = nein<br/>1 = ja|

*Konfigurationsbeispiele finden Sie am Ende der Dokumentation*

Gehen Sie zum Bestätigen in die Plugin-Konfiguration und starten Sie den Homebridge-Daemon mit einem Klick auf "(Re) Anfang" neu.

![demon-homebridge](../images/demon-homebridge.png)

Jeedom zu HomeKit hinzufügen
===========================

Im App Store gibt es mehrere HomeKit-kompatible Apps. Diese Dokumentation verwendet die App "Home" von Apple.

![app-domicile](../images/app-domicile.jpg)

Die Bridge lässt sich manuell hinzufügen, indem Sie den PIN-Code eingeben oder scannen und die Bridge auswählen, oder automatisch durch Scannen des QR-Codes.

Bridge per QR-Code hinzufügen
-------------------------

Um die Bridge zu HomeKit hinzuzufügen, scannen Sie einfach den QR-Code des Blocks **HomeKit** mit der App "Kamera". Oben auf dem Bildschirm erscheint eine Mitteilung. Tippen Sie darauf, und die Bridge wird automatisch zu HomeKit hinzugefügt.

![qr-code](../images/qr-code.png)
![qr-code1](../images/qr-code1.png)
![qr-code21](../images/qr-code21.png)

>Wie oben in der Dokumentation erklärt, wird Homebridge von Apple nicht offiziell anerkannt. Eine Meldung weist darauf hin, dass das Zubehör nicht zertifiziert ist; bestätigen Sie mit "Trotzdem hinzufügen".

Die Bridge ist nun in HomeKit eingebunden.

Bridge manuell hinzufügen
-------------------

Um Jeedom zu HomeKit hinzuzufügen, öffnen Sie die App "Home" und tippen Sie auf "Gerät hinzufügen".

![home-1](../images/home-1.jpg)


>Im Beispiel heißt das Zuhause "Test". Der Name lässt sich in den Einstellungen der App ändern.

Scannen Sie den PIN-Code und wählen Sie die hinzuzufügende Bridge aus. Die Jeedom-Bridge wird in HomeKit eingebunden

![home-2](../images/home-2.jpg)
![home-3](../images/home-3.jpg)
![home-4](../images/home-4.png)


>Der PIN-Code kann auch manuell eingegeben werden: Tippen Sie auf "Kein Code vorhanden oder Scannen nicht möglich?"

>Zusätzliche Plattformen und zusätzliches Zubehör müssen manuell hinzugefügt werden (nicht per QR-Code)

>Die Jeedom-Bridge kann nicht auf mehreren iOS-Geräten hinzugefügt werden. Um Homebridge auf mehreren iOS-Geräten zu nutzen, teilen Sie einfach das Zuhause wie folgt:

![partage](../images/partage.png)

Zubehör in HomeKit ordnen
====================================

Das Zubehör muss in HomeKit richtig einsortiert werden. Legen Sie dafür Räume an, denen Sie das Zubehör zuordnen.


>Die Räume aus Jeedom werden nicht in Homebridge importiert. Das liegt nicht an Jeedom, sondern an der Raumverwaltung von Apple.

Das erste einzuordnende Zubehör ist die Jeedom-Bridge. Wählen Sie den Raum, in dem sie stehen soll. Gibt es ihn noch nicht, legen Sie ihn mit "Erstellen" an und geben Sie dem neuen Raum einen Namen. Sie können ihm auch ein eigenes Hintergrundbild geben. Schließen Sie das Anlegen des Raums mit "Sichern" ab.

![home-5](../images/home-5.jpg)
![home-05](../images/home-05.jpg)
![home-051](../images/home-051.jpg)

Nun müssen Sie nur noch das gesamte Zubehör den einzelnen Räumen zuordnen.

![home-052](../images/home-052.jpg)


>Mit der Funktion "Zu Favoriten hinzufügen" erscheint das Zubehör auf der Hauptseite der App

![home-053](../images/home-053.jpg)

**Das Zubehör muss einzeln "eingeordnet" werden. Bei vielen Geräten braucht dieser Teil Zeit**.

Die vollständige Dokumentation der App "Home" von Apple finden Sie unter: [https://support.apple.com/de-de/HT204893](https://support.apple.com/de-de/HT204893){:target="_blank" rel="noopener"}.

Jeedom zu Matter hinzufügen
===========================

Matter ist ein gemeinsamer Smart-Home-Standard von Apple, Google, Amazon, Samsung und anderen. Zusätzlich zur HomeKit-Bridge erstellt das Plugin eine **Matter-Bridge** mit Ihren Jeedom-Geräten: Sie können sie über Google Home, Amazon Alexa, Samsung SmartThings, Home Assistant oder jede andere Matter-kompatible App steuern. Alles läuft über Ihr lokales Netzwerk.

>Homebridge ist nicht Matter-zertifiziert. Beim Hinzufügen der Bridge weisen die Apps darauf hin, dass das Zubehör nicht zertifiziert ist: Das ist normal.

HomeKit oder Matter?
-------------------

* **Behalten Sie in der App „Home“ (iPhone, iPad, Mac) HomeKit**: Es zeigt mehr Gerätetypen an (Alarm, Garagen, Tore, Ventile, Kameras…).
* **Für Google Home, Amazon Alexa, Samsung SmartThings und die anderen verwenden Sie Matter.**

Beide Bridges funktionieren gleichzeitig, mit denselben Geräten.

>Fügen Sie nicht beide Bridges in der App „Home“ hinzu: Jedes Gerät würde dort doppelt erscheinen.

Was Sie brauchen
-------------

* **Aktuelle Abhängigkeiten**: Homebridge 2.5.1 oder neuer. Die Version steht im Statusbanner.
* **IPv6 in Ihrem lokalen Netzwerk**: siehe *Das Netzwerk*, direkt danach.
* **Ein Matter-Hub** derselben Marke wie die App:

|App|Steuerzentrale|
|---------------|----------------|
|Apple Home|HomePod, HomePod mini oder Apple TV 4K<br/>Seit iOS 18 kann die Bridge ohne Steuerzentrale hinzugefügt werden, für die Steuerung von unterwegs ist aber eine nötig|
|Google Home|Google-Gerät, das als Matter-Hub dient: Nest-Lautsprecher oder -Display, Google TV Streamer…|
|Amazon Alexa|Matter-kompatibler Echo|
|Samsung SmartThings|Matter-kompatibler SmartThings Hub|

>Thread ist nicht nötig: Es betrifft nur kleine Funkgeräte, nicht die Bridge von Jeedom.

Das Netzwerk
---------

Matter funktioniert nur über **IPv6**, in Ihrem lokalen Netzwerk. Eine Internetverbindung mit IPv6 ist nicht nötig: Die lokale Adresse, die sich jedes Gerät selbst gibt (sie beginnt mit `fe80::`), genügt.

* Jeedom, die Hubs und das Telefon müssen sich im **selben Netzwerk** befinden. VLANs, Gastnetzwerke und Routing zwischen Netzwerken werden **nicht unterstützt**.
* Auf Ihrem Router: IPv6 im lokalen Netzwerk aktiviert, WLAN-Isolierung deaktiviert, Multicast (mDNS) nicht gefiltert.
* Läuft auf Jeedom eine Firewall, lassen Sie mDNS (UDP-Port 5353) und Matter (UDP-Port 5540; war er schon belegt, nennt das Log *homebridge* den verwendeten Port) durch.
* **Jeedom im Docker-Container**: Netzwerk *host* oder *macvlan* mit aktiviertem IPv6. Im Netzwerkmodus *bridge* kann Matter nicht funktionieren.

Das Statusbanner der Konfigurationsseite prüft diese Punkte und zeigt, was zu tun ist:

|Meldung im Banner|Was tun|
|---------------|----------------|
|IPv6 deaktiviert oder keine fe80::-Adresse|Aktivieren Sie IPv6 auf der angegebenen Netzwerkschnittstelle. Wurde es bei der Installation von Jeedom abgeschaltet (Option einiger Proxmox-Skripte), zeigt das Banner den Befehl zum Kopieren und Ausführen an|
|Docker im Netzwerkmodus „bridge“|Stellen Sie den Container auf das Netzwerk *host* um (oder *macvlan* mit aktiviertem IPv6)|
|Ihre Steuerzentralen antworten über IPv4, aber nicht über IPv6|Ihre HomePods oder Apple TVs sind da, aber Ihr Netzwerk blockiert IPv6 zwischen ihnen und Jeedom: Prüfen Sie den Router (lokales IPv6, WLAN-Isolierung, Multicast), die Firewall von Jeedom und ob sich alles im selben Netzwerk befindet|
|Die Systemzeit ist nicht synchronisiert|Stellen Sie die Uhrzeit von Jeedom ein (NTP): Bei falscher Uhrzeit kann die Kopplung fehlschlagen|
|Die Matter-Bridge ist nicht gestartet|Sehen Sie sich die Fehler im Protokoll *homebridge_daemon* an und starten Sie den Daemon neu|

Bridge hinzufügen
---------------

Die Codes finden Sie in der Plugin-Konfiguration, Abschnitt *Kopplung*, Block **Matter**. Scannen Sie den *QR-Code* oder geben Sie den *Code für die manuelle Kopplung* ein: Das Ergebnis ist dasselbe.

![matter-non-appaire](../images/hb2-matter-non-appaire.png)

>Der QR-Code von HomeKit und der von Matter sind verschieden: Nehmen Sie den aus dem Block **Matter**.

>Die Bridge akzeptiert die erste Kopplung 48 Stunden lang nach dem Start des Daemons. Danach starten Sie den Daemon neu.

### Google Home

Google akzeptiert eine nicht zertifizierte Bridge nur, wenn sie in einem Projekt auf Ihren Namen angemeldet ist. Das ist nur einmal nötig, **mit demselben Google-Konto wie die App Google Home**:

1. Öffnen Sie die [Google Home Developer Console](https://console.home.google.com/projects){:target="_blank" rel="noopener"} und erstellen Sie ein Projekt.
2. Fügen Sie eine *Matter*-Integration hinzu und wählen Sie einen Gerätetyp (*Bridge*, falls angeboten).
3. Wählen Sie unter *Vendor ID* *Test VID* und dann `0xFFF1`. Geben Sie unter *Product ID* `0x8001` ein.
4. Speichern Sie. Es muss nichts veröffentlicht werden.

Dann in der App Google Home: *Geräte* > *Hinzufügen* > *Matter-fähiges Gerät*, und den QR-Code scannen.

### Amazon Alexa

In der Alexa-App: *Geräte* > *+* > *Gerät hinzufügen* > *Matter*, und den QR-Code scannen.

### Samsung SmartThings

In der App SmartThings: *+* > *Gerät hinzufügen*, und den QR-Code scannen.

### Apple Home

Nur wenn Sie die HomeKit-Bridge in „Home“ nicht verwenden (sonst ist dort alles doppelt):

1. *+* > *Gerät hinzufügen*, und den QR-Code des Blocks **Matter** scannen.
2. Bestätigen Sie das Hinzufügen des nicht zertifizierten Zubehörs.
3. Ordnen Sie das Zubehör den Räumen zu.

>In „Home“ heißt die Bridge „Matter Accessory“ und nicht wie im Plugin angegeben: Die App übernimmt diesen Namen nicht. Das Zubehör behält seine Namen.

Eine zweite App hinzufügen
--------------------------------

Dieselbe Matter-Bridge kann gleichzeitig in mehreren Apps sein. Aber **QR-Code und Code des Plugins gelten nur für die erste**. Für die weiteren liefert eine bereits gekoppelte App einen neuen Code:

* **Home**: in den Einstellungen der Bridge den Kopplungsmodus aktivieren;
* **Alexa**: in den Geräteeinstellungen *Weitere Assistenten und Apps* > *Weitere hinzufügen*;
* **Google Home, SmartThings**: in den Geräteeinstellungen die Option zum Teilen über Matter.

Geben Sie diesen Code sofort in der neuen App ein, er gilt nur wenige Minuten.

>In „Home“ finden Sie eine bereits von einer anderen App des iPhones hinzugefügte Bridge unter *Gerät hinzufügen* > *Weitere Optionen*.

Unter den Codes zeigt der Block **Matter** die Apps, die die Bridge hinzugefügt haben, mit dem von ihnen vergebenen Namen:

![matter-appaire](../images/hb2-matter-appaire.png)

>*iOS (Freigabe)* fügt das iPhone oder iPad beim Koppeln automatisch hinzu, damit die Bridge mit anderen Apps geteilt werden kann. Es zählt bei der Anzahl der Controller mit, ist aber kein weiteres Gerät. *Nicht zertifizierter Controller* steht für eine Hausautomationssoftware (Gladys, ein Plugin…).

In Matter gesendete Geräte
-----------------------------

Es muss nichts weiter konfiguriert werden: Ein *an Homebridge gesendetes* Gerät geht an HomeKit **und** Matter, mit denselben generischen Typen und denselben Einstellungen.

Jede App zeigt die Typen an, die sie kennt:

|In Jeedom|Apple Home|Google Home|Amazon Alexa|Samsung SmartThings|
|---------------|:------:|:------:|:------:|:------:|
|Leuchten|✔|✔|✔|✔|
|Steckdosen, Schalter, Szenarien|✔|✔|✔|✔|
|Modi, Taster, Rollläden ohne Zustand|✔|✔|✔|✔|
|Rollläden|✔|✔|✔ (4)|✔|
|Schlösser|✔|Teilweise (1)|✔|✔|
|Thermostate|✔|✔|✔|✔|
|Ventilatoren|✔|✔|✔|Teilweise|
|Temperatur, Luftfeuchtigkeit, Helligkeit, Wetter|✔|✔|✔|✔|
|Tür, Fenster, Bewegung, Anwesenheit|✔|✔|✔|✔|
|Rauch, CO|✔|✔|✔|✔|
|Wasserleck, Überschwemmung|✔|✖|✔|✔|
|Luftqualität, CO2, PM2.5|✔|✔|✔ (4)|✔|
|Programmierbare Schalter, Türklingeln|✔|✖|✔|✔|
|Garagen, Tore, motorisierte Fenster|✖|Teilweise (2)|✖|✔|
|Lautsprecher|✖|✔|✖|✔|
|Wasserhähne, Bewässerung, Ventile|✖|✖|✖|✔|
|Leistung, Verbrauch, Erzeugung|Teilweise (3)|Nicht geprüft|✖|Nicht geprüft|

(1) Google Home erlaubt das Entriegeln eines Matter-Schlosses nicht ohne PIN-Code.<br/>
(2) Nur in der Android-App.<br/>
(3) Ab iOS 27, und die Leistung nur bei Steckdosen. Im Bereich Energie zählen die Geräte einer Bridge nur in der Gesamtsumme.<br/>
(4) Amazon nennt weder die Neigung der Rollläden noch CO2.

>Stand Dezember 2026, laut Dokumentation der Apps ([Google](https://developers.home.google.com/matter/supported-devices){:target="_blank" rel="noopener"}, [Amazon](https://developer.amazon.com/docs/alexaplus/smarthome/supported-matter-device-categories.html){:target="_blank" rel="noopener"}) und Rückmeldungen der Community. Diese Listen ändern sich mit den App-Updates: Ein heute fehlendes Gerät kann später erscheinen, ohne dass in Jeedom etwas geändert wird.

**Was nicht in Matter gesendet wird**: der Alarm, Sirenen, Kamerabilder, Druck, Geräuschpegel, UV, Wind, Regen, Erschütterungen, Sabotage und die generischen Typen „Info/Generisch“. In HomeKit bleiben sie verfügbar.

Details nach Gerätetyp
----------------------------

* **Leuchten**: einfaches Ein/Aus ohne *Action/Lichtschieber*, mit ihm dimmbar. Farbe und Farbtemperatur kommen hinzu, wenn das Gerät die Info **und** die Aktion hat. Eine Farbleuchte ohne Farbtemperatur-Aktion bietet trotzdem Weißtöne an: Sie werden als Farbe gesendet.
* **Szenarien**: eine Steckdose pro Szenario, wie die Schalter in HomeKit.
* **Rollläden**: Position, Bewegungsrichtung und Neigung der Lamellen (nur eine in Matter: die horizontale, wenn das Gerät beide hat). Die Stopptaste verwendet *Action/Stop Button Pane*; ohne diesen Befehl bewirkt sie nichts.
* **Rollläden ohne Zustand**: eine Steckdose pro Taste (Auf, Ab, Stopp), die sich von selbst ausschaltet.
* **Schlösser**: verriegeln und entriegeln. Ohne *Action/Sperrtaste Schließen* wird das Verriegeln abgelehnt und nichts gesendet.
* **Ventilatoren**: aus, niedrig (33 %), mittel (66 %), hoch (100 %) und die Drehzahl in % mit *Action/Ventilator Drehgeschwindigkeit*.
* **Garagen, Tore, motorisierte Fenster**: öffnen und schließen. Stoppen wird abgelehnt (Jeedom hat dafür keinen generischen Typ), und ein Fenster kann nicht auf einen Prozentwert gefahren werden. Mit einer Toggle-Taste wird der Impuls nicht gesendet, wenn der gewünschte Zustand bereits erreicht ist.
* **Wasserhähne, Bewässerung, Ventile**: öffnen und schließen. Die von der App gewünschte Dauer wird an *Action/Generisches Ventil Dauer* gesendet, falls vorhanden.
* **Thermostate**: der Sollwert und die Modi Heizen und Aus, dazu Kühlen, wenn er in der Modus-Anpassung des Plugins konfiguriert ist. Einen Modus Auto gibt es nicht, weil Matter dafür zwei Sollwerte verlangt: Der automatische oder manuelle Modus von Jeedom wird als Heizen angezeigt (oder als Kühlen, wenn das Thermostat gerade kühlt). Heizen startet den konfigurierten Modus Heizen oder, falls keiner vorhanden ist, den Modus Auto. Ein Modus ohne Befehl wird abgelehnt.
* **HC-Thermostate**: beide Sollwerte und die in der Modus-Anpassung des Plugins gewählten Modi. Ein Modus ohne Befehl wird abgelehnt, und Auto wird nicht angeboten, wenn es ausgeblendet ist. Matter verlangt, dass der Kühlsollwert mindestens so hoch ist wie der Heizsollwert.
* **CO**: der Alarm und der Gehalt in ppm, wenn das Gerät ihn liefert. Ein kombinierter Rauch- und CO-Melder ergibt zwei Zubehörteile.
* **Luftqualität**: die Qualität mit denselben Schwellenwerten wie in HomeKit, dazu der CO2- (ppm) oder PM2.5-Wert (µg/m³), wenn das Gerät ihn liefert.
* **Programmierbare Schalter und Türklingeln**: ein einziges Zubehör pro Gerät, mit einer Taste pro Nummer. In Automationen werden nur die konfigurierten Betätigungen (einfach, doppelt, lang) angeboten. Eine Türklingel ist eine Taste mit einfachem Druck.
* **Taster und Aktion/Generisch**: eine Steckdose, die sich von selbst ausschaltet.
* **Modi**: eine Steckdose pro Modus, eingeschaltet, wenn er der aktuelle ist. Beim Ausschalten kehrt der vorherige Modus zurück.
* **Lautsprecher**: Lautstärke sowie Stummschalten und Ton wieder einschalten.
* **Leistung, Verbrauch und Erzeugung**: werden dem Zubehör hinzugefügt, wenn das Gerät nur eine Sache steuert (Steckdose, Leuchte, Rollladen…). Andernfalls (Zähler, Drehstrom…) haben sie ein eigenes Zubehör. *Info/Stromerzeugung* gibt es nur in Matter. Ein Verbrauch ohne Leistung wird in Matter nicht erfasst.
* **Batterie**: Ladestand und Ladevorgang werden jedem Zubehör des Geräts hinzugefügt.
* **Wetter**: Temperatur und Luftfeuchtigkeit.

>Nach einem Befehl zeigt die App sofort den gewünschten Zustand an. Ist das Gerät nicht gefolgt, erscheint sein echter Zustand einige Sekunden später wieder (20 Sekunden bei einem Schloss).

Name, Raum und Änderungen
---------------------------

* **Name**: der des Geräts oder sein Pseudonym. Matter begrenzt ihn auf 32 Zeichen, und ein Buchstabe mit Akzent oder Umlaut zählt doppelt: Ein zu langer Name wird abgeschnitten.
* **Raum**: Die Räume von Jeedom werden nicht übertragen, das Zubehör muss in jeder App eingeordnet werden. Zur Orientierung stehen Raum und Name aus Jeedom im *Hersteller* des Zubehörs.
* **Identifizieren**: Bietet die App an, ein Zubehör zu identifizieren, wird sein Name in das Log *homebridge_daemon* geschrieben und auf der Konfigurationsseite des Plugins angezeigt, falls sie geöffnet ist.
* **Neustart des Daemons**: Das Zubehör übernimmt den aktuellen Zustand von Jeedom.
* **Entferntes, deaktiviertes oder abgewähltes Gerät**: Es verschwindet beim nächsten Neustart auch aus Matter.
* **Leistung, Verbrauch oder Batterie bei einem Gerät hinzugefügt, das schon in Matter ist**: Das erscheint nicht von selbst, und das Log weist darauf hin. Wählen Sie das Gerät ab, starten Sie den Daemon neu, wählen Sie es wieder an und starten Sie erneut neu. Sie müssen es wieder in seinen Raum legen.
* **Anzahl des Zubehörs**: Die Grenze von 149 der HomeKit-Bridge bleibt gleich, da beide Bridges dieselben Geräte teilen.

Matter-Bridge entfernen oder neu erstellen
---------------------------------

Um eine App nicht mehr zu verwenden, löschen Sie dort einfach die Bridge. Ist sie in keiner App mehr, starten Sie den Daemon neu: Der QR-Code des Plugins ist dann wieder nutzbar. Bei „Home“ kann ein Rest bleiben: Löschen Sie ihn auch in den iPhone-Einstellungen > Allgemein > Matter-Zubehör (oder *Matter* > *Zubehör*, je nach iOS-Version).

Um von vorn zu beginnen, verwenden Sie die Schaltfläche *Matter reparieren* im Abschnitt *Fehlerbehebung*: Es wird eine neue Bridge mit neuem QR-Code erstellt. Die HomeKit-Bridge bleibt unberührt. Entfernen Sie zuerst die alte Bridge aus **allen** Apps.

Plugins für Homebridge installieren
=====================================

>Achtung: nur für fortgeschrittene Benutzer, die Englisch verstehen.

Manchmal reichen die generischen Typen nicht aus, um Ihr Gerät einzubinden, weil sein Verhalten nicht **generisch**, sondern wirklich **spezifisch** ist oder weil es in Jeedom kein passendes Plugin gibt. In diesen Fällen können Sie ein "*Plugin für Homebridge*" verwenden.

>**Achtung, Begriffe**: Wie Sie merken, kommt man mit dem Wort Plugin schnell durcheinander... von welchem Plugin ist die Rede? Für Jeedom? Für Homebridge? Deshalb gelten hier folgende Bezeichnungen:

* ***Plugin für Homebridge***: ein Modul, das Homebridge ergänzt, um sich mit Ihrem Gerät zu verbinden.
* ***Homebridge-Plugin***: das Jeedom-Plugin namens Homebridge, das über den Market in Jeedom installiert wird.
* ***Jeedom-Plugin xxx***: ein Plugin xxx, das über den Market (oder anders) in Jeedom installiert wird

Die Software Homebridge ist modular aufgebaut, und Sie können Module (Plugins) hinzufügen, die sich direkt mit Ihren Geräten verbinden (ein Beispiel ist das *Plugin für Homebridge* namens homebridge-camera-ffmpeg, das schon in den Abhängigkeiten enthalten ist und mit dem Sie Ihre Kameras aus dem *Jeedom-Plugin Camera* importieren können). Ein weiteres Beispiel sind die Plugins
und homebridge-alexa (ebenfalls vorinstalliert), die sich etwas von den anderen unterscheiden; siehe das [Tutorial für homebridge-gsh in der Community (auf Französisch)](https://community.jeedom.com/t/tuto-homebridge-et-google-smart-home/13855){:target="_blank" rel="noopener"} und das [Tutorial für homebridge-alexa in der Community (auf Französisch)](https://community.jeedom.com/t/homebridge-et-homebridge-alexa-question-sur-les-noms/66104/15){:target="_blank" rel="noopener"}.

![schema partiel](../images/partialSchema.png)

>Manche *Plugins für Homebridge* bieten ebenfalls Matter an: Das steht in ihrer Dokumentation. Ihre Geräte können dann einen eigenen Matter-QR-Code haben.

Erste Methode (über die Plugin-Konfiguration)
----------------

>Diese Methode funktioniert zu Hause (lokal) ebenso wie aus der Ferne, da sie die gewohnte Jeedom-Oberfläche nutzt.

Um ein *Plugin für Homebridge* hinzuzufügen, müssen Sie zuerst das passende Plugin finden... Suchen Sie dazu in dieser Liste: [http://www.homebridge.io](http://www.homebridge.io){:target="_blank" rel="noopener"}, dann "Find a plugin" (es gibt Hunderte!!). Vielleicht finden Sie mehrere: Vergleichen Sie sie und achten Sie auf kürzlich aktualisierte, noch gepflegte Plugins mit den gewünschten Funktionen.
![findAPlugin.png](../images/findAPlugin.png)

Haben Sie das richtige gefunden, gehen Sie in die Konfiguration des *Homebridge-Plugins* und klicken Sie auf die Schaltfläche "*Plugins für Homebridge*". ![bouton-plugins](../images/hb2-bouton-plugins.png)

Geben Sie den Namen des Plugins ein (mit oder ohne homebridge- am Anfang, oder @autor/homebridge-xxx für ein unter dem Namen seines Autors veröffentlichtes Plugin), klicken Sie auf "Suchen", prüfen Sie auf der Karte, ob es sich als kompatibel mit Ihrer Installation ausweist, und klicken Sie auf "Installieren".

![fenetre-plugins](../images/hb2-fenetre-plugins.png)

Erster Schritt geschafft ;-) Auf der GitHub-Seite des gefundenen *Plugins für Homebridge* steht wahrscheinlich ein Befehl wie npm install ... **führen Sie ihn nicht aus!** Das hat dieser erste Schritt schon für Sie erledigt :-) (manche erklären auch, wie man Homebridge installiert; auch das ist natürlich schon geschehen...)

![noNPM](../images/noNPM.png)

Zweiter Schritt: Jetzt braucht das *Plugin für Homebridge* seine Konfiguration... Die meisten Plugins geben auf GitHub eine JSON-Struktur dafür an. Bietet das Plugin in Config-UI-X ein Formular an (Schaltfläche *Konfigurieren* in *Plugins für Homebridge*), ist das der einfachste Weg, aus Ihrem lokalen Netzwerk heraus. Andernfalls kopieren Sie sie in einen neuen Block des Reiters **Plattformen** oder **Zubehör** (Schaltfläche *Plattformen und Zubehör* der Konfiguration des Homebridge-Plugins, dann *Plattform hinzufügen* oder *Zubehör hinzufügen*).

![bouton-plateformes](../images/hb2-bouton-plateformes.png)

![fenetre-plateformes](../images/hb2-fenetre-plateformes.png)

Möglicherweise ist das *Plugin für Homebridge* keine Plattform, sondern ein Zubehör

![thisIsAccessory](../images/thisIsAccessory.png)![thisIsPlatform](../images/thisIsPlatform.png)

Fügen Sie es in diesem Fall unter **Zusätzliches Zubehör** hinzu

>Achtung: Kopieren Sie nur das Objekt platform (ein Objekt beginnt mit { und endet mit }), nicht das ganze Array platforms (mit s!!). (Ebenso bei accessories und accessory)

![onlyPlatform](../images/onlyPlatform.png)![onlyAccessory](../images/onlyAccessory.png)

>Jede Plattform (oder jedes Zubehör) hat einen eigenen Block: Um eine weitere hinzuzufügen, klicken Sie auf *Plattform hinzufügen*, ein Trennzeichen ist nicht mehr nötig.

>Achtung: Das JSON-Format ist recht schwer zu schreiben; achten Sie auf die " und die , am Zeilenende usw.!!! Jeder Block wird bei der Eingabe geprüft und zeigt den Fehler an.

![bloc-erreur](../images/hb2-bloc-erreur.png)

Nach dem Kopieren müssen Sie sie an Ihr System anpassen... Benutzernamen/Passwörter, Schlüssel, IPs usw. ändern (bei diesem Teil kann ich Ihnen nicht helfen... jedes *Plugin für Homebridge* hat seine Eigenheiten... lesen Sie die Anleitung auf der GitHub-Seite des Plugins aufmerksam...).

Danach können Sie speichern und den Daemon neu starten... und beten ;-) Nein, schauen Sie einfach ins Log homebridge_daemon, dort sehen Sie, ob es Fehler gibt (normalerweise beginnen die Zeilen mit dem Namen des Plugins in eckigen Klammern...).

![logEx](../images/logEx.png)

Bei Fehlern liegt es meist an einem Passwort, einem Schlüssel oder einer IP... Prüfen Sie Ihre Daten und schauen Sie auf GitHub, wie man sie erhält. Kommen Sie nicht weiter, können Sie in der Community einen Beitrag mit dem Tag **#plugin-homebridge** erstellen, damit ich sehe, ob alles stimmig ist... Wenn ja, verweise ich Sie sehr wahrscheinlich an das GitHub des betreffenden *Plugins für Homebridge*, damit Sie dort fragen (auf Englisch...). **(Sie werden verstehen, dass ich nicht für Hunderte von Plugins, die von vielen Leuten weltweit entwickelt werden, Support leisten kann...)**

Wenn alles klappt, haben Sie Ihr *Plugin für Homebridge* konfiguriert! Viel Spaß ;-)

Zweite Methode (über die Oberfläche Config-UI-X)
--------------------------------------------------------

>Diese Methode funktioniert nur von zu Hause aus (lokal), da diese Oberfläche einen anderen Port als Jeedom nutzt (33221) und daher standardmäßig (z. B. über das Jeedom-DNS) nicht erreichbar ist, außer mit Portweiterleitung (nicht empfohlen!) oder Reverse-Proxy (schon besser :))

Seit Kurzem gehört die Oberfläche **Config-UI-X** zum *Homebridge-Plugin*; sie ist über folgende Schaltfläche erreichbar:

![bouton-configuix](../images/hb2-bouton-configuix.png)

Das Plugin lässt sich auch über den Reiter "Plugins" dieser Oberfläche installieren; suchen Sie in der oberen Leiste:

![cuixPlugins](../images/cuix-plugins.png)

Und klicken Sie auf "installieren".

![pluginEx](../images/pluginEx.png)

Ist das *Plugin für Homebridge* installiert, bietet es entweder keine Einstellungen (klicken Sie dann auf "Config-Editor öffnen" und beachten Sie die Schreibregeln der JSON-Konfigurationsdatei aus der ersten Methode (außer dem \| natürlich))

![manualPlugin](../images/manualPlugin.png)

oder es bietet eine Schaltfläche "Einstellungen", die Ihnen beim Konfigurieren hilft (leider auf Englisch, noch nicht übersetzbar):

![pluginExOK](../images/pluginExOK.png)

Wenn Sie mit der Konfiguration fertig sind, klicken Sie unten in diesem Fenster auf Speichern.

![enregistrer](../images/enregistrer.png)

Starten Sie nun den Daemon neu, damit die neue Konfiguration übernommen wird; das geht in Jeedom oder in der Oberfläche über die Power-Schaltfläche oben rechts

![Bild](https://user-images.githubusercontent.com/28622481/211325734-f348d49f-da65-4e16-a79d-2898fa191ba0.png)



Fehlerbehebung
=================

Support
-------
**Bitte nutzen Sie das Forum, erstellen Sie *ein* Thema pro Anfrage und lesen Sie die anderen Themen, wenn sie Ihrem ähneln (die nach Erscheinen dieses Plugins erstellten, logisch :-))**

Wichtig bei Mehrfachsteckdosen/Mehrfachrelais
------------------------------------------

>Die Verweise auf den Zustand in den Aktionen sind unverzichtbar, wenn ein Gerät mehrere gleichartige Zustände hat (Mehrfachsteckdose, Mehrfachrelais)!! Sonst lässt sich der Zustand nicht mit seinen Aktionen verknüpfen.

Für ein "virtuelles" Gerät:

![RefEtat](../images/reference-etat.png)

Für ein physisches Zubehör (z. B. Dimmer 2 von Fibaro):

![Dimmer](../images/ref2.png)

Häufig gestellte Fragen
----

**-> Die Homebridge-Bridge erscheint nicht in der App „Home“!**

>Prüfen Sie, ob der Status des Homebridge-Daemons OK ist.

![demon-homebridge.png](../images/demon-homebridge.png)

>Um Ihr Jeedom über eine kompatible App (z. B. Home oder Eve) zu HomeKit hinzuzufügen, muss Ihr iOS-Gerät mit demselben Netzwerk wie Ihr Jeedom verbunden sein. (Zwischen Jeedom und Ihrem iOS-Gerät darf es **kein Routing** geben)

![page-configuration](../images/hb2-matter-page-configuration.png)

**-> Der Homebridge-Daemon startet nicht!**

>Prüfen Sie, ob Sie die neueste Version der Abhängigkeiten haben. Im Zweifel können Sie sie mit einem Klick auf "Beleben" neu installieren. Funktioniert das nicht oder steht ein Fehler im Log der Abhängigkeiten, klappen Sie unten auf der Konfigurationsseite des Plugins den Abschnitt *Fehlerbehebung* auf und klicken Sie auf *Reparieren & neu installieren*.

![dependances-homebridge](../images/dependances-homebridge.png)

**-> Mein Gerät erscheint nicht in Homebridge!**

>Prüfen Sie, ob in der Raumkonfiguration des Homebridge-Plugins "An Homebridge senden" aktiviert ist.

**-> "An Homebridge senden" ist aktiviert, aber mein Gerät erscheint immer noch nicht!**

>Prüfen Sie in der Konfiguration Ihres Geräts, ob es aktiviert und einem Raum zugeordnet ist.

<br/>

>Prüfen Sie, ob die generischen Typen richtig konfiguriert sind. Jedes an Homebridge gesendete Gerät muss mindestens einen generischen Typ vom Typ "Zustand" haben.

![ypegelumi](../images/ypegelumi.png)

>Sehen Sie sich das Gerät im Fenster seines Raums an. Ist es rot, hat ein Fehler verhindert, dass es beim Start des Daemons erstellt wird: Er steht auf seiner Karte. War es bereits in „Home“, bleibt es dort mit „Keine Antwort“, mit seinem Raum und seinen Automationen, bis der Fehler behoben ist. Die anderen Geräte sind nicht betroffen.

**-> Mein Homebridge führt die Befehle nicht aus!**

>Das Plugin muss auf dem neuesten Stand sein. Prüfen Sie den generischen Typ des Befehls.

**-> Ich sehe den Zustand eines Geräts, kann es aber nicht steuern!**

>Prüfen Sie, ob die generischen Typen richtig konfiguriert sind. Die Typen müssen zueinander passen. Wenn Sie den Typ "Info/Staatslicht" haben, prüfen Sie, ob die Aktionen Typen wie "Action/Lichtknopf an" usw. haben. Siehe auch den Verweis auf den Zustand (der wichtige Punkt oben)

**-> In der App „Home“ oder Eve erscheint bei mehreren Geräten "Keine Antwort"**

![sans-reponse](../images/sans-reponse.png)

1. Starten Sie Ihr iPhone, Ihr iPad oder Ihren Mac neu (das Gerät, das "Keine Antwort" anzeigt). Hilft das nicht, weiter mit dem nächsten Punkt.
2. Wenn Sie HomeKit-Steuerzentralen haben (iPad (bei alter HomeKit-Architektur)/Apple TV/HomePod), starten Sie alle neu!
3. Wenn Sie keine HomeKit-Steuerzentrale haben (iPad (bei alter HomeKit-Architektur)/Apple TV/HomePod), prüfen Sie, ob Sie mit demselben Netzwerk wie Ihr Jeedom verbunden sind. (Das HomeKit-Protokoll unterstützt kein Routing)
4. Hilft das nicht, starten Sie Ihren Router neu.
5. Hilft das nicht, prüfen Sie, ob der Daemon läuft. Wenn nicht, starten Sie ihn neu. Prüfen Sie, ob das Log Fehler enthält.
6. Hilft das nicht, starten Sie eine Reparatur: Schaltfläche *Reparieren* im Abschnitt *Fehlerbehebung* (aufzuklappen) unten in der Plugin-Konfiguration (die Bridge muss aus „Home“ entfernt werden).
7. Hilft das nicht, haben Sie ein Netzwerkproblem: Achten Sie darauf, dass Multicast/Multicast-DNS/mDNS auf der gesamten Strecke zwischen Jeedom, Ihrem iPhone/iPad/... und Ihrer HomeKit-Steuerzentrale (iPad (bei alter HomeKit-Architektur)/Apple TV/HomePod) aktiviert ist. Routing zwischen diesen drei Geräten wird nicht unterstützt. Testen Sie auch die Einstellung IGMP Snooping: Ist sie aktiviert, schalten Sie sie aus und umgekehrt (aber einheitlich auf all Ihren Geräten).

**-> Das Hinzufügen der Matter-Bridge schlägt fehl oder die Bridge wird nicht gefunden**

1. Sehen Sie sich das Statusbanner des Plugins an: Dort werden IPv6, Docker, Systemzeit und der Start der Bridge geprüft.
2. Prüfen Sie, ob Telefon, Hub und Jeedom im selben Netzwerk sind (kein VLAN, kein Gastnetzwerk, kein aktives VPN auf dem Telefon).
3. Prüfen Sie, ob Sie den QR-Code des Blocks **Matter** scannen, nicht den von HomeKit.
4. Ist die Bridge schon in einer anderen App? Der Code des Plugins gilt nur für die erste: siehe *Eine zweite App hinzufügen*.
5. Läuft der Daemon seit mehr als zwei Tagen, ohne dass die Bridge hinzugefügt wurde? Starten Sie ihn neu: Die Bridge nimmt eine erste Kopplung nur 48 Stunden nach ihrem Start an.
6. Prüfen Sie bei Google Home das Projekt in der Google Home Developer Console: gleiches Google-Konto, *Vendor ID* `0xFFF1` und *Product ID* `0x8001`.
7. Als letzten Ausweg *Matter reparieren* im Abschnitt *Fehlerbehebung*, dann die Bridge mit dem neuen QR-Code hinzufügen.

**-> Ein Gerät ist in HomeKit, aber nicht in meiner Matter-App**

>Die App kennt diesen Gerätetyp vielleicht nicht: siehe die Tabelle im Kapitel *In Matter gesendete Geräte*. Wird der Typ unterstützt, prüfen Sie im Log homebridge_daemon, ob beim Erstellen des Zubehörs kein Fehler auftritt.

**-> Meine Geräte erscheinen in „Home“ doppelt**

>Die HomeKit- und die Matter-Bridge wurden beide in „Home“ hinzugefügt. Entfernen Sie eine von beiden (behalten Sie vorzugsweise HomeKit).

**-> Ein Befehl schlägt fehl oder der Zustand springt zurück**

>Sehen Sie im Log homebridge_daemon nach: Existiert der Befehl in Jeedom nicht, steht dort « rien n'est envoyé » (nichts wird gesendet) und der fehlende generische Typ.

>In den Logs stehen viele Informationen; das nächste Kapitel erklärt, wie man sie liest.

Die Homebridge-Logs verstehen
-----------------------------------

<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 1 (111)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ Accessoire visible, pas coché pour Homebridge
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ KO : Accessoire Ignoré
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>Zubehör 1 ist sichtbar, aber "An Homebridge senden" ist nicht aktiviert. Das Zubehör wird daher nicht zu Homebridge hinzugefügt.

<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 2 (222)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ Nouvel accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ OK : Ajout de l'accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>
oder
<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 2 (222)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ OK :  Mise à jour de l'accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>Zubehör 2 ist sichtbar und "An Homebridge senden" ist aktiviert. Das Zubehör wird daher zu Homebridge hinzugefügt.

<pre><code>----
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 3 (333)
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Info/Prise Etat"
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] │ Accessoire sans Type Générique
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] │ KO : Accessoire Ignoré
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>Zubehör 3 ist sichtbar und "An Homebridge senden" ist aktiviert. Es gibt aber keinen generischen Typ für den Zustand (oder er ist nicht sichtbar). Das Zubehör wird daher nicht in Homebridge eingebunden. Fügen Sie zur Behebung dem Zubehör den generischen Typ "Info/Zustandsstecker" hinzu (oder aktivieren Sie das Kästchen "sichtbar").

<pre><code>----

[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 4 (444)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Info/Lumière Etat" ou "Info/Lumière Couleur"
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Action/Prise Bouton On" ou reférence à l'état non définie sur la commande On
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] │ Nouvel accessoire (Accessoire 4)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] │ OK : Ajout de l'accessoire (Accessoire 4)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>Die generischen Typen passen nicht zusammen. Die Typen der Aktionen entsprechen nicht dem Info-Typ. Ändern Sie zur Behebung die generischen Typen des Zubehörs so, dass Aktions- und Info-Typen zueinander passen.

<pre><code>----
HAP Warning: Characteristic E863F129-079E-48FF-8F27-9C2605A29F52 not in required or optional characteristics for service 00000080-0000-1000-8000-0026BB765291. Adding anyway.
----</code></pre>

>Diese Warnung können Sie ignorieren.

<pre><code>----
sh: 1: homebridge: not found
----</code></pre>

>Die Homebridge-Abhängigkeiten sind nicht installiert oder es fehlen Dateien. Klicken Sie auf "Beleben"

![dependances-homebridge](../images/dependances-homebridge.png)

<pre><code>----
[12/25/2026, 4:10:00 AM] [Jeedom] [INFO] [Commande de Matter] Nom:Volet salon(d1383075-0a3a-4bd7-bc78-4d8510e04a62):40%
[12/25/2026, 4:10:01 AM] [Jeedom] [INFO] [Commande envoyée à Matter] Cause de modif: "Etat" (1796) Envoi position:40% dans Volet salon
----</code></pre>

>Die erste Zeile ist eine Anfrage aus einer Matter-App. Die zweite ist ein Jeedom-Zustand, der an Matter gesendet wurde, mit dem auslösenden Jeedom-Befehl und seiner ID.

<pre><code>----
[12/25/2026, 4:10:00 AM] [Jeedom] [INFO] [Matter] Lampe bureau : état remis à jour (onOff, levelControl)
----</code></pre>

>Der Zustand der Lampe hatte sich geändert, während der Daemon gestoppt war: Er wurde beim Start korrigiert.


Konfigurationsbeispiele
=========================

Licht
-------

Art des Zubehörs: Dimmer 2 von Fibaro (Z-Wave)

![lumiere](../images/lumiere.png)

Art des Zubehörs: Doppelkontakt von Nodon (EnOcean)

![lumiere-2](../images/lumiere-2.png)

Werden beide Kontakte verwendet, übertragen Sie die generischen Typen von On-1 auf On-2, von Off-1 auf Off-2 und von Etat-1 auf Etat-2.

**Beispiel einfache Leuchte mit 3 Befehlen: binärer Zustand (0 oder 1)/Einschalttaste/Ausschalttaste:**

|Generischer Typ|Auf welchen Befehl anwenden|
|--------------|-----------------------------|
|Info/Staatslicht|Auf den Info-Befehl mit dem binären Zustand der Leuchte<br/>0 = Aus<br/> 1 = Ein|  
|Action/Lichtknopf an|Auf den Befehl zum Einschalten der Leuchte|
|Action/Lichtknopf aus|Auf den Befehl zum Ausschalten der Leuchte|

<br/>
**Beispiel dimmbare Leuchte (Zustand und Helligkeit getrennt):**

|Generischer Typ|Auf welchen Befehl anwenden|
|--------------|-----------------------------|
|Info/Staatslicht|Auf den Info-Befehl mit dem binären Zustand der Leuchte<br/>0 = Aus<br/> 1 = Ein<br/>**Dieser generische Typ MUSS verwendet werden, sonst wird Ihr Gerät nicht als Leuchte erkannt!**|
|Info/Lichthelligkeit|Auf den Info-Befehl mit dem Helligkeitswert|
|Action/Lichtschieber|Auf den Aktionsbefehl zum Ändern der Helligkeit|
|Action/Lichtknopf an|Auf den Befehl zum Einschalten der Leuchte|
|Action/Lichtknopf aus|Auf den Befehl zum Ausschalten der Leuchte|

<br/>
**Beispiel dimmbare Leuchte, ein einziger Befehl liefert Zustand und Helligkeit:**

|Generischer Typ|Auf welchen Befehl anwenden|
|--------------|-----------------------------|
|Info/Staatslicht|Auf den Info-Befehl mit dem Helligkeitswert, der auch angibt, ob die Leuchte an ist:<br/>0 = Aus<br/> ungleich 0 = Ein<br/>**Dieser generische Typ MUSS verwendet werden, sonst wird Ihr Gerät nicht als Leuchte erkannt!**|
|Action/Lichtschieber|Auf den Aktionsbefehl zum Ändern der Helligkeit|
|Action/Lichtknopf an|Auf den Befehl zum Einschalten der Leuchte|
|Action/Lichtknopf aus|Auf den Befehl zum Ausschalten der Leuchte|

Temperatur und Luftfeuchtigkeit
---------------------------

Art des Zubehörs: Oregon-Sensor (RFXCOM) und Xiaomi Aqara

![temperature](../images/temperature.png)

Öffnungsmelder
----------------------

Art des Zubehörs: Fibaro-Melder (Z-Wave)

### Fenster #

![fenetre](../images/fenetre.png)

Wird ein Temperatursensor verwendet, setzen Sie "Info/Temperatur" auf den Befehl Temperatur.

### Tür #

![porte](../images/porte.png)

Wird ein Temperatursensor verwendet, setzen Sie "Info/Temperatur" auf den Befehl Temperatur.

Wassermelder
------------------

Art des Zubehörs: Fibaro-Melder (Z-Wave)

![fuite](../images/fuite.png)

Rauchmelder
--------------------

Art des Zubehörs: Fibaro-Melder (Z-Wave)

![fumee](../images/fumee.png)

Rollläden
----------------- 

Art des Zubehörs: Fibaro FGR-222 (Z-Wave)

![volet](../images/volet.png)

Garagentor
-----------------

Art des Zubehörs: Aeotec - Garagentorsteuerung (GEN5) (Z-Wave)

![garage](../images/garage.png)

Programmierbarer Schalter
-----------------------

### Programmierbarer Schalter mit mehreren Werten #

Art des Zubehörs: NODON Wandschalter Z-Wave Plus

![bouton](../images/bouton.png)

Die Tabelle oben zeigt die Werte, die der Schalter für jede Art von Tastendruck liefert. Diese Werte tragen Sie in den Einstellungen des Plugins ein.

![tg-inter](../images/tg-inter.png)

So sieht das Ergebnis in der App „Home“ aus:

![inter01](../images/inter01.png)
![inter02](../images/inter02.png)

Art des Zubehörs: Taster Xiaomi Aqara, einfacher Klick

![bouton-xiaomi](../images/bouton-xiaomi.png)

### Programmierbarer Schalter, binär #

Dieser generische Typ hat 3 Optionen (einfacher Klick, langer Klick und Doppelklick). Das Zubehör muss pro generischem Typ einen Info-Befehl haben. Dieser Befehl muss binär sein.

Art des Zubehörs: NODON Wandschalter EnOcean

Der EnOcean-Schalter von NODON hat 4 Info-Befehle (bt1, bt2, bt3 und bt4). Jeder ist binär:

![enocean](../images/enocean.png)

Hier sind die Einstellungen für dieses Zubehör:

![tg-bouton02](../images/tg-bouton02.png)

Homebridge erstellt 1 Zubehör mit 4 Tasten:

![bt01](../images/bt01.png)

Art des Zubehörs: EDISIO Schalter mit 4 Tasten:

Dieses Zubehör hat 2 Aktionen pro Taste, aber mit 2 verschiedenen binären IDs (1 ID pro Aktion).

![edisio](../images/edisio.png)

Hier sind die Einstellungen für dieses Zubehör:

![edisio02](../images/edisio02.png)

Homebridge erstellt 1 Zubehör mit 4 Tasten und 2 Aktionen pro Taste:

![edisio03](../images/edisio03.png)

Taster
------------------------------------------------

Dieser generische Typ wird für Zubehör ohne Zustandsrückmeldung verwendet. Der Taster ist das perfekte Beispiel.
In diesem Beispiel startet ein einfacher Druck auf den Taster ein Skript (mit dem Plugin Script).

Der Taster wird mit dem Plugin Virtuel erstellt.

![BP](../images/bp.png)

Hier sind die Einstellungen für dieses Zubehör:

![TGBP](../images/tgbp.png)

In der App „Home“ wird der Taster als Schalter dargestellt. Ein Tippen startet das Skript, und der Schalter springt von selbst auf OFF (0) zurück.

>Kamerabefehle (Zoom, Dézoom, Haut, Bas, Gauche, Droite, Présets) und Aktion/Generisch (vom Typ "Standard") werden automatisch als Taster angelegt.

Virtuell
--------

Art des Zubehörs: bistabiler Schalter mit dem Plugin Virtuel

![virtuel](../images/virtuel.png)

![virtuel-tg](../images/virtuel-tg.png)

Kamera
------

Homebridge unterstützt Kameras.

![camera2.](../images/camera2.png)

Tippen Sie auf das Bild der gewünschten Kamera, und sie erscheint live im Vollbild!

![camera3](../images/camera3.png)

Je nach Hardware kann die Übertragungsqualität variieren. Auf einem NUC gen7 core i7 zum Beispiel ist es fast live! Die Latenz ist sehr gering.

### Mitteilung mit Foto #
Kameras können eine Mitteilung anzeigen, wenn ein Anwesenheitssensor eine Bewegung erkennt.

![notif](../images/notif.jpg)

**Vor iOS 13**: Kamera und Sensor mussten im selben Raum eingerichtet und die Mitteilungen des Sensors aktiviert sein.

**Seit iOS 13**: Der Bewegungssensor muss zum selben Gerät gehören. So umgehen Sie das Problem:
1. *"motion":true,* wie im Beispiel in das **JSON Ihrer Kamera** einfügen (dadurch entstehen in Ihrer Kamera ein "virtueller" Bewegungsmelder und Schalter. Beim Betätigen des Schalters wird der integrierte Melder ausgelöst).
2. In „Home“ eine **Automation** erstellen, die den Schalter der Kamera einschaltet, wenn Ihr Jeedom-Bewegungsmelder auslöst.
3. **Mitteilungen aktivieren** in der Kamera (Zahnrad > Mitteilungen).
4. Lösen Sie Ihren Jeedom-Bewegungsmelder aus: Sie erhalten eine Mitteilung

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

> Weitere Informationen (auf Englisch) hier: [Wiki Homebridge-Camera-FFMPEG](https://sunoo.github.io/homebridge-camera-ffmpeg/automation/switch.html)

### Konfigurationsbeispiele #

Die unten beschriebenen Kameras wurden getestet und funktionieren in Homebridge.

Kameras werden über die rote Schaltfläche "Zusätzliche Homebridge-Plattform" eingebunden.

![plateforme-hb](../images/plateforme-hb.png)

Danach fügen Sie die konfigurierten Kameras im Menü "Zuhause" der App "Home" hinzu: Tippen Sie auf "+", dann auf "Gerät hinzufügen". Scannen Sie den Homebridge-PIN-Code des Plugins und wählen Sie die Kamera aus (Achtung: nicht den QR-Code scannen, sonst erscheint "Gerät bereits hinzugefügt" und das Hinzufügen ist nicht möglich).

>Seit homebridge-camera-ffmpeg > 2.0.0 werden Kameras automatisch hinzugefügt, das manuelle Hinzufügen entfällt!!!

### Foscam C1 #

>Diese Kamera macht wegen einer nicht konformen Pixelgröße Probleme und lässt sich kaum richtig zum Laufen bringen: nicht empfohlen!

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

Ersetzen Sie xxx.xxx.xxx.xxx durch die IP-Adresse der Kamera, login durch den Benutzernamen und password durch das Passwort der Kamera.

### Foscam C1 V2 #

>Diese Kamera macht wegen einer nicht konformen Pixelgröße Probleme und lässt sich kaum richtig zum Laufen bringen: nicht empfohlen!

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Ihr Name",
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

Ersetzen Sie xxx.xxx.xxx.xxx durch die IP-Adresse der Kamera, login durch den Benutzernamen und password durch das Passwort der Kamera.

### Foscam FI9821P #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"ihr Name",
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

Ersetzen Sie xxx.xxx.xxx.xxx durch die IP-Adresse der Kamera, login durch den Benutzernamen und password durch das Passwort der Kamera.

### Foscam FI9803 V3 #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Ihr Name",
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

Ersetzen Sie xxx.xxx.xxx.xxx durch die IP-Adresse der Kamera, login durch den Benutzernamen und password durch das Passwort der Kamera.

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

Ersetzen Sie xxx.xxx.xxx.xxx durch die IP-Adresse der Kamera, login durch den Benutzernamen und password durch das Passwort der Kamera.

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

Ersetzen Sie xxx.xxx.xxx.xxx durch die IP-Adresse der Kamera, login durch den Benutzernamen und password durch das Passwort der Kamera. Danke an gui59169 für die Einbindung dieser Kamera.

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

Ersetzen Sie xxx.xxx.xxx.xxx durch die IP-Adresse der Kamera, login durch den Benutzernamen und password durch das Passwort der Kamera. Danke an mguyard für die Einbindung dieser Kamera.

In Surveillance Station mit der rechten Maustaste auf die Kamera klicken und "Share streaming Path" wählen

### Netatmo Welcome #

Diese Kamera soll im Laufe des Jahres 2018 offiziell HomeKit-kompatibel werden.
Die Einbindung in Homebridge ist dennoch möglich.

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


Ersetzen Sie xxx.xxx.xxx.xxx durch die IP-Adresse der Kamera und Local_Access_Key -> siehe im Plugin Camera die Aufnahme-URL /Local_Access_Key/live/snapshot_720.jpg.

![camera](../images/camera.png)

### Mehrere Kameras (oder Plattformen) konfigurieren #

Um mehrere Plattformen zu konfigurieren, setzen Sie jede Konfiguration in einen eigenen Block (*Plattform hinzufügen*).
Um mehrere Kameras zu konfigurieren, setzen Sie sie beide durch ein Komma getrennt in das Array "**cameras**" (oder einfacher in eine neue platform: "Camera-ffmpeg", sie werden automatisch zusammengeführt).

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

Und in einem anderen Block:

<pre><code>{
    "platform": "Alexa",
    "name": "Alexa",
    "username": "....",
    "password": "...."
}</code></pre>

**Das gilt auch für jede andere Plattform, zum Beispiel das NEST-Thermostat, Alexa oder Google Smart Home.**

### Migration der Kameras zu homebridge-camera-ffmpeg > 2.0.0 #

Seit der neuesten Version des Plugins homebridge-camera-ffmpeg erscheinen die Kameras automatisch in „Home“, ohne dass man sie manuell hinzufügen muss. Hatten Sie sie jedoch bereits manuell hinzugefügt, entstehen Duplikate. So finden Sie die alte Kamera und entfernen sie aus „Home“:

![ProcedureMigrationCameras](../images/migrationCameras.png)

(diese Anleitung erscheint auch in der Homebridge-Konfiguration, wenn der Daemon läuft und Sie noch nicht auf "J'ai fait ces modifications, merci!" geklickt haben)


NETATMO-Wetterstation
---------------------

Art des Zubehörs: Innenmodul, Außenmodul und zusätzliches Innenmodul.

### Innenmodul #

![netatmo-1](../images/netatmo-1.png)

### Außenmodul #

![netatmo-2](../images/netatmo-2.png)

### Zusätzliches Innenmodul #

![netatmo-3](../images/netatmo-3.png)

Darstellung in „Home“:

![netatmo-4](../images/netatmo-4.png)

Darstellung in Eve mit den Kurven:

![netatmo-5](../images/netatmo-5.png)

Generischer Typ Info/Generisch
---------------------

Mit dem generischen Typ "Info/Generisch" lässt sich jeder "Info"-Wert beliebigen Typs an Homebridge übergeben. **Einige Beispiele sind in diesem Kapitel beschrieben.**

**Die an Homebridge übergebene Information darf höchstens 64 Zeichen lang sein.**

>**Nur die App Elgato Eve ist mit diesem generischen Typ kompatibel. Geräte mit diesem generischen Typ erscheinen nicht in der App „Home“ von Apple.**

>**Siri und Automationen sind mit diesem generischen Typ nicht möglich**

>**Das Zubehör kann nicht umbenannt werden**


![custom-2](../images/custom-2.png)


### Verwendung mit dem Plugin Vigilance Météo #

![custom-7](../images/custom-7.png)

![custom-6](../images/custom-6.png)

Spezielle Plugins
===================

Plugin "Thermostat"
---------------------

>Zur Konfiguration des Plugins "Thermostat" siehe dessen Dokumentation unter: (https://doc.jeedom.com/de_DE/plugins/wellness/thermostat/).

### Konfiguration #

Die Modi "Heizen", "Kühlen", "Aus" und "Auto" sind zu konfigurieren: Ordnen Sie jedem HomeKit-Modus einen Modus des Plugins "Thermostat" zu.

Für "Aus" wird automatisch der Befehl vorgeschlagen, dessen Name Ausschalten bedeutet (Off, Arrêt, Éteint, Stop…); Sie können einen anderen wählen. Ohne Befehl für "Aus" bewirkt "Aus" in „Home“ nichts (es wird eine Warnung ins Log geschrieben).

>Diese Einstellungen gelten auch für Matter: Nur die konfigurierten Modi werden akzeptiert. In Matter gibt es den Modus Auto nur für HC-Thermostate.

Die Zeile "Auto" bietet drei Möglichkeiten:
* **Sollwert erneut senden** (Standard): "Auto" in „Home“ sendet den aktuellen Sollwert erneut, wodurch das Plugin Thermostat wieder in den Modus "Aucun" (keiner) wechselt (siehe **E** unten).
* **Ausblenden**: "Auto" wird in „Home“ nicht mehr angeboten (nützlich für eine Klimaanlage ohne Automatikmodus).
* **Ein Modusbefehl**: "Auto" in „Home“ führt diesen Befehl aus (zum Beispiel den Auto-Modus einer Klimaanlage). Ein Befehl namens Auto, Automatique… wird automatisch vorgeschlagen.

![thermostat](../images/thermostat.png)


### Übersicht #

![thermostat1](../images/thermostat1.png)

* **A**: Zieltemperatur oder Sollwert: an das Plugin Thermostat gesendete Temperatur (wechselt in „Home“ und Eve in den Modus Auto / Modus "Aucun" im Thermostat-Widget)
* **B**: Raumtemperatur: Referenztemperatur für das Plugin Thermostat.
* **C**: Befehl zum Ändern des Sollwerts A: Temperatur mit dem Schieberegler erhöhen oder senken. Dadurch ändert sich auch der Heizmodus E, der im Jeedom-Dashboard auf AUCUN wechselt.
* **D**: Vom Plugin Thermostat gemeldeter Status: Gestoppt (oder Deaktiviert oder Aus) (grüner Kreis in „Home“) / Heizen (orangefarbener Kreis in „Home“) / Kühlen (blauer Kreis in „Home“).

* **E**: Modus Auto (in „Home“ oder Eve): entspricht standardmäßig dem Modus "Aucun" in Jeedom, bei dem das Plugin Thermostat anhand der übermittelten Temperatur entscheidet, was zu tun ist. In diesem Modus stellen Sie mit dem Schieberegler C eine Zieltemperatur ein. Er kann auch einen Befehl ausführen oder ausgeblendet werden (Zeile "Auto" der Thermostat-Konfiguration im Homebridge-Plugin)

* **F**: Modus Kühlen: angepasster Modus, manuell in der Thermostat-Konfiguration des Homebridge-Plugins zugeordnet. Startet den zugehörigen Modus im Plugin Thermostat. (Wechselt zurück in den Modus AUTO, wenn eine Zieltemperatur gesetzt wird)

* **G**: Modus Heizen: angepasster Modus, manuell in der Thermostat-Konfiguration des Homebridge-Plugins zugeordnet. Startet den zugehörigen Modus im Plugin Thermostat. (Wechselt zurück in den Modus AUTO, wenn eine Zieltemperatur gesetzt wird)

* **H**: Aus / Off: schaltet das Thermostat aus (Befehl aus der Zeile "Aus" der Thermostat-Konfiguration im Homebridge-Plugin).
* **I**: Verriegelung/Kindersicherung (nur in Eve): sperrt das Thermostat. (geändert)

### Verwendung #

Ein Tippen auf "HEIZEN" aktiviert den zugehörigen Modus des Thermostats. Ebenso bei "KÜHLEN".

Plugin "Alarme" (Alarm)
---------------

>Die Alarmfunktion in Homebridge ist (derzeit) nur mit dem Jeedom-Plugin "Alarme" kompatibel. Zur Konfiguration des Plugins "Alarme" siehe dessen Dokumentation unter: https://jeedom.github.io/plugin-alarm/fr_FR/.

**Das funktioniert mit der App „Home“ von Apple und mit Elgato Eve.**

### Konfiguration #

In HomeKit hat die Alarmfunktion 4 Modi: "Deaktiviert", "Nacht", "Abwesend" und "Zuhause".

![alarme](../images/alarme.png)
![alarmeeve](../images/alarmeeve.png)

Der Modus "Deaktiviert" setzt alle Alarmmodi des Plugins "Alarme" außer Kraft. Die Aktionen des Reiters "Désactivation OK" werden ausgeführt (je nach verlassenem Modus).

![inhibe](../images/inhibe.png)

Die 3 anderen Modi werden in der Konfiguration des Homebridge-Plugins festgelegt.


![configalarme](../images/configalarme.png)


>Der "Jeedom-Modus" entspricht den Modi des Plugins "Alarme".

![modealarme](../images/modealarme.png)

Ordnen Sie einfach den "Jeedom-Modus" dem gewünschten Homebridge-Modus zu.

### Verwendung #

Tippen Sie einfach auf das Symbol "Alarm" in der App „Home“.

![iconealarme](../images/iconealarme.png)

Und wählen Sie den Modus.

![selmodealarme](../images/selmodealarme.png)

Der Alarm ist aktiviert.

Im Dashboard:

![alarmeactive](../images/alarmeactive.png)

In der App „Home“:

![alarmeactive2](../images/alarmeactive2.png)

Zum Deaktivieren wählen Sie einfach "Deaktiviert". Die im Bereich "Désactivation OK" des Plugins "Alarme" festgelegten Aktionen werden ausgeführt.

![desactivationok](../images/desactivationok.png)

Bei einem ausgelösten Alarm erscheint eine Mitteilung auf dem Telefon.

![alarmedeclanchee](../images/alarmedeclanchee.png)
![reinitialiseralarme](../images/reinitialiseralarme.png)

Um ihn unscharf zu schalten, tippen Sie auf das Symbol "Alarm" und wählen "Deaktiviert".


Die im Bereich "Réinitialisation" des Plugins "Alarme" festgelegten Aktionen werden ausgeführt.

![reinitialisation](../images/reinitialisation.png)


Plugin "Météo" (Wetter)
---------------

Das Wetter-Plugin ist mit den Apps „Home“ und Eve kompatibel. „Home“ (und Matter) zeigt jedoch nur Temperatur und Luftfeuchtigkeit. In Eve sind alle Informationen verfügbar.

![config-meteo](../images/config-meteo.png)

Um das Wetter-Plugin zu aktivieren, aktivieren Sie einfach "An Homebridge senden". Die Konfiguration erfolgt von selbst.

![meteo-eve](../images/meteo-eve.png)
![meteo-home](../images/meteo-home.png)

Plugin "Mode"
---------------------

Das Plugin Mode wird automatisch vom Plugin konfiguriert.
![mode](../images/mode.png)

In der App „Home“ werden die Modi als Schalter dargestellt (als Steckdosen in Matter).

![modehk](../images/modehk.png)

Um einen Modus zu aktivieren, stellen Sie seinen Schalter auf ON. Der Schalter des vorherigen Modus wechselt automatisch auf OFF. Stellen Sie einen aktiven Modus auf OFF, geht der vorherige wieder auf ON.

Die Modi funktionieren mit Siri. Im Beispiel oben heißen die Modi:

* **1**: Je suis présent (Ich bin da).
* **2**: Je suis absent (Ich bin weg).
* **3**: Nuit (Nacht).

Das Plugin setzt automatisch das Wort "mode" davor. Die Schalter heißen dann:
* **1**: Mode je suis présent.
* **2**: Mode je suis absent.
* **3**: Mode nuit.

Enthält der ursprüngliche Name des Modus bereits das Wort "mode" (oder "modo" auf Spanisch), wird es nicht hinzugefügt.

Um den Modus "je suis absent" zu aktivieren, sagen Sie Siri (hier auf Französisch): "Dis Siri, Active le mode je suis absent".

![modesiri](../images/modesiri.png)

>Manche Modi funktionieren nicht mit Siri, zum Beispiel ein Nacht- oder Tagmodus. Wenn Sie Siri bitten, den Nachtmodus zu aktivieren, schaltet Siri Night Shift ein. Sie können das umgehen, indem Sie es ausdrücklich sagen: "Hey Siri, schalte den Schalter Modus Nacht ein", oder indem Sie den Schalter mit der Szene "Gute Nacht" verknüpfen.


Änderungsprotokoll
=========
[Siehe hier](changelog)
