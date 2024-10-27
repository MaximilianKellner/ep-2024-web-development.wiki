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
Wenn diese unoptimierten Inhalte hochgeladen werden, können sie das Design stören, die Performance der Website beeinträchtigen oder aufgrund falscher Formate schlecht oder gar nicht dargestellt werden.

## Zielsetzung 
Um dieses Problem zu lösen, wollen wir einen Service aufbauen, welcher es einem Admin ermöglicht, die idealen Attribute für Medien auf der gegebenen Website zu finden und diese einzustellen. Diese Konfiguration soll dann immer für einen Link/Kunden gespeichert werden. Immer wenn der Kunde den Dienst dann über den gegebenen Link mit der gespeicherten Konfiguration aufruft, soll er einfach Dateien hochladen und diese ohne weiteres Wissen konvertieren lassen können. 
Die Kunden sollen bei diesem Service keinen Account erstellen müssen und werden alleine über den Link authentifiziert und zugeordnet. Der Service sollte zudem später ein Creditsystem integrieren, welches den Zugriff auf das System limitiert. Diese Credits werden ebenfalls von Admin-Nutzern verwaltet, welche über einen gesicherten Admin Bereich die Konfiguration sowie die Creditanzahl anpassen können.


## Funktionen
| **Kunde**                                              | **Admin**                                                       |
|-----------------------------------------------------------|------------------------------------------------------------------|
| Einfache Optimierung ohne Einstellungen tätigen zu müssen | Auf Basis von Kunden-Einstellungen einen personalisierten Link erstellen |
| Gängige Medientypen (Bild, Audio, Video) optimieren können | Voreingestellte Profile für Nutzergruppen erstellen ("lazy user", "media professional", …) |
| Über einen Link Zugang zum personalisierten Upload- und Optimierungsbereich erhalten | Voreingestellte Profile auf Nutzer anwenden |
| Verbleibende Credits angezeigt bekommen                   | Nutzerdaten (Link, Link-Ablaufdatum, Credits, Medien, Optimierungs-Details) verwalten und konfigurieren |
| Möglichkeit, über die Fertigstellung der Optimierung per E-Mail benachrichtigt zu werden | E-Mail-Bereich für Kundenkommunikation |
| Optimierte Datei herunterladen                            | Automatische Benachrichtigung, wenn die Kunden-Credits einen bestimmten Wert unterschritten haben |
| Optional: Erweiterte Einstellungen, um die Optimierung zu ändern | Persistente Speicherung (Medien, Kundendaten) |
| Optional: Erweiterte Einstellungen für Bild-Beschneidung, Helligkeitsanpassung, "schnelle" Optimierung | Login und Logout |


## Entwicklungspotenzial
### Lastverteilung
Bei einer hohen Auslastung des Systems durch übergroße oder einer hohen Anzahl hochgeladener Bilder kann es zu hohen Auslastung kommen. Hier könnte man je nach Bedarf server-seitige Optimierungen oder skalierbare Cloud-Lösungen (Amazon stellt bspw. je nach Nutzung mehr Speicher/Rechenleistung zur Verfügung) in Betracht ziehen.

### Analysen
In der jetzigen Version ist der Admin lediglich dazu in der Lage die Links für Kunden zu erstellen und wenn nötig Punkte hinzuzufügen. Im Laufe der Zeit könnte man diesem aber auch Analysen des Systems zur Verfügung stellen, das Fragen wie "Welche Bildformate werden besonders oft genutzt?" beantworten kann. Des Weiteren könnten Konfigurationsvorlagen vorliegen die der Nutzer benutzen kann. Darunter fallen ebenfalls Aspekte wie meistgenutzte Formate.

### Speicherung
Ein weiterer Aspekt zur Verbesserung unseres Systems ist die Speicherung der geladenen Inhalte. Wenn ein Nutzer ein bereits komprimiertes Bild erneut herunterladen möchte, muss er das momentan erneut komprimieren lassen. Anstatt dessen könnte man Caching verwenden um bereits hochgeladene Bilder nicht erneut komprimieren zu müssen. Dies würde die Benutzerfreundlichkeit steigern, da für den erneuten Download keine Punkte abgezogen werden.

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
- Eine flexible Plattform, die sich leicht an unterschiedliche Anforderungen und Workflows anpassen lässt.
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

