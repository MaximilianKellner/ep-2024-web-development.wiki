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