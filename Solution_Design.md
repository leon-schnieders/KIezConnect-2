# Solution Design Concept – KiezConnect

**Version:** 1.0  
**Datum:** 24. April 2026  
**Status:** Entwurf  

---

## Annahmen

Dieses Solution Design basiert auf folgenden Annahmen (zu validieren):

| ID | Annahme |
|----|---------|
| A-01 | Budget: ~500-1000€ (kleines Kursprojekt) |
| A-02 | Zeitrahmen: 1 Semester (~4-5 Monate) |
| A-03 | Team: 1-2 Entwickler |
| A-04 | Geschäftsmodell: Kostenlos (Kursprojekt) |
| A-05 | Technologie: Flutter (Cross-Platform) |
| A-06 | Sicherheits-Checks: Basis-Verifizierung (E-Mail, Telefon) |
| A-07 | Pilotgebiet: Ein spezifisches Viertel |

---

## Vision

### Executive Summary – Future Press Release

**KiezConnect: Nachbarschaftshilfe wird digital – Erfolgreicher Pilot in Berlin-Mitte**

*Berlin, April 2027* – Vor einem Jahr startete KiezConnect als Pilotprojekt in einem Berliner Stadtteil. Heute ist die App aus dem Viertel nicht mehr wegzudenken. Über 300 aktive Nutzer haben in den ersten sechs Monaten mehr als 450 Hilfsanfragen gestellt und beantwortet.

> *"Ich brauchte Hilfe beim Aufbau eines neuen Regals. Über KiezConnect habe ich innerhalb von zwei Stunden einen Nachbarn gefunden, der mir geholfen hat. Früher hätte ich niemanden gekannt, den ich fragen könnte."* – Maria S., 34, Anwohnerin

Die App verbindet Menschen, die Hilfe brauchen, mit Nachbarn, die helfen möchten – einfach, sicher und vertrauenswürdig. Mit Kategorien wie Handwerk, Transport, Einkaufen und Gartenarbeit finden Nutzer schnell die richtige Unterstützung. Das integrierte Bewertungssystem schafft Vertrauen: Über 85% der abgeschlossenen Hilfeleistungen wurden mit 5 Sternen bewertet.

> *"Als Rentner habe ich Zeit, anderen zu helfen. Die App gibt mir die Möglichkeit, sinnvoll aktiv zu sein und gleichzeitig neue Menschen kennenzulernen."* – Heinrich K., 72, Helfer

KiezConnect respektiert die Privatsphäre der Nutzer: Standortdaten werden nur mit expliziter Zustimmung geteilt. Nutzer können ihr Viertel manuell auswählen oder die automatische Standorterkennung aktivieren. Die Basis-Verifizierung per E-Mail und Telefon sorgt für Sicherheit, ohne unnötige Daten zu erheben.

**Ausblick:** Das Team arbeitet an der Erweiterung auf weitere Stadtteile und plant soziale Features wie Nachbarschafts-Events und Gruppen-Chats.

---

### Business Goals

#### BG-01 – Nutzerbasis aufbauen

**Beschreibung**

Innerhalb von 6 Monaten nach Launch eine aktive Nutzerbasis von mindestens 200 Nutzern im Pilotgebiet aufbauen. Dies ist kritisch für den Netzwerkeffekt: Die App funktioniert nur, wenn genügend Nutzer sowohl Hilfe suchen als auch anbieten.

**Erfolgskriterien**

- Mindestens 200 registrierte Nutzer im Pilotgebiet
- Mindestens 50 aktive Nutzer pro Monat (mindestens eine Interaktion)
- Verhältnis von Hilfesuchenden zu Helfern: maximal 3:1

**Rationale**

Ohne kritische Masse an Nutzern hat die App keinen Wert. Der Netzwerkeffekt ist der wichtigste Erfolgsfaktor.

---

#### BG-02 – Hilfsanfragen erfolgreich vermitteln

**Beschreibung**

Mindestens 70% der Hilfsanfragen sollen innerhalb von 24 Stunden einen Helfer finden. Dies ist das Kernversprechen der App: Schnelle Hilfe im Viertel.

**Erfolgskriterien**

- 70% der Hilfsanfragen erhalten innerhalb von 24 Stunden einen Zusatz eines Helfers
- Durchschnittliche Antwortzeit: unter 12 Stunden
- Mindestens 50 abgeschlossene Hilfeleistungen in den ersten 6 Monaten

**Rationale**

Schnelle Vermittlung ist der Hauptgrund, warum Nutzer die App verwenden würden.

