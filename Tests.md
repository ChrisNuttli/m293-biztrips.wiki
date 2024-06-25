## POST

### Airports

TestID: PO-A1\
Endpoint: api/airports/\
Request Body:
``` json
{
	"airportCode": "ZRH",
	"airportName": "Zuerich Flughafen",
	"country": "Switzerland",
	"city": "Kloten",
}
```

Erwartete Antwort: `201 - Created`\
Tatsächliche Antwort:

---

### Flights

TestID: PO-F1\
Endpoint: api/flights/\
Request Body:
``` json
{
	
}
```

Erwartete Antwort: `201 - Created`\
Tatsächliche Antwort:

### Hotels

TestID: PO-H1\
Endpoint: api/hotels/\
Request Body:
``` json
{
	
}
```

Erwartete Antwort: `201 - Created`\
Tatsächliche Antwort:

### Hotelrooms

TestID: PO-R1\
Endpoint: api/hotel/1/rooms/\
Request Body:
``` json
{
	
}
```

Erwartete Antwort: `201 - Created`\
Tatsächliche Antwort:

### Meetingrooms

TestID: PO-MR1\
Endpoint: api/hotels/1/meetingrooms\
Request Body:
``` json
{
	
}
```

Erwartete Antwort: `201 - Created`\
Tatsächliche Antwort:

### Bookings

TestID: PO-B1\
Endpoint: api/bookings/\
Request Body:
``` json
{
	
}
```

Erwartete Antwort: `201 - Created`\
Tatsächliche Antwort:

### Participants

TestID: PO-P1\
Endpoint: api/bookings/participants/\
Request Body:
``` json
{
	
}
```

Erwartete Antwort: `201 - Created`\
Tatsächliche Antwort:

### Flight Bookings

TestID: PO-BF1\
Endpoint: api/bookings/flights/\
Request Body:
``` json
{
	
}
```

Erwartete Antwort: `201 - Created`\
Tatsächliche Antwort:

### Hotelroom Bookings

TestID: PO-BR1\
Endpoint: api/bookings/hotelrooms/\
Request Body:
``` json
{
	
}
```

Erwartete Antwort: `201 - Created`\
Tatsächliche Antwort:

### Meetings

TestID: PO-M1\
Endpoint: api/bookings/meetings/\
Request Body:
``` json
{
	
}
```

Erwartete Antwort: `201 - Created`\
Tatsächliche Antwort:

## GET

### Airports

TestID: GE-A1\
Endpoint: api/airports/\
Request Body: -\
Erwartete Antwort: \
Tatsächliche Antwort: 

### Flights

TestID: GE-F1\
Endpoint: api/flights/\
Request Body: -\
Erwartete Antwort: \
Tatsächliche Antwort: 

### Hotels

TestID: GE-H1\
Endpoint: api/hotels/\
Request Body: -\
Erwartete Antwort: \
Tatsächliche Antwort: 

### Hotelrooms

TestID: GE-R1\
Endpoint: api/hotels/1/rooms/\
Request Body: -\
Erwartete Antwort: \
Tatsächliche Antwort: 

### Meetingrooms

TestID: GE-MR1\
Endpoint: api/hotels/1/meetingrooms/\
Request Body: -\
Erwartete Antwort: \
Tatsächliche Antwort: 

### Bookings

TestID: GE-B1\
Endpoint: api/bookings/\
Request Body: -\
Erwartete Antwort: \
Tatsächliche Antwort: 

### Flight Bookings

TestID: GE-BF1\
Endpoint: api/bookings/flights/\
Request Body: -\
Erwartete Antwort: \
Tatsächliche Antwort: 

### Hotelroom Bookings

TestID: GE-BR1\
Endpoint: api/bookings/hotelrooms/\
Request Body: -\
Erwartete Antwort: \
Tatsächliche Antwort: 

### Participants

TestID: GE-P1\
Endpoint: api/bookings/participants/\
Request Body: -\
Erwartete Antwort: \
Tatsächliche Antwort: 

### Meetings

TestID: GE-M1\
Endpoint: api/booking/meetings/\
Request Body: -\
Erwartete Antwort: \
Tatsächliche Antwort: 

## PUT

### Airports

TestID: PU-A1\
Endpoint: api/airports/1/\
Request Body:
``` json
{
	"airportCode": "ZRH",
	"airportName": "Zuerich Flughafen",
	"country": "Switzerland",
	"city": "Kloten",
}
```

Erwartete Antwort: `200 - OK`\
Tatsächliche Antwort: 

### Flights

### Hotels

### Hotelrooms

### Meetingrooms

### Bookings

### Hotelroom Bookings

### Flight Bookings

### Participants

### Meetings

## DELETE

### Airports

TestID: DE-A1\
Endpoint: api/airports/1/\
Request Body: -\
Erwartete Antwort: \
Tatsächliche Antwort: 

### Flights

### Hotels

### Hotelrooms

### Meetingrooms

### Bookings

### Hotelroom Bookings

### Flight Bookings

### Participants

### Meetings