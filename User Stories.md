## User Stories

1. Als Hotelbetreiber möchte ich mein Hotel eintragen können, damit Kunden räume buchen können.

Anforderungen:
- [ ] Hotelbetreiber können nahegelegene Flughäfen angeben.
- [ ] Hotelbetreiber müssen ihre Zimmerangebote mit Preisen, Kapazitäten und Konditionen abgeben.
- [ ] Hotelbetreiber können ihre Meetingraumangebote mit Preisen, Kapazitäten und Konditionen angeben.

- [ ] Das System muss eine Seite zum eintragen von Hotels zur verfügung stellen. 					(GET newhotel/)
- [ ] Das System muss Hotels abspeichern können. 													(POST api/hotels/[:hotelID])
- [ ] Das System muss eine Seite zum eintragen von Hotelräumen zur verfügung stellen. 				(GET newhotelroom/)
- [ ] Das System muss Zimmerangebote von Hotels abspeichern können. 								(POST api/hotels/:hotelID/rooms/)
- [ ] Das System muss Zimmerangebote von Hotels abändern können. 									(PUT api/hotels/:hotelID/rooms/:roomID)
- [ ] Das System muss Zimmerangebote von Hotels entfernen können. 									(DELETE api/hotels/:hotelID/rooms/:roomID)
- [ ] Das System muss eine Seite zum eintragen von Meetingräumen zur verfügung stellen.				(GET newmeetingroom/)
- [ ] Das System muss Meetingraumangebote von Hotels abspeichern können. 							(POST api/hotels/:hotelID/meetingrooms/)
- [ ] Das System muss Meetingraumangebote von Hotels abändern können. 								(PUT api/hotels/:hotelID/meetingrooms/:meetingRoomID)
- [ ] Das System muss Meetingraumangebote von Hotels entfernen können. 								(DELETE api/hotels/:hotelID/meetingrooms/:meetingRoomID)

2. Als Airlinebetreiber möchte ich Flüge eintragen können, damit Kunden diese Buchen können.

Anforderungen:
- [ ] Airlinebetreiber müssen die abflugs- und ankunftsflughäfen angeben.
- [ ] Airlinebetreiber müssen die Preise pro Kabinenklasse für Flüge angeben.

- [ ] Das System muss eine Seite zur Erfassung von Flügen zur verfügung stellen. 					(GET flight/)
- [ ] Das System muss Flüge abspeichern können. 													(POST api/flights/[:flightID])
- [ ] Das System muss Flüge abändern können. 														(PUT api/flights/:flightID)
- [ ] Das System muss Flüge entfernen können. 														(DELETE api/flights/:flightID)
- [ ] Das System muss eine Seite zur Erfassung von Flughäfen zur verfügung stellen. 				(GET newairport/)
- [ ] Das System muss Flughäfen abspeichern können 													(POST api/airports/)
- [ ] Das System muss Flughäfen auslesen können 													(GET api/airports/[:airportID])

3. Als User möchte ich Trips für mich und mein Team buchen können, damit ich weniger organisatorischen Aufwand habe.

Anforderungen:
- [ ] Kunden sollen einen Start- und Zielort angeben können.
- [ ] Kunden sollen anhand der eingegeben Start- und Zielorte Flüge und deren Kabinenklassen aussuchen können.
- [ ] Kunden sollen mehrere Flüge mit unterschiedlichen Kabinenklassen buchen können.
- [ ] Kunden sollen anhand des Zielorts ein Hotel aussuchen können.
- [ ] Kunden sollen Räume für Meetings anhand des Hotelangebots buchen können.
- [ ] Kunden sollen mehrere Hotelräume aus unterschiedlichen Preisklassen buchen können.

- [ ] Es sollen mehrere Meetings pro Trip gebucht werden können.
- [ ] Auf der Bestätigungsansicht soll eine Kostenaufstellung mit dem vollen Preis angezeigt werden.

- [ ] Das System muss eine Seite für das Buchen von Trips zur Verfügung stellen. 					(GET booking/)
- [ ] Das System muss Buchungen abspeichern können. 												(POST api/booking/)
- [ ] Das System muss Meetings abspeichern können. 													(POST api/meetings/)
- [ ] Das System muss Hotels anhand des Zielflughafens auslesen können. 							(GET api/hotels/)
- [ ] Das System muss Flüge anhand der Start und Zielorte auslesen können. 							(GET api/flights/)