---

#### BG-03 – Vertrauen durch Qualität aufbauen

**Beschreibung**

Ein Vertrauenssystem etablieren, das Nutzern Sicherheit gibt, Hilfe anzufordern oder anzubieten. Bewertungen und Verifizierung sind die Grundpfeiler.

**Erfolgskriterien**

- Durchschnittliche Bewertung: ≥ 4.0 von 5 Sternen
- 100% der aktiven Nutzer sind verifiziert (E-Mail + Telefon)
- Keine schwerwiegenden Sicherheitsvorfälle

**Rationale**

Ohne Vertrauen werden Nutzer die App nicht nutzen. Gerade bei Hilfe im persönlichen Umfeld ist Vertrauen kritisch.

---

#### BG-04 – Datenschutz gewährleisten

**Beschreibung**

Die App muss vollständig DSGVO-konform sein und das Vertrauen der Nutzer in den Umgang mit ihren Daten stärken.

**Erfolgskriterien**

- 100% der Nutzer willigen aktiv in die Datennutzung ein
- Keine Datenschutzverletzungen
- Transparente Datenschutzerklärung jederzeit zugänglich

**Rationale**

Datenschutz ist in Deutschland besonders wichtig. Ein Verstoß könnte das gesamte Projekt gefährden.

---

#### BG-05 – Soziale Vernetzung fördern

**Beschreibung**

Neben praktischer Hilfe auch soziale Kontakte ermöglichen – Menschen, die einfach nur Nachbarn kennenlernen wollen, sollen die App nutzen können.

**Erfolgskriterien**

- Mindestens 20% der Nutzer nutzen auch die sozialen Features (Chat, Profil)
- Mindestens 10 neue Kontakte pro Monat über die App geknüpft

**Rationale**

Die soziale Komponente erweitert den Nutzerkreis und erhöht die Bindung an die App.

---

## Value Proposition

### Value Propositions by Customer Segment

#### VP-01 – Für Nachbarn, die Hilfe brauchen

**Customer Segment**

Menschen jeden Alters, die in einem Stadtteil wohnen und gelegentlich Hilfe bei alltäglichen Aufgaben benötigen (Reparaturen, Transport, Einkaufen, Gartenarbeit).

**Value**

- **Schnelle Hilfe vor Ort:** Innerhalb von Stunden Hilfe von Nachbarn erhalten, nicht Tagen
- **Gezielte Suche:** Kategorien ermöglichen schnelles Finden der richtigen Hilfe
- **Vertrauenswürdige Helfer:** Verifizierte Nutzer mit Bewertungen
- **Kostenlos:** Keine finanziellen Hürden, Hilfe gegen Gegenleistung oder symbolic
- **Privacy geschützt:** Standort nur nach Zustimmung, keine unnötigen Daten

**Current Alternatives**

- Facebook-Gruppen: Unübersichtlich, keine Verifizierung, Datenschutzbedenken
- Persönliches Netzwerk: Begrenzt, nicht immer verfügbar
- Professionelle Dienste: Teuer, unpersönlich

**Why Our Solution is Better**

- Schneller als persönliches Netzwerk
- Vertrauenswürdiger als Facebook-Gruppen
- Günstiger als professionelle Dienste
- Besserer Datenschutz als Alternativen

---

#### VP-02 – Für Nachbarn, die helfen möchten

**Customer Segment**

Menschen, die gerne im Viertel helfen möchten, aber keinen einfachen Weg kennen, ihre Verfügbarkeit bekannt zu geben. Oft ältere Menschen, Rentner, oder Menschen mit flexibler Zeit.

**Value**

- **Sinnvolle Zeitnutzung:** Zeit und Fähigkeiten sinnvoll einsetzen
- **Neue Kontakte:** Nachbarn kennenlernen, Gemeinschaft erleben
- **Flexibel:** Nur helfen, wenn man Zeit und Lust hat
- **Anerkennung:** Bewertungssystem gibt Wertschätzung
- **Kein Zwang:** Keine Verpflichtung, jederzeit pausieren

**Current Alternatives**

- Ehrenamtliche Organisationen: Oft bürokratisch, nicht flexibel
- Persönliches Fragen: Nur begrenztes Netzwerk
- Keine Möglichkeit: Viele wollen helfen, wissen aber nicht wie

**Why Our Solution is Better**

- Einfacher Zugang ohne bürokratische Hürden
- Flexibel und selbstbestimmt
- Direktes Feedback durch Bewertungen

---

#### VP-03 – Für Menschen, die soziale Kontakte suchen

