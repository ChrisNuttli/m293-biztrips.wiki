# Arbeitsaufteilung
## API Endpunkte
### Database

```plantuml
@startwbs
- GET /
	- GET /trips
	- GET /login
	- GET /register
	- GET /user
		- GET /trips
		- GET /bookings

	+ /api
		+ /user
			-_ getUser
			-_ postUserLogin
			+_ putUser
			+_ deleteUser

		- /booking
			-_ getBooking
			-_ getBookings
			+_ putBooking
			+_ patchBooking

		+ /userBooking
			-_ getBookingsByUser
			-_ getUsersByBooking
			+_ putUserBooking
			+_ patchUserBooking
		
		- /trip
			-_ getTrip
			-_ getTrips
			+_ putTrip
			+_ patchTrip
			+_ deleteTrip

		+ /tripInstance
			-_ getTripInstance
			-_ getTripInstances
			+_ putTripInstance
			+_ patchInstance
			+_ deleteInstance
@endwbs
```

### Pages

```plantuml
@startwbs
* /
** /trips
** /login
** /register
** /user
** /user/trips
** /user/bookings
@endwbs
```

## Pages & Components

```plantuml
@startwbs
* UI
** /
*** layoutMask
****_ navigation
****_ login/logout-button

** /trips
***_ tripCard
***_ tripsGrid
***_ tripsFilter

** /login
***_ loginUI

** /register
***_ registrationUI

** /user/
***_ dashboard

** /user/trips
***_ tripList
***_ tripManager

** /user/bookings
***_ bookingsList
***_ bookingManager

@endwbs
```