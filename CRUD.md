# Seiten

/ (home)\
newbooking/\
flights/\
flights/:flightID\
hotels/\
hotels/:hotelID\
newairport/\

# Forms
## Book Trip

Page: newbooking/\
Method: GET & POST\
Endpoints:
- api/booking/
- api/booking/participant/
- api/booking/hotelroom/
- api/booking/meeting/
- api/booking/flight/
Type: Multi-Stage

Elements:
*Stage 1 - Datum und Teilnehmer*

date-input	startDate\
date-input	endDate<>

**Mehrere Einträge möglich**
text-input	participantFirstname\
text-input	participantLastname\
text-input	participantAddress\
text-input	participantCity\
text-input	participantEmail\

*Stage 2 - Flugtickets*

**Mehrere Einträge möglich**\
dropdown	fromAirport\
dropdown	toAirport\
date-input	departureDateTime\
date-input	arrivalDateTime\
dropdown 	airline\
radiobutton	class\
dropdown	participant\

*Stage 3 - Hotelzimmer*

dropdown	Hotel

**Mehrere Einträge möglich**\
date-input	checkinDateTime\
date-input	checkoutDateTime\
dropdown	participant\
dropdown	hotelRoom\

*Stage 4 - Meetings*

**Mehrere Einträge möglich**\
dropdown	meetingRoom\
date-input	date\
time-input	startTime\
time-input	endTime\

## Add Hotel

Page: hotels/\
Method: POST\
Endpoints:
- /api/hotels/
Type: Single-Stage

Elements:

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
Endpoints:
- /api/hotels/:hotelID/rooms/
Type: Single-Stage

Elements:

hidden-input		hotelID\
text-input			roomNr\
number-input		capacity\
number-input		pricePerNight\
text-input-list		conditions

## Add Meetingrooms

Page: hotels/:hotelID/\
Method: POST\
Endpoints:
- /api/hotels/:hotelID/meetingrooms/
Type: Single-Stage

Elements:

hidden-input		hotelID\
text-input			roomNr\
number-input		capacity\
number-input		pricePerHour\
text-input-list		utilities

## Update Hotelrooms

Page: hotels/:hotelID/\
Method: PUT\
Endpoints:\
- /api/hotels/:hotelID/rooms/:roomID
Type: Single-Stage

Elements:

hidden-input		hotelID\
hidden-input		roomID\
text-input			roomNr\
number-input		capacity\
number-input		pricePerNight\
text-input-list		conditions

## Update Meetingrooms

Page: hotels/:hotelID/\
Method: PUT\
Endpoints:
- /api/hotels/:hotelID/meetingrooms/:meetingRoomID
Type: Single-Stage

Elements:

hidden-input		hotelID\
hidden-input		meetingRoomID\
text-input			roomNr\
number-input		capacity\
number-input		pricePerHour\
text-input-list		utilities

## Add Airport

Page: newairport/\
Method: POST\
Endpoints:
- /api/airports/
Type: Single-Stage

Elements:

text-input		code\
text-input		name\
text-input		county\
text-input		city\

## Add Flight

Page: flights/
Method: POST
Endpoints:
- /api/flights/
Type: Single-Stage

Elements:

dropdown		fromAirport\
dropdown		toAirport\
text-input		airline\
number-input	economyPrice\
number-input	premiumEconomyPrice\
number-input	businessPrice\
number-input	firstClassPrice\

## Update Flight

Page: flights/:flightID
Method: PUT
Endpoints:
- /api/flights/:flightID
Type: Single-Stage

Elements:

hidden-input	flightID\
dropdown		fromAirport\
dropdown		toAirport\
text-input		airline\
number-input	economyPrice\
number-input	premiumEconomyPrice\
number-input	businessPrice\
number-input	firstClassPrice\

# API-Endpunkte

| Method 	| Endpoint 												|
| --- 		| --- 													|
| POST		| api/booking/											|
| POST		| api/booking/participant/								|
| POST		| api/booking/hotelroom/								|
| POST		| api/booking/meeting/									|
| POST		| api/booking/flight/									|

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