**Customer Segment**

Menschen, die im Viertel neue Menschen kennenlernen möchten, ohne spezifische Hilfe zu benötigen. Dies können Neuankömmlinge, einsame Menschen oder einfach gesellige Nachbarn sein.

**Value**

- **Leichter Einstieg:** Profil erstellen und Kontakte knüpfen ohne sofort Hilfe anzufordern
- **Chat-Funktion:** Einfache Kommunikation mit Nachbarn
- **Lokale Gemeinschaft:** Teil eines Viertel-Netzwerks sein
- **Events (zukünftig):** Nachbarschaftstreffen organisieren

**Current Alternatives**

- Soziale Medien: Nicht standortbezogen, unpersönlich
- Bars/Cafés: Zufällig, nicht gezielt
- Vereine: Oft mit Verpflichtungen verbunden

**Why Our Solution is Better**

- Standortbezogen: Nur Menschen im eigenen Viertel
- Gezielt: Man kann nach Interessen filtern
- Niedrigschwellig: Keine Verpflichtungen

---

## Value Creation Architecture

### Executive Summary

**Visual Representation:**

```
┌─────────────────────────────────────────────────────────────────┐
│                    KiezConnect Wertschöpfung                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│    ┌──────────┐         ┌──────────────┐         ┌──────────┐  │
│    │  Nutzer  │◄───────►│  KiezConnect │◄───────►│  Nutzer  │  │
│    │(Hilfe    │         │    App       │         │(Hilfe    │  │
│    │ suchend) │         │  (Mobile)    │         │ anbietend│  │
│    └──────────┘         └──────────────┘         └──────────┘  │
│         │                      │                      │        │
│         │                      │                      │        │
│    ┌──────────┐         ┌──────────────┐         ┌──────────┐  │
│    │  Nutzer  │◄───────►│   Backend    │◄───────►│  Nutzer  │  │
│    │(Soziale  │         │   Server    │         │(Soziale  │  │
│    │ Kontakte)│         │  (Firebase) │         │ Kontakte)│  │
│    └──────────┘         └──────────────┘         └──────────┘  │
│                                                                  │
│    Externe Dienste:                                               │
│    ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│    │   E-Mail     │  │    SMS      │  │   Maps      │          │
│    │  Provider    │  │  Provider    │  │   API       │          │
│    └──────────────┘  └──────────────┘  └──────────────┘          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Narrative Description**

Die Wertschöpfung von KiezConnect basiert auf drei Hauptgruppen:

1. **Nutzer (Kunden):** Sowohl Hilfesuchende als auch Helfer und sozial Orientierte. Sie interagieren primär mit der Mobile App.

2. **KiezConnect Plattform:** Die Mobile App (Frontend) und der Backend-Server (Firebase) bilden das digitale Rückgrat. Die App ermöglicht die Interaktion, der Server verwaltet Daten, Authentifizierung und Matching.

3. **Externe Partner:** E-Mail- und SMS-Provider für Benachrichtigungen, Maps-API für Standortdienste.

---

### Value Creation Elements

#### VCA-01 – Hilfesuchender Nutzer

**Type:** Customer

**Description**

Ein Nachbar, der aktuell Hilfe bei einer alltäglichen Aufgabe benötigt und die App nutzt, um Hilfe im Viertel zu finden.

**Role in Value Creation**

- Erstellt Hilfsanfragen mit Beschreibung und Kategorie
- Sucht und filtert verfügbare Helfer
- Kommuniziert mit potenziellen Helfern
- Bewertet erhaltene Hilfe

**Interacts With**

- VCA-02 (Helfer)
- VCA-04 (KiezConnect App)
- VCA-05 (Backend Server)

**Value Received**

- VP-01 (Schnelle, vertrauenswürdige Hilfe vor Ort)

---

#### VCA-02 – Helfender Nutzer

**Type:** Customer

**Description**

Ein Nachbar, der seine Zeit und Fähigkeiten anbietet, um anderen im Viertel zu helfen.

**Role in Value Creation**

- Profil mit Fähigkeiten und Verfügbarkeit erstellen
- Hilfsanfragen im Viertel durchsuchen
- Hilfe anbieten und Zusagen machen
- Hilfeleistungen durchführen
- Bewertungen erhalten

**Interacts With**

- VCA-01 (Hilfesuchender)
- VCA-04 (KiezConnect App)
- VCA-05 (Backend Server)

**Value Received**

- VP-02 (Sinnvolle Zeitnutzung, neue Kontakte, Anerkennung)

---

#### VCA-03 – Sozial orientierter Nutzer

**Type:** Customer

**Description**

Ein Nachbar, der primär soziale Kontakte sucht und die App als Community-Plattform nutzt.

**Role in Value Creation**

- Profil erstellen und Interessen angeben
- Mit anderen Nutzern chatten
- Events oder Treffen organisieren (zukünftig)
- Teil der Nachbarschafts-Community sein

**Interacts With**

- VCA-04 (KiezConnect App)
- VCA-05 (Backend Server)

**Value Received**

- VP-03 (Soziale Kontakte, Gemeinschaftsgefühl)

---

#### VCA-04 – KiezConnect Mobile App

**Type:** Digital Element

**Description**

Die mobile Anwendung für iOS und Android, die als Haupt-Interface für alle Nutzer dient.

**Role in Value Creation**

- Nutzer-Authentifizierung und Profilverwaltung
- Hilfsanfragen erstellen und durchsuchen
- Chat und Nachrichtenfunktion
- Standort-basierte Dienste
- Bewertungssystem

**Interacts With**

- VCA-01, VCA-02, VCA-03 (Nutzer)
- VCA-05 (Backend Server)

**Value Provided**

- Ermöglicht alle Kernfunktionen der App
- Schnittstelle für Nutzerinteraktionen

**Implemented As**

- Flutter App (Cross-Platform)

---

#### VCA-05 – Backend Server (Firebase)

**Type:** Digital Element

**Description**

Der Cloud-basierte Backend-Dienst, der Datenverwaltung, Authentifizierung und Business-Logik bereitstellt.

**Role in Value Creation**

- Benutzer-Authentifizierung (E-Mail, Telefon)
- Datenbank für Profile, Anfragen, Nachrichten
- Push-Benachrichtigungen
- Matching-Algorithmus für Hilfsanfragen
- Sicherheits- und Datenschutzfunktionen

**Interacts With**

- VCA-04 (Mobile App)
- Externe Dienste (E-Mail, SMS, Maps)

**Value Provided**

- Zentrales Datenmanagement
- Sichere Authentifizierung
- Skalierbare Infrastruktur

---

## Information Architecture

### Executive Summary

**Visual Representation:**

```
┌─────────────────────────────────────────────────────────────────┐
│                    KiezConnect Information Model                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│    ┌─────────────┐                                               │
│    │   User     │◄────────────────────────────┐                  │
│    └─────────────┘                              │                  │
│         │ 1:N                                 │                  │
│         │                                      │                  │
│    ┌────┴────┐                    ┌────────────┴─────────┐       │
│    │ Profile │                    │    HelpRequest      │       │
│    └─────────┘                    └──────────┬──────────┘       │
│                                              │ 1:N               │
│                                              │                   │
│                                    ┌─────────┴────────┐          │
│                                    │  HelpOffer      │          │
│                                    └─────────┬────────┘          │
│                                              │                   │
│                                              │ 1:1               │
│                                    ┌─────────┴────────┐          │
│                                    │   Conversation  │          │
│                                    └─────────┬────────┘          │
│                                              │                   │
│                                              │ 1:N               │
│                                    ┌─────────┴────────┐          │
│                                    │    Message       │          │
│                                    └───────────────────┘          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Narrative Description**

