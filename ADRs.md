# ADR: Auswahl von Docker als Containerisierungstechnologie

## Kontext
Für unser Projekt benötigen wir eine Containerisierungslösung, um:
- Konsistente Entwicklungsumgebungen sicherzustellen
- Den Deployment-Prozess zu vereinfachen und zu beschleunigen
- Skalierbarkeit zu ermöglichen
- Die Isolation von Services zu gewährleisten (Trennung von Softwarekomponenten)

## Entscheidung
Wir haben uns für Docker als Containerisierungstechnologie entschieden.

## Begründung

### Ausschlaggebende Faktoren

#### Vorhandene Expertise
- Das Team verfügt bereits über grundlegende Docker-Kenntnisse
- Mehrere Teammitglieder haben Docker in früheren Projekten eingesetzt
- Die Lernkurve für neue Teammitglieder wird als moderat eingeschätzt

#### Technische Vorteile
- Große, aktive Community mit umfangreicher Dokumentation
- Breite Verfügbarkeit von offiziellen Docker Images
- Gute Integration mit gängigen CI/CD-Tools
- Bewährte Stabilität und Performance

#### Praktische Aspekte
- Docker Desktop bietet eine benutzerfreundliche Entwicklungsumgebung
- Einfache Installation und Setup
- Gute IDE-Integration (VS Code, IntelliJ)

### Alternativen

#### Podman
- Ähnliche Funktionalität wie Docker
- Daemonless Architecture (Anwendung läuft nicht im Hintergrund, nur auf Anfrage)
- Weniger verbreitet, geringere Community (-> weniger Support)

#### Kubernetes (direkt)
- Zu komplex für unsere aktuellen Anforderungen
- Steile Lernkurve
- Überdimensioniert für Projektgröße

## Konsequenzen

### Positiv
- Schneller Projektstart durch vorhandenes Know-how
- Einfache Onboarding-Prozesse für neue Teammitglieder
- Große Auswahl an vorgefertigten Images
- Gute Dokumentationsmöglichkeiten durch Dockerfile

### Negativ
- Potenzielle Lock-in-Effekte durch Docker-spezifische Features (siehe Risiken)
- Mögliche Performance-Nachteile gegenüber nativen Lösungen
- Security-Updates müssen regelmäßig eingespielt werden

### Risiken
- Abhängigkeit von Docker Hub
- Mögliche Lizenzänderungen durch Docker


***

# ADR: Konvertierungstechnologie

##Kontext
Für unser Projekt benötogen wir eine Konvertierungslösung, die:
- Bilder zuverlässig komprimieren und anpassen kann
- die Qualitätssicherung gewährleistet (Datenintegrität)
- die Lauffähigkeit unserer Anwendung gewährleistet (-> Effizienz)

## Entscheidung
--- Steht noch aus ---

## Mögliche Optionen

1. Sharp.js

> * Eines der schnellsten Node.js Framweorks für Bildverarbeitung
> * Deutlich schneller als Alternativen wie ImageMagick oder GraphicsMagick
> * Speicherung in kleinen Streams (Bild wird nicht in den RAM geladen, sondern in kleinen Teilen verarbeitet)

2. Jimp

> * Reine JS-Implementierung
> * Keine nativen Abhängigkeiten
> * Deutlich langsamer als Sharp.js
> * Hoher Speicher- und Ressourcenverbrauch

3. GraphicsMagick/ImageMagick für Node.js

> * Sehr umfangreiche Funktionen (z.B. Bildmanipulation mit Effekten)
> * Benötigt externe Installation von GraphicsMagick
> * Langsamer als Sharp.js

4. Canvas

> * Volle Kontrolle über Bildmanipulation
> * Browser-ähnliche Nachteile bei API-Einbindung
> * Komplexe mplementierung
> * Weniger optimiert für Bildverarbeitung

# ADR: Backend

## Kontext:

Wir benötigen eine Laufzeitumgebung, um:
- JS Server-seitig ausführen zu können

## Entscheidung:

Wir haben uns für Deno entschieden.

## Begründung

- Deno (Laufzeitumgebung):
    - Good:
        - Build-In Testing, HTTP-Server, Formatter (analog zu Prettier), Lint
        - Große Standard-Library
        - Support von npm
        - confifuration > convention → lightweight, adaptive

    - Neutral:
        - Ressourcenschonender als Node.js
        - Support von Next.js, React.js, Vue.js
        - Support von TS (static typing)
        - API-Abstraktionen wie auf Client-Seite
        - Security first approach

## Alternativen

- Node.js (Laufzeitumgebung):
    - Good:
        - Großes Ökosystem (npm)
        - Support von JS
    - Neutral:
        - Große, aktive Community
        - Stabilität durch LTS
        - confifuration > convention → lightweight, adaptive
    - Bad:
        - Wenige built-in features

- Bun (Laufzeitumgebung):

    - Good:
        - Support von npm
        - Kompatibel zu Node.js APIs
        - confifuration > convention → lightweight, adaptive
    - Neutral:
        - Ressourcenschonender als Node.js
        - Große Standard-Library (HTTP-Server, Web-Socket)
        - Support von TS
        - “Schneller” als Node.js und Deno (queries per second)
    - Bad:
        - Relativ neu und “unreif”

- Nest.js (Framework):

    - Good:
        - Viele built-in Modulte und Features
    - Neutral:
        - 
    - Bad:
        - Großer Overhead
        - Steile Lernkurve
        - Architektur angelehnt an Angular

- Next.js (Framework):

    - Good:
        - Minimalistisch (z.B. keine eingebaute DB)
    - Neutral:
        - Fullstack Framework
        - Generiert React Views
    - Bad
        - Steile Lernkurve (wegen React)
        - Dynamic Typing file upload
        
- Express.js (Framework):

    - Good:
        - Easy to learn
        - Routing Management
        - Middleware libs
        - RESTful ready
    - Neutral:
        - Templating
        - Basiert auf Node.js
    - Bad:

- Spring Boot (Framework):

    - Good:
        - Leichtes Einbinden von Dependencies und Modulen (Initializr)
        - Embedded Server (Tomcat)
        - Kotlin/ Java (Static Typing)
        - MVC
    - Neutral:
        - Generiert HTML mittels Templates
        - convention > configuration
        - Support von Docker
        - Built-in Auth, Testing, ..
        - “Reifes” Framework
    - Bad: