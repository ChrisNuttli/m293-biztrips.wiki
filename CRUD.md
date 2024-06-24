# Seiten

/ (home)
newbooking/
newflight/
newhotel/
newairport/
newmeetingroom/
newhotelroom/

# API-Endpunkte

| Method 	| Endpoint 											|
| --- 		| --- 												|
| POST		| api/booking/										|
| POST		| api/hotels/										|
| GET		| api/hotels/[:hotelID]								|
| POST		| api/hotels/:hotelID/rooms/						|
| GET		| api/hotels/:hotelID/rooms/[:roomID]/				|
| PUT		| api/hotels/:hotelID/rooms/:roomID/				|
| DELETE	| api/hotels/:hotelID/rooms/:roomID/				|
| POST		| api/hotels/:hotelID/meetings/						|
| GET		| api/hotels/:hotelID/meetings/[:meetingRoomID]/	|
| PUT		| api/hotels/:hotelID/meetings/:meetingRoomID/		|
| DELETE	| api/hotels/:hotelID/meetings/:meetingRoomID/		|
| POST		| api/flights/										|
| GET		| api/flights/[:flightID]/							|
| PUT		| api/flights/:flightID/							|
| DELETE	| api/flights/:flightID/							|
| POST		| api/airports/										|
| GET		| api/airports/[:flightID]/							|