KiezConnect verwaltet fünf Haupttypen von Geschäftsinformationen:

1. **User:** Alle registrierten Nutzer mit ihren Profilen und Einstellungen
2. **Profile:** Nutzerprofile mit Namen, Fähigkeiten, Verfügbarkeit und Bewertungen
3. **HelpRequest:** Hilfsanfragen mit Beschreibung, Kategorie, Status und Standort
4. **HelpOffer:** Angebote von Helfern auf Hilfsanfragen
5. **Conversation/Message:** Chat-Unterhaltungen zwischen Nutzern

Diese Informationstypen verbinden die verschiedenen Nutzergruppen und ermöglichen das Matching von Hilfesuchenden und Helfern.

---

### Business Entities

#### BE-01 – User

**Description**

Ein registrierter Nutzer der KiezConnect-App. Kann sowohl Hilfe suchen als auch anbieten.

**Key Information**

- Benutzer-ID (eindeutig)
- E-Mail-Adresse (verifiziert)
- Telefonnummer (verifiziert)
- Anzeigename
- Profilbild (optional)
- Adresse/Standort (nur Viertel, nicht exakt)
- Interessen/Fähigkeiten
- Verfügbarkeitsstatus
- Registrierungsdatum
- Letzte Aktivität

**Relationships**

