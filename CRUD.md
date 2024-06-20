# API-Endpunkte

| Endpoint 				| Methods 	| Types 			 | Need Auth? 	| Called Function |
| --- 					| --- 		| --- 				 | --- 			| --- |
| / 					| GET 		| html, js, css, img | no 			| none |
| /trips/				| GET		| html, js, css 	 | no 			| none |
| /trips/				| POST		| json			 	 | no 			| getTrips(filter) |
| /login/				| GET		| html, js, css, img | no 			| none |
| /login/				| POST 		| plain 			 | no 			| loginUser(email, password) |
| /register/			| GET		| html, js, css, img | no 			| none |
| /register/			| PUT		| plain 			 | no 			| registerUser(userData) |
| /user/ 				| GET 		| html, js, css, img | yes 			| none |
| /user/				| DELETE 	| plain 			 | yes 			| deleteUser(userID) |
| /user/trips/			| GET		| html, js, css, img | yes 			| none |
| /user/trips/			| PUT		| plain 			 | yes 			| createTrip(userID, tripData) |
| /user/trips/			| PATCH		| plain 			 | yes 			| updateTrip(tripID, tripData) |
| /user/trips/			| DELETE	| plain 			 | yes 			| deleteTrip(tripID) |
| /user/trips/instance/	| GET		| json				 | yes 			| getTripInstance(instanceID) |
| /user/trips/instance/	| PUT		| plain 			 | yes 			| createTripInstance(instanceID, instanceData) |
| /user/trips/instance/	| PATCH		| plain 			 | yes 			| updateTripInstance(instanceID, instanceData) |
| /user/trips/instance/	| DELETE	| plain 			 | yes 			| deleteTripInstance(instanceID) |
| /user/bookings/		| GET		| html, js, css, img | yes 			| none |
| /user/bookings/		| PUT 		| plain 			 | yes 			| createBooking(userID, tripInstanceID) |
| /user/bookings/		| PATCH		| plain 			 | yes 			| updateBooking(bookingID, status) |