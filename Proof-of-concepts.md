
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

   

1. Bildformat wählen: Verwende das WebP-Format, das im Vergleich zu JPEG und PNG deutlich kleinere Dateien bei gleichbleibender Qualität ermöglicht. 

2. Qualität anpassen: Anpassen der Bildqualität, sodass ein guter Kompromiss zwischen Dateigröße und visueller Qualität erreicht wird. Werte zwischen 80-90% Qualität sind in den meisten Fällen ein guter Richtwert. Nutzung von WebP (Im Gegensatz zu JPEG/JPG deutlich kleiner bei gleichbleibender Qualität) 

3. Dynamische Skalierung: Erstellung mehrerer Versionen jedes Bildes in verschiedenen Auflösungen, um sie je nach Endgerät und Bildschirmgröße des Nutzers auszuliefern. 

4. Caching: Nutzung aggressiver Caching-Strategien, um Downloadaufwand für wiederholende Bildanfragen zu reduzieren. 

***
