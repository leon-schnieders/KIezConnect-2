# System Design Concept – KiezConnect

**Version:** 1.0  
**Datum:** 24. April 2026  
**Status:** Entwurf  

---

## Neue Annahmen basierend auf zusätzlichem Input

| ID | Annahme | Quelle |
|----|---------|--------|
| SA-01 | Open Source und kostengünstig | Benutzer-Input |
| SA-02 | Betrieb auf Stadt-Servern (2020) | Benutzer-Input |
| SA-03 | Breite Geräteunterstützung (auch 2015) | Benutzer-Input |
| SA-04 | PWA statt Native App | Neue Entscheidung |
| SA-05 | Node.js + PostgreSQL Backend | Neue Entscheidung |
| SA-06 | iOS 10+ / Android 6+ Support | Neue Entscheidung |

---

## System Goals

### SG-01 – Benutzer-Authentifizierung bereitstellen

**Beschreibung**

Das System muss eine sichere Benutzer-Authentifizierung bereitstellen, die sowohl E-Mail- als auch Telefon-Verifizierung umfasst.

**Rationale**

Unterstützt BG-03 (Vertrauen durch Qualität) und BG-04 (Datenschutz gewährleisten).

**Erfolgskriterien**

- E-Mail-Verifizierung innerhalb von 5 Minuten möglich
- Telefon-Verifizierung per SMS innerhalb von 2 Minuten
- 100% der aktiven Nutzer sind verifiziert

---

### SG-02 – Hilfsanfragen verwalten

**Beschreibung**

Das System muss Hilfsanfragen erstellen, speichern, durchsuchen und vermitteln können.

**Rationale**

Unterstützt BG-02 (Hilfsanfragen erfolgreich vermitteln).

**Erfolgskriterien**

- Anfragen werden in unter 3 Sekunden gespeichert
- Anfragen können nach Kategorie, Standort und Zeit gefiltert werden
- 70% der Anfragen erhalten innerhalb von 24 Stunden ein Angebot

---

### SG-03 – Matching von Hilfesuchenden und Helfern

**Beschreibung**

Das System muss relevante Hilfsanfragen an passende Helfer im Viertel推送 und das Matching ermöglichen.

**Rationale**

Unterstützt BG-02 (Hilfsanfragen erfolgreich vermitteln).

**Erfolgskriterien**

- Matching-Algorithmus berücksichtigt Kategorie, Standort und Bewertungen
-推送Benachrichtigungen innerhalb von 5 Minuten nach neuer Anfrage

---

### SG-04 – Kommunikation ermöglichen

**Beschreibung**

Das System muss eine sichere Kommunikation zwischen Nutzern ermöglichen.

**Rationale**

Unterstützt BP-04 (Kommunikation) und BG-05 (Soziale Vernetzung).

**Erfolgskriterien**

- Nachrichten werden in unter 2 Sekunden zugestellt
- Chat-Verläufe sind persistent gespeichert
- Keine personenbezogenen Daten in unverschlüsselter Form

---

### SG-05 – Bewertungssystem implementieren

**Beschreibung**

Das System muss ein vertrauenswürdiges Bewertungssystem implementieren.

**Rationale**

Unterstützt BG-03 (Vertrauen durch Qualität).

**Erfolgskriterien**

- Bewertungen können nur nach abgeschlossener Hilfeleistung erstellt werden
- Durchschnittliche Bewertung ist für alle Nutzer sichtbar
- Manipulationsschutz durch Audit-Log

---

### SG-06 – Datenschutz gewährleisten

**Beschreibung**

Das System muss DSGVO-konform sein und die Privatsphäre der Nutzer schützen.

**Rationale**

Unterstützt BG-04 (Datenschutz gewährleisten).

**Erfolgskriterien**

- Standortdaten nur mit expliziter Zustimmung
- Nutzer können ihre Daten löschen lassen
- Datenschutzerklärung ist in der App zugänglich

---

## System Architecture

### Architecture Overview

**Architecture Style:** Three-Tier mit Open Source Stack

**Key Architecture Principles:**

1. **Open Source:** Nur Open-Source-Komponenten für maximale Kosteneffizienz.

2. **Leichtgewichtige Clients:** Progressive Web App (PWA) für breite Geräteunterstützung ohne App-Store-Abhängigkeit.

