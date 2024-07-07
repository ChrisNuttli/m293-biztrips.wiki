# BizTrips-API Documentation
Plan Trips for your business
# 📁 Folder: airports 


## End-point: Get the airport by IATA Code
### Method: GET
>```
>/airports/:iataCode
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Response: 200
```json
{
    "id": 1,
    "name": "Zürich Airport",
    "iataCode": "ZRH",
    "country": "Switzerland",
    "city": "Zürich"
}
```

### Response: 404
```json
[]
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Delete Airport
### Method: DELETE
>```
>/airports/:iataCode
>```
### Response: 200
```json
null
```

### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Created an airport entry
### Method: POST
>```
>/airports
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"code": "<string>",
	"name": "<string>",
	"country": "<string>",
	"city": "<string>"
}
```

### Response: 201
```json
{
    "iataCode": "LAX",
    "name": "Los Angeles International Airport",
    "country": "United States",
    "city": "Los Angeles",
    "id": 2
}
```

### Response: 400
```json
{
    "iataCode": "LAX",
    "name": "Los Angeles International Airport",
    "country": "United States",
    "city": "Los Angeles",
    "id": 2
}
```

### Response: 400
```json
{
    "iataCode": "LAX",
    "name": "Los Angeles International Airport",
    "country": "United States",
    "city": "Los Angeles",
    "id": 2
}
```

### Response: 409
```json
null
```

### Response: 409
```json
Error: Insert failed, duplicate id
    at Function.insert (C:\Users\fujit\source\GitlabRepos\m293-biztrips\m293-biztrips\node_modules\lodash-id\src\index.js:49:18)
    at C:\Users\fujit\source\GitlabRepos\m293-biztrips\m293-biztrips\node_modules\lodash\lodash.js:4430:28
    at arrayReduce (C:\Users\fujit\source\GitlabRepos\m293-biztrips\m293-biztrips\node_modules\lodash\lodash.js:697:21)
    at baseWrapperValue (C:\Users\fujit\source\GitlabRepos\m293-biztrips\m293-biztrips\node_modules\lodash\lodash.js:4429:14)
    at LodashWrapper.wrapperValue (C:\Users\fujit\source\GitlabRepos\m293-biztrips\m293-biztrips\node_modules\lodash\lodash.js:9114:14)
    at create (C:\Users\fujit\source\GitlabRepos\m293-biztrips\m293-biztrips\node_modules\json-server\lib\server\router\plural.js:216:48)
    at Layer.handle [as handle_request] (C:\Users\fujit\source\GitlabRepos\m293-biztrips\m293-biztrips\node_modules\express\lib\router\layer.js:95:5)
    at next (C:\Users\fujit\source\GitlabRepos\m293-biztrips\m293-biztrips\node_modules\express\lib\router\route.js:149:13)
    at next (C:\Users\fujit\source\GitlabRepos\m293-biztrips\m293-biztrips\node_modules\express\lib\router\route.js:145:7)
    at Route.dispatch (C:\Users\fujit\source\GitlabRepos\m293-biztrips\m293-biztrips\node_modules\express\lib\router\route.js:119:3)
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get all airports
### Method: GET
>```
>/airports
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Query Params

|Param|value|
|---|---|
|country|<string>|
|city|<string>|


### Response: 200
```json
[
    {
        "id": 1,
        "name": "Zürich Airport",
        "iataCode": "ZRH",
        "country": "Switzerland",
        "city": "Zürich"
    },
    {
        "iataCode": "LAX",
        "name": "Los Angeles International Airport",
        "country": "United States",
        "city": "Los Angeles",
        "id": 2
    }
]
```

### Response: 200
```json
[
    {
        "id": 1,
        "name": "Zürich Airport",
        "iataCode": "ZRH",
        "country": "Switzerland",
        "city": "Zürich"
    }
]
```

