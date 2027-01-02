---
layout: default
lang: de_DE
title: Homebridge-Plugin - Matter-Changelog
description: Changelog des Matter-Teils des Homebridge-Plugins
---

Matter-Changelog
================

In der Beta
----------

**Neu: Matter**

- Ihre Jeedom-Geräte lassen sich jetzt zusätzlich zu HomeKit auch über **Google Home**, **Amazon Alexa**, **Samsung SmartThings** und jede **Matter**-kompatible App steuern. Es muss nichts neu konfiguriert werden: Es sind dieselben Geräte, dieselben generischen Typen und dieselben Einstellungen. Alles ist in der Dokumentation erklärt (Kapitel *Jeedom zu Matter hinzufügen*).
- HomeKit bleibt unverändert. Behalten Sie in der App „Home“ die HomeKit-Bridge und fügen Sie die Matter-Bridge nicht zusätzlich hinzu: Jedes Gerät wäre dort doppelt.
- Matter benötigt IPv6 in Ihrem lokalen Netzwerk und einen kompatiblen Hub (HomePod, Apple TV, Google Nest, Echo, SmartThings Hub…).

**In Matter verfügbare Geräte:**

- **Leuchten**: Ein/Aus, Dimmer, Farbtemperatur und Farbe.
- **Steckdosen, Schalter und Szenarien.**
- **Rollläden**: Position, Stopp und Neigung der Lamellen. Rollläden ohne Zustand haben eine Taste pro Aktion.
- **Schlösser**: verriegeln und entriegeln.
- **Thermostate**: der Sollwert und die Modi Heizen, Kühlen und Aus. HC-Thermostate haben zusätzlich ihre beiden Sollwerte und den Modus Auto.
- **Ventilatoren**: ein, aus und Drehzahl.
- **Garagen, Tore und motorisierte Fenster**: öffnen und schließen.
- **Wasserhähne, Bewässerung und Ventile**: öffnen und schließen, mit Dauer.
- **Sensoren**: Temperatur, Luftfeuchtigkeit, Helligkeit, Tür und Fenster, Bewegung, Anwesenheit, Rauch, CO, Wasserleck, Luftqualität, CO2, PM2.5, Temperatur und Luftfeuchtigkeit des Wetters.
- **Programmierbare Schalter und Türklingeln**: einfacher, doppelter und langer Druck, in Automationen verwendbar. Eine Fernbedienung ist ein einziges Zubehör mit all ihren Tasten.
- **Taster und Modi**: in Form von Steckdosen.
- **Lautsprecher**: Lautstärke und Stummschaltung.
- **Elektrische Leistung, Verbrauch und Erzeugung**, bei allen Geräten. Die Erzeugung gibt es nur in Matter.
- **Batterie**: Ladestand und Ladevorgang, bei jedem Zubehör des Geräts.
- Jede App zeigt die Typen an, die sie kennt: „Home“ zeigt zum Beispiel Garagen, Ventile und Lautsprecher in Matter noch nicht an. Eine Tabelle in der Dokumentation gibt den Überblick.

**Konfigurationsseite des Plugins:**

- Neuer Block **Matter** neben HomeKit: QR-Code, Code für die manuelle Kopplung und Liste der Apps, die die Bridge hinzugefügt haben. Sobald die Bridge hinzugefügt ist, erinnert er daran, wie man eine weitere App hinzufügt.
- Das Statusbanner prüft, was Matter braucht: IPv6, Netzwerk des Docker-Containers, erreichbare Hubs, Systemzeit und Start der Bridge. Es zeigt, was zu tun ist, mit einem Befehl zum Kopieren, wenn IPv6 bei der Installation abgeschaltet wurde.
- Neue Schaltfläche *Matter reparieren* in *Fehlerbehebung*: erstellt die Matter-Bridge neu, ohne HomeKit anzutasten. *Reparieren* erstellt beide neu.
- Neue Option *Interne Matter-Protokolle anzeigen*, standardmäßig deaktiviert, damit das Log lesbar bleibt.
- Das Identifizieren eines Zubehörs in einer Matter-App zeigt seinen Namen auf der Konfigurationsseite an, wie bei HomeKit.

**Gut zu wissen:**

- Homebridge ist nicht Matter-zertifiziert: Die Apps zeigen beim Hinzufügen der Bridge eine Warnung an, das ist normal.
- **Google Home** verlangt zusätzlich, dass die Bridge einmalig in einem Projekt auf Ihren Namen bei Google angemeldet wird: Die Anleitung steht in der Dokumentation.
- Der QR-Code des Plugins gilt für die erste App. Für weitere teilen Sie die Bridge aus der ersten heraus.
- Fügen Sie einem Gerät, das schon in Matter ist, eine Leistung, einen Verbrauch oder eine Batterie hinzu, müssen Sie es ab- und wieder anwählen, damit das erscheint (das Log weist darauf hin).

Entwicklungsgeschichte
===========================

Details nach Datum, zur Erinnerung. Die Nummern sind die der PRs (**HJ**: homebridge-jeedom, **PL**: Jeedom-Plugin).

25-12-2026
----------