- Hat ein Profile (BE-02)
- Erstellt mehrere HelpRequests (BE-03)
- Bietet Hilfe an in HelpOffers (BE-04)
- Nimmt teil an Conversations (BE-05)

---

#### BE-02 – Profile

**Description**

Das erweiterte Profil eines Nutzers mit Informationen, die anderen Nutzern angezeigt werden.

**Key Information**

- Profil-ID
- Benutzer-ID (FK)
- Über mich-Text
- Fähigkeiten (Liste)
- Verfügbarkeit (Zeiten, Tage)
- Alter (optional)
- Interessen
- Bewertungsdurchschnitt
- Anzahl Bewertungen

**Relationships**

- Gehört zu einem User (BE-01)

---

#### BE-03 – HelpRequest

**Description**

Eine Anfrage nach Hilfe von einem Nutzer. Der Kerninhalt der App.

**Key Information**

- Anfrage-ID
- Ersteller-ID (User, FK)
- Titel
- Beschreibung
- Kategorie (Handwerk, Transport, Einkaufen, Garten, Sonstiges)
- Standort (Viertel)
- Gewünschter Zeitraum
- Status (offen, in Bearbeitung, erledigt, storniert)
- Erstellungsdatum
- Aktualisierungsdatum

**Relationships**

- Erstellt von einem User (BE-01)
- Hat mehrere HelpOffers (BE-04)

---

#### BE-04 – HelpOffer

**Description**

Ein Angebot eines Helfers auf eine Hilfsanfrage.

**Key Information**

- Offer-ID
- Anfrage-ID (FK, HelpRequest)
- Helfer-ID (User, FK)
- Nachricht
- Vorgeschlagener Zeitpunkt
- Status (ausstehend, angenommen, abgelehnt, zurückgezogen)
- Erstellungsdatum

**Relationships**

- Bezieht sich auf HelpRequest (BE-03)
- Erstellt von einem User (BE-01)

---

#### BE-05 – Conversation

**Description**

Eine Chat-Unterhaltung zwischen zwei oder mehr Nutzern.

**Key Information**

- Conversation-ID
- Teilnehmer-IDs (Liste)
- Letzte Nachricht
- Letzte Aktivität
- Erstellungsdatum

**Relationships**

- Hat mehrere Messages (BE-06)
- Beteiligt mehrere Users (BE-01)

---

#### BE-06 – Message

**Description**

Eine einzelne Nachricht in einer Conversation.

**Key Information**

- Message-ID
- Conversation-ID (FK)
- Absender-ID (User, FK)
- Inhalt
- Timestamp
- Gelesen-Status

**Relationships**

- Gehört zu Conversation (BE-05)
- Gesendet von User (BE-01)

---

#### BE-07 – Review

**Description**

Eine Bewertung nach einer abgeschlossenen Hilfeleistung.

**Key Information**

- Review-ID
- Anfrage-ID (FK)
- Bewerter-ID (User, FK)
- Bewerteter-ID (User, FK)
- Sterne (1-5)
- Kommentar (optional)
- Timestamp

**Relationships**

- Bezogen auf HelpRequest (BE-03)
- Bewerter und Bewerteter sind Users (BE-01)

---

## Business Processes

### Executive Summary

KiezConnect unterstützt fünf Haupt-Geschäftsprozesse:

1. **Benutzer-Registrierung:** Neuer Nutzer erstellt Konto und Profil
2. **Hilfe suchen:** Nutzer erstellt Anfrage und findet Helfer
3. **Hilfe anbieten:** Nutzer findet Anfragen und bietet Hilfe an
4. **Kommunikation:** Nutzer chatten miteinander
5. **Bewertung:** Nutzer bewerten abgeschlossene Hilfeleistungen

---

### Business Process Specifications

#### BP-01 – Benutzer-Registrierung

**Summary**

Ein neuer Nutzer registriert sich in der KiezConnect-App, verifiziert seine E-Mail und Telefonnummer und erstellt ein Profil. Der Prozess dauert ca. 5-10 Minuten.

**Involved Parties**

- VCA-01, VCA-02, VCA-03 (Neuer Nutzer)
- VCA-04 (KiezConnect App)
- VCA-05 (Backend Server)

**Business Goals**

- BG-01 (Nutzerbasis aufbauen)
- BG-03 (Vertrauen durch Qualität)

**Creates/Updates**

- Creates: User (BE-01)
- Creates: Profile (BE-02)

**Process Steps**