3. **Stadt-Server kompatibel:** Optimiert für Server aus 2020 mit moderaten Ressourcen.

4. **Datensparsamkeit:** Nur die minimal notwendigen Daten werden erhoben.

5. **Privacy by Design:** Datenschutz ist in die Architektur eingebaut.

6. **Breite Plattformunterstützung:** iOS 10+ / Android 6+ (Smartphones von 2015)

---

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         KiezConnect System Architecture                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │                        User Devices                                 │ │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐  │ │
│  │  │  Alte Smartphones│  │   Moderne        │  │   Desktop/       │  │ │
│  │  │  (2015+)         │  │   Smartphones    │  │   Tablet         │  │ │
│  │  │  iOS 10+/And 6+  │  │   (alle)         │  │   (alle)         │  │ │
│  │  └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘  │ │
│  │           │                     │                     │            │ │
│  │           └─────────────────────┼─────────────────────┘            │ │
│  │                                 │                                     │ │
│  └─────────────────────────────────┼─────────────────────────────────────┘ │
│                                    │                                       │
│                                    ▼ HTTPS                                │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │              KiezConnect Web App (PWA) (SE-01)                     │ │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐  │ │
│  │  │  HTML/CSS/  │ │  JavaScript │ │  Service    │ │   Cache     │  │ │
│  │  │  Components │ │  Services   │ │  Worker     │ │  Storage    │  │ │
│  │  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘  │ │
│  └───────────────────────────────┬─────────────────────────────────────┘ │
│                                  │                                       │
│                                  ▼ REST API                              │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │              Node.js Backend Server (SE-02)                         │ │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐  │ │
│  │  │  Express    │ │  Auth       │ │  Business   │ │  WebSocket  │  │ │
│  │  │  API        │ │  Middleware │ │  Logic      │ │  Server     │  │ │
│  │  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘  │ │
│  └───────────────────────────────┬─────────────────────────────────────┘ │
│                                  │                                       │
│         ┌────────────────────────┼────────────────────────┐             │
│         │                        │                        │             │
│         ▼                        ▼                        ▼             │
│  ┌─────────────┐          ┌─────────────┐          ┌─────────────┐     │
│  │  PostgreSQL │          │   Redis      │          │   Open      │     │
│  │  Database   │          │  (Cache)     │          │   Street    │     │
│  │  (SE-03)    │          │  (SE-04)     │          │   Map       │     │
│  └─────────────┘          └─────────────┘          │  (PE-01)    │     │
│                                                      └─────────────┘     │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │              Stadt-Server (HE-01)                                   │ │
│  │  - Ubuntu 20.04 LTS                                                 │ │
│  │  - 8GB RAM, 4 CPU Cores                                             │ │
│  │  - Docker für Containerisierung                                     │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### System Elements

#### User Types

**UT-01 – Registrierter Nutzer**

**Description**

Ein Benutzer, der die KiezConnect-App auf seinem persönlichen Gerät nutzt. Dies umfasst sowohl Hilfesuchende als auch Helfende.

**Primary Goals**

- Hilfe suchen und finden
- Hilfe anbieten und leisten
- Mit anderen Nutzern kommunizieren
- Vertrauenswürdige Hilfe erhalten und geben

**Interacts With**

- SE-01 (KiezConnect Web App)

**Business Stakeholder**

- Repräsentiert VCA-01, VCA-02, VCA-03 (alle Nutzertypen)

---

**UT-02 – Gast-Nutzer**

**Description**

Eine Person, die die App im Browser öffnet, aber noch nicht registriert ist.

**Primary Goals**

- Die App erkunden
- Sich über die Funktionen informieren
- Registrieren

**Interacts With**

- SE-01 (KiezConnect Web App)

---

#### Software Elements

**SE-01 – KiezConnect Web App (PWA)**

**Type:** Web Application (Progressive Web App)

**Beschreibung**

Eine Progressive Web App, die als Haupt-Interface für alle Nutzer dient. PWA läuft im Browser und kann auf dem Home-Screen installiert werden.

**Key Responsibilities**

