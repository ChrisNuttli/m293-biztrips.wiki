# Datenbank

## Struktur

``` ts
interface Trips {
	tripID: Number;
	flightIDFK: Number;
	hotelIDFK: Number;
	image: String;
}

interface Airport {
	airportID: Number;
	airportCode: String;
	country: String;
	city: String;
}

interface Hotel {
	hotelID: Number;
	nearAirportIDFK: Number[];
	name: String;
	address: String;
	city: String;
	contactFirstname: String;
	contactLastname: String;
	contactEmail: String;
	availableMeetingRooms: {
		meetingRoomID: Number;
		maxParticipants: Number;
		utilities: String[];
		pricePerDay: Number;
	}[];
}

interface Flight {
	flightID: Number;
	fromAirportIDFK: Number;
	toAirportIDFK: Number;
	airline: String;
	prices: {
		economy: Number;
		premiumEconomy: Number;
		business: Number;
		first: Number;
	}
}

interface Booking {
	bookingID: Number;
	tripIDFK: Number;
	hotelIDFK: Number;
	startDate: [Number, Number, Number];
	endDate: [Number, Number, Number];
	meetings: {
		roomIDFK: Number;
		startDateTime: [Number, Number, Number, Number, Number];
		endDateTime: [Number, Number, Number, Number, Number];
	}[];
	participants: {
		fullName: String;
		email: String;
	}[];
	
	paymentMethod: "credit"|"mail";
	paymentDetails?: {
		firstname: String;
		lastname: String;
		company?: String;
		address: String;
		city: String;
		email: String;
	};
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