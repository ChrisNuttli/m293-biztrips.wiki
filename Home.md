# Home

Willkommen zum Wiki des Projekts Biztrips von Christian Nuttli

## Projektbeschreibung

### Ausgangslage

Die Applikation entspricht einer Webseite die für das Buchen von Businesstrips verwendet wird.

Es besteht eine mit Beispieldaten befüllte JSON-Datei als Datenbank und eine rudimentäre Hauptseite mit der Implementierung von einzelnen CRUD-Services für Produkte und Shipping.

### Auftrag

Ausgehend von der vorgegebenen Vorlage der biztrips Applikation und den Daten mit dem JSON server auf Port 3001 soll die Applikation umgesetzt werden:

1. Mindestens 3 use-cases definieren & umsetzen.
2. Services anhand der definierten Use-Cases umsetzen.
3. Es müssen mehrere Seiten erstellt werden.

## Umsetzung

### User Stories

1. Als User möchte ich Trips die zum Angebot stehen anhand von relevanten Eckdaten filtern können, damit ich effizienter einen geeigneten Trip auswählen kann.

Anforderungen:
- User sollen mehrere Filter gleichzeitig anwenden können.
- User sollen die folgenden Daten zur Filterung setzen können:
  - Start- und Enddatum
  - Teilnehmermenge (Min & Max)
  - Preisbereich

- Das System muss die relevanten Eckdaten abspeichern können.
- Das System muss die angebotenen Trips auslesen können.
- Das System muss eine geeignete UI zur Setzung der gewünsten Filter bereitstellen.

2. Als User möchte ich eigene Trips erstellen, bearbeiten und entfernen können, damit andere User diese buchen können.

Anforderungen:
- Bereits gebuchte Trips sollen auch nicht geändert werden, wenn das Tripangebot bearbeitet wird.
- Anbieter sollen Trips mehrmals an verschiedenen Datums durchführen lassen können.
- Trips ohne definierte Durchführungsdaten sollen als nicht verfügbar angezeigt werden.
- Wenn eine Tripdurchführung gebucht wird, soll diese nicht mehr für andere User zur Verfügung stehen.

- Das System muss ein Interface zum Erfassen und Bearbeiten der Tripdaten zur Verfügung stellen.
- Das System muss die verschiedenen Durchführungen eines Trips abspeichern können.
- Das System muss Buchungen, anhand der gewählten Tripdurchführung auslesen können.

3. Als User möchte ich Trips für mich und mein Team/meine Firma buchen können, damit ich weniger organisatorischen Aufwand habe.

Anforderungen:
- User sollen die genauen Informationen und die Durchführungsdaten zu Trips einsehen können.
- User sollen Trips anhand der verfügbaren Durchführungsdaten buchen können.
- User sollen Buchungen stornieren können.

- Das System muss Buchungen für Trips abspeichern können.
- Das System muss eine UI für die Buchung von Trips zur Verfügung stellen.
- Das System muss eine UI für das Stornieren von Trips zur Verfügung stellen.

### Datenbankstruktur

``` ts
trips: {
	tripId: Number;
	minParticipants: Number;
	maxParticipants: Number;
	priceInUSCent: Number;
	dateSlots?:{
		startdate: Date;
		enddate: Date;
		bookedByUserId?: Number;
	}[],
},
user: {

}
```