1. Der Nutzer lädt die App herunter und startet sie
2. Der Nutzer gibt seine E-Mail-Adresse ein und bestätigt sie
3. Der Nutzer gibt seine Telefonnummer ein und verifiziert sie per SMS-Code
4. Der Nutzer erstellt einen Anzeigenamen und (optional) ein Profilbild
5. Der Nutzer wählt sein Viertel (manuell oder automatisch)
6. Der Nutzer gibt Interessen und Fähigkeiten ein
7. Der Nutzer akzeptiert die Datenschutzerklärung
8. Das System erstellt den Account und das Profil
9. Der Nutzer erhält eine Bestätigung und kann die App nutzen

**Alternative Flows**

- Wenn E-Mail nicht verifiziert werden kann: Fehlermeldung, erneut versuchen
- Wenn Telefonnummer nicht verifiziert werden kann: Alternative E-Mail-Option anbieten

---

#### BP-02 – Hilfe suchen

**Summary**

Ein Nutzer, der Hilfe benötigt, erstellt eine Hilfsanfrage, erhält Angebote von Helfern und wählt einen Helfer aus. Der Prozess dauert typischerweise 1-24 Stunden.

**Involved Parties**

- VCA-01 (Hilfesuchender)
- VCA-02 (Helfer)
- VCA-04 (KiezConnect App)
- VCA-05 (Backend Server)

**Business Goals**

- BG-02 (Hilfsanfragen erfolgreich vermitteln)
- BG-03 (Vertrauen durch Qualität)

**Creates/Updates**

- Creates: HelpRequest (BE-03)
- Creates: HelpOffer (BE-04)
- Updates: HelpRequest Status

**Process Steps**

1. Der hilfesuchende Nutzer öffnet die App und tippt auf "Hilfe anfordern"
2. Der Nutzer wählt eine Kategorie (Handwerk, Transport, Einkaufen, Garten, Sonstiges)
3. Der Nutzer gibt einen Titel und eine Beschreibung ein
4. Der Nutzer gibt den gewünschten Zeitraum ein
5. Der Nutzer bestätigt den Standort (Viertel)
6. Der Nutzer sendet die Anfrage ab
7. Das System speichert die Anfrage und benachrichtigt relevante Helfer im Viertel
8. Helfer sehen die Anfrage und können Angebote erstellen
9. Der hilfesuchende Nutzer erhält Angebote und kann Profile und Bewertungen der Helfer einsehen
10. Der hilfesuchende Nutzer wählt einen Helfer aus und bestätigt die Auswahl
11. Beide Nutzer erhalten eine Bestätigung und können chatten

**Alternative Flows**

- Wenn keine Helfer reagieren: Nach 24h Erinnerung an hilfesuchenden Nutzer
- Wenn Nutzer die Anfrage stornieren möchte: Anfrage kann jederzeit storniert werden

---

#### BP-03 – Hilfe anbieten

**Summary**

Ein helfender Nutzer durchsucht offene Hilfsanfragen im Viertel und bietet seine Hilfe an. Der Prozess dauert ca. 2-5 Minuten.

**Involved Parties**

- VCA-02 (Helfer)
- VCA-01 (Hilfesuchender)
- VCA-04 (KiezConnect App)
- VCA-05 (Backend Server)

**Business Goals**

- BG-02 (Hilfsanfragen erfolgreich vermitteln)
- BG-03 (Vertrauen durch Qualität)

**Creates/Updates**

- Creates: HelpOffer (BE-04)
- Updates: HelpRequest Status

**Process Steps**

1. Der helfende Nutzer öffnet die App und sieht offene Anfragen im Viertel
2. Der Nutzer kann nach Kategorie filtern
3. Der Nutzer klickt auf eine Anfrage und liest die Details
4. Der Nutzer sieht das Profil und die Bewertungen des Hilfesuchenden
5. Der Nutzer entscheidet, ob er helfen kann und möchte
6. Der Nutzer erstellt ein Angebot mit einer kurzen Nachricht
7. Das System sendet das Angebot an den hilfesuchenden Nutzer
8. Der hilfesuchende Nutzer kann das Angebot annehmen oder ablehnen

**Alternative Flows**

- Wenn Nutzer kein Angebot machen möchte: Zurück zur Übersicht
- Wenn Angebot abgelehnt wird: Nutzer wird benachrichtigt, kann andere Anfragen prüfen

---

#### BP-04 – Kommunikation

**Summary**

Zwei Nutzer (hilfesuchend und helfend) kommunizieren miteinander, um die Hilfeleistung zu koordinieren. Der Prozess ist asynchron und kann beliebig lange dauern.

