# Spezifikation – Dokumentenauslesesystem

## 1. Grundlage und Ziel

Quelle: *Pflichtenheft Dokumentenauslesesystem*, Gruppe 5, Version 1.0, Status Erstversion/Entwurf, Datum 25.09.2026.

Das System soll eine zentrale Ablage und Verwaltung digitaler Dokumente ermöglichen. Dokumente sollen unabhängig von ihrem Dateiformat gespeichert, strukturiert abgelegt und über ihren gesamten Lebenszyklus verwaltet werden. Zusätzlich soll das System Dokumente erfassen und automatisch relevante Dokumentinformationen erkennen.

## 2. Benutzer

Das Pflichtenheft nennt unterschiedliche Benutzergruppen, legt konkrete Rollen und Berechtigungsstufen jedoch noch nicht fest. Im Use-Case-Diagramm ist eine Administratorrolle als Vorschlag gekennzeichnet.

- Benutzer: erfasst, lädt hoch, ordnet zu und verwaltet Dokumente.
- Administrator: im Diagramm als Vorschlag dargestellt; Rolle und Rechte noch festzulegen.

## 3. User Stories

### US-01 – Einzelnes Dokument hochladen
Als Benutzer möchte ich ein einzelnes Dokument über die Weboberfläche hochladen, damit es zentral gespeichert und seine verfügbaren Informationen erfasst werden.

### US-02 – Mehrere Dokumente hochladen
Als Benutzer möchte ich mehrere Dokumente gemeinsam hochladen, damit sie einzeln verarbeitet und gespeichert werden.

### US-03 – Drag & Drop
Als Benutzer möchte ich Dateien per Drag & Drop erfassen, damit ich Dokumente einfach in das System übernehmen kann.

### US-04 – Verzeichnisimport
Als Benutzer möchte ich Dokumente aus definierten Verzeichnissen importieren, damit sie in der zentralen Ablage verfügbar sind.

### US-05 – Scannererfassung und OCR
Als Benutzer möchte ich Dokumente per Scanner erfassen und gescannte Dokumente per OCR auslesen lassen.

### US-06 – Dokumentinformationen erkennen
Als Benutzer möchte ich, dass das System relevante Dokumentinformationen automatisch erkennt und als Dokumentdaten übernimmt.

### US-07 – Dokumentzuordnung
Als Benutzer möchte ich Dokumente Kunden, Projekten, Vorgängen oder anderen Objekten zuordnen können.

### US-08 – Dokumentenlebenszyklus verwalten
Als Benutzer möchte ich gespeicherte Dokumente von der Erfassung bis zur Archivierung oder Löschung verwalten können.

## 4. Funktionale Anforderungen

- **FR-001:** Das System muss digitale Dokumente zentral, strukturiert und nachvollziehbar speichern und verwalten können.
- **FR-002:** Dokumente müssen formatunabhängig gespeichert werden; mindestens PDF, DOCX, XLSX, JPG/PNG und TXT müssen unterstützt werden.
- **FR-003:** Das System muss den Dokumentenlebenszyklus von Erstellung/Erfassung bis Archivierung oder Löschung unterstützen.
- **FR-004:** Das System muss Einzel- und Mehrfachupload ermöglichen.
- **FR-005:** Das System muss Drag & Drop ermöglichen.
- **FR-006:** Das System muss Dokumente aus definierten Verzeichnissen importieren können.
- **FR-007:** Das System muss Dokumentenerfassung per Scanner ermöglichen.
- **FR-008:** Das System muss Dokumentinformationen automatisch erkennen können. Welche Informationen erkannt werden, richtet sich nach den definierten Dokumentdaten.
- **FR-009:** Das System muss OCR für gescannte Dokumente bereitstellen.
- **FR-010:** Dokumente müssen Kunden, Projekten, Vorgängen oder anderen Objekten zugeordnet werden können.
- **FR-011:** Für jedes Dokument müssen definierte Dokumentdaten gespeichert werden können.

## 5. Dokumentdaten und Metadaten