Mark Phan ist in München geboren, hat Maschinenbau studiert und anschließend mehrere Jahre in der Industrie gearbeitet. In dieser Zeit hat er durch Reisen nach Vietnam, wo seine Familie urpsrünglich herkommt, das Land und dessen Kultur wiederentdeckt. Auf einer dieser Reisen hat er Cecilia Meier kennengelernt. Sie ist ebenfalls schon immer reisebegeistert gewesen und ist deshalb urpsrünglich Stewardess geworden.

Die beiden haben bereits mehrere Länder in Südost-Asien bereist und diese Reisen von Anfang an dokumentiert. Mittlerweile betreiben sie einen Youtube-Kanal, einen Instagramm-Account und einen eigenen Blog, auf dem sie mehrmals wöchentlich Updates von ihrem Alltag auf Reisen posten.

Die beiden haben ihre Jobs gekündigt und haben die letzten Jahre Geld angespart, um aus ihrer Leidenschaft einen Beruf zu machen. Sie verdienen bereits so viel über Werbeeinnahmen und Sponsorings, dass sie fast gänzlich davon leben könnten. So werben sie unter anderem für Hotels und Reiseunternehmen, indem sie Foto- und Video-Stories auf ihren Social Media Kanälen posten. 

Den Blog hat Mark selbst entwickelt, da er sich nebenbei ins Webdevelopment- und Webdesign eingearbeitet hat. Hier sieht er ein mögliches zweites finanzielles Standbein, was sich auch gut mit ihrem Lifestyle verbinden lässt. Die Reiseerlebnisse hat er mittels eines Kachel-Layouts realisiert, das Bilder und Videos enthält. Das Laden dauert demensprechend lange.

Mark befürchtet, dass viele Besucher des Blogs schnell die Lust verlieren, während sie so eine “verzögerte User Experience” geboten bekommen. Ein befreundeter Webdesigner hat ihm von der sogenannten Bouncing Rate erzählt. Da Mark und Cecilia direkt auf ihrer Webseite bzw. die dort präsentierten Video- und Bild-Stories für ihre Sponsoren werben, befürchten sie hierdurch finanzielle Einbußen bzw. schlechtere Deals mit den Geschäftspartnern. Auch wird ihre Webseite von Google schlechter gerankt und wird somit noch weniger potenziellen Interessenten und Kunden angezeigt.

Weitere Herausforderungen hat er beim Betreiben seines Instagram-Kanals. Um eine perfekte Darstellung eines Bildes oder eines Videos auf Instagram zu haben, muss es ein bestimmtes Seitenverhältnis haben oder eine bestimmte Größe haben, je nach Kategorie (z. B. Stories, Reels). Da er etwas unorganisiert ist und an einem Tag viele Dateien zusammenkommen, kommt es schon mal vor, dass er hier Fehler beim Bearbeiten der Dateien (mit Photoshop) macht. Dies hat zufolge, dass die Bilder an den Seiten einen weißen Streifen haben und dies unprofessionell wirkt.

Er wünscht sich einen automatisierten Prozess, der ihm die Arbeit des Zuordnens und Anpassens der Medien, abgestimmt auf die einzelnen Kategorien, abnimmt.

### Admin
Name: Johanna Appleboum

Alter: 27

Beruf: Softwareentwicklerin/ Administratorin (Startup mit < 10 Mitarbeitern)

Familienstand: Ledig

Berufserfahrung: 2 Jahre

Einkommen: 45.000 € (Jahr)

Johanna Appleboum hat vor zwei Jahren ihren Bachelor in Informatik abgeschlossen und hat seitdem bei einem kleinen Start-Up gearbeitet. Ihr aktuelles Projekt, das sie mitentwickelt hat und nun auch administrativ betreut, fordert sie jeden Tag aufs Neue.

