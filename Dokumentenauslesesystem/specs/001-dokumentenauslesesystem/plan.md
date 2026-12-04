# Projektplan – Dokumentenauslesesystem

## 1. Projektgrundlage

Dieser Plan wird aus dem *Pflichtenheft Dokumentenauslesesystem*, Gruppe 5, Version 1.0 vom 25.09.2026, abgeleitet. Die Quelle gibt eine webbasierte Anwendung vor, legt jedoch keinen konkreten Technologie-Stack fest. Daher werden hier keine Programmiersprachen, Frameworks oder Datenbanksysteme als beschlossen dargestellt.

## 2. Fachliche Systembereiche

1. Zentrale Dokumentenablage
2. Dokumenten- und Metadatenverwaltung
3. Einzel- und Mehrfachupload
4. Drag-&-Drop-Erfassung
5. Import aus definierten Verzeichnissen
6. Scannererfassung
7. Automatische Dokumentinformationserkennung
8. OCR für gescannte Dokumente
9. Zuordnung zu Kunden, Projekten, Vorgängen oder anderen Objekten
10. Dokumentversionen und Schlagwörter gemäß fachlichem Datenmodell
11. Dokumentenlebenszyklus mit Archivierung und Löschung

Die Modulgliederung ordnet die Anforderungen und die Datenbankmodell-Abbildung aus dem Pflichtenheft.

## 3. Vorgeschlagene Umsetzungsphasen

### Phase 1 – Anforderungen klären
- Benutzergruppen und Berechtigungen definieren.
- Regeln für Archivierung und Löschung festlegen.
- Zu erkennende Dokumentinformationen definieren.
- OCR-Umfang und Scanneranbindung klären.
- Importverzeichnisse und Importablauf festlegen.
- Such-/Filterfunktionen und Abnahmekriterien festlegen.

### Phase 2 – System- und Datenmodell
- Fachliches Datenmodell mit Benutzer, Dokument, DokumentVersion, Schlagwort, Kunde, Projekt, Vorgang und DokumentSchlagwort ausarbeiten.
- Beziehungen und Kardinalitäten anhand der Abbildung auf Seite 7 prüfen.
- Metadaten und Dokumentlebenszyklus konkretisieren.
- Technologie- und Betriebsumgebung mit Auftraggeber/Lehrperson festlegen.

### Phase 3 – Dokumentenerfassung und Ablage
- Zentrale Dokumentenablage einrichten.
- Einzel- und Mehrfachupload implementieren.
- Drag & Drop implementieren.
- Unterstützte Formate PDF, DOCX, XLSX, JPG/PNG und TXT berücksichtigen.
- Verzeichnisimport nach Klärung der Schnittstelle implementieren.
- Scannererfassung nach Klärung der technischen Anbindung implementieren.

### Phase 4 – Dokumentverarbeitung
- Automatische Dokumentinformationserkennung implementieren.
- OCR für gescannte Dokumente implementieren.
- Erkannte Informationen als Dokumentdaten speichern.
- Dokumente Kunden, Projekten, Vorgängen oder anderen Objekten zuordnen.
- Dokumentversionen und Schlagwörter gemäß fachlichem Modell berücksichtigen.

### Phase 5 – Verwaltung und Lebenszyklus
- Dokumente anzeigen und verwalten.
- Archivierung und Löschung gemäß den noch festzulegenden Regeln implementieren.
- Such- und Filterfunktionen gemäß geklärtem Bedarf ergänzen.
- Berechtigungen gemäß den noch festzulegenden Rollen umsetzen.

### Phase 6 – Tests und Abnahme
- Einzel- und Mehrfachupload testen.
- Drag & Drop und Verzeichnisimport testen.
- Scannererfassung und OCR mit vereinbarten Testdokumenten testen.
- Automatische Erkennung und Metadatenspeicherung prüfen.
- Dokumentzuordnung und Lebenszyklus testen.
- Sicherheits-, Performance- und Abnahmetests anhand der noch festzulegenden Kriterien durchführen.

## 4. Abhängigkeiten und Risiken

- OCR-Umsetzung hängt von der Festlegung der benötigten OCR-Funktionalität ab.
- Scannererfassung und Verzeichnisimport hängen von der technischen Schnittstellendefinition ab.
- Automatische Erkennung hängt davon ab, welche Dokumentinformationen erkannt werden sollen.
- Archivierung und Löschung hängen von den fachlichen Aufbewahrungsregeln ab.
- Berechtigungen hängen von der Definition der Benutzergruppen und Rollen ab.
- Konkrete Technologieplanung hängt von der noch nicht festgelegten technischen Umgebung ab.

## 5. Liefergegenstand laut Pflichtenheft

Eine webbasierte Anwendung zur zentralen Dokumentenablage und -verwaltung mit den geforderten Erfassungsarten, Formaten, automatischer Dokumentinformationserkennung, OCR, Dokumentzuordnung und Dokumentdatenverwaltung.

## 6. Nicht festgelegt

Konkrete Termine, Dauer einzelner Phasen, Teamverantwortlichkeiten, Programmiersprachen, Frameworks, Datenbanksystem, Hosting, Scannerhersteller und verbindliche Meilensteintermine sind in der Quelle nicht angegeben und werden daher nicht erfunden.