### Response: 200
```json
[
    {
        "id": 1,
        "name": "Zürich Airport",
        "iataCode": "ZRH",
        "country": "Switzerland",
        "city": "Zürich"
    }
]
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
# 📁 Folder: flights 


## End-point: Get flight by id
### Method: GET
>```
>/flights/:flightID
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Response: 200
```json
{
    "id": 1,
    "departureAirportIATA": "ZRH",
    "destinationAirportIATA": "LAX",
    "airline": "Swiss",
    "economyPrice": 742.37,
    "premiumEconomyPrice": 1959.71,
    "businessPrice": 4472.77,
    "firstClassPrice": 6374.87
}
```

### Response: 404
```json
{}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Update flight corresponding to the provided flightlID
### Method: PATCH
>```
>/flights/:flightID
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"departureAirportIATA": "<string>",
	"destinationAirportIATA": "<string>",
	"airline": "<string>",
	"economyPrice": "<number>",
	"premiumEconomyPrice": "<number>",
	"businessPrice": "<number>",
	"firstClassPrice": "<number>"
}
```

### Response: 200
```json
{
    "id": 1,
    "departureAirportIATA": "ZRH",
    "destinationAirportIATA": "LAX",
    "airline": "Swiss",
    "economyPrice": 739.95,
    "premiumEconomyPrice": 1959.71,
    "businessPrice": 4472.77,
    "firstClassPrice": 6374.87
}
```

### Response: 404
```json
{
    "id": 1,
    "departureAirportIATA": "ZRH",
    "destinationAirportIATA": "LAX",
    "airline": "Swiss",
    "economyPrice": 739.95,
    "premiumEconomyPrice": 1959.71,
    "businessPrice": 4472.77,
    "firstClassPrice": 6374.87
}
```

### Response: 400
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Delete Flight
### Method: DELETE
>```
>/flights/:flightID
>```
### Response: 200
```json
null
```

### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Create a flight entry
### Method: POST
>```
>/flights
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"departureAirportIATA": "<string>",
	"destinationAirportIATA": "<string>",
	"airline": "<string>",
	"economyPrice": "<number>",
	"premiumEconomyPrice": "<number>",
	"businessPrice": "<number>",
	"firstClassPrice": "<number>"
}
```

### Response: 201
```json
{
    "departureAirportIATA": "LAX",
    "destinationAirportIATA": "ZRH",
    "airline": "Swiss",
    "economyPrice": 739.95,
    "premiumEconomyPrice": 1999.95,
    "businessPrice": 4500,
    "firstClassPrice": 6350,
    "id": 3
}
```

### Response: 409
```json
null
```

### Response: 400
```json
null
```

### Response: 400
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get all flights
### Method: GET
>```
>/flights?departureAirportIATA=<string>&destinationAirportIATA=<string>
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Query Params

|Param|value|
|---|---|
|departureAirportIATA|<string>|
|destinationAirportIATA|<string>|


### Response: 200
```json
[
    {
        "id": 1,
        "departureAirportIATA": "ZRH",
        "destinationAirportIATA": "LAX",
        "airline": "Swiss",
        "economyPrice": 739.95,
        "premiumEconomyPrice": 1999.95,
        "businessPrice": 4500,
        "firstClassPrice": 6350
    },
    {
        "departureAirportIATA": "LAX",
        "destinationAirportIATA": "ZRH",
        "airline": "Swiss",
        "economyPrice": 739.95,
        "premiumEconomyPrice": 1999.95,
        "businessPrice": 4500,
        "firstClassPrice": 6350,
        "id": 2
    }
]
```

### Response: 200
```json
[
    {
        "id": 1,
        "departureAirportIATA": "ZRH",
        "destinationAirportIATA": "LAX",
        "airline": "Swiss",
        "economyPrice": 739.95,
        "premiumEconomyPrice": 1999.95,
        "businessPrice": 4500,
        "firstClassPrice": 6350
    }
]
```

