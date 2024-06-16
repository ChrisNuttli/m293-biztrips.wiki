# Arbeitsaufteilung

## API Endpunkte
```plantuml
@startwbs
* api
** user
*** c - postUser
*** r - getUser
*** r - authenticateUser
*** d - deleteUser

** trip
*** c - postTrip
*** r - getTrip
*** r - getTrips
*** u - updateTrip
*** d - deleteTrip

** tripInstance
*** c - postTripInstance
*** r - getTripInstance
*** r - getTripInstances
*** u - updateInstance
*** d - deleteInstance

** booking
*** c - postBooking
*** r - getBooking
*** r - getBookings
*** u - updateBookingStatus

** userBooking
*** c - postUserBooking
*** r - getBookingsByUser
*** r - getUsersByBooking
*** u - updateUserBooking

@endwbs
```

## Pages

```plantuml
@startwbs
* /
** login
** registration
** trips
*** new
*** [tripID]
@endwbs
```