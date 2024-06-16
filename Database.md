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
	name: String;
	lastname: String;
}
```

``` mermaid
erDiagram
    User ||..o{ Trip : creates
    Trip ||..o{ TripInstance : includes
    User }|..o{ Booking : books
    Booking |o..|| TripInstance : reserves
```