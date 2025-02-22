
* [Dateiübertragung Client - -> Server](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/POCs/datei%C3%BCbertragung/poc-datei%C3%BCbertragung.md)
* [Konvertierung WebP -> SVG](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/POCs/weitere-POCs/poc-raster-zu-vektorgrafik-not-implemented.md)
* [mehrere Uploads gleichzeitig](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/POCs/weitere-POCs/poc-mehrere-uploads-gleichzeitig.md)
* Benachrichtigung an user senden (Publish subscribe?) -> E-Mail, Push Notification
    * [Benachrichtigung mit Downloadoption an Service-Nutzer senden (E-Mail)](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/POCs/email-notification/poc-email-notification.md)
    * [Benachrichtigung mit Downloadoption an Service-Nutzer senden (Remote Push Notification)](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/POCs/remote-push-notification/poc-remote-push-notification.md)
* [Zip download ? oder einzel download? --> Wie kann man Serverseitig zipen](https://github.com/MaximilianKellner/ep-2024-web-development/wiki/Proof-of-concepts/#zip-ordner-vs-einzeldownloads)
* [Upload-Fortschritt anzeigen](https://github.com/MaximilianKellner/ep-2024-web-development/blob/main/POCs/progress-indication/poc-progress-indication.md)


***

### Optimale Server-seitige Bildkomprimierung 

   

1. Bildformat wählen: Verwendung des WebP-Formats, das im Vergleich zu JPEG und PNG deutlich kleinere Dateien bei gleichbleibender Qualität ermöglicht. 

2. Qualität anpassen: Anpassen der Bildqualität, sodass ein guter Kompromiss zwischen Dateigröße und visueller Qualität erreicht wird. Werte zwischen 80-90% Qualität sind in den meisten Fällen ein guter Richtwert. Nutzung von WebP (Im Gegensatz zu JPEG/JPG deutlich kleiner bei gleichbleibender Qualität) 

3. Dynamische Skalierung: Erstellung mehrerer Versionen jedes Bildes in verschiedenen Auflösungen, um sie je nach Endgerät und Bildschirmgröße des Nutzers auszuliefern. 

4. Zwischenspeicherung: Nutzung von Caching-Strategien, um Downloadaufwand für wiederholende Bildanfragen zu reduzieren. (Feature)