- Rollläden: Position, Stopp, Neigung (HJ #377).
- Schlösser (HJ #379).
- Ventilatoren (HJ #380).
- Garagen, Tore und motorisierte Fenster (HJ #381).
- Wasserhähne, Bewässerung und Ventile (HJ #382).
- Kohlenmonoxid. Rauchmelder geben auch an, warum der Alarm ertönt (HJ #383).
- Luftqualität, CO2 und PM2.5 (HJ #384).
- Programmierbare Schalter und Türklingeln (HJ #386).
- Taster und Rollläden ohne Zustand (HJ #387).
- Modi (HJ #388).
- Leistung, Verbrauch und Erzeugung bei allen Geräten, nicht mehr nur bei Steckdosen (HJ #389).
- HC-Thermostate (HJ #390).
- Thermostate mit nur einem Sollwert (HJ #394).
- Temperatur und Luftfeuchtigkeit des Wetters (HJ #391).
- Lautsprecher (HJ #392).
- Statusbanner: Prüfung des Docker-Netzwerks und der Hubs über IPv6, Befehl zum Kopieren, um IPv6 wieder zu aktivieren (PL #400).
- Matter-Block: Hinweis, sobald die Bridge hinzugefügt ist, dass weitere Apps über die erste hinzugefügt werden (PL #403).

20-12-2026
----------

- Das Identifizieren eines Zubehörs löst keine zwei Benachrichtigungen mehr aus, wenn die Identifizierung früher endet (HJ #375).

15-12-2026
----------

- DebugInfo: Die Matter-Kopplungscodes stehen in einem eigenen Abschnitt, der nie für das Forum kopiert wird (PL #338, #341).

14-12-2026
----------

- Liste der Apps, die die Bridge hinzugefügt haben, mit ihrem Namen (PL #331, #333).

13-12-2026
----------

- Konfigurationsseite: Block Matter neben HomeKit, mit dem Code für die manuelle Kopplung und selbst aktualisiertem Kopplungsstatus (PL #297, #299, #301, #307).
- Statusbanner: Prüfung von IPv6, Systemzeit und Start der Matter-Bridge (PL #318).
- Schaltflächen zur Fehlerbehebung: Die Bestätigung erklärt, was mit der Matter-Bridge geschieht (PL #309).
- Eine Änderung des Bridge-Namens verlangt eine Bestätigung, wenn sie bereits in Matter gekoppelt ist (PL #318).

08-12-2026
----------

- Korrektur von Fehlern beim Start bei langen Namen mit Akzenten (HJ #364).

29-11-2026
----------

- Kompatibilität mit Homebridge 2.5.1: Der Befehl „umschalten“ (Google, Alexa, SmartThings…) kommt bei Jeedom an, ebenso ein gehaltener Dimmer (HJ #360).
- Ein nach der Erstellung eines Zubehörs hinzugefügter Messwert füllt das Log nicht mehr mit Fehlern: Eine einzige Meldung erklärt, wie man ihn erhält (HJ #361).

03-11-2026
----------

- Nach einem Neustart des Daemons übernimmt das Zubehör den aktuellen Zustand von Jeedom statt den des vorherigen Starts (HJ #344).

01-11-2026
----------

- Umstieg auf Homebridge 2.5.0, nötig für Farben und Thermostate (PL #272, HJ #343).

30-10-2026
----------

- Leuchten: Ein/Aus, Dimmer, Farbtemperatur und Farbe (HJ #329, #330, #331).
- Leuchten: Die richtige Farbe wird angezeigt, wenn eine Lampe Farbe und Farbtemperatur zugleich meldet (HJ #332, #333).
- Steckdosen: Umschalten sendet keine zwei Befehle mehr (HJ #328).
- Das Identifizieren eines Zubehörs schreibt seinen Namen ins Log und zeigt ihn auf der Konfigurationsseite an (HJ #337, #338, PL #267).
- Option zum Anzeigen oder Ausblenden der internen Matter-Protokolle (PL #265).

22-10-2026
----------

- Kopplungscode beim Überfahren des Matter-QR-Codes angezeigt (PL #249).

21-10-2026
----------

- Batterie: Ladestand, Warnung bei niedrigem Stand und Ladevorgang (HJ #309).
- Stromerzeugung (HJ #316).
- Mehrfachsteckdosen: Leistung und Verbrauch der richtigen Steckdose zugeordnet (PL #247).
- Ein entferntes, deaktiviertes oder abgewähltes Gerät verschwindet auch aus Matter (HJ #312, #314).
- Helligkeit: Sehr niedrige oder sehr hohe Werte werden akzeptiert (HJ #310).

Anfang Oktober 2026
----------

- 05-10: Matter-QR-Code und Schaltfläche *Matter reparieren* auf der Konfigurationsseite des Plugins.
- 02-10: Sensoren für Temperatur, Luftfeuchtigkeit, Helligkeit, Tür und Fenster, Bewegung, Anwesenheit, Rauch und Wasserleck.
- 01-10: Szenarien.

30-09-2026
----------

- Erste Version: Steckdosen und Schalter (HJ #303).
