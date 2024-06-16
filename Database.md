# Datenbank

## Struktur

``` ts
trips: {
	tripId: Number;
	creatorId: Number;
	minParticipants: Number;
	maxParticipants: Number;
	priceInUSCent: Number;
	dateSlots?:{
		startdate: Date;
		enddate: Date;
		bookedByUserId?: Number;
	}[],
},
user: {
	userId: Number;
	email: String;
	password: String;
	name: String;
	lastname: String;
}
```