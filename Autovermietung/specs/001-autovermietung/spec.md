# Spezifikation – Vermietungssystem / Autovermietung

## 1. Grundlage und Ziel

Quelle: *Pflichtenheft Vermietungssystem / Autovermietung*, Gruppe 5, Version 1.0, Status Erstversion/Entwurf, Datum 02.10.2026.

Das Produkt dient der digitalen Verwaltung einer Autovermietung. Kunden sollen Fahrzeuge für einen bestimmten Zeitraum auswählen, reservieren und mieten können. Anbieter sollen Fahrzeuge und Kunden verwalten können. Das System unterstützt Verfügbarkeit, Mietdauer, Preisberechnung, Rückgabe und Aktualisierung der Verfügbarkeit.

## 2. Benutzer und Rollen

- **Kunde/Benutzer:** sucht verfügbare Fahrzeuge, reserviert und mietet Fahrzeuge, legt die Mietdauer fest, sieht eigene Vermietungen und gibt Fahrzeuge zurück.
- **Mandantenadministrator:** verwaltet Daten und Funktionen seines Mandanten.
- **Administrator:** übernimmt übergeordnete Administrationsaufgaben.

## 3. User Stories

### US-01 – Kundenverwaltung
Als Administrator oder Mandantenadministrator möchte ich Kundendaten verwalten, damit sie für Reservierungen und Vermietungen verwendet werden können.

### US-02 – Fahrzeugverwaltung
Als Anbieter bzw. berechtigter Administrator möchte ich Fahrzeuge/Mietobjekte verwalten, damit sie zur Vermietung angeboten werden können.

### US-03 – Verfügbarkeit anzeigen
Als Kunde möchte ich verfügbare Fahrzeuge für einen gewünschten Zeitraum sehen, damit ich ein passendes Fahrzeug auswählen kann.

### US-04 – Fahrzeug reservieren
Als Kunde möchte ich ein verfügbares Fahrzeug für einen gewünschten Zeitraum reservieren, damit es für diesen Zeitraum vorgemerkt wird.

### US-05 – Fahrzeug mieten
Als Kunde möchte ich ein Fahrzeug mieten können, damit eine Vermietung mit Kunde, Fahrzeug und Mietzeitraum angelegt wird.

### US-06 – Mietdauer festlegen
Als Kunde möchte ich Beginn und Ende der Mietdauer festlegen können.

### US-07 – Gesamtpreis berechnen
Als Kunde möchte ich den Gesamtpreis meiner Vermietung erhalten. Die konkrete Preisformel ist laut Quelle noch offen.

### US-08 – Fahrzeug zurückgeben
Als Kunde bzw. berechtigter Benutzer möchte ich ein gemietetes Fahrzeug zurückgeben, damit die Vermietung beendet und die Verfügbarkeit aktualisiert wird.

### US-09 – Vermietungen anzeigen
Als berechtigter Benutzer möchte ich bestehende Vermietungen anzeigen können.

### US-10 – Mandanten und Administration verwalten
Als Administrator bzw. Mandantenadministrator möchte ich entsprechend meiner Rolle Mandanten-, Benutzer-, Kunden-, Fahrzeug- und Vermietungsdaten verwalten.

### US-11 – Import und Export
Als berechtigter Benutzer möchte ich standardisierte Import- und Exportfunktionen verwenden können. Die konkreten Standards sind noch zu erheben.

## 4. Funktionale Anforderungen

- **FR-001:** Das System muss Kunden verwalten können.
- **FR-002:** Das System muss Fahrzeuge bzw. Mietobjekte verwalten können.
- **FR-003:** Das System muss verfügbare Mietobjekte anzeigen und den gewünschten Zeitraum berücksichtigen.
- **FR-004:** Das System muss die Reservierung eines verfügbaren Mietobjekts ermöglichen.
- **FR-005:** Das System muss Vermietungen zwischen Kunde, Mietobjekt und Zeitraum verwalten.
- **FR-006:** Benutzer müssen Beginn und Ende der gewünschten Mietdauer festlegen können.
- **FR-007:** Das System muss den Gesamtpreis einer Vermietung berechnen; die Preisformel ist noch offen.
- **FR-008:** Das System muss die Rückgabe eines gemieteten Mietobjekts ermöglichen.
- **FR-009:** Nach Reservierung, Vermietung und Rückgabe muss die Verfügbarkeit aktualisiert werden.
- **FR-010:** Das System muss bestehende Vermietungen anzeigen können.
- **FR-011:** Die Umsetzung muss Klassen/Objekte, Vererbung, abstrakte Klasse, Polymorphie, mindestens ein Interface, Kapselung, Collections und eine eigene Exception verwenden.
- **FR-012:** Das System muss mandantenfähig sein und Administrator sowie Mandantenadministrator vorsehen.
- **FR-013:** Das System muss standardisierte Import- und Exportfunktionen vorsehen; Standards sind offen.
- **FR-014:** Das System muss eine Browseranwendung für Benutzer und Administratoren sowie eine Smartphoneanwendung für Benutzer bereitstellen.