Das Projekt mit dem Namen “OmniMize” realisiert einen Dienst zur Komprimierung von Video-, Bild- und bald auch Audio-Medien. Die Web-App ist vor allem auf viele Nutzergruppen zugeschnitten, z. B. die Nutzer mit sehr speziellen Anforderungen und diejenigen, die einfach nur eine Komprimierung ihrer Dateien brauchen.

Wenn Johanna mal wieder durch die vielen Menupunkte durcklicken muss, verliert sie den Überblick. Sie wünscht sich, dass alle Interaktionsmöglichkeiten über wenige Klicks erreichbar wären und dass sie immer weiß, in welchem Kontext sie sich im Dashboard befindet bzw. welche Informationen für sie gerade relavant sind. Und überhaupt gefällt ihr das starres Design von den meisten Dashboards nicht. Hier würde sie es gut finden, wenn sie eine Möglichkeit hätte, dies nach bei Bedarf jederzeit den persönlichen Wünschen anpassen zu können.

Wenn gerade viele Kunden die Software nutzen, wirkt sich das auf die Performance der Admin-Sicht aus. Johanna muss dann externe Tools bemühen, um herauszufinden, was genau der Grund für den Performanceverlust ist, seien es netzbedingte Schwierigkeiten (starke Auslastung durch viele Requests) oder eventuell softwarebedingte Probleme (muss diese optimiert werden?). Sie wünscht sich, dass es in der Software-Oberfläche auch eine Möglichkeit gäbe, um dies zu diagnostizieren. Auch wünscht sie sich, dass die Software generell viele Nutzeranfragen verarbeiten könnte, ohne dass man später skalieren muss.

Es ist desöfteren vorgekommen, dass die Kunden die mit ihrem Account verbundene E-Mail Adresse dazu genutzt haben, um so ihren Frust über Bugs und allgemeine Bedienschwierigkeiten mitzuteilen. Das hat das Postfach gefüllt und es fiel Johanna schwer, die Nachrichten richtig zuzuordnen. Sie wünscht sich, dass die Software ihr erleichtert, die Masse an Kunden-Mails richtig zu labeln, sodass sie für jeden Kunden ein Ticket mit dem richtigen Label anlegen kann. Außerdem würde sie sich wünschen, die Software würde die Nachrichten so aufbereiten, dass man das Anliegen des Kunden sofort erkennen würde.

Da Johanna in ihrem Team die einzige Person ist (und es keinen Kunden-Support gibt, da zu teuer, wie immer…), die das Projekt aus der Entwicklerseite betreut, hat sie generell wenig Zeit, um auf Kundenanfragen zu antworten. Da die Kunden keine Einsicht auf ihren Account haben, gehen hier nämlich regelmäßig E-Mails ein, in denen Kunden nach Details zu Vertragsangelegenheiten, zu Änderungen ihrer Konditionen oder Fragen zum Kontostand haben. Johanna wünscht sich, dass das System hier die Beantowrtung automatisiert bzw. es bei wichtigen Systemereignissen, die den Kunden betreffen, diese automatisch darüber benachrichtig würden.

Eine große Herausforderung ist ebenfalls die Einhaltung von personenbezogenen Informationen einerseits und das speichern von Inhalten mit kriminell relevanten Inhalten andererseits. Da Johanna keine Einsicht in die Medien der Kunden hat, wünscht sie sich, dass die Software diese überprüfen könnte und sie bei Verdacht (kriminell relevante Inhalte) darüber informieren würde, sodass die Firma juristische Maßnahmen einleiten kann.

Johanna wünscht sich ein anpassbares Dashboard, das alle wichtigen Funktionen schnell zugänglich macht, integrierte Diagnose-Tools zur Performanceüberwachung, sowie eine automatisierte Verwaltung von Kundenanfragen und Benachrichtigungen. Außerdem hätte sie gern eine automatische Erkennung potenziell krimineller Inhalte, um rechtliche Maßnahmen einzuleiten, falls nötig.