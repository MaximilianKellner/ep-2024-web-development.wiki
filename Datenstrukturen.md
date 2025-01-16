# Einführung
Um in unserem Projekt auf Kundenanforderungen einzugehen, stellt sich die Frage, wie Kundenwünsche in unserer Applikation gehandhabt werden. Darunter fallen allgemeine Informationen, wie Kundenname, Ansprechpartner und Anschrift, aber auch Informationen, die für unsere Anwendung eine wichtige Rolle spielen, wie die Anzahl an Credits und die gewünschte Größe eines Bildes. Je nach Kundenmenge stehen uns für die Umsetzung zwei Optionen zur Verfügung.
# Option 1: JSON-Datei
## Vorteil
* Einfache Implementierung
* Flexibilität (JSON ist schemalos -> lässt sich leicht anpassen)
* Lesbarkeit (s. Debugging)
* Portabilität
* Leichtgewicht (Performance!)
## Nachteil
* Bei großen Datenmengen schwer zu managen
* Erlauben keinen gleichzeitigen Zugriff
## Aufbau

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Formatted JSON</title>
  <style>
    pre {
      font-family: "Courier New", Courier, monospace;
      background-color: #f4f4f4;
      padding: 10px;
      border-radius: 5px;
      border: 1px solid #ddd;
      overflow: auto;
    }
  </style>
</head>
<body>
  <h1>Formattierte JSON</h1>
  <pre>
{
  "customerData": {
    "id": 1,
    "name": "Max Mustermann",
    "email": "max.mustermann@example.com",
    "phone": "+49 123 456789",
    "address": {
      "street": "Musterstraße 1",
      "city": "Musterstadt",
      "postalCode": "12345",
      "country": "Deutschland"
    }
  },
  "configSettings": {
    "credits": "9999",
    "maxFileInKB": "500",
    "maxWidthInPX": "500",
    "bwFilter": true
  }
}
  </pre>
</body>
</html>

# Option2: Datenbank
## Vorteil
* Effizienz bei großen Mengen an Daten
* Datenintegrität/-sicherheit
* Paralleler Zugriff
* Datenverknüpfungen (s. JOINS)
## Nachteil
* Hohe Komplexität (Einrichtung, Instandhaltung)
* Hohe Komplexität bei proportional wenigem Nutzen (s. kleine Anwendungen)
* Wartungsaufwand
* Bedarf einer Infrastruktur (s. Cloud-Instanzen oder Server-Monitoring)