## 5. Szenarien aus dem Pflichtenheft

- **S01 Kundenverwaltung:** Administrator oder Mandantenadministrator verwaltet Kundendaten.
- **S02 Fahrzeugverwaltung:** Anbieter verwaltet angebotene Fahrzeuge/Mietobjekte.
- **S03 Verfügbarkeit anzeigen:** Kunde ruft verfügbare Fahrzeuge für einen Zeitraum auf.
- **S04 Fahrzeug reservieren:** Kunde wählt Fahrzeug und Zeitraum; System prüft Verfügbarkeit und erstellt bei Erfolg eine Reservierung.
- **S05 Fahrzeug mieten:** System ordnet Kunde, Fahrzeug und Mietzeitraum einer Vermietung zu.
- **S06 Gesamtpreis berechnen:** System berechnet Preis anhand Mietobjekt und Mietdauer; Formel offen.
- **S07 Fahrzeug zurückgeben:** System beendet Vermietung und aktualisiert Verfügbarkeit.
- **S08 Vermietungen anzeigen:** Berechtigte Benutzer sehen bestehende Vermietungen.

## 6. Datenmodell – fachliche Entitäten aus der Abbildung

Die Datenbankmodell-Abbildung auf Seite 7 zeigt folgende Tabellen/Entitäten und zentrale Attribute:

- **Kunde:** kunde_id, vorname, nachname, email, telefon, adresse, registrierungsdatum, status
- **Miete:** mietung_id, kunde_id, fahrzeug_id, mietbeginn, mietende, gesamtpreis, status
- **Fahrzeug:** fahrzeug_id, kategorie_id, mietanbieter_id, kennzeichen, marke, modell, baujahr, preis_pro_tag, status
- **Kategorie:** kategorie_id, bezeichnung, beschreibung
- **Mandant:** mandant_id, name, adresse, kontakt_email, status
- **Mietanbieter:** mietanbieter_id, mandant_id, name, adresse, kontakt_email, status
- **Benutzer:** benutzer_id, mandant_id, rolle, vorname, nachname, email, passwort_hash, status

Die genaue Klassenstruktur und weitere Attribute sind laut Pflichtenheft noch zu entwickeln.

## 7. Schnittstellen und technische Vorgaben

- Webanwendung mit Browseroberfläche.
- Smartphoneanwendung für Benutzer.
- Spring-Boot-Backend.
- Angular-Frontend.
- SQL-Datenbank.
- Standardisierter Import/Export; konkrete Standards offen.
- Weitere externe Systeme sind nicht beschrieben.

## 8. Qualitäts- und Betriebsanforderungen laut Quelle

- Zugriff muss entsprechend den Benutzerrollen getrennt werden.
- Die Oberfläche soll für die vorgesehenen Benutzergruppen geeignet sein.
- Konkrete Antwortzeiten, Ressourcenwerte, Sicherheitsanforderungen, Backup-/Wiederherstellungsregeln, Verfügbarkeitswerte und Browser-/Smartphoneplattformen sind nicht festgelegt.

## 9. Akzeptanzgrundlage

Die Abnahme erfolgt anhand der final festgelegten Anforderungen. Kunden, Mietobjekte, Verfügbarkeiten und Vermietungen müssen verwaltet werden können. Reservierung, Mietdauer, Preisberechnung und Rückgabe müssen funktionieren. Die geforderten OOP-Konzepte müssen im Quellcode nachvollziehbar sein. Abzugeben sind Quellcode, UML-Klassendiagramm und kurze Dokumentation.

## 10. Offene Punkte aus dem Pflichtenheft

- Konkrete Klassenstruktur und Attribute.
- Preisberechnungsformel.
- Benutzerrechte und Mandantenstruktur.
- Konkretes SQL-Datenbanksystem.
- Unterstützte Browser und Smartphonebetriebssysteme.
- Import-/Exportstandards.
- Sicherheitsanforderungen.
- Performance- und Verfügbarkeitswerte.
- Konkrete Abnahmetests.
