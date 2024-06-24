# Seiten

/ (home)
newbooking/
newflight/
newhotel/
newairport/

# API-Endpunkte

| Method 	| Endpoint 												|
| --- 		| --- 													|
| POST		| api/customer/											|
| POST		| api/booking/											|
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
| GET		| api/airports/[:flightID]/								|
