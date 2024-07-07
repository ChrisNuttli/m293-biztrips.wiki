
## Airport
### Flughafen hinzufügen

Endpoint: /airports\
Methode: POST

#### Erfolgreicher POST

Test-ID: AP-Post_1\
Vorbereitung: Keine

Body:
``` json
{
	"iataCode": "ZRH",
	"name": "Zürich Airport",
	"country": "Switzerland",
	"city": "Zürich"
}
```

Erwartete Antwort: `201 Created`\
Erhaltene Antwort: ``

#### Konflikt wegen bestehender ID

Test-ID: AP-Post_2\
Vorbereitung: AP-Post_1 ausführen

Body:
``` json
{
	"id": 1,
	"iataCode": "LAX",
	"name": "Los Angeles International Airport",
	"country": "United States",
	"city": "Los Angeles"
}
```

Erwartete Antwort: `409 Conflict`\
Erhaltene Antwort: ``

#### Konflikt wegen bestehendem IATA-Code

Test-ID: AP-Post_3\
Vorbereitung: AP-Post_1 ausführen

Body:
``` json
{
	"iataCode": "ZRH",
	"name": "Zürich Airport",
	"country": "Switzerland",
	"city": "Zürich"
}
```

Erwartete Antwort: `409 Conflict`\
Erhaltene Antwort: ``

#### Fehlende Daten

#### Ungültige Daten


### Flughafen aktualisieren
### Flughafen entfernen
### Flughafen anhand des IATA-Codes auslesen
### Alle Flughäfen auslesen
### Flughäfen anhand des Landes auslesen
### Flughäfen anhand der Stadt auslesen


## Vorgehen

Damit die Test-Iterationen isoliert voneinander ablaufen wird die Datenbank vor jedem Testlauf geleert.
Um sicherzustellen, dass keine falschen Daten gespeichert werden, wird nach jedem nicht-GET Request ein dazugehöriger GET auf dem selben Endpunkt durchgeführt.

Weil viele der Objekte Abhängigkeiten zueinander haben, ist die Reihenfolge und Menge der POST-Requests wichtig.
Es werden immer erst alle tests durchgeführt die fehlschlagen sollten, um dem "Fail-Fast"-Prinzip gerecht zu werden.


## Reihenfolge

### Erfolgreich

1. POST-Requests
   1. /airports 								x2
   2. /flights 									x2
   3. /hotels									x1
   4. /hotels/1/hotelRooms						x2
   5. /hotels/1/meetingRooms					x1
   6. /bookings									x3
   7. /bookings/1/meetings						x1
   8. /bookings/1/participants					x1
   9. /bookings/2/participants					x2
   10. /bookings/3/participants					x3
   11. /bookings/1/participants/1/planeTickets	x2
   12. /bookings/2/participants/1/planeTickets	x2
   13. /bookings/2/participants/2/planeTickets	x3
   14. /bookings/3/participants/1/planeTickets	x2
   15. /bookings/3/participants/2/planeTickets	x2
   16. /bookings/3/participants/3/planeTickets	x2
2.  PUT-Requests
   1.  /bookings/1/participants/1/hotelBooking
   2.  /bookings/2/participants/1/hotelBooking
   3.  /bookings/2/participants/2/hotelBooking
   4.  /bookings/3/participants/1/hotelBooking
   5.  /bookings/3/participants/2/hotelBooking
   6.  /bookings/3/participants/3/hotelBooking
3. PATCH-Requests
   1. /flights/1
   2. /hotels/1
   3. /hotels/2/hotelRooms
   4. /hotels/2/meetingRooms
   5. /booking/1
   6. /booking/2/meetings/1
   7. /booking/3/participants/1
   8. /booking/3/participants/2/planeTickets/1