### Response: 200
```json
[
    {
        "id": 1,
        "departureAirportIATA": "ZRH",
        "destinationAirportIATA": "LAX",
        "airline": "Swiss",
        "economyPrice": 739.95,
        "premiumEconomyPrice": 1999.95,
        "businessPrice": 4500,
        "firstClassPrice": 6350
    }
]
```

### Response: 200
```json
[
    {
        "departureAirportIATA": "LAX",
        "destinationAirportIATA": "ZRH",
        "airline": "Swiss",
        "economyPrice": 739.95,
        "premiumEconomyPrice": 1999.95,
        "businessPrice": 4500,
        "firstClassPrice": 6350,
        "id": 2
    }
]
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
# 📁 Folder: hotels 

## 📁 Folder: rooms 


## End-point: Get a hotel room by roomNr
### Method: GET
>```
>/hotels/:hotelID/rooms/:roomNr
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Response: 200
```json
[
    {
        "hotelID": 1,
        "roomNr": "051",
        "capacity": 5,
        "price": 75,
        "isMeetingRoom": false,
        "id": 1
    }
]
```

### Response: 404
```json
{}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Updates a hotelroom
### Method: PATCH
>```
>/hotels/:hotelID/rooms/:roomNr
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"capacity": "<integer>",
	"price": "<number>",
	"isMeetingRoom": "<boolean>"
}
```

### Response: 200
```json
{
    "roomNr": "051",
    "hotelID": 1,
    "capacity": 3,
    "price": 50,
    "isMeetingRoom": false,
    "id": 1
}
```

### Response: 404
```json
{
    "roomNr": "051",
    "hotelID": 1,
    "capacity": 3,
    "price": 50,
    "isMeetingRoom": false,
    "id": 1
}
```

### Response: 400
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Delete a hotelroom
### Method: DELETE
>```
>/hotels/:hotelID/rooms/:roomNr
>```
### Response: 200
```json
{}
```

### Response: 404
```json
{}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get rooms in a hotel
### Method: GET
>```
>/hotels/:hotelID/rooms?capacity=<integer>&isMeetingRoom=<boolean>
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Query Params

|Param|value|
|---|---|
|capacity|<integer>|
|isMeetingRoom|<boolean>|


### Response: 200
```json
[
    {
        "hotelID": 1,
        "roomNr": "051",
        "capacity": 5,
        "price": 75,
        "isMeetingRoom": false,
        "id": 1
    },
    {
        "hotelID": 1,
        "roomNr": "k-022",
        "capacity": 25,
        "price": 250,
        "isMeetingRoom": true,
        "id": 2
    },
    {
        "hotelID": 1,
        "roomNr": "02-5",
        "capacity": 5,
        "price": 25,
        "isMeetingRoom": true,
        "id": 3
    }
]
```

### Response: 200
```json
[
    {
        "hotelID": 1,
        "roomNr": "051",
        "capacity": 5,
        "price": 75,
        "isMeetingRoom": false,
        "id": 1
    },
    {
        "hotelID": 1,
        "roomNr": "02-5",
        "capacity": 5,
        "price": 25,
        "isMeetingRoom": true,
        "id": 3
    }
]
```

### Response: 200
```json
[
    {
        "hotelID": 1,
        "roomNr": "k-022",
        "capacity": 25,
        "price": 250,
        "isMeetingRoom": true,
        "id": 2
    },
    {
        "hotelID": 1,
        "roomNr": "02-5",
        "capacity": 5,
        "price": 25,
        "isMeetingRoom": true,
        "id": 3
    }
]
```

### Response: 200
```json
[
    {
        "hotelID": 1,
        "roomNr": "02-5",
        "capacity": 5,
        "price": 25,
        "isMeetingRoom": true,
        "id": 3
    }
]
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Create a hotel room
### Method: POST
>```
>/hotels/:hotelID/rooms
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"roomNr": "<string>",
	"hotelID": "<integer>",
	"capacity": "<integer>",
	"price": "<number>",
	"isMeetingRoom": "<boolean>"
}
```

