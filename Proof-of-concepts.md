
* [Dateiübertragung Client - -> Server](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts#datei%C3%BCbertragung-vom-client-zum-server)
* [Konvertierung WebP -> SVG](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts/_edit#konvertierung-rastergrafik-zu-vektorgrafik-webp---svg)
* [mehrere Uploads gleichzeitig](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts/_edit#mehrere-uploads-gleichzeitig)
* Benachrichtigung an user senden (Publish subscribe?) -> E-Mail, Push Notification
    * [Benachrichtigung mit Downloadoption an Service Nutzer senden (E-Mail)](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts/_edit#benachrichtigung-mit-downloadoption-an-service-nutzer-senden-e-mail)
    * [Benachrichtigung mit Downloadoption an Service Nutzer senden (Remote Push Notification)](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts/_edit#benachrichtigung-mit-downloadoption-an-service-nutzer-senden-remote-push-notification)
* [Zip download ? oder einzel download? --> Wie kann man Serverseitig zipen](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts/_edit#zip-ordner-vs-einzeldownloads)
* [Upload-Fortschritt anzeigen](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts/_edit#upload-fortschritt)


***

## Dateiübertragung vom Client zum Server
### Problem:
Die Dateiübertragung vom Client zum Server soll ermöglicht werden, sodass Fotos und Videos zuverlässig vom Client hochgeladen und auf dem Server gespeichert werden können.

### Stakeholder:
* Service Nutzer

### Scope:
Das Testen eines der Dateiübertragung zwischen Client und Server. Zudem die Auswahl und das Hochladen von Dateien (Fotos und Videos) von der Client-Seite, Empfang und sichere Speicherung der Dateien auf der Server-Seite und die Bestätigung der erfolgreichen Übertragung an den Client.

### Resources:
* HTTP-Client
* HTTP-Server mit erreichbarem Speicherplatz
* Testdaten

### Success Criteria:
* Der Client kann eine Datei erfolgreich auswählen und an den Server übertragen.
* Der Server empfängt und speichert die Datei korrekt und vollständig.
* Der Client erhält eine Bestätigung der erfolgreichen Übertragung.


***


## Konvertierung Rastergrafik zu Vektorgrafik (WebP -> SVG)

### Problem:
Die Transformation zwischen Raster- und Vektorgrafiken kann Probleme verursachen. Bei Vektorgrafiken gibt es verschiedene Layer welche sich überdecken. bei Rastergrafiken gibt es nur voneinander unabhängige Pixel. 

### Scope:
* Die Konvertierung von (WebP-)Bildern in das SVG-Format auf dem Server.

### Resources:
* Server mit Konvertierungs-Software und ausreichender Speicherkapazität
* Testdaten

### Success Criteria:
* Der Server verarbeitet die Datei und konvertiert sie erfolgreich in das SVG-Format.

***


## Zip-Ordner vs. Einzeldownloads 
  

### Zip-Ordner 

#### Vorteile: 

- Geringere Serverbelastung, da nur eine Datei gesendet wird 

- Einfachere Verwaltung und Organisation der Dateien auf Server-Seite 

- Schnellerer Download für den Endnutzer, da nur eine Datei heruntergeladen werden muss 


#### Nachteile: 

- Höhere Latenz für den Endnutzer, da der komplette Zip-Ordner erst heruntergeladen werden muss, bevor die Dateien verwendet werden können 

- Zusätzlicher Aufwand, um den Zip-Ordner auf dem Endgerät zu entpacken 
 

### Einzeldownloads 

#### Vorteile: 

- Niedrigere Latenz für den Endnutzer, da Dateien sofort verwendet werden können 

- Einfachere Handhabung auf Endgeräten, da keine Entpackvorgänge nötig sind 


#### Nachteile: 

- Höhere Serverbelastung, da jede Datei einzeln gesendet werden muss 

- Komplexere Verwaltung und Organisation der Dateien auf Server-Seite 

 
### Optimale Server-seitige Bildkomprimierung 

   

1. Bildformat wählen: Verwendung des WebP-Formats, das im Vergleich zu JPEG und PNG deutlich kleinere Dateien bei gleichbleibender Qualität ermöglicht. 

2. Qualität anpassen: Anpassen der Bildqualität, sodass ein guter Kompromiss zwischen Dateigröße und visueller Qualität erreicht wird. Werte zwischen 80-90% Qualität sind in den meisten Fällen ein guter Richtwert. Nutzung von WebP (Im Gegensatz zu JPEG/JPG deutlich kleiner bei gleichbleibender Qualität) 

3. Dynamische Skalierung: Erstellung mehrerer Versionen jedes Bildes in verschiedenen Auflösungen, um sie je nach Endgerät und Bildschirmgröße des Nutzers auszuliefern. 

4. Zwischenspeicherung: Nutzung von Caching-Strategien, um Downloadaufwand für wiederholende Bildanfragen zu reduzieren. (Feature)

***

## Mehrere Uploads gleichzeitig

### Problem:
   * Ab einer bestimmten Anzahl parallel ablaufender Client-Requests pro Zeiteinheit bzw. ab einem bestimmten aufkommenden Datenvolumen kann der Server die übertragenen Datenpakete nicht mehr verarbeiten.
   * Je länger der Upload dauert, desto höher ist auch das Risiko, dass der Upload abgebrochen wird (durch Nutzer, durch Server, Netz-bedingt).
   * Je mehr gleichzeitige Uploads stattfinden, desto höher die Wahrscheinlichkeit, dass die Serverauslastung ihr Maximum erreicht.
   * Je länger der Server eine Nutzeranfrage verarbeitet, desto länger bleiben seine Ressourcen reserviert.

### Stakeholder:
   * Service Nutzer
   * Content Manager

### Scope:
   * Implementierung eines HTTP-Clients, der einen Web-Server hinsichtlich seiner beschränkten und bestimmbaren Ressourcen (Speicher, CPU, Connection Pool) testet.
   * Installation einer Umgebung, um die Auslastung des Servers zu überwachen.

### Resources:
   * HTTP-Client
   * HTTP-Server
   * Monitoring Tools (Wireshark, …)
   * Load Testing Tools

### Success Criteria:
   * Der Server verwirft Client-Anfragen, bei drohender Komplett-Auslastung.
   * Der Server antwortet mit passendem HTTP-Statuscode (503, 429) und Response-Header (Retry-After).
   * Der Client zeigt dem Service Nutzer eine passende (Aufklärung über Server-Überlastung) Nachricht an.
   * Bei einem abgebrochenen Upload wird dem Nutzer eine Option angezeigt, den (Teil-)Upload zu wiederholen.
   * Bei einem abgebrochenen Upload werden dem Nutzer die (nicht) erfolgreich hochgeladenen Dateien demensprechend markiert angezeigt.
   * Bei einem wiederholten Upload (Datei liegt serverseitig vor) wird dies dem Nutzer angezeigt.
   * Wenn die Dateigröße des (Batch-)Uploads das verfügbare Upload-Limit übersteigt, wird dem Nutzer dies unmittelbar angezeigt.
   * Wenn der Client-Request länger als 10 Sekunden keine Datenpakete sendet, antwortet Server mit Statuscode 408, wird die Verbindung geschlossen und dem Nutzer eine entsprechende Meldung angezeigt → Upload neu starten.

***
## Upload-Fortschritt
### Darstellung Uploadfortschritt: 

1. Ladeleiste (Progress Bar): 
   - Einfachste Variante, bei der die Fortschrittsanzeige als horizontale Leiste dargestellt wird. 
   - Der Füllstand der Leiste korreliert direkt mit dem aktuellen Uploadfortschritt. 
   - Gut geeignet für einzelne Dateien oder kleine Bildserien. 

2. Prozentzahl: 
   - Zusätzlich zur Ladeleiste kann der aktuelle Fortschritt in Prozent angezeigt werden. 
   - Gibt dem Nutzer eine präzisere Rückmeldung zum Uploadstatus. 
   - Besonders hilfreich bei größeren Dateien oder Batchuploads. 

3. Geschwindigkeitsanzeige: 
   - Neben dem reinen Fortschritt kann auch die Uploadgeschwindigkeit visualisiert werden. 
   - Dies gibt dem Nutzer einen Eindruck von der Dauer des gesamten Uploads. 
   - Kann bei langsamen Netzwerkverbindungen beruhigend wirken. 

4. Verbleibende Zeit: 
   - Basierend auf der Uploadgeschwindigkeit kann auch die voraussichtliche verbleibende Zeit bis zum Abschluss des Uploads angezeigt werden. 
***

## Benachrichtigung mit Downloadoption an Service Nutzer senden (E-Mail):

### Problem:
* Große Uploads können eine längere Zeitdauer in Anspruch nehmen. Im Sinne einer guten UX kann dem Service Nutzer zugemutet werden, auf die Beendigung des Uploads und der Konvertierung zu warten
* Dafür möchte der Service Nutzer den Download der konvertierten Dateien auf einen späteren Zeitpunkt verlegen.
* Der Service Nutzer möchte die konvertierten Dateien von einem anderen Gerät aus öffnen (über E-Mail Client)
### Stakeholder:
* Service Nutzer
* Content Manager

### Scope:
* Implementierung eines HTTP-Servers, der nach Abschluss der Konvertierung den ensprechenden Nutzer per Mail über den Status seines Uploads und der Konvertierung informiert.

### Resources:
* HTTP-Client
* HTTP-Server
* E-Mail Versanddienst (Mailersend API)

### Success Criteria:
* Die Benachrichtigung über den Status des Konvertierung erreicht das Postfach des Service Nutzers in wenigen Minuten.
* Bei fehlgeschlagener Zustellung wird nach einer festgelegten Zeit ein erneuter Sendeversuch unternommen.
* Der in der E-Mail enthaltene Link führt zum persönlichen Upload-Bereich des Service Nutzers.


## Benachrichtigung mit Downloadoption an Service Nutzer senden (Remote Push Notification)

### Problem:
* Große Uploads können eine längere Zeitdauer in Anspruch nehmen. Im Sinne einer guten UX kann dem Service Nutzer zugemutet werden, auf die Beendigung des Uploads und der Konvertierung zu warten.
* Der Nutzer möchte so bald wie möglich über den Zustand seines Uploads informiert werden, unabhängig seines Aufenthaltsorts.

### Stakeholder:
* Service Nutzer
* Content Manager

### Scope:
* Implementierung eines HTTP-Servers, der nach Abschluss der Konvertierung den ensprechenden Nutzer per Push Notification über den Status seines Uploads und der Konvertierung informiert.

### Resources:
* HTTP-Server
* Android-Device
* iOS-Device
* Push Notification Service

### Success Criteria:
* Das Empfangen der Push Notifications kann von Devices mit Android OS und iOS geschehen.
* Die Benachrichtigung über den Status des Konvertierung erscheint auf dem Device-Screen in wenigen Minuten nach Vollendung der Konvertierung.
* Der in der Push Notification enthaltene Link öffnet den Browser, der die Webseite mit dem persönlichen Upload-Bereich des Service Nutzers öffnet.
* Der in der Push Notification enthaltene Link (nicht der selbe wie oben) öffnet den Browser, der den Download initiiert (nur letzter Konvertierungsauftrag).
* Mehrere Service Nutzer können mit einem Upload assoziiert werden und so gleichzeitig Nachrichten erhalten.
* Versenden und Empfangen passiert asynchron und zuverlässig.

***

## Mehrere Uploads gleichzeitig

### Problem:
* Ab einer bestimmten Anzahl von Client-Requests pro Zeiteinheit bzw. ab einem bestimmten aufkommenden Datenvolumen kann der Server die übertragenen Datenpakete nicht mehr verarbeiten.
* Je länger der Upload dauert, desto höher ist auch das Risiko, dass der Upload abgebrochen wird (durch Nutzer, durch Server, Netz-bedingt).
* Je mehr gleichzeitige Uploads stattfinden, desto höher die Wahrscheinlichkeit, dass die Serverauslastung ihr Maximum erreicht.
* Je länger der Server eine Nutzeranfrage verarbeitet, desto länger bleiben seine Ressourcen reserviert.

### Stakeholder:
* Service Nutzer
* Content Manager

### Scope:
* Implementierung eines HTTP-Clients, der einen Web-Server hinsichtlich seiner beschränkten und bestimmbaren Ressourcen (Speicher, CPU, Connection Pool) testet.
* Installation einer Umgebung, um die Auslastung des Servers zu überwachen.

### Resources:
* HTTP-Client
* HTTP-Server
* Monitoring Tools (Wireshark, …)
* Load Testing Tools

### Success Criteria:
* Der Server verwirft Client-Anfragen, bei drohender Komplett-Auslastung.
* Der Server antwortet mit passendem HTTP-Statuscode (503, 429) und Response-Header (Retry-After).
* Der Client zeigt dem Service Nutzer eine passende (Aufklärung über Server-Überlastung) Nachricht an.
* Bei einem abgebrochenen Upload wird dem Nutzer eine Option angezeigt, den (Teil-)Upload zu wiederholen.
* Bei einem abgebrochenen Upload werden dem Nutzer die (nicht) erfolgreich hochgeladenen Dateien demensprechend markiert angezeigt.
* Bei einem wiederholten Upload (Datei liegt serverseitig vor) wird dies dem Nutzer angezeigt.
* Wenn die Dateigröße des (Batch-)Uploads das verfügbare Upload-Limit übersteigt, wird dem Nutzer dies unmittelbar angezeigt.
* Wenn der Client-Request länger als 10 Sekunden keine Datenpakete sendet, antwortet Server mit Statuscode 408, wird die Verbindung geschlossen und dem Nutzer eine entsprechende Meldung angezeigt → Upload neu starten.