**Involved Parties**

- VCA-01 (Hilfesuchender)
- VCA-02 (Helfer)
- VCA-04 (KiezConnect App)
- VCA-05 (Backend Server)

**Business Goals**

- BG-02 (Hilfsanfragen erfolgreich vermitteln)
- BG-05 (Soziale Vernetzung fördern)

**Creates/Updates**

- Creates: Conversation (BE-05)
- Creates: Message (BE-06)

**Process Steps**

1. Wenn ein Helfer ein Angebot annimmt, wird automatisch eine Conversation erstellt
2. Beide Nutzer können in der Conversation chatten
3. Nachrichten werden in Echtzeit zugestellt
4. Nutzer können Details klären (genauer Zeitpunkt, Treffpunkt, etc.)
5. Nach Abschluss der Hilfe kann die Conversation geschlossen werden

**Alternative Flows**

- Wenn ein Nutzer keine Nachrichten mehr erhalten möchte: Conversation stummschalten
- Bei Missbrauch: Möglichkeit, Conversation zu melden

---

#### BP-05 – Bewertung

**Summary**

Nach Abschluss einer Hilfeleistung können beide Parteien sich gegenseitig bewerten. Dies schafft Vertrauen und hilft anderen Nutzern bei der Entscheidung.

**Involved Parties**

- VCA-01 (Hilfesuchender)
- VCA-02 (Helfer)
- VCA-04 (KiezConnect App)
- VCA-05 (Backend Server)

**Business Goals**

- BG-03 (Vertrauen durch Qualität)

**Creates/Updates**

- Creates: Review (BE-07)
- Updates: User Bewertungsdurchschnitt

**Process Steps**

1. Nach Abschluss der Hilfeleistung (beide bestätigen) werden beide Nutzer zur Bewertung aufgefordert
2. Der Nutzer vergibt 1-5 Sterne
3. Der Nutzer kann einen optionalen Kommentar eingeben
4. Das System speichert die Bewertung
5. Der Bewertungsdurchschnitt des anderen Nutzers wird aktualisiert

**Alternative Flows**

- Wenn ein Nutzer nicht bewertet: Kein Zwang, Bewertung ist optional
- Wenn Bewertung unfair erscheint: Möglichkeit, Bewertung zu melden

---

## Quality Requirements

### Business Quality Requirements

#### BQR-01 – Benutzerfreundlichkeit

**Category:** Service Quality

**Description**

Die App muss einfach zu bedienen sein, auch für Nutzer, die nicht technikaffin sind. Eine intuitive Benutzerführung ist entscheidend für die Akzeptanz.

**Applies To**

- BP-01 (Benutzer-Registrierung)
- BP-02 (Hilfe suchen)
- VP-01, VP-02, VP-03

**Acceptance Criteria**

- Registrierung in unter 10 Minuten abgeschlossen
- Hilfsanfrage in unter 3 Minuten erstellt
- Durchschnittliche App-Bewertung in Stores: ≥ 4.0 Sterne
- Nutzer können alle Funktionen ohne Anleitung nutzen

---

#### BQR-02 – Reaktionszeit

**Category:** Business Performance

**Description**

Die App muss schnell und responsiv sein. Ladezeiten sollten minimal sein, um die Nutzererfahrung nicht zu beeinträchtigen.

**Applies To**

- VCA-04 (KiezConnect App)
- VCA-05 (Backend Server)

**Acceptance Criteria**

- App-Start: unter 3 Sekunden
- Seitenaufrufe: unter 1 Sekunde
- Nachrichten: unter 2 Sekunden Zustellung
- Benachrichtigungen: unter 5 Sekunden nach Ereignis

---

#### BQR-03 – Datenschutz

**Category:** Compliance

**Description**

Die App muss vollständig DSGVO-konform sein. Nutzer müssen volle Kontrolle über ihre Daten haben.

**Applies To**

- Alle Prozesse und Value Propositions

**Acceptance Criteria**

- 100% der Nutzer willigen aktiv in Datennutzung ein
- Datenschutzerklärung jederzeit zugänglich
- Standortdaten nur mit expliziter Zustimmung
- Nutzer können Daten löschen lassen
- Keine Weitergabe an Dritte ohne Zustimmung

---

#### BQR-04 – Verfügbarkeit

**Category:** Service Quality

**Description**

Die App muss zuverlässig verfügbar sein. Nutzer müssen jederzeit auf die Kernfunktionen zugreifen können.

**Applies To**

- VCA-04 (KiezConnect App)
- VCA-05 (Backend Server)

**Acceptance Criteria**

- Verfügbarkeit: 99% (außer geplante Wartung)
- Geplante Wartung nur nachts (2-5 Uhr)
- Bei Ausfall: informative Fehlermeldung

---

#### BQR-05 – Vertrauensbildung

**Category:** Customer Satisfaction

**Description**

Das Vertrauenssystem muss glaubwürdig und transparent sein. Nutzer müssen sich sicher fühlen.

**Applies To**

- BP-05 (Bewertung)
- VP-01, VP-02

**Acceptance Criteria**

- 100% der aktiven Nutzer sind verifiziert
- Bewertungen sind für alle sichtbar
- Keine gefälschten Bewertungen (Monitoring)
- Sicherheits-Checks werden transparent kommuniziert

---

#### BQR-06 – Lokale Relevanz

**Category:** Business Performance

**Description**

Die App muss wirklich nur relevante Hilfsanfragen im Viertel anzeigen. Standortdaten müssen korrekt verwendet werden.

**Applies To**

- BP-02 (Hilfe suchen)
- BP-03 (Hilfe anbieten)

**Acceptance Criteria**

- Anfragen werden nur im selben Viertel angezeigt
- Standortauswahl ist korrekt
- Nutzer können Viertel manuell ändern

---

## Constraints

### Business Constraints

#### BC-01 – Budget-Limit

**Category:** Resource

**Description**

Das Projekt hat ein begrenztes Budget als Kursprojekt.

**Source:** Kursanforderungen

**Geltungsbereich:** Gesamtes Projekt

**Acceptance Criteria**

- Entwicklungskosten unter 1000€
- Keine kostenpflichtigen Lizenzen für kritische Komponenten
- Nutzung von Firebase (kostenloser Tier ausreichend)

---

#### BC-02 – Zeitrahmen

**Category:** Business

**Description**

Das Projekt muss innerhalb eines Semesters (ca. 4-5 Monate) abgeschlossen werden.

**Source:** Kursplan

**Geltungsbereich:** Gesamtes Projekt

**Acceptance Criteria**

- MVP innerhalb von 4 Monaten
- Finale Abgabe am Ende des Semesters
- Dokumentation vollständig

---

#### BC-03 – DSGVO-Compliance

**Category:** Legal/Regulatory

**Description**

Die App muss den deutschen Datenschutzgesetzen entsprechen.

**Source:** Deutsche Gesetzgebung

**Geltungsbereich:** Alle datenverarbeitenden Komponenten

**Acceptance Criteria**

- Datenschutzerklärung vorhanden
- Opt-in für alle Datenverarbeitungen
- Löschkonzept implementiert
- Keine unnötigen Daten erhoben

---

#### BC-04 – Technologie-Wahl

**Category:** Resource

**Description**

Das Team hat begrenzte Erfahrung mit App-Entwicklung.

**Source:** Team-Fähigkeiten

**Geltungsbereich:** Technologie-Entscheidungen

**Acceptance Criteria**

- Flutter oder React Native (bekannter)
- Firebase für Backend (einfach einzurichten)
- Keine komplexen Custom-Entwicklungen

---

#### BC-05 – Feature-Scope

**Category:** Business

**Description**

Als Kursprojekt muss der Scope realistisch bleiben. Nicht alle Features können in einem Semester umgesetzt werden.

**Source:** Projektumfang

**Geltungsbereich:** Feature-Priorisierung

**Acceptance Criteria**

- Mindestens 3 Kernfunktionen vollständig implementiert
- Optionale Features nur wenn Zeit bleibt
- Klare Priorisierung: Must-have vs. Nice-to-have

---

## Annahmen-Liste (zu validieren)

| ID | Annahme | Validierungsstatus |
|----|---------|-------------------|
| A-01 | Budget: ~500-1000€ | Offen |
| A-02 | Zeitrahmen: 1 Semester | Offen |
| A-03 | Team: 1-2 Entwickler | Offen |
| A-04 | Geschäftsmodell: Kostenlos | Bestätigt |
| A-05 | Technologie: Flutter | Offen |
| A-06 | Sicherheits-Checks: Basis | Bestätigt |
| A-07 | Pilotgebiet: Ein Viertel | Bestätigt |

---

## Dokumentensteuerung

**Dokumentversion:** 1.0  
**Datum:** 24. April 2026  
**Autoren:** [Agent]  
**Status:** Entwurf – zur Überprüfung  

**Nächste Überprüfung:** [Nach Validierung der Annahmen]