- Benutzer-Authentifizierung und Profilverwaltung
- Hilfsanfragen erstellen, durchsuchen und verwalten
- Hilfe-Angebote erstellen und annehmen
- Chat und Nachrichtenfunktion
- Standort-basierte Dienste und Viertel-Auswahl
- Bewertungssystem
- Offline-Fähigkeit durch Service Worker

**Interagiert Mit**

- SE-02 (Node.js Backend)
- PE-01 (OpenStreetMap)
- UT-01, UT-02 (Benutzer)

**Value Creation Element**

- Implementiert VCA-04 (KiezConnect Mobile App)

**Technologie**

- React.js (Frontend Framework)
- Service Worker für Offline-Fähigkeit
- IndexedDB für lokale Datenspeicherung

**Element Design**

- Element Design Concept to be created

---

**SE-02 – Node.js Backend Server**

**Type:** Backend Service

**Beschreibung**

Der Node.js-basierte Backend-Server, der die API bereitstellt und die Business-Logik ausführt.

**Key Responsibilities**

- REST API für Frontend-Kommunikation
- Benutzer-Authentifizierung (JWT)
- Business-Logik für Hilfsanfragen, Matching, Bewertungen
- WebSocket-Server für Echtzeit-Kommunikation (Chat)
- Integration mit externen Diensten

**Interagiert Mit**

- SE-01 (KiezConnect Web App)
- SE-03 (PostgreSQL Database)
- SE-04 (Redis Cache)
- PE-01 (OpenStreetMap)

**Value Creation Element**

- Implementiert VCA-05 (Backend Server)

**Technologie**

- Node.js mit Express.js
- JWT für Authentifizierung
- Socket.io für WebSockets

**Element Design**

- Element Design Concept to be created

---

**SE-03 – PostgreSQL Database**

**Type:** Database

**Beschreibung**

Die relationale Datenbank für die Speicherung aller Geschäftsdaten.

**Key Responsibilities**

- Benutzerdaten speichern
- Hilfsanfragen und Angebote speichern
- Chat-Verläufe speichern
- Bewertungen speichern

**Interagiert Mit**

- SE-02 (Node.js Backend)

**Technologie**

- PostgreSQL 14+
- pgAdmin für Administration

---

**SE-04 – Redis Cache**

**Type:** Database (Cache)

**Beschreibung**

Der In-Memory-Cache für schnelle Datenzugriffe und Session-Management.

**Key Responsibilities**

- Session-Daten speichern
- Caching von häufig abgefragten Daten
- Real-time Benachrichtigungen

**Interagiert Mit**

- SE-02 (Node.js Backend)

**Technologie**

- Redis 6+

---

#### Hardware Elements

**HE-01 – Stadt-Server**

**Beschreibung**

Die Server der Stadtverwaltung, auf denen die Anwendung gehostet wird. Server aus 2020 mit moderaten Ressourcen.

**Technische Spezifikation:**

- Ubuntu 20.04 LTS
- 8 GB RAM
- 4 CPU Cores
- 500 GB SSD
- Docker und Docker Compose installiert

**Läuft:** SE-02 (Node.js Backend), SE-03 (PostgreSQL), SE-04 (Redis)

**Procurement Status:** Existiert bereits (Stadt-Server)

---

**HE-02 – Endbenutzer-Geräte**

**Beschreibung**

Persönliche Geräte der Nutzer, auf denen die PWA im Browser läuft.

**Unterstützte Geräte:**

- Smartphones ab 2015 (iOS 10+ / Android 6+)
- Tablets
- Desktop-Computer (Chrome, Firefox, Safari, Edge)

**Procurement Status:** Keine Beschaffung erforderlich – Nutzer verwenden ihre eigenen Geräte.

---

#### Partner Elements

**PE-01 – OpenStreetMap**

**Provider:** OpenStreetMap Foundation

**Beschreibung**

Die freie Weltkarte für standortbasierte Dienste, Viertel-Auswahl und Kartendarstellung. Open Source und kostenlos.

**Used By:** SE-01 (KiezConnect Web App)

---

**PE-02 – SMS-Provider (Open Source)**

**Provider:** Eigenes Gateway oder Twilio (kostenloser Tier)

**Beschreibung**

Externe Dienste für SMS-Verifizierung.

**Used By:** SE-02 (Node.js Backend)

---

## System Scenarios

### SSc-01 – Benutzer-Registrierung

