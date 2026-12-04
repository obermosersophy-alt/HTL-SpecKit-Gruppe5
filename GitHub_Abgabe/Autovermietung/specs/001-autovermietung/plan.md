# Projektplan – Vermietungssystem / Autovermietung

## 1. Projektgrundlage

Dieser Plan wird aus dem *Pflichtenheft Vermietungssystem / Autovermietung*, Gruppe 5, Version 1.0 vom 02.10.2026, abgeleitet. Er beschreibt eine mögliche Reihenfolge der Umsetzung. Nicht im Pflichtenheft festgelegte Details bleiben offen.

## 2. Vorgegebener Technologie-Stack

- Backend: Spring Boot
- Frontend: Angular
- Datenhaltung: SQL-Datenbank (konkretes Produkt offen)
- Ziel: Webanwendung sowie Smartphoneanwendung für Benutzer
- Architekturdetails und konkrete Infrastruktur sind im Pflichtenheft nicht weiter festgelegt.

## 3. Vorgeschlagene fachliche Module

1. Benutzer-, Rollen- und Mandantenverwaltung
2. Kundenverwaltung
3. Fahrzeug-, Kategorie- und Mietanbieter-Verwaltung
4. Verfügbarkeitsprüfung
5. Reservierungsverwaltung
6. Vermietungsverwaltung
7. Mietdauer- und Preisberechnung
8. Rückgabe und Verfügbarkeitsaktualisierung
9. Anzeige bestehender Vermietungen
10. Import und Export

Diese Modulgliederung ordnet die im Pflichtenheft geforderten Funktionen; sie ist kein zusätzlich bestätigter Umfang.

## 4. Vorgeschlagene Umsetzungsphasen

### Phase 1 – Anforderungen klären
- Offene Punkte aus `clarify.md` mit Auftraggeber/Lehrperson klären.
- Preisformel, Rollenrechte, Mandantenregeln und Import-/Exportstandards festlegen.
- Abnahmetests und Testdaten vereinbaren.

### Phase 2 – Datenmodell und Architektur
- Klassen- und Datenbankmodell aus den Entitäten Kunde, Miete, Fahrzeug, Kategorie, Mietanbieter, Mandant und Benutzer ausarbeiten.
- UML-Klassendiagramm erstellen.
- OOP-Anforderungen gezielt in der Klassenstruktur berücksichtigen.

### Phase 3 – Backend
- Spring-Boot-Projekt und SQL-Anbindung einrichten.
- Mandanten- und Benutzerverwaltung implementieren.
- Kunden-, Fahrzeug- und Kategorienverwaltung implementieren.
- Verfügbarkeit, Reservierung, Vermietung, Preisberechnung und Rückgabe implementieren.
- Import-/Exportfunktionen nach Klärung der Standards ergänzen.

### Phase 4 – Frontend und Smartphone-Nutzung
- Angular-Browseroberfläche für Kunden und Administratoren erstellen.
- Funktionen für Suche, Reservierung, Miete, Rückgabe und Vermietungsübersicht integrieren.
- Smartphoneanwendung für Benutzer gemäß noch festzulegender Plattform umsetzen.

### Phase 5 – Tests und Abnahme
- Funktionstests für Kunden- und Fahrzeugverwaltung durchführen.
- Zeitraumbasierte Verfügbarkeits- und Reservierungstests durchführen.
- Preisberechnung und Rückgabe testen.
- Mandantentrennung und Rollenrechte testen.
- OOP-Konzepte im Quellcode nachweisen.
- UML-Klassendiagramm und kurze OOP-Dokumentation fertigstellen.

## 5. Abhängigkeiten und Risiken

- Preisberechnung kann erst vollständig implementiert und getestet werden, wenn die Formel festgelegt ist.
- Rollen- und Mandantentrennung benötigen konkrete Berechtigungsregeln.
- Import/Export benötigt definierte Standards.
- Smartphoneumsetzung benötigt die Festlegung der unterstützten Plattformen.
- Abnahme benötigt konkrete Testfälle und Testdaten.

## 6. Liefergegenstände laut Pflichtenheft

- Quellcode
- UML-Klassendiagramm
- Kurze Dokumentation der verwendeten OOP-Konzepte

## 7. Nicht festgelegt

Konkrete Termine, Dauer einzelner Phasen, Teamverantwortlichkeiten, SQL-Produkt, Hosting und verbindliche Meilensteintermine sind in der Quelle nicht angegeben und werden daher hier nicht erfunden.