### Response: 201
```json
{
    "roomNr": "051",
    "hotelID": 1,
    "capacity": 2,
    "price": 50,
    "isMeetingRoom": false,
    "id": 1
}
```

### Response: 409
```json
null
```

### Response: 409
```json
null
```

### Response: 400
```json
null
```

### Response: 400
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get a hotel by id
### Method: GET
>```
>/hotels/:hotelID
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Response: 200
```json
{
    "id": 1,
    "img": "/images/items/1.jpg",
    "nearAirportIATA": "LAX",
    "name": "Holiday Inn",
    "address": "Hollywoodstreet 42",
    "city": "Los Angeles",
    "contactFirstname": "Sam",
    "contactLastname": "Learner",
    "contactEmail": "s.learner@holiday.com"
}
```

### Response: 404
```json
{}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Update a hotel
### Method: PATCH
>```
>/hotels/:hotelID
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"img": "<string>",
	"nearAirportIATA": "<string>",
	"name": "<string>",
	"address": "<string>",
	"city": "<string>",
	"contactFirstname": "<string>",
	"contactLastname": "<string>",
	"contactEmail": "<string>"
}
```

### Response: 200
```json
{
    "img": "/images/items/2.jpg",
    "nearAirportIATA": "ZRH",
    "name": "Hotel Schweizerhof",
    "address": "Bahnhofplatz 7",
    "city": "Zürich",
    "contactFirstname": "Doris",
    "contactLastname": "Leuthard",
    "contactEmail": "d.leuthard@schweizerhof.ch",
    "id": 2
}
```

### Response: 404
```json
{}
```

### Response: 400
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Delete a hotel
### Method: DELETE
>```
>/hotels/:hotelID
>```
### Response: 200
```json
{}
```

### Response: 404
```json
{}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Create a hotel entry
### Method: POST
>```
>/hotels
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"id": "<integer>",
	"img": "<string>",
	"nearAirportIATA": "<string>",
	"name": "<string>",
	"address": "<string>",
	"city": "<string>",
	"contactFirstname": "<string>",
	"contactLastname": "<string>",
	"contactEmail": "<string>"
}
```

### Response: 201
```json
{
    "img": "/images/items/2.jpg",
    "nearAirportIATA": "ZRH",
    "name": "Hotel Schweizerhof",
    "address": "Bahnhofplatz 7",
    "city": "Zürich",
    "contactFirstname": "Ueli",
    "contactLastname": "Maurer",
    "contactEmail": "u.maurer@schweizerhof.ch",
    "id": 2
}
```

### Response: 409
```json
null
```

### Response: 400
```json
null
```

### Response: 400
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get all Hotels
### Method: GET
>```
>/hotels?nearAirportIATA=<string>&city=<string>
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Query Params

|Param|value|
|---|---|
|nearAirportIATA|<string>|
|city|<string>|


### Response: 200
```json
[
    {
        "id": 1,
        "img": "/images/items/1.jpg",
        "nearAirportID": 2,
        "name": "Holiday Inn",
        "address": "Hollywoodstreet 42",
        "city": "Los Angeles",
        "contactFirstname": "Sam",
        "contactLastname": "Learner",
        "contactEmail": "s.learner@holiday.com"
    }
]
```

### Response: 200
```json
[
    {
        "id": 1,
        "img": "/images/items/1.jpg",
        "nearAirportIATA": "LAX",
        "name": "Holiday Inn",
        "address": "Hollywoodstreet 42",
        "city": "Los Angeles",
        "contactFirstname": "Sam",
        "contactLastname": "Learner",
        "contactEmail": "s.learner@holiday.com"
    }
]
```

