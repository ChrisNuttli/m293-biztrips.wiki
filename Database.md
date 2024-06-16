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

interface User {
	userId: Number;
	email: String;
	password: String;
	name: String;
	lastname: String;
}
```