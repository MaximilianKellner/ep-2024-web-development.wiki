# Einführung
Um in unserem Projekt auf Kundenanforderungen einzugehen, stellt sich die Frage, wie Kundenwünsche in unserer Applikation gehandhabt werden. Darunter fallen allgemeine Informationen, wie Kundenname, Ansprechpartner und Anschrift, aber auch Informationen, die für unsere Anwendung eine wichtige Rolle spielen, wie die Anzahl an Credits und die gewünschte Größe eines Bildes. Je nach Kundenmenge stehen uns für die Umsetzung zwei Optionen zur Verfügung.
# Option 1: JSON-Datei
## Vorteil
* Einfache Implementierung
* Flexibilität (JSON ist schemalos -> lässt sich leicht anpassen)
* Lesbarkeit, Gut geeignet für Debugging
* Portabilität
* Leichtgewichtig, Gute Performance für kleinere Datenmengen

## Nachteil
* Bei großen Datenmengen schwer zu managen
* Erlauben keinen gleichzeitigen Zugriff

## Aufbau

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
  <h3>Formattierte JSON</h3>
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
* Höhere Komplexität
* Wartungsaufwand
* Bedarf einer Infrastruktur (s. Cloud-Instanzen oder Server-Monitoring)

# Ergebnis der Entscheidung: PostgreSQL

Schlussendlich haben wir uns für eine PostgreSQL Datenbank in folgendem Format entschieden, da es sich besser für größere Datenmengen und parallelen Zugriff eignet. Trotz des höheren Wartungsaufwands überwiegen die Vorteile in Bezug auf Effizienz, Sicherheit und Datenintegrität.

## Anlegen des DB-Schemas
```
CREATE TABLE customer (
    customer_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_name  VARCHAR(255) NOT NULL,
    email          VARCHAR(320) UNIQUE NOT NULL CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'),
    expiration_date DATE NOT NULL,
    credits        INTEGER DEFAULT 0 CHECK (credits >= 0),
    img_url        TEXT,
    max_file_size_kb  INTEGER CHECK (max_file_size_kb > 0),
    max_file_width_px INTEGER CHECK (max_file_width_px > 0),
    link_token UUID DEFAULT gen_random_uuid() UNIQUE NOT NULL
);
```
```
CREATE TABLE admin (
    admin_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username   VARCHAR(100) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL
);
```

```
CREATE VIEW active_customer AS
SELECT * FROM customer
WHERE expiration_date >= CURRENT_DATE;
```

```
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
```

### Beispieldaten
```

'Stava', 'contact@stava.com', 'https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fcdn.hashnode.com%2Fres%2Fhashnode%2Fimage%2Fupload%2Fv1654952873734%2FaCWW9H1li.png',
'OpenAI', 'support@openai.com', 'https://mrvian.com/wp-content/uploads/2023/02/logo-open-ai.png',
'Mozilla', 'info@mozilla.org', 'https://upload.wikimedia.org/wikipedia/commons/a/a0/Firefox_logo%2C_2019.svg',
'Kein-Bild-test', 'Kein-Bild@Kein-Bild.org', 'fehlerhafte-url-zum-testen',
'unter 30 Tage Ablauf', <-Ablaufdatum weniger als 30 Tage in der Zukunft -- Color Code Amber->,
'unter 5 Tage Ablauf', <-Ablaufdatum weniger als 5 Tage in der Zukunft -- Color Code Rot->,
'unter 3 Tage Ablauf', <-Kunde bekommt eine Email auf die Angegebene Adresse, dass sein Link bald abläuft->,

```