### Response: 200
```json
[
    {
        "id": 1,
        "img": "/images/items/1.jpg",
        "nearAirportIATA": "LAX",
        "name": "Holiday Inn",
        "address": "Hollywoodstreet 42",
        "city": "Los Angeles",
        "contactFirstname": "Sam",
        "contactLastname": "Learner",
        "contactEmail": "s.learner@holiday.com"
    }
]
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
# 📁 Folder: trips 

## 📁 Folder: meetings 


## End-point: Update a Meeting
### Method: PATCH
>```
>/trips/:tripID/meetings/:meetingID
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"hotelID": "<integer>",
	"meetingRoomNr": "<string>",
	"date": {
		"year": "<integer>",
		"month": "<integer>",
		"day": "<integer>"
	},
	"startTime": {
		"hour": "<integer>",
		"minute": "<integer>"
	},
	"endTime": {
		"hour": "<integer>",
		"minute": "<integer>"
	}
}
```

### Response: 200
```json
null
```

### Response: 404
```json
{}
```

### Response: 400
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get a Meeting by ID
### Method: GET
>```
>/trips/:tripID/meetings/:meetingID
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Response: 200
```json
{
    "tripID": 1,
    "hotelID": 1,
    "meetingRoomNr": "k-022",
    "date": {
        "year": 2024,
        "month": 8,
        "day": 2
    },
    "startTime": {
        "hour": 8,
        "minute": 0
    },
    "endTime": {
        "hour": 11,
        "minute": 0
    },
    "id": 1
}
```

### Response: 404
```json
{}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Delete a Meeting
### Method: DELETE
>```
>/trips/:tripID/meetings/:meetingID
>```
### Response: 200
```json
{}
```

### Response: 404
```json
{}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Create a Meeting for a Trip
### Method: POST
>```
>/trips/:tripID/meetings
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"tripID": "<integer>",
	"hotelID": "<integer>",
	"meetingRoomNr": "<string>",
	"date": {
		"year": "<integer>",
		"month": "<integer>",
		"day": "<integer>"
	},
	"startTime": {
		"hour": "<integer>",
		"minute": "<integer>"
	},
	"endTime": {
		"hour": "<integer>",
		"minute": "<integer>"
	}
}
```

### Response: 201
```json
{
    "tripID": 1,
    "hotelID": 1,
    "meetingRoomNr": "k-022",
    "date": {
        "year": 2024,
        "month": 8,
        "day": 2
    },
    "startTime": {
        "hour": 8,
        "minute": 0
    },
    "endTime": {
        "hour": 11,
        "minute": 45
    },
    "id": 1
}
```

### Response: 409
```json
null
```

### Response: 400
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get all Meetings of a Trip
### Method: GET
>```
>/trips/:tripID/meetings
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Response: 200
```json
[
    {
        "tripID": 1,
        "hotelID": 1,
        "meetingRoomNr": "k-022",
        "date": {
            "year": 2024,
            "month": 8,
            "day": 2
        },
        "startTime": {
            "hour": 8,
            "minute": 0
        },
        "endTime": {
            "hour": 11,
            "minute": 45
        },
        "id": 1
    }
]
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
## 📁 Folder: participants 

### 📁 Folder: planeTickets 


## End-point: Update a Plane Ticket for a Trips Participant
### Method: PATCH
>```
>/trips/:tripID/participants/:participantID/planeTickets/:planeTicketID
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"departureDateTime": {
		"year": "<integer>",
		"month": "<integer>",
		"day": "<integer>",
		"hour": "<integer>",
		"minute": "<integer>"
	},
	"arrivalDateTime": {
		"year": "<integer>",
		"month": "<integer>",
		"day": "<integer>",
		"hour": "<integer>",
		"minute": "<integer>"
	},
	"class": "<string>",
	"price": "<number>"
}
```

### Response: 200
```json
{
    "tripID": 1,
    "participantID": 1,
    "flightID": 1,
    "departureDateTime": {
        "year": 2024,
        "month": 8,
        "day": 1,
        "hour": 8,
        "minute": 45
    },
    "arrivalDateTime": {
        "year": 2024,
        "month": 8,
        "day": 1,
        "hour": 12,
        "minute": 30
    },
    "class": "firstClass",
    "price": 850,
    "id": 1
}
```

### Response: 404
```json
null
```

