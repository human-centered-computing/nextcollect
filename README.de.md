[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextCollect


## Zweck

NextCollect ruft automatisch Daten aus autorisierten Quellen in konfigurierten Zeitintervallen ab und speichert die erhobenen Beobachtungen mit Herkunftsnachweis. Es unterstützt zuverlässige historische Datensätze für menschenzentrierte Analysen und Berichte und reduziert wiederkehrende manuelle Erfassung.

**Autorisierte Quelle → zeitgesteuerte Erfassung → Validierung und Normalisierung → idempotente Speicherung → Laufprotokoll und Überwachung.**

## Vorgeschlagener Umfang

- Pro Institution Quelle, Konnektor, Zeitplan (Intervall oder Kalender), Zeitzone, zulässige Felder, Ziel, verantwortliche Person und Aufbewahrung festlegen.
- Daten aus genehmigten APIs, Datenbanken oder Dateien über versionierte Konnektoren mit minimalen Rechten abrufen; Quellzeitpunkt, Erfassungszeitpunkt, Quellenkennung, Lauf-ID und Schemaversion speichern.
- Datensätze validieren; gültige Daten auch bei Wiederholungen ohne Duplikate speichern; historische Momentaufnahmen oder inkrementelle Datensätze gemäß Richtlinie bewahren. Verpasste Zeitfenster, Fehler und Wiederholungen erfassen und kontrollierte Nachholung erlauben.
- Laufstatus, letzte erfolgreiche Erfassung und Datenaktualität anzeigen; bei anhaltenden Ausfällen zuständige Betreiber benachrichtigen. Zugangsdaten nie in Code, Protokolle oder Exporte aufnehmen.

## Modulgrenzen

NextCollect verantwortet zeitgesteuerte Erfassungsaufträge, Kontrollpunkte und Erfassungsverlauf. NextIntegration verantwortet wiederverwendbare Konnektoren, NextData strukturierte Daten-Governance und Schemata und NextStorage Datei-/Objektspeicher. NextForm verarbeitet menschliche Formulareingaben, nicht periodische Quellenabfragen. NextConfig verwaltet institutionsspezifische Konfiguration; NextID/NextRole autorisieren Personen und Dienstidentitäten; NextLog/NextMonitor und NextAudit liefern Überwachung und unabhängige Prüfbelege.

## Abnahmekriterien (vorgeschlagen)

Mit synthetischen oder ausdrücklich autorisierten Daten die Erfassung im konfigurierten Intervall, korrekte Zeit- und Herkunftsmetadaten, idempotente Wiederholungen, Erholung nach Quellenausfällen, Validierung/Quarantäne ungültiger Datensätze, Mandantentrennung, berechtigten Zugriff und Aufbewahrung nachweisen. Manuellen Aufwand und Datenaktualität mit einem vorab definierten Ausgangswert vergleichen; Implementierung allein belegt keinen verifizierten menschlichen Nutzen.

- **Eigenständiges Produkt-Repository:** [NextCollect](https://github.com/human-centered-computing/nextcollect)
- [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextCollect/README.de.md) · [Framework-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.de.md) · [NextRoadmap-Analyse](https://github.com/human-centered-computing/nextroadmap/tree/main/NextCollect)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextStorage](https://github.com/human-centered-computing/nextstorage) · [NextConfig](https://github.com/human-centered-computing/nextconfig) · [NextID](https://github.com/human-centered-computing/nextid) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextLog](https://github.com/human-centered-computing/nextlog) · [NextMonitor](https://github.com/human-centered-computing/nextmonitor) · [NextAudit](https://github.com/human-centered-computing/nextaudit) · [NextForm](https://github.com/human-centered-computing/nextform)

**Status:** Privater Dokumentations- und Planungsarbeitsbereich. Die Repository-Erstellung autorisiert oder belegt keinen laufenden Collector, Scheduler, angeschlossene Quelle, periodischen Auftrag, produktive Datenerfassung oder Bereitstellung.
