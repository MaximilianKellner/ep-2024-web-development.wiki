# ADR: Auswahl von Docker als Containerisierungstechnologie

## Status

--- Steht noch aus ---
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
- Wir verfügen bereits über grundlegende Docker-Kenntnisse
- Wir haben Docker in früheren Projekten eingesetzt
- Einfache Einarbeitung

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

[0001 - Frontend Design](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/ADR/0001-frontend-design.md)<br>
[0002 - Frontend Logic](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/ADR/0002-frontend-logic.md)<br>
[0003 - Dateispeicherung](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/ADR/0003-dateispeicherung.md)<br>
[0004 - Backend Main-Stack](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/ADR/0004-backend-main-stack.md)<br>
[0005 - Komprimierung](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/ADR/0005-komprimierung.md)<br>
[0006 - Backend Web-Framework](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/ADR/0006-backend-web-framework.md)<br>
[0007 - Backend Remote Push-Notification-Service](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/ADR/0007-backend-remote-push-notification-web.md)<br>
[0008 - Backend E-Mail-Notification](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/ADR/0008-backend-email-notification.md)<br>
[0009 - Backend File-Download](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/ADR/0009-backend-file-download.md)<br>
[0010 - Frontend File-Transfer with Indication](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/ADR/0010-frontend-file-transfer-with-indication.md)<br>