### Response: 400
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get Plane Ticket
### Method: GET
>```
>/trips/:tripID/participants/:participantID/planeTickets/:planeTicketID
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Response: 200
```json
{
	"flightID": "<integer>",
	"departureDateTime": {
		"year": "<integer>",
		"month": "<integer>",
		"day": "<integer>",
		"hour": "<integer>",
		"minute": "<integer>"
	},
	"arrivalDateTime": {
		"year": "<integer>",
		"month": "<integer>",
		"day": "<integer>",
		"hour": "<integer>",
		"minute": "<integer>"
	},
	"class": "first",
	"price": "<number>",
	"img": "<string>",
	"id": "<integer>"
}
```

### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Create a Plane Ticket entry for a Trips Participant
### Method: POST
>```
>/trips/:tripID/participants/:participantID/planeTickets
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"tripID": "<integer>",
	"participantID": "<integer>",
	"flightID": "<integer>",
	"departureDateTime": {
		"year": "<integer>",
		"month": "<integer>",
		"day": "<integer>",
		"hour": "<integer>",
		"minute": "<integer>"
	},
	"arrivalDateTime": {
		"year": "<integer>",
		"month": "<integer>",
		"day": "<integer>",
		"hour": "<integer>",
		"minute": "<integer>"
	},
	"class": "<string>",
	"price": "<number>"
}
```

### Response: 201
```json
{
    "tripID": 1,
    "participantID": 1,
    "flightID": 1,
    "departureDateTime": {
        "year": 2024,
        "month": 8,
        "day": 1,
        "hour": 8,
        "minute": 45
    },
    "arrivalDateTime": {
        "year": 2024,
        "month": 8,
        "day": 1,
        "hour": 12,
        "minute": 30
    },
    "class": "business",
    "price": 449.95,
    "id": 1
}
```

### Response: 400
```json
null
```

### Response: 400
```json
null
```

### Response: 409
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get all Plane Tickets for a Trips Participant
### Method: GET
>```
>/trips/:tripID/participants/:participantID/planeTickets
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Response: 200
```json
[
	{
		"flightID": "<integer>",
		"departureDateTime": {
			"year": "<integer>",
			"month": "<integer>",
			"day": "<integer>",
			"hour": "<integer>",
			"minute": "<integer>"
		},
		"arrivalDateTime": {
			"year": "<integer>",
			"month": "<integer>",
			"day": "<integer>",
			"hour": "<integer>",
			"minute": "<integer>"
		},
		"class": "economy",
		"price": "<number>",
		"img": "<string>",
		"id": "<integer>"
	},
	{
		"flightID": "<integer>",
		"departureDateTime": {
			"year": "<integer>",
			"month": "<integer>",
			"day": "<integer>",
			"hour": "<integer>",
			"minute": "<integer>"
		},
		"arrivalDateTime": {
			"year": "<integer>",
			"month": "<integer>",
			"day": "<integer>",
			"hour": "<integer>",
			"minute": "<integer>"
		},
		"class": "premiumEconomy",
		"price": "<number>",
		"img": "<string>",
		"id": "<integer>"
	}
]
```

### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
### 📁 Folder: hotelBooking 


## End-point: Add a Hotel Booking for a Trips Participant
### Method: PUT
>```
>/trips/:tripID/participants/:participantID/hotelBooking
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"tripID": "<integer>",
	"participantID": "<integer>",
	"hotelID": "<integer>",
	"roomNr": "<string>",
	"checkinDateTime": {
		"year": "<integer>",
		"month": "<integer>",
		"day": "<integer>",
		"hour": "<integer>",
		"minute": "<integer>"
	},
	"checkoutDateTime": {
		"year": "<integer>",
		"month": "<integer>",
		"day": "<integer>",
		"hour": "<integer>",
		"minute": "<integer>"
	}
}
```

### Response: 200
```json
null
```

### Response: 400
```json
null
```

### Response: 400
```json
null
```

### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get a Hotel Booking for a Trips Participant
### Method: GET
>```
>/trips/:tripID/participants/:participantID/hotelBooking
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Response: 200
```json
null
```

### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Update a Participant of a Trip
### Method: PATCH
>```
>/trips/:tripID/participants/:participantID
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"firstname": "<string>",
	"lastname": "<string>",
	"address": "<string>",
	"city": "<string>",
	"email": "<string>"
}
```

### Response: 200
```json
null
```

### Response: 400
```json
null
```

### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get a Participant of a Trip
### Method: GET
>```
>/trips/:tripID/participants/:participantID
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Response: 200
```json
{
	"firstname": "<string>",
	"lastname": "<string>",
	"address": "<string>",
	"city": "<string>",
	"email": "<string>",
	"id": "<integer>"
}
```

### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Remove a Participant from a Trip
### Method: DELETE
>```
>/trips/:tripID/participants/:participantID
>```
### Response: 200
```json
null
```

### Response: 404
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Create a Participant for a Trip
### Method: POST
>```
>/trips/:tripID/participants
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"tripID": "<integer>",
	"firstname": "<string>",
	"lastname": "<string>",
	"address": "<string>",
	"city": "<string>",
	"email": "<string>"
}
```

### Response: 201
```json
{
    "tripID": 1,
    "firstname": "Joe",
    "lastname": "Biden",
    "address": "Obamnastreet 22",
    "city": "Washington D.C.",
    "email": "j.biden@potus.us.gov",
    "id": 1
}
```

### Response: 409
```json
{
    "tripID": 1,
    "firstname": "Joe",
    "lastname": "Biden",
    "address": "Obamnastreet 22",
    "city": "Washington D.C.",
    "email": "j.biden@potus.us.gov",
    "id": 1
}
```

### Response: 400
```json
null
```

### Response: 400
```json
null
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Get all Participants of a Trip
### Method: GET
>```
>/trips/:tripID/participants
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Response: 200
```json
[
    {
        "tripID": 1,
        "firstname": "Joe",
        "lastname": "Biden",
        "address": "Obamnastreet 22",
        "city": "Washington D.C.",
        "email": "j.biden@potus.us.gov",
        "id": 1
    }
]
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: get Trip
### Method: GET
>```
>/trips/:tripID
>```
### Headers

|Content-Type|Value|
|---|---|
|Accept|application/json|


### Response: 200
```json
{
    "startDate": {
        "year": 2024,
        "month": 8,
        "day": 1
    },
    "endDate": {
        "year": 2024,
        "month": 8,
        "day": 12
    },
    "id": 1
}
```

### Response: 404
```json
{}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃

## End-point: Create a Trip entry
### Method: POST
>```
>/trips
>```
### Headers

|Content-Type|Value|
|---|---|
|Content-Type|application/json|


### Body (**raw**)

```json
{
	"startDate": {
		"year": "<integer>",
		"month": "<integer>",
		"day": "<integer>"
	},
	"endDate": {
		"year": "<integer>",
		"month": "<integer>",
		"day": "<integer>"
	}
}
```

### Response: 201
```json
{
    "startDate": {
        "year": 2024,
        "month": 8,
        "day": 1
    },
    "endDate": {
        "year": 2024,
        "month": 8,
        "day": 12
    },
    "id": 1
}
```

### Response: 201
```json
{
    "startDate": {
        "year": 2024,
        "month": 8,
        "day": 1
    },
    "endDate": {
        "year": 2024,
        "month": 8,
        "day": 12
    },
    "id": 1
}
```

### Response: 201
```json
{
    "startDate": {
        "year": 2024,
        "month": 8,
        "day": 1
    },
    "endDate": {
        "year": 2024,
        "month": 8,
        "day": 12
    },
    "id": 1
}
```

### Response: 201
```json
{
    "startDate": {
        "year": 2024,
        "month": 8,
        "day": 1
    },
    "endDate": {
        "year": 2024,
        "month": 8,
        "day": 12
    },
    "id": 1
}
```


⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃ ⁃