**Goal:** SG-01 (Benutzer-Authentifizierung bereitstellen)

**Realizes Business Process:** BP-01 (Benutzer-Registrierung)

**Actors:** UT-01 (Registrierter Nutzer), PE-02 (SMS-Provider)

**Scenario Flow:**

1. UT-01 öffnet SE-01 im Browser und startet Registrierung
2. SE-01 zeigt Registrierungsformular an
3. UT-01 gibt E-Mail-Adresse ein
4. SE-01 sendet Verifizierungs-E-Mail
5. UT-01 klickt auf Verifizierungs-Link
6. SE-02 bestätigt E-Mail-Verifizierung
7. UT-01 gibt Telefonnummer ein
8. SE-02 sendet SMS-Verifizierungscode
9. UT-01 gibt SMS-Code ein
10. SE-02 bestätigt Telefon-Verifizierung
11. UT-01 erstellt Profil (Name, Viertel, Fähigkeiten)
12. SE-02 speichert Profil in SE-03 (PostgreSQL)
13. SE-01 zeigt Bestätigung und Hauptmenü

**Alternative Flows:**

- Wenn E-Mail nicht verifiziert wird: Nutzer kann erneut senden lassen

---

### SSc-02 – Hilfe suchen

**Goal:** SG-02 (Hilfsanfragen verwalten), SG-03 (Matching)

**Realizes Business Process:** BP-02 (Hilfe suchen)

**Actors:** UT-01 (Hilfesuchender Nutzer)

**Scenario Flow:**

1. UT-01 öffnet SE-01 und tippt auf "Hilfe anfordern"
2. SE-01 zeigt Formular für neue Hilfsanfrage
3. UT-01 wählt Kategorie (Handwerk, Transport, etc.)
4. UT-01 gibt Titel und Beschreibung ein
5. UT-01 gibt gewünschten Zeitraum ein
6. UT-01 bestätigt oder wählt Viertel
7. UT-01 sendet Anfrage ab
8. SE-01 sendet Anfrage an SE-02
9. SE-02 speichert Anfrage in SE-03
10. SE-02 identifiziert relevante Helfer im Viertel
11. SE-02 sendet Push-Benachrichtigung an relevante Helfer
12. SE-01 zeigt Bestätigung an UT-01

---

### SSc-03 – Hilfe anbieten

**Goal:** SG-02 (Hilfsanfragen verwalten), SG-03 (Matching)

**Realizes Business Process:** BP-03 (Hilfe anbieten)

**Actors:** UT-01 (Helfender Nutzer)

**Scenario Flow:**

1. UT-01 öffnet SE-01 und sieht offene Anfragen im Viertel
2. UT-01 filtert nach Kategorie (optional)
3. UT-01 klickt auf eine Anfrage
4. SE-01 zeigt Anfragedetails und Profil des Hilfesuchenden
5. UT-01 entscheidet, ob er helfen kann und möchte
6. UT-01 erstellt Angebot mit Nachricht
7. SE-01 sendet Angebot an SE-02
8. SE-02 speichert Angebot und verknüpft mit Anfrage
9. SE-02 benachrichtigt Hilfesuchenden
10. SE-01 zeigt Bestätigung an Helfer

---

### SSc-04 – Kommunikation

**Goal:** SG-04 (Kommunikation ermöglichen)

**Realizes Business Process:** BP-04 (Kommunikation)

**Actors:** UT-01 (Hilfesuchender), UT-01 (Helfer)

**Scenario Flow:**

1. Wenn Hilfesuchender Angebot annimmt, erstellt SE-02 automatisch Conversation
2. SE-01 zeigt Chat an
3. UT-01 sendet Nachricht
4. SE-01 sendet Nachricht an SE-02
5. SE-02 speichert Nachricht in SE-03
6. SE-02 pusht Nachricht an anderen Nutzer (WebSocket)
7. Anderer Nutzer erhält Benachrichtigung
8. Beide können chatten, bis Hilfe abgeschlossen ist

---

### SSc-05 – Bewertung

**Goal:** SG-05 (Bewertungssystem implementieren)

**Realizes Business Process:** BP-05 (Bewertung)

**Actors:** UT-01 (Hilfesuchender), UT-01 (Helfer)

**Scenario Flow:**