Das Pflichtenheft nennt folgende Daten:
- Dokumententitel
- Dokumenttyp
- Erstellungsdatum
- Änderungsdatum
- Autor/Ersteller
- Verantwortlicher
- Abteilung
- Kunde/Lieferant
- Projekt
- Status
- Schlagwörter
- Aufbewahrungsfrist

## 6. Szenarien aus dem Pflichtenheft

- **S01 Einzelnes Dokument hochladen:** Benutzer wählt ein Dokument über die Weboberfläche aus; System speichert es und erfasst verfügbare Informationen.
- **S02 Mehrere Dokumente hochladen:** Benutzer übermittelt mehrere Dokumente; System verarbeitet und speichert sie einzeln.
- **S03 Drag & Drop:** Benutzer zieht eine Datei in den vorgesehenen Bereich; System übernimmt und speichert sie.
- **S04 Verzeichnisimport:** Dokumente aus einem definierten Verzeichnis werden in die zentrale Ablage übernommen.
- **S05 Scannererfassung:** Scanner erzeugt ein Dokument; System übernimmt es und ermöglicht weitere Verarbeitung einschließlich OCR.
- **S06 Automatische Erkennung:** System analysiert Dokumentinformationen und übernimmt erkannte Informationen als Dokumentdaten.
- **S07 Dokumentzuordnung:** Benutzer ordnet Dokument einem Kunden, Projekt, Vorgang oder anderen Objekt zu.
- **S08 Dokument verwalten:** Benutzer verwaltet ein Dokument von der Erfassung bis zur Archivierung oder Löschung.

## 7. Schnittstellen und technische Umgebung

- Das System wird als über eine Weboberfläche erreichbare Anwendung konzipiert.
- Upload, Drag & Drop, Import aus definierten Verzeichnissen und Scannererfassung sind vorgesehen.
- Für Verzeichnisimport und Scannererfassung sind technische Schnittstellen erforderlich; konkrete Umsetzung offen.
- Eine konkrete Hardware- oder Softwareumgebung ist nicht festgelegt.
- Konkrete externe Softwaresysteme werden in den allgemeinen Anforderungen nicht genannt.

## 8. Datenmodell – fachliche Entitäten aus der Abbildung

Die Datenbankmodell-Abbildung auf Seite 7 stellt ein fachliches Datenmodell dar. Sichtbar sind unter anderem:
- Benutzer
- Dokument
- DokumentVersion
- Schlagwort
- Kunde
- Projekt
- Vorgang
- DokumentSchlagwort

Die Abbildung beschreibt Zuordnungen und Dokumentversionen. Konkrete Rechte und weitere Stammdaten sind laut Hinweis noch festzulegen.

## 9. Qualitäts- und Betriebsanforderungen laut Quelle

- Die Weboberfläche soll intuitiv und für unterschiedliche Benutzergruppen geeignet sein.
- Konkrete Antwortzeiten, Ressourcenanforderungen, Sicherheitsanforderungen, Backup-/Wiederherstellungsregeln, Verfügbarkeit und Usability-Kriterien sind nicht festgelegt.
- Die Anwendung soll Dokumente zentral und nachvollziehbar verwalten.

## 10. Abnahmegrundlage

Die Abnahme erfolgt anhand der im finalen Pflichtenheft festgelegten Funktionen. Dokumente müssen erfasst, gespeichert, strukturiert verwaltet und den vorgesehenen Objekten zugeordnet werden können. OCR und die genannten Erfassungsarten müssen entsprechend der finalen Spezifikation funktionieren. Konkrete Testfälle und Grenzwerte sind noch festzulegen.

## 11. Offene Punkte aus dem Pflichtenheft

- Konkrete Benutzergruppen und Rollen sowie Berechtigungen.
- Regeln für Archivierung und Löschung.
- Automatisch zu erkennende Informationen.
- OCR-Technologie und OCR-Umfang.
- Technische Scanneranbindung.
- Verzeichnisse für automatischen Import.
- Weitere Dateiformate.
- Such- und Filterfunktionen.
- Sicherheits-, Performance- und Verfügbarkeitsanforderungen.
- Konkrete Abnahmetests und messbare Abnahmekriterien.
