
* [Dateiübertragung Client - -> Server](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts#datei%C3%BCbertragung-vom-client-zum-server)
* [Konvertierung WebP -> SVG](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts#konvertierung-rastergrafik-zu-vektorgrafik-webp---svg)
* [mehrere Uploads gleichzeitig](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts/#mehrere-uploads-gleichzeitig)
* Benachrichtigung an user senden (Publish subscribe?) -> E-Mail, Push Notification
    * [Benachrichtigung mit Downloadoption an Service-Nutzer senden (E-Mail)](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts/#benachrichtigung-mit-downloadoption-an-service-nutzer-senden-e-mail)
    * [Benachrichtigung mit Downloadoption an Service-Nutzer senden (Remote Push Notification)](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts/#benachrichtigung-mit-downloadoption-an-service-nutzer-senden-remote-push-notification)
* [Zip download ? oder einzel download? --> Wie kann man Serverseitig zipen](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts/#zip-ordner-vs-einzeldownloads)
* [Upload-Fortschritt anzeigen](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts/#upload-fortschritt)


***

## Dateiübertragung vom Client zum Server
### Problem:
Die Dateiübertragung vom Client zum Server soll ermöglicht werden, sodass Fotos und Videos zuverlässig vom Client hochgeladen und auf dem Server gespeichert werden können.

### Stakeholder:
* Service-Nutzer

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

### Fail Criteria
* Komplexe Bildstruktur (viele Farbeabstufungen bei realitätsnahen Bildern)
* Verlust von Dateiinformationen (Bilddetails/Daten können bei Konvertierung verloren gehen)
* Technische Grenze (nicht alle Bildeffekte sind in SVG darstellbar)

### Fallbacks
* PNG als Standardalternative
* JPEG für realitätsnahe Bilder (geringster Verlust von Daten)
* Placeholder-Grafiken bereitstellen
* Server-seitiges Rendering von Alternativen (Parallele Generierung von SVG (gewünscht von Kunden) und PNG-Fallback)

***


## Zip-Ordner vs. Einzeldownloads 

### Problem
Unterschiedliche Downloadstrategien für Dateipakete können Nutzererfahrung und Systemperformance beeinflussen. ZIP-Ordner bieten Kompression und gebündelte Bereitstellung, Einzeldownloads ermöglichen selektive Auswahl.

### Scope

* Analyse und Vergleich von ZIP-Archivierung versus Einzeldownload-Mechanismus
* Untersuchung von Performance, Benutzerfreundlichkeit und Systembelastung

### Ressources

* Webserver mit Download-Infrastruktur
* Testdatensätze verschiedener Größen und Formate
* Performance-Monitoring-Tools
* Lasttest-Umgebung

### Success Criteria

* Erfolgreiche Implementierung beider Downloadmethoden
* Messung von:
> * Downloadgeschwindigkeit
> * Serverbelastung
> * Speichereffizienz
> * Usability

### Fail Criteria 

* Übermäßige Serverressourcennutzung
* Fehlerhafte Archivierungsprozesse
* Datenverlust während Komprimierung

 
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
   * Service-Nutzer
   * Content Manager

### Scope:
   * Implementierung eines HTTP-Clients, der einen Web-Server hinsichtlich seiner beschränkten und bestimmbaren Ressourcen (Speicher, CPU, Connection Pool) testet.
   * Installation einer Umgebung, um die Auslastung des Servers zu überwachen.

### Resources:
   * HTTP-Client (Postman)
   * HTTP-Server
   * Monitoring Tools (Wireshark, …)
   * Load Testing Tools

### Description:
   * Der Client schickt POST-Request mit Dateien an Server
   * Der Server empfängt alle Dateien vollständig und schickt dann einen Response mit Statuscode 200.

### Success Criteria:
   * Alle Dateien sind vollständig hochgeladen worden, keine der Dateien ist beschädigt und der Server kann weiterhin Requests verarbeiten.

### Fail Criteria:
   * Alle Ressourcen des Servers sind soweit ausgelastet, dass er keine Requests mehr verarbeiten kann -> Server antwortet nicht.
   * Mindestens ein Upload ist unvollständig bzw. fehlerhaft und die dazugehörigen Dateien sind beschädigt.
   * Client- und Server-Status-Informationen zum Upload weichen voneinander ab.
   * Dateien liegen bereits (ganz oder teilweise) Server-seitig vor

### Fallbacks:
   * Der Server verwirft Client-Anfragen, bei drohender Komplett-Auslastung:
   <br>-> Der Server antwortet mit passendem HTTP-Statuscode (503 [Service Unavailable], 429 [Too Many Requests]) und Response-Header (Retry-After).
   <br>-> Der Client zeigt dem Service-Nutzer eine passende Nachricht an (Aufklärung über Server-Überlastung).
   * Der Upload wird wird abgebrochen:
   <br>-> Der Server antwortet mit Statuscode 400 (Bad Request).
   <br>-> Die (nicht) erfolgreich hochgeladenen Dateien werden dem Service-Nutzer demensprechend markiert angezeigt.
   * Bei einem wiederholten Upload (Datei liegt serverseitig vor):
   <br>-> Der Server antwortet mit Statuscode 409 (Conflict).
   <br>-> Die bereits erfolgreich hochgeladenen Dateien werden dem Service-Nutzer demensprechend markiert angezeigt.
   * Die Dateigröße des (Batch-)Uploads übersteigt das verfügbare Upload-Limit:
   <br>-> Der Server antwortet mit Statuscode 402 (Payment Required).
   <br>-> Dem Service-Nutzer wird dies unmittelbar (vor Upload auf den Server) angezeigt (Auswahl der Dateien anpassen, Upload-Limit anpassen)
   * Wenn der Client-Request länger als X Sekunden keine Datenpakete sendet:
   <br>-> Der Server antwortet mit Statuscode 408 (Request Timeout).
   <br>-> Der Server schließt die Verbindung.
   <br>-> Dem Service-Nutzer wird eine entsprechende Meldung angezeigt (Upload neu starten).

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

## Benachrichtigung mit Downloadoption an Service-Nutzer senden (E-Mail):

### Problem:
* Große Uploads können eine längere Zeitdauer in Anspruch nehmen. Im Sinne einer guten UX kann dem Service-Nutzer nicht zugemutet werden, auf die Beendigung des Uploads und der Konvertierung zu warten
* Dafür möchte der Service-Nutzer den Download der konvertierten Dateien auf einen späteren Zeitpunkt verlegen.
* Der Service-Nutzer möchte die konvertierten Dateien von einem anderen Gerät aus öffnen (über E-Mail Client)
### Stakeholder:
* Service-Nutzer
* Content Manager

### Scope:
* Implementierung eines HTTP-Servers, der nach Abschluss der Konvertierung den ensprechenden Nutzer per Mail über den Status seines Uploads und der Konvertierung informiert.

### Resources:
* HTTP-Client (Postman)
* HTTP-Server
* E-Mail Versanddienst (Mailersend API)

### Description:
* Der Client schickt einen POST request an den Server:
 <br>->E-Mail an Service-Nutzer abschicken, wenn die Convertierung fertig.
* Der Server antwortet mit Statuscode 200.
* Der Server wartet, bis die Konvertierung der Dateien fertig ist.
* Der Server erstellt eine Nachricht, die den Link enthält, der zum Download-bereich des Service-Nutzers führt.
* Der Server verschickt die Nachricht über einen SMTP-Service an die E-Mail Adresse des Service-Nutzers.

### Success Criteria:
* Die Benachrichtigung über den Status des Konvertierung erreicht das Postfach des Service-Nutzers innerhalb von X Minuten.
* Der in der E-Mail enthaltene Link führt zum persönlichen Upload-Bereich des Service-Nutzers.

### Fail Criteria:
* Der Zustellversuch scheitert:
<br>-> 550 5.1.1. User unknown, 550 MAILBOX NOT FOUND, ... (Bezeichnung abweichend, je nach Implementierung und Grund)
<br>-> 552 Mail size limit exceeded
<br>-> Connection Timed Out
<br>-> Domain Not Found
<br>-> Relay Access Denied
<br>-> Spam Blocks

### Fallbacks:
* Bei fehlgeschlagener Zustellung:
<br>-> Nach X Minuten werden Y erneute Sendeversuche unternommen (je nach Error).
<br>-> Der Server antwortet mit Statuscode 400.
<br>-> Client-seitig wird der Nutzer darüber informiert, dass der Zustellversuch gescheitert ist und welche möglichen Lösungsansätzen es für ihn gibt (E-Mail Adresse validieren, Spam-Filter prüfen, Postfach leeren)
<br>-> Content Manager benachrichtigen.

## Benachrichtigung mit Downloadoption an Service-Nutzer senden (Remote Push Notification)

### Problem:
* Große Uploads können eine längere Zeitdauer in Anspruch nehmen. Im Sinne einer guten UX kann dem Service-Nutzer nicht zugemutet werden, auf die Beendigung des Uploads und der Konvertierung zu warten.
* Der Nutzer möchte so bald wie möglich über den Zustand seines Uploads informiert werden, unabhängig seines Aufenthaltsorts.

### Stakeholder:
* Service-Nutzer
* Content Manager

### Scope:
* Implementierung eines HTTP-Servers, der nach Abschluss der Konvertierung den ensprechenden Nutzer per Push Notification über den Status seines Uploads und der Konvertierung informiert.
* Primär: Web-Push Notifications.

### Resources:
* HTTP-Client (Webbrowser, obligatorisch)
* HTTP-Server
* Android-Device (optional)
* iOS-Device (optional)
* Push Notification Service

### Description:
* Der Client überprüft, ob die notwendigen Berechtigungen erteilt wurden (wenn nein, Berechtigungen abfragen).
* Der Client schickt einen POST request an den Server:
<br>->Push Notification an Service-Nutzer abschicken, wenn die Convertierung fertig.
* Der Server wartet, bis die Konvertierung der Dateien fertig ist.
* Der Server erstellt eine Nachricht, die den Link enthält, über den die konvertierten Dateien zugänglich sind.
* Der Server verschickt die Nachricht über einen Push-Notication-Service an das Device des Service-Nutzers.
* Über einen Click auf die Push-Notification öffnet sich ein neues Browser-Fenster, das die optimierten Dateien anzeigt.

### Success Criteria:
* Die Benachrichtigung über den Status der Konvertierung (Fail, Success) erscheint auf dem Device-Screen in X Millisekunden nach Vollendung der Konvertierung:
<br>-> Auf Android und iOS.
<br>-> Alle mit dem Link assozierten Service-Nutzer und beim Push-Notification Service registrierten Service-Nutzer erhalten die Notification.
* Der in der Push Notification enthaltene Link öffnet die Website mit dem Download-Bereich der Service-Nutzers.
* Der in der Push Notification enthaltene Link (nicht der selbe wie oben) initiiert den Download (Dateien aus dem letzten Konvertierungsauftrag).

### Fail Criteria:
* Der Service-Nutzer hat nicht den notwendigen Notification-Service Permissions zugestimmt.
* Der Browser unterstützt Service Worker nicht.

### Fallbacks:
* Client hat nicht die nötigen Permissions gesetzt:
<br>-> Service-Nutzer darüber informieren, dass er die Permissions setzten muss.
* Push-Notification-Service wird ganz oder teilweise nicht untersützt:
<br>-> Service-Nutzer darüber informieren, einen unterstüzten Browser zu verwenden.
<br>-> Content Manager benachrichtigen.

## Progress Indication

### Problem:
* Upload, Download und Komprimierung von größeren Dateimengen kann, je nach Server- und Netz-Auslastung, eine längere Zeit dauern.
* Als Service-Nutzer möchte man zu jedem Zeitpunkt darüber in Kenntnis gesetzt werden, in welchem Zustand der Service sich gerade befindet (wartend, Download, Upload, ..), wie lange sich der Service noch in diesem Zustand befinden wird und welche Probleme es gibt (z.B. clientseitige Verbindungsprobleme).
### Stakeholder:
* Service-Nutzer
### Scope:
* Implementierung eines Client-Server-Systems, das die Prozesse Upload, Download und Konvertierung in Form von Events und Anzeigen in der UI abbildet. Hierbei kann die Konvertierung in Form von setTimeout() ersetzt werden, da der Fokus des POCs auf der Fortschritts- und Statusanzeige liegt.<br>
Zusätzlich soll überprüft werden, ob Server-Sent Events dazu geeignet sind, den Client über den Komprimierungsfortschritt zu informieren.
### Resources:
* HTTP-Client
* HTTP-Server
### Description:
* Der Service-Nutzer lädt die Dateien per drag-and-drop oder über File Explorer hoch
* Anzeige: Zustand steht auf "Upload Bereit". "Bereits geladen", "Verbleibende Zeit" und "Bit-Rate" stehen bei 0
* Der Service-Nutzer startet über einen Button-Click den Upload
* Der Client schickt einen POST-Request an den Server -> Request enthält die zu konvertierenden Dateien
* Anzeige: Der Zustand wechselt auf "Upload"
* "Bereits geladen", "Verbleibende Zeit" und "Bit-Rate" werden mit dem Fortschreiten des Uploads im Takt von 500 ms aktualisiert
* Der Server beginnt den POST-Request zu verarbeiten
* Der Server schickt den ersten Server-Sent Event, um den Client den Start der Optimierung zu bestätigen
* Anzeige: Der Zustand wechselt auf "Optimierung"
* Der Server schickt in regelmäßigen Abständen SSEs an den Client, mit Angaben zur verbleibenden Zeit
* Der Server schickt ein SSE, wenn die optimierten Dateien zum Download bereit stehen
* Anzeige: Der Zustand wechselt auf "Download Bereit"
* Der Service-Nutzer startet über einen Button-Click den Download
* Der Client schickt einen GET-Request an den Server
* Der Server schickt die optimierten Dateien an ihn zurück
### Success criteria:
* Der Client empfängt Status-Updates mittels SSE mindestens einmal pro Sekunde (1000 ms).
* SSE kommen garantiert beim Client an
* Die Angaben "Bereits geladen", "Verbleibende Zeit" und "Bit-Rate" zeigen valide Zahlen an (ohne Widersprüche, z.B. steigende Uploadgeschwindigkeit und steigende verbleibende Zeit)
* Der Übergang des Zustandes passiert nur, wenn alle Dateien für den nächsten Prozess vollständig und bereit sind (z.B. kein Download von beschädigten Dateien) -> In diesem Fall ist es der Ausnahme-Zustand "Error"
* Fehler und Exceptions werden zu über 90 % erkannt und an den Client weitergeschickt 
### Fail criteria:
* Status-Updates dauern länger als 1000 ms
* Mindestens ein SSE erreicht den Client nicht
* Die Status-Anzeige zeigt länger als 5000 ms keine Updates an
* Die Status-Anzeige enthält widersprüchliche Angaben
* Es gibt einen Zustandswechsel, obwohl die Dateien nicht komplett und fehlerfrei sind
* Der Client erfährt nichts von einem Error oder einer Exception
* Im Zustand "Error" gibt es sich ändernde Werte in der Status-Anzeige (mindestens zwei Prozesse laufen parallel ab)
### Fallbacks:
* Der Client sendet alle 1000 ms eine Anfrage an den Server, um den Status abzufragen.
* Der Client bietet dem Service-Nutzer einen Restart eines Prozesses an -> bei gescheitertem/-r Upload, Download, Optimierung
* Der Client bietet dem Service-Nutzer an, ihn über E-Mail oder Push Notification darüber zu informieren, wenn der Download möglich ist
* Der Client informiert den Service-Nutzer über bestehende Probleme
* Der Server sendet SSEs mit Fehler- und Ausnahmeinformationen an den Client, der diese zur Anpassung der Anzeige und für Fehlerbehebungsschritte nutzt.
### Outcome: