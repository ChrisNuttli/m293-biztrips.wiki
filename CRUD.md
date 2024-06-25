# Seiten

/ (home)\
newbooking/\
flights/\
flights/:flightID/\
hotels/\
hotels/:hotelID/\
newairport/

# Forms
## Book Trip

Page: newbooking/\
Method: GET & POST\
Type: Multi-Stage\
Endpoints:\
- api/booking/
- api/booking/participant/
- api/booking/hotelroom/
- api/booking/meeting/
- api/booking/flight/

Elements:\
*Stage 1 - Datum und Teilnehmer*

date-input	startDate\
date-input	endDate

**Mehrere Einträge möglich**\
text-input	participantFirstname\
text-input	participantLastname\
text-input	participantAddress\
text-input	participantCity\
text-input	participantEmail

*Stage 2 - Flugtickets*

**Mehrere Einträge möglich**\
dropdown	fromAirport\
dropdown	toAirport\
date-input	departureDateTime\
date-input	arrivalDateTime\
dropdown 	airline\
radiobutton	class\
dropdown	participant

*Stage 3 - Hotelzimmer*

dropdown	Hotel

**Mehrere Einträge möglich**\
date-input	checkinDateTime\
date-input	checkoutDateTime\
dropdown	participant\
dropdown	hotelRoom

*Stage 4 - Meetings*

**Mehrere Einträge möglich**\
dropdown	meetingRoom\
date-input	date\
time-input	startTime\
time-input	endTime

## Add Hotel

Page: hotels/\
Method: POST\
Type: Single-Stage\
Endpoints:\
- /api/hotels/

Elements:\
text-input	name\
text-input	address\
text-input	city\
text-input	contactFirstname\
text-input	contactLastname\
text-input	contactEmail

**Mehrere Einträge möglich**\
dropdown	nearAirports

## Add Hotelrooms

Page: hotels/:hotelID/\
Method: POST\
Type: Single-Stage\
Endpoints:\
- /api/hotels/:hotelID/rooms/

Elements:\
hidden-input		hotelID\
text-input			roomNr\
number-input		capacity\
number-input		pricePerNight\
text-input-list		conditions

## Add Meetingrooms

Page: hotels/:hotelID/\
Method: POST\
Type: Single-Stage\
Endpoints:\
- /api/hotels/:hotelID/meetingrooms/

Elements:\
hidden-input		hotelID\
text-input			roomNr\
number-input		capacity\
number-input		pricePerHour\
text-input-list		utilities

## Update Hotelrooms

Page: hotels/:hotelID/\
Method: PUT\
Type: Single-Stage\
Endpoints:\
- /api/hotels/:hotelID/rooms/:roomID/

Elements:\
hidden-input		hotelID\
hidden-input		roomID\
text-input			roomNr\
number-input		capacity\
number-input		pricePerNight\
text-input-list		conditions

## Update Meetingrooms

Page: hotels/:hotelID/\
Method: PUT\
Type: Single-Stage\
Endpoints:\
- /api/hotels/:hotelID/meetingrooms/:meetingRoomID/

Elements:\
hidden-input		hotelID\
hidden-input		meetingRoomID\
text-input			roomNr\
number-input		capacity\
number-input		pricePerHour\
text-input-list		utilities

## Add Airport

Page: newairport/\
Method: POST\
Type: Single-Stage\
Endpoints:\
- /api/airports/

Elements:\
text-input		code\
text-input		name\
text-input		county\
text-input		city

## Add Flight

Page: flights/
Method: POST\
Type: Single-Stage\
Endpoints:\
- /api/flights/

Elements:\
dropdown		fromAirport\
dropdown		toAirport\
text-input		airline\
number-input	economyPrice\
number-input	premiumEconomyPrice\
number-input	businessPrice\
number-input	firstClassPrice\

## Update Flight

Page: flights/:flightID/\
Method: PUT\
Type: Single-Stage\
Endpoints:\
- /api/flights/:flightID/

Elements:\
hidden-input	flightID\
dropdown		fromAirport\
dropdown		toAirport\
text-input		airline\
number-input	economyPrice\
number-input	premiumEconomyPrice\
number-input	businessPrice\
number-input	firstClassPrice

# API-Endpunkte

| Method 	| Endpoint 												|
| --- 		| --- 													|
| POST		| api/bookings/											|
| POST		| api/bookings/participants/								|
| POST		| api/bookings/hotelrooms/								|
| POST		| api/bookings/meetings/									|
| POST		| api/bookings/flights/									|
| POST		| api/hotels/											|
| GET		| api/hotels/[:hotelID]									|
| POST		| api/hotels/:hotelID/rooms/							|
| GET		| api/hotels/:hotelID/rooms/[:roomID]/					|
| PUT		| api/hotels/:hotelID/rooms/:roomID/					|
| DELETE	| api/hotels/:hotelID/rooms/:roomID/					|
| POST		| api/hotels/:hotelID/meetingrooms/						|
| GET		| api/hotels/:hotelID/meetingrooms/[:meetingRoomID]/	|
| PUT		| api/hotels/:hotelID/meetingrooms/:meetingRoomID/		|
| DELETE	| api/hotels/:hotelID/meetingrooms/:meetingRoomID/		|
| POST		| api/flights/											|
| GET		| api/flights/[:flightID]/								|
| PUT		| api/flights/:flightID/								|
| DELETE	| api/flights/:flightID/								|
| POST		| api/airports/											|
| GET		| api/airports/[:airportID]/							|