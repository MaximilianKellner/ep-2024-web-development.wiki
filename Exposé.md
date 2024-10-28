# Exposé: Web-Applikation zum Komprimieren von Bilddateien

## Projektbeteiligte
### Professor
[Christian Noss](https://github.com/cnoss)
### Mentor
[Volker Schaefer](https://github.com/vschaefer)
### Projetteam
[Maximilian Elias Kellner](https://github.com/MaximilianKellner)

[Oliver Russmann](https://github.com/orussmann)

[Yassin El Fraygui](https://github.com/Yasabi04)

## Problemstellung
Nach der Fertigstellung einer Website müssen Inhalte oft regelmäßig angepasst und erweitert werden. Besonders bei Medien wie Fotos und Videos treten jedoch häufig Probleme auf. Kunden fehlt meist das Wissen, um die Dateien in die richtigen Formate, Auflösungen oder Dateigrößen zu konvertieren.
Wenn diese unoptimierten Inhalte in das CMS hochgeladen werden, können sie das Content-Management-System (CMS) verlangsamen oder den Speicher überfüllen. Manche CMS Systeme lehnen derartige Dateien auch ab, da sie das Design stören, die Performance der Website beeinträchtigen oder aufgrund falscher Formate schlecht oder gar nicht dargestellt werden können.

## Zielsetzung 
Um dieses Problem zu lösen, soll ein Service aufgebaut werden, welcher es einem Admin ermöglicht, die idealen Attribute für Medien auf der gegebenen Website zu finden und diese einzustellen. Diese Konfiguration soll dann jeweils für einen Link/Kunden gespeichert werden. Wenn der Kunde den Dienst über den Link mit einer gespeicherten Konfiguration aufruft, soll er einfach Dateien hochladen und diese ohne weiteres Wissen konvertieren lassen können. 
Die Kunden sollen bei diesem Service keinen Account erstellen müssen und werden alleine über den Link authentifiziert und zugeordnet.

## Probleme und Risiken
* Das Projekt handhabt große und komplexe Dateitypen. Dabei sind die Hardwareanforderungen vergleichsweise hoch und eine relativ große Speicherkapazität ist von Nöten. Wenn viele Nutzer gleichzeitig auf das System zugreifen könnte dies zu Überlastungen führen. Bei Cloud basierten Lösungen könnten in diesen Peaks zudem extrem hohe Kosten entstehen.

* die Dateien könnten sensible Daten beinhalten. Besonders aus Bilddateien sind leicht personenbezogene Daten zu entnehmen. Diese müssen geschützt werden.
* Falls das System die Option bietet die Daten zwischenzuspeichern müssen diese redundant gespeichert werden, sodass es keine Datenverluste gibt, wenn Kunden das System zum Zwischenspeichern nutzen und die Originaldatei löschen.


## Entwicklungspotenzial
### Lastverteilung
Bei einer hohen Auslastung des Systems durch übergroße oder einer hohen Anzahl hochgeladener Bilder kann es zu hohen Auslastung kommen. Wenn viele Prozesse um dieselben Ressourcen konkurrieren (z. B. CPU-Kerne oder RAM), kann dies zu Verzögerungen führen, da das Betriebssystem die Ressourcen zwischen den Prozessen aufteilen muss. Darüber hinaus ist es eine rechenintensive Aufgabe Bilder zu komprimieren. Bei mehreren Dateien komt es daher zu einer sehr hohen Auslastung der CPU. Hier könnte man je nach Bedarf server-seitige Optimierungen oder skalierbare Cloud-Lösungen (Amazon stellt bspw. je nach Nutzung mehr Speicher/Rechenleistung zur Verfügung) in Betracht ziehen. Dies wäre für Nutzer mit einer hohen Menge an Bildern von Vorteil, sodass eine Überbeanspruchung des Systems ausbleibt.

### Analysen
In der ersten Version soll der Admin lediglich dazu in der Lage sein, die Links für Kunden zu erstellen und wenn nötig Punkte hinzuzufügen. Im Laufe der Zeit könnte man diesem aber auch Analysen des Systems zur Verfügung stellen, das Fragen wie "Welche Bildformate werden besonders oft genutzt?" beantworten kann. 
Wenn man über diese Informationen verfügt, könnte man in späteren Versionen dem Nutzer Konfigurationsvorlagen an die Hand geben (Formate für Instagram-Beiträge, Desktop-Hintergründe, etc.).


### Speicherung
Ein weiterer Aspekt zur Verbesserung unseres Systems ist die Speicherung der geladenen Inhalte. Wenn ein Nutzer ein bereits komprimiertes Bild erneut herunterladen möchte, muss er das momentan erneut komprimieren lassen. Anstatt dessen könnte man Caching verwenden um bereits hochgeladene Bilder nicht erneut komprimieren zu müssen. Dies würde die Effizienz/Nutzungskomfort steigern, da für den erneuten Download keine Punkte abgezogen werden.

## Nutzergruppen
### Kunden
#### Erwartungen
- Eine problemlose Benutzererfahrung, bei der sie nur über einen Link ihre Dateien hochladen und die konvertierten Dateien direkt verwenden können.
- Sicherer, schneller Zugriff auf die benötigten Funktionen.
- Transparenz bei der Nutzung von Credits und einfache Handhabung, wenn das Creditsystem aktiv ist.
### Admin
#### Erwartungen
- Ein einfach zu bedienendes Dashboard oder Admin-Panel, um die Medienkonfigurationen für verschiedene Kunden anzupassen.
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
### Kunde
Name: Mark Phan, Cecilia Meier

Alter: 33, 31

Beruf: Influencer/ Reiseblogger- und vlogger

Familienstand: Ledig, ledig

Berufserfahrung: Ingenieur, Stewardess

Einkommen: 25.000 € (Jahr)
#### Bio
- Geboren in München, mit vietnamesischen Wurzeln und starkem Interesse an der vietnamesischen Kultur.
- Studium im Bereich Maschinenbau; danach mehrere Jahre in der Industrie tätig.
- Leidenschaftlicher Reisender, betreibt gemeinsam mit seiner Partnerin Cecilia Meier einen YouTube-Kanal, Instagram-Account und Blog.
- Hat seine Website selbst gestaltet und sich Kenntnisse in Webdesign und -entwicklung angeeignet.

#### Goals
- Aufbau eines beruflichen Standbeins durch Reiseinhalte mit einem Mix aus Social Media und Blog-Plattformen.
- Sicherstellung einer guten User Experience und Performance des Blogs, um den Traffic zu steigern.
- Optimierung des Blogs, um von Google besser gerankt zu werden und langfristig höhere Sponsoreneinnahmen zu erzielen.

#### Frustrations
- Langsame Ladezeiten im Blog durch viele eingebettete Bilder und Videos, was zu hoher Absprungrate (Bounce Rate) führt.
- Unzureichende Google-Rankings und dadurch weniger Sichtbarkeit und Sponsor-Chancen.
- Schwierige Bearbeitung und Formatierung von Bildern/Videos für Social-Media-Kategorien; manuelle Anpassungen führen oft zu Fehlern (z. B. weiße Ränder).

#### Needs
- Automatisierte Lösung zur Medienbearbeitung, die das richtige Seitenverhältnis und die passende Dateigröße für verschiedene Social-Media-Formate übernimmt.
- Optimierung des Blog-Layouts und schnellere Ladezeiten, um die User Experience zu verbessern und die Absprungrate zu verringern.
- Effizientere Verwaltung und Anpassung der Medieninhalte für verschiedene Plattformanforderungen.


### Admin
Name: Johanna Appleboum

Alter: 27

Beruf: Softwareentwicklerin/ Administratorin (Startup mit < 10 Mitarbeitern)

Familienstand: Ledig

Berufserfahrung: 2 Jahre

Einkommen: 45.000 € (Jahr)
#### Bio
- Vor zwei Jahren Bachelor in Informatik abgeschlossen, arbeitet seitdem in einem kleinen Start-Up.
- Verantwortlich für ein Projekt namens “OmniMize” – ein Dienst zur Komprimierung von Video-, Bild- und bald Audio-Medien.
- Entwickelt und betreut administrativ die Web-App, die eine breite Nutzergruppe anspricht, von Laien bis zu Anwendern mit speziellen Anforderungen.

#### Goals
- Verbesserte Navigation und Kontextübersicht im Dashboard.
- Optimierung der Software-Performance für eine hohe Anzahl gleichzeitiger Nutzer.
- Besseres Kundenmanagement und strukturierte Bearbeitung von Kundenanfragen und -problemen.
- Sicherstellung der Einhaltung rechtlicher Anforderungen, insbesondere bei der Erkennung krimineller Inhalte.

#### Frustrations
- Unübersichtliches Dashboard mit zu vielen Menüpunkten und starrem Design.
- Leistungseinbußen bei hoher Nutzung, ohne klare Ursachenanalyse in der Admin-Oberfläche.
- Überfülltes Postfach mit Kundenanfragen und Beschwerden, ohne effiziente Möglichkeit zur Kategorisierung und Bearbeitung.
- Fehlende Unterstützung bei der automatischen Überprüfung von potentiell kriminellen Inhalten.

#### Needs
- Anpassbares Dashboard mit schnellem Zugriff auf alle wesentlichen Funktionen.
- Integrierte Diagnose-Tools zur Performance-Überwachung direkt in der Software.
- Automatisierte Verwaltung und Bearbeitung von Kundenanfragen, inklusive Labels und sofort erkennbarer Anliegen.
- Automatische Erkennung und Meldung krimineller Inhalte zur rechtzeitigen Einleitung juristischer Schritte.
