# Datenbank

## Struktur

``` ts
interface Trips {
	tripID: Number;
	minParticipants: Number;
	maxParticipants: Number;
	price: Number;
	startDate: [Number, Number, Number, Number, Number];
	endDate: [Number, Number, Number, Number, Number];
	availableHotelsIDFK: Number[];
}

interface Booking {
	bookingID: Number;
	costumer: {
		firstname: String;
		lastname: String;
		company?: String;
		address: String;
		city: String;
		email: String;
	};
	participants: {
		firstname: String;
		lastname: String;
		email: String;
	}[]
}

interface Hotel {
	hotelID: Number;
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
	}[]
}

interface Meeting {
	hotelID: Number;
	tripID: Number;
	meetingRoomID: Number;
	startDateTime: [Number, Number, Number, Number, Number];
	endDateTime: [Number, Number, Number, Number, Number];
	participants: Number;
}
```

## Konzeptionelles Diagramm

```mermaid
erDiagram
    Trip ||..o{ Booking : "is booked for"
    Meeting }o..|| Booking : "is planned for"
    Hotel ||..o{ Meeting : hosts
    Hotel ||..o{ Trip : "is available for"
```