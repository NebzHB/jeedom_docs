---
layout: default
lang: de_DE
title: Plugin Mérite – Änderungsprotokoll
description: Änderungsprotokoll des Plugins „Mérite“ (deserve)
---
Sofern nichts angegeben ist, handelt es sich wahrscheinlich um ein kleines Update zur Rechtschreibung oder zur Kompatibilität mit Jeedom V4.x

# Änderungsprotokoll

## 28-12-2026
- Cron zum Erhöhen oder Verringern mit Bedingung hinzugefügt.

## Anfangszustand
- Ausführung der Verdienst-Aktionen (Ziel erreicht) und Abzugs-Aktionen (Ziel verloren), der Reihe nach, mit einer optionalen Bedingung pro Ereignis
- Speicherung von Ereignissen und Neugestaltung des Layouts der Geräte
- Option „Zurücksetzen“ pro Gerät, ohne die Abzugs-Aktionen auszulösen
- *Ist verdienstvoll* wird neu berechnet, wenn sich das Ziel ändert
- Auswahl der Szenario-Schlüsselwörter für Aktionen (Meldung, Variable, Szenario…)
- Neue Befehle „Prozent des Ziels“ und „Fehlend“
- Konfigurierbare Stufen in Prozent des Ziels
- Regelmäßige Punkte: Hinzufügen oder Abziehen von Punkten nach einem Cron, mit einer optionalen Bedingung
- Code-Bereinigung und Minimalversion von Jeedom 4.3
