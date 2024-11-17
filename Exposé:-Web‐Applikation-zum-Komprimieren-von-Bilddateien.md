## Projektbeteiligte
### Betreuer
[Christian Noss](https://github.com/cnoss),
[Volker Schaefer](https://github.com/vschaefer)
### Projektteam
* [Maximilian Elias Kellner](https://github.com/MaximilianKellner)
* [Oliver Russmann](https://github.com/orussmann)
* [Yassin El Fraygui](https://github.com/Yasabi04)
### Bildquellen:
* <a href="https://de.freepik.com/fotos-kostenlos/schoene-junge-frau-im-heimbuero-von-zu-hause-aus-arbeiten-telearbeitskonzept_11013636.htm#fromView=image_search&page=1&position=0&uuid=a81f63da-8267-4073-8d08-c29d3da8f4d2">Content Manager</a>
* <a href="https://de.freepik.com/fotos-kostenlos/schoener-junger-mann-im-urlaub_10853278.htm#fromView=image_search_similar&page=1&position=27&uuid=323e013a-1533-4ed2-a680-488d2f604b4c">Service Nutzer</a>

## Problemstellung
Während des gesamten Lebenszyklus einer Website werden Inhalte meist regelmäßig aktualisiert und erweitert. Insbesondere bei Medien wie Fotos und Videos treten dabei oft technische Herausforderungen auf. Service Nutzern fehlt es häufig an den notwendigen Kenntnissen, um Dateien in die passenden Formate, Auflösungen oder Dateigrößen zu konvertieren. Werden diese nicht optimierten Inhalte in das Content-Management-System (CMS) hochgeladen, kann dies zu einer Verlangsamung des CMS führen oder den Speicherplatz erheblich beanspruchen. Einige CMS lehnen solche Dateien zudem ab, da sie die Gestaltung beeinträchtigen, die Performance der Website negativ beeinflussen oder aufgrund inkompatibler Formate unzureichend oder gar nicht dargestellt werden können.

## Zielsetzung 
Um dieses Problem zu lösen, soll ein Service aufgebaut werden, welcher es einem Content Manager ermöglicht, die idealen Parameter für Medien auf der gegebenen Website zu finden und diese einzustellen. Diese Konfiguration soll dann jeweils für einen Link/ Service Nutzer gespeichert werden. Wenn der Service Nutzer den Dienst über den Link mit einer gespeicherten Konfiguration aufruft, soll er einfach Dateien hochladen und diese ohne weiteres Wissen konvertieren lassen können. 
Die Service Nutzer sollen bei diesem Service keinen Account erstellen müssen und werden alleine über den Link authentifiziert und zugeordnet.

## Probleme und Risiken
* Das Projekt handhabt große und komplexe Dateitypen. Dabei sind die Hardwareanforderungen vergleichsweise hoch und eine relativ große Speicherkapazität ist von Nöten. Wenn viele Nutzer gleichzeitig auf das System zugreifen könnte dies zu Überlastungen führen. Bei Cloud basierten Lösungen könnten in diesen Peaks zudem extrem hohe Kosten entstehen.

* Uploads von großen Dateien können viel Zeit in Anspruch nehmen. Zudem kann es zu Time-outs. Internetausfällen oder anderen Problemen in dieser Zeit kommen

* Konvertierung zwischen Pixel- und Vectorgrafiken können problematisch sein

* die Dateien könnten sensible Daten beinhalten. Besonders aus Bilddateien sind leicht personenbezogene Daten zu entnehmen. Diese müssen geschützt werden.

* Falls das System die Option bietet die Daten zwischenzuspeichern müssen diese redundant gespeichert werden, sodass es keine Datenverluste gibt, wenn Service Nutzern das System zum Zwischenspeichern nutzen und die Originaldatei löschen.

## Entwicklungspotenzial
### Lastverteilung
Bei einer hohen Auslastung des Systems durch übergroße oder einer hohen Anzahl hochgeladener Bilder kann es zu hohen Auslastung kommen. Wenn viele Prozesse um dieselben Ressourcen konkurrieren (z. B. CPU-Kerne oder RAM), kann dies zu Verzögerungen führen, da das Betriebssystem die Ressourcen zwischen den Prozessen aufteilen muss. Darüber hinaus ist es eine rechenintensive Aufgabe Bilder zu komprimieren. Bei mehreren Dateien komt es daher zu einer sehr hohen Auslastung der CPU. Hier könnte man je nach Bedarf server-seitige Optimierungen oder skalierbare Cloud-Lösungen (Amazon stellt bspw. je nach Nutzung mehr Speicher/Rechenleistung zur Verfügung) in Betracht ziehen. Dies wäre für Nutzer mit einer hohen Menge an Bildern von Vorteil, sodass eine Überbeanspruchung des Systems ausbleibt.

### Analysen
In der ersten Version soll der Content Manager lediglich dazu in der Lage sein, die Links für Service Nutzer zu erstellen und wenn nötig Punkte hinzuzufügen. Im Laufe der Zeit könnte man diesem aber auch Analysen des Systems zur Verfügung stellen, das Fragen wie "Welche Bildformate werden besonders oft genutzt?" beantworten kann. 
Wenn man über diese Informationen verfügt, könnte man in späteren Versionen dem Nutzer Konfigurationsvorlagen an die Hand geben (Formate für Instagram-Beiträge, Desktop-Hintergründe, etc.).


### Speicherung
Ein weiterer Aspekt zur Verbesserung unseres Systems ist die Speicherung der geladenen Inhalte. Wenn ein Nutzer ein bereits komprimiertes Bild erneut herunterladen möchte, muss er das momentan erneut komprimieren lassen. Anstatt dessen könnte man Caching verwenden um bereits hochgeladene Bilder nicht erneut komprimieren zu müssen. Dies würde die Effizienz/Nutzungskomfort steigern, da für den erneuten Download keine Punkte abgezogen werden.

## Nutzergruppen
### Service Nutzer
#### Erwartungen
- Eine problemlose Benutzererfahrung, bei der sie nur über einen Link ihre Dateien hochladen und die konvertierten Dateien direkt verwenden können.
- Sicherer, schneller Zugriff auf die benötigten Funktionen.
- Transparenz bei der Nutzung von Credits und einfache Handhabung, wenn das Creditsystem aktiv ist.
### Content Manager
#### Erwartungen
- Ein einfach zu bedienendes Dashboard oder Control-Panel für den Content Manager, um die Medienkonfigurationen für verschiedene Service Nutzer anzupassen.
- Möglichkeit, die Nutzung der Plattform zu überwachen (z. B. Anzahl der Conversions, Credit-Verbrauch).
- Eine flexible Plattform, die sich leicht an unterschiedliche Workflows (Bildgröße, Formate, Qualitätsstufen) anpassen lässt.
### Weitere Stakeholder

| Stakeholder                          | Typ   | Beschreibung                                                                                  |
|--------------------------------------|------------|-------------------------------------------------------------------------------------------------------|
| Cloud-Dienstleister                  | Sekundär   | Dienstleister für die Skalierbarkeit der Anwendung in der Cloud.                                      |
| API-Dienstleister                    | Sekundär   | Anbieter für Optimierungsdienste und zusätzliche Funktionalitäten.                                    |
| Bundesministerium der Justiz         | Tertiär    | Überwacht die Einhaltung des Urheberrechts und reguliert Inhalte wie Gewaltverherrlichung.            |
| Europäische Union           | Tertiär     | Regelt den Schutz personenbezogener Daten, um die Privatsphäre der Nutzer sicherzustellen.            |
| Bundesbeauftragte für den Datenschutz und die Informationsfreiheit        | Tertiär   | Nationale Instanzen zur Überwachung und Umsetzung der DSGVO-Konformität.                              |

## Personas
### Service Nutzer

<img src="https://github.com/user-attachments/assets/fa72bde5-467d-49a2-b236-b956d30a0c0a" alt="Asian man holding a camera looking for a good image motif" width="500">

Name: Mark Phan

Alter: 33

Beruf: Influencer/ Reiseblogger- und vlogger

Familienstand: Ledig

Berufserfahrung: Ingenieur

Einkommen: 25.000 € (Jahr)

#### Bio
- Geboren in München, mit vietnamesischen Wurzeln und starkem Interesse an der vietnamesischen Kultur
- Studium im Bereich Maschinenbau; danach mehrere Jahre in der Industrie tätig
- Leidenschaftlicher Reisender, betreibt gemeinsam mit seiner Partnerin Cecilia Meier einen YouTube-Kanal, Instagram-Account und Blog
- Hat seinen Job gekündigt, um Vollzeit-Resevlogger zu sein
- Hat seine Website selbst gestaltet und sich Kenntnisse in Webdesign und -entwicklung angeeignet

#### Charaktereigenschaften
- Diszipliniert
- Reiselustig
- Weltoffen
- Anpassungsfähig
- Kreativ
- Perfektionistisch
- Unorganisiert
- Stressanfällig

#### Nutzung von Medien und Technik
- Laptop (MacBook Pro)
- Smartphone (iPhone)
- Nikon Z30, Rode SmartLav+, GoPro
- Wordpress
- YouTube, Instagram, Twitter
- Google Sheets
- ChatGPT
- Discord

#### Frustrations
- Langsame Ladezeiten im Blog
- hohe Absprungrate
- unzureichende Google-Rankings
- Schwierigkeiten bei der korrekten Formatierung und Anpassung von Medieninhalten für verschiedene Social-Media-Plattformen

#### Goals
- Optimierung des Blogs für bessere User Experience, Performance und Google-Rankings, um Traffic und Sponsoreneinnahmen zu steigern
- Fehler bei manueller Anpassung zu vermeiden
- Medien an die Format- und Qualitätsanforderunge der jeweiligen Socia-Media Kanäle anpassen

#### Needs
- Automatisierte Medienbearbeitung für Social-Media-Formate mit Kategoriesierung und Anpassung

### Content Manager

<img src="https://github.com/user-attachments/assets/025f964f-928b-402d-855c-6a76e1890e83" alt="Woman with glasses sitting at a table looking at a laptop screen" width="500">

Name: Johanna Appleboum

Alter: 27

Beruf: Softwareentwicklerin/ Content Manager (Startup mit < 10 Mitarbeitern)

Familienstand: Ledig

Berufserfahrung: 2 Jahre

Einkommen: 45.000 € (Jahr)

#### Bio
- Bachelor in Informatik, abgeschlossen vor zwei Jahren; seitdem tätig in einem kleinen Start-Up
- Verantwortlich für das Projekt „OmniMize“ – ein Dienst zur Komprimierung von Medien (Video, Bild, Audio)
- Entwickelt und administriert eine Web App für Nutzer mit verschiedenen Anforderungen

#### Charaktereigenschaften
- Zuverlässig
- Gewissenhaft
- Engagiert
- Eigenständig
- Kritisch denkend
- Verantwortungsbewusst
- Übervorsichtig
- Kontrollbedürftig

#### Nutzung von Medien und Technik
- Laptop (Linux), Multi-Monitor Setup
- Smartphone (Android)
- AWS
- Jetbrains IDEs
- Docker
- Slack

#### Frustrations
- Unübersichtliche Navigation
- starres Dashboard-Design
- Leistungsprobleme bei hoher Auslastung, ohne Diagnosemöglichkeit in der Content-Manager-Oberfläche
- Unstrukturiertes Feedback des Service Nutzers im Postfach, das schwer zuzuordnen und zu priorisieren
- Keine Möglichkeit, kriminelle Inhalte automatisch zu erkennen und rechtzeitig zu melden

#### Goals
- optimale User Experience
- effizientes Arbeiten
- Verbesserungspotential für Softwareupdates identifizieren
- repetitive Arbeit eliminieren
- schädliche Inhalte finden

#### Needs
- Medienoptimierung ohne Einbrüche in Geschwindigkeit und Responsivität des Systems
- Anpassbares Dashboard für schnellen Zugriff und klare Kontextübersicht
- Tools zur Diagnose und Überwachung der Performance bei hoher Nutzung
- Automatisierte Bearbeitung und Kategorisierung von Service-Nutzer-Anfragen (Ticket-System)
- Automatische Erkennung krimineller Inhalte für rechtliche Schritte