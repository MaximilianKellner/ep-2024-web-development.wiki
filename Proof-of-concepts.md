
* Dateiübertragung Client --> Server
* Konvertierung WebP -> SVG
* mehrere Uploads gleichzeitig
* Benachrichtigung an user senden (Publish subscribe?) -> E-Mail, Push Notification
* Zip download ? oder einzel download? --> Wie kann man Serverseitig zipen
* Upload-Fortschritt anzeigen


***

## Dateiübertragung vom Client zum Server
### Beschreibung 
Das Ziel dieses Proof of Concepts ist es, einen erfolgreichen Upload vom Client zum Server zu ermöglichen. Dabei soll es sich um die Übertragung von Fotos oder Videos handeln.

### Bedingung für Erfolg

* Der Client kann eine Datei auswählen und an den Server senden.
* Der Server empfängt die Datei korrekt und speichert sie ab.
* (Der Client erhält eine Bestätigung, dass die Datei erfolgreich übertragen wurde.)

### Bedingung für Misserfolg

* Der Client kann keine Datei auswählen oder senden.
* Der Server empfängt die Datei nicht oder kann sie nicht speichern.
* Der Server empfängt die Datei fehlerhaft oder nur teilweise.

***