1. Nach Abschluss der Hilfeleistung fragt SE-01 beide Nutzer nach Bewertung
2. UT-01 vergibt 1-5 Sterne
3. UT-01 gibt optionalen Kommentar ein
4. SE-01 sendet Bewertung an SE-02
5. SE-02 speichert Bewertung in SE-03
6. SE-02 aktualisiert Durchschnittsbewertung des Bewerteten
7. Bewertung wird im Profil sichtbar

---

## Quality Requirements

### SQR-01 – Performance

**Category:** Performance

**Beschreibung**

Die App muss responsiv sein und schnelle Ladezeiten haben, auch auf älteren Geräten.

**Applies To:** SE-01, SE-02

**Acceptance Criteria**

- App-Start: unter 5 Sekunden (auch auf älteren Geräten)
- Seitenaufrufe: unter 2 Sekunden
- Nachrichten: unter 2 Sekunden Zustellung
- Anfragen speichern: unter 3 Sekunden

**Unterstützung:** BQR-01 (Benutzerfreundlichkeit), BQR-02 (Reaktionszeit)

---

### SQR-02 – Skalierbarkeit

**Category:** Scalability

**Beschreibung**

Das System muss in der Lage sein, mit wachsender Nutzerzahl umzugehen.

**Applies To:** SE-02, SE-03, SE-04

**Acceptance Criteria**

- Unterstützt 5000 registrierte Nutzer ohne Performance-Verlust
- Container-Skalierung via Docker Compose möglich
- Redis Cache für Performance-Optimierung

**Unterstützung:** BG-01 (Nutzerbasis aufbauen)

---

### SQR-03 – Verfügbarkeit

**Category:** Availability

**Beschreibung**

Das System muss zuverlässig verfügbar sein.

**Applies To:** SE-01, SE-02, SE-03, SE-04

**Acceptance Criteria**

- 99% Verfügbarkeit während Betriebszeiten
- Geplante Wartung nur nachts
- Bei Ausfall: informative Fehlermeldung

**Unterstützung:** BQR-04 (Verfügbarkeit)

---

### SQR-04 – Sicherheit

**Category:** Security

**Beschreibung**

Das System muss sicher sein und die Daten der Nutzer schützen.

**Applies To:** SE-01, SE-02, SE-03

**Acceptance Criteria**

- JWT-basierte Authentifizierung mit Refresh Tokens
- Alle Datenübertragung verschlüsselt (TLS 1.2+)
- Keine sensiblen Daten im Klartext gespeichert
- Password-Hashing mit bcrypt

**Unterstützung:** BQR-03 (Datenschutz), BQR-05 (Vertrauensbildung)

---

### SQR-05 – Datenschutz

**Category:** Compliance

**Beschreibung**

Das System muss DSGVO-konform sein.

**Applies To:** SE-01, SE-02, SE-03

**Acceptance Criteria**

- Standortdaten nur mit Opt-in
- Datenschutzerklärung in App zugänglich
- Nutzer können Daten löschen (Right to be Forgotten)
- Datenverarbeitung nur mit Einwilligung
- Alle Daten auf deutschen Servern

**Unterstützung:** BQR-03 (Datenschutz), BC-03 (DSGVO-Compliance)

---

### SQR-06 – Geräte-Kompatibilität

**Category:** Compatibility

**Beschreibung**

Die App muss auf einem breiten Spektrum an Geräten funktionieren, einschließlich älterer Smartphones.

**Applies To:** SE-01, HE-02

**Acceptance Criteria**

- iOS 10+ unterstützt (iPhone 5S und neuer)
- Android 6+ unterstützt (ab 2015)
- Progressive Web App funktioniert in allen modernen Browsern
- Responsive Design für alle Bildschirmgrößen

**Unterstützung:** BC-04 (Technologie-Wahl)

---

### SQR-07 – Ressourcen-Effizienz

**Category:** Performance

**Beschreibung**

Das System muss effizient mit den Ressourcen der Stadt-Server umgehen.

**Applies To:** SE-02, SE-03, SE-04

**Acceptance Criteria**

- Moderate RAM-Nutzung (unter 6GB)
- CPU-Nutzung unter 80% bei Normalbetrieb
- Docker-Container mit Ressourcen-Limits
- Redis Caching für Datenbank-Entlastung

**Unterstützung:** SC-02 (Stadt-Server Constraints)

---

## Constraints

### SC-01 – Open Source Anforderung

**Category:** Resource

**Beschreibung**

Das Projekt muss vollständig mit Open-Source-Komponenten realisiert werden.

**Source:** Benutzer-Input

**Geltungsbereich:** Gesamtes System

**Acceptance Criteria**

- Node.js (Open Source)
- PostgreSQL (Open Source)
- Redis (Open Source)
- React.js (Open Source)
- OpenStreetMap (Open Source)
- Keine kostenpflichtigen Lizenzen

**Rückverweis auf BC-xx:** BC-01 (Budget-Limit)

---

### SC-02 – Stadt-Server (2020)

**Category:** Resource

**Beschreibung**

Das System muss auf den Servern der Stadt aus 2020 laufen.

**Source:** Benutzer-Input

**Geltungsbereich:** Backend-Infrastruktur

**Acceptance Criteria**

- Kompatibel mit Ubuntu 20.04 LTS
- Läuft mit 8GB RAM
- Docker-Unterstützung erforderlich
- Moderate Ressourcennutzung

**Rückverweis auf BC-xx:** BC-01 (Budget-Limit)

---

### SC-03 – Breite Geräteunterstützung

**Category:** Business

**Beschreibung**

Das System muss ein breites Spektrum an Endgeräten unterstützen, einschließlich älterer Smartphones.

**Source:** Benutzer-Input

**Geltungsbereich:** Frontend

**Acceptance Criteria**

- iOS 10+ Support (ab iPhone 5S)
- Android 6+ Support (ab 2015)
- PWA für browser-basierte Nutzung
- Keine native App erforderlich

**Rückverweis auf BC-xx:** BC-05 (Feature-Scope)

---

### SC-04 – DSGVO-Compliance

**Category:** Legal/Regulatory

**Beschreibung**

Die App muss den deutschen Datenschutzgesetzen entsprechen.

**Source:** BC-03 aus Solution Design

**Geltungsbereich:** Alle datenverarbeitenden Komponenten

**Acceptance Criteria**

- Datenschutzerklärung vorhanden
- Opt-in für alle Datenverarbeitungen
- Löschkonzept implementiert
- Alle Daten auf deutschen Servern

**Rückverweis auf BC-xx:** BC-03 (DSGVO-Compliance)

---

### SC-05 – Zeitrahmen

**Category:** Business

**Beschreibung**

Das Projekt muss innerhalb eines Semesters abgeschlossen werden.

**Source:** BC-02 aus Solution Design

**Geltungsbereich:** Gesamtes System

**Acceptance Criteria**

- MVP innerhalb von 4 Monaten entwickelbar
- Open Source beschleunigt Entwicklung
- PWA ermöglicht schnelle Iteration

**Rückverweis auf BC-xx:** BC-02 (Zeitrahmen)

---

## Annahmen-Liste (zu validieren)

| ID | Annahme | Validierungsstatus |
|----|---------|-------------------|
| SA-01 | Open Source und kostengünstig | Bestätigt |
| SA-02 | Betrieb auf Stadt-Servern (2020) | Bestätigt |
| SA-03 | Breite Geräteunterstützung (auch 2015) | Bestätigt |
| SA-04 | PWA statt Native App | Bestätigt |
| SA-05 | Node.js + PostgreSQL Backend | Bestätigt |
| SA-06 | iOS 10+ / Android 6+ Support | Bestätigt |

---

## Traceability-Matrix

| System Goal | Business Goal | System Scenario |
|-------------|---------------|-----------------|
| SG-01 | BG-03, BG-04 | SSc-01 |
| SG-02 | BG-02 | SSc-02, SSc-03 |
| SG-03 | BG-02 | SSc-02, SSc-03 |
| SG-04 | BG-05 | SSc-04 |
| SG-05 | BG-03 | SSc-05 |
| SG-06 | BG-04 | SSc-01, SSc-02 |

---

## Dokumentensteuerung

**Dokumentversion:** 1.0  
**Datum:** 24. April 2026  
**Autoren:** [Agent]  
**Status:** Entwurf – zur Überprüfung  

**Nächste Überprüfung:** [Nach Validierung der Annahmen]