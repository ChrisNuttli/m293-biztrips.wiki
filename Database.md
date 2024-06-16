# Datenbank

## Struktur

``` ts
interface Trips {
	tripId: Number;
	creatorId: Number;
	minParticipants: Number;
	maxParticipants: Number;
	priceInUSCent: Number;
	dateSlots?:{
		startdate: Date;
		enddate: Date;
		bookedByUserId?: Number;
	}[];
}

interface TripInstance {
	instanceId: Number;
	tripId: Number;
	startdate: Date;
	enddate: Date;
}

interface User {
	userId: Number;
	email: String;
	password: String;
	firstname: String;
	lastname: String;
}
```

## Konzeptionelles Diagramm

```mermaid
erDiagram
    User ||..o{ Trip : creates
    Trip ||..o{ TripInstance : includes
    User }|..o{ Booking : books
    Booking }o..|| TripInstance : reserves
```

## Logisches Diagramm

```mermaid
erDiagram
	User {
		int userID PK
		string email UK
		string password
		string firstname
		string lastname
	}

	Trip {
		int tripID PK
		int creatorIDFK FK
		int minParticipants
		int maxParticipants
		int priceInUSCent
	}

	TripInstance {
		int tripInstanceID PK
		int tripIDFK FK
		date startdate
		date enddate
	}

	UserBookingJcnTbl {
		int userIDFS PK, FK
		int bookingIDFK PK, FK
	}

	Booking {
		int bookingID PK
		int tripInstanceIDFK FK
		string status "can only be 'booked', 'cancelled' or 'completed' (default: 'booked')"
	}

	User ||..o{ Trip : ""
	Trip ||..o{ TripInstance : ""
	User ||..o{ UserBookingJcnTbl : ""
	User ||..o{ Booking : ""
	UserBookingJcnTbl }o..|| Booking : ""
	Booking }|..o{ TripInstance : ""
```