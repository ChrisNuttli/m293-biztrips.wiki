# Datenbank

## Struktur

``` ts
interface User {
	userID: Number;
	email: String;
	password: String;
	firstname: String;
	lastname: String;
}

interface Trips {
	tripID: Number;
	creatorIDFK: Number;
	minParticipants: Number;
	maxParticipants: Number;
	price: Number;
}

interface TripInstance {
	instanceID: Number;
	tripIDFK: Number;
	startDate: Date;
	endDate: Date;
}

interface Booking {
	bookingID: Number;
	customerIDFK: Number;
	tripInstanceIDFK: Number;
	status: "booked"|"cancelled"|"done";
}

interface UserBookingJcnTbl {
	userIDFK: Number;
	bookingIDKF: Number;
	status: "pending"|"accepted"|"declined";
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
		decimal price
	}

	TripInstance {
		int tripInstanceID PK
		int tripIDFK FK
		date startdate
		date enddate
	}

	UserBookingJcnTbl {
		int userIDFK PK, FK
		int bookingIDFK PK, FK
		string status "can only be 'pending', 'accepted' oder 'declined' (default: 'pending')"
	}

	Booking {
		int bookingID PK
		int customerIDFK FK
		int tripInstanceIDFK FK
		string status "can only be 'booked', 'cancelled' or 'done' (default: 'booked')"
	}

	User ||..o{ Trip : ""
	Trip ||..o{ TripInstance : ""
	User ||..o{ UserBookingJcnTbl : ""
	User ||..o{ Booking : ""
	UserBookingJcnTbl }o..|| Booking : ""
	Booking }|..o{ TripInstance : ""
```