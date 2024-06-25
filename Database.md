# Datenbank

## Struktur

``` ts
interface Airports {
	airportID: Number;
	airportCode: String;
	airportName: String;
	country: String;
	city: String;
}

interface Hotels {
	hotelID: Number;
	nearAirportIDFK: Number[];
	name: String;
	address: String;
	city: String;
	contactFirstname: String;
	contactLastname: String;
	contactEmail: String;
}

interface MeetingRooms {
	meetingRoomID: Number;
	hotelID: Number;
	roomNr: String;
	pricePerHour: Number;
	capacity: Number;
	utilities: String[];
}

interface HotelRooms {
	hotelRoomID: Number;
	hotelID: Number;
	roomNr: String;
	capacity: Number;
	pricePerNight: Number;
	conditions: String[];
}

interface Flights {
	flightID: Number;
	fromAirportIDFK: Number;
	toAirportIDFK: Number;
	airline: String;
	prices: {
		economy: Number;
		premiumEconomy: Number;
		business: Number;
		first: Number;
	};
}

interface MeetingRoomBooking {
	bookingIDFK: Number;
	meetingRoomIDFK: Number;
	date: [Number, Number, Number];
	startTime: [Number, Number];
	endTime: [Number, Number];
}

interface FlightBookings {
	bookingIDFK: Number;
	participantIDFK: Number;
	flightIDFK: Number;
	departureDateTime: [Number, Number, Number, Number, Number];
	arrivalDateTime: [Number, Number, Number, Number, Number];
	class: "economy"| "premium economy" | "business" | "first";
	price: Number;
}

interface HotelroomBookings {
	bookingIDFK: Number;
	participantIDFK: Number;
	hotelRoomIDFK: Number;
	checkinDateTime: [Number, Number, Number, Number, Number];
	checkoutDateTime: [Number, Number, Number, Number, Number];
	price: Number;
}

interface Participant {
	participantID: Number;
	bookingIDFK: Number;
	firstname: String;
	lastname: String;
	address: String;
	city: String;
	email: String;
}

interface Bookings {
	bookingID: Number;
	startDate: [Number, Number, Number];
	endDate: [Number, Number, Number];
}
```

## Konzeptionelles Diagramm

```mermaid
erDiagram
    Trip ||..o{ Booking : "is booked for"
    Meeting }o..|| Booking : "is planned for"
    Hotel ||..o{ MeetingRoom : hosts
    Hotel ||..o{ Trip : "is available for"
```