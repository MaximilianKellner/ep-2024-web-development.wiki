# Einführung
Um in unserem Projekt auf Kundenanforderungen einzugehen, stellt sich die Frage, wie Kundenwünsche in unserer Applikation gehandhabt werden. Darunter fallen allgemeine Informationen, wie Kundenname, Ansprechpartner und Anschrift, aber auch Informationen, die für unsere Anwendung eine wichtige Rolle spielen, wie die Anzahl an Credits und die gewünschte Größe eines Bildes. Dafür stehen uns für die umsetzung zwei Optionen zur Verfügung.
# Option 1: JSON-Datei
## Vorteil
## Nachteil
## Aufbau
`const a = 3`
´{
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
}´
# Option2: Datenbank
## Vorteil
## Nachteil