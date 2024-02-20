Welcome to the T3A2B-Torch-Express-API wiki!

# API Routes

## /services – GET
Request Body format:
N/A
Response Body Format:


## /services- POST
Request Body format:

```JSON
{
    "eventName" : string,
    "collectionTime" : Date,
    "estimatedTravelTime" : number,
    "capacity" : number,
    "pickupLocation" : location_id,
    "dropoffLocation" : location_id,
}
```

Response Body Format:


## /services/:id - GET

Request Body format:


N/A


Response Body Format:


## /services/:id - PUT

Request Body format:
N/A
Response Body Format:

## /services/:id – DELETE

### Request Body format:

N/A

### Response Body Format:

N/A

### Response code:
 
204 No Content

## /users - GET

### Request Body format:
N/A

### Response Body Format:
```JSON
[
  {
    "_id": "65d2e730ff45cf961cc9786b",
    "name": "Test Administrator",
    "email": "admin@example.com",
    "password": "admin1234",
    "DOB": "1995-04-11T14:00:00.000Z",
    "is_admin": true,
    "reservations": [
	"65d2e730ff45cf961cc9787e",
	"65d2e730ff45cf961cc9787f",
	"65d2e730ff45cf961cc97883"
    ],
    "__v": 0
  },
  ...
]
```
### Response code:
200, OK

### Validation / Authorisation
Not implemented

## /users - POST

### Request Body format:
```JSON
{
	"name": "Jeremy Coleson",
	"email": "smellycat@example.com",
	"password": "password",
	"DOB": "1990-04-11",
	"is_admin": false
}
```
Response Body Format:
```JSON
{
	"name": "Jeremy Coleson",
	"email": "smellycat@example.com",
	"password": "password",
	"DOB": "1990-04-11T00:00:00.000Z",
	"is_admin": false,
	"reservations": [],
	"_id": "65d344baf4c8c412cbe3c398",
	"__v": 0
}
```
### Response code:
201, Created

### Validation / Authorisation
Not implemented

## /users/:id - GET
### Request Body format:
N/A
### Response Body Format:
```JSON
{
	"_id": "65d2e730ff45cf961cc9786b",
	"name": "Test Administrator",
	"email": "admin@example.com",
	"password": "admin1234",
	"DOB": "1995-04-11T14:00:00.000Z",
	"is_admin": true,
	"reservations": [
		"65d2e730ff45cf961cc9787e",
		"65d2e730ff45cf961cc9787f",
		"65d2e730ff45cf961cc97883"
	],
	"__v": 0
}
```
### Response code:
200, OK

### Validation / Authorisation
Not implemented

## /users/:id  - PUT

Request Body format:
```JSON
{
	"name": "ChangedName", (Optional)
	"email": "somethingelse@example.com.au", (Optional)
	"is_admin": false (Optional)
	"password": "another password" (Optional)
	"DOB": "1990-04-11T00:00:00.000Z" (Optional)
}
```
Response Body Format:
```JSON
{
	"_id": "65d341c3ddaa46fb534d276e",
	"name": "ChangedName",
	"email": "somethingelse@example.com.au",
	"password": "another password",
	"DOB": "1990-04-11T00:00:00.000Z",
	"is_admin": false,
	"reservations": [],
	"__v": 0
}
```
### Response code:
200, OK

### Validation / Authorisation
Not implemented

## /users/:id – DELETE

### Request Body format:
N/A
### Response Body Format:
N/A
### Response code:
204 No Content
### Validation / Authorisation
Not implemented

## /reservations - GET

Request Body format:
N/A
Response Body Format:

## /reservations - POST

Request Body format:
N/A
Response Body Format:

## /reservations/:id – GET

Request Body format:
N/A
Response Body Format:

## /services/reservations/:id – POST

Request Body format:
N/A
Response Body Format:

## /locations - GET

Request Body format:
N/A
Response Body Format:

## /locations - POST

Request Body format:
```JSON
{
	"name": "Test Location",
	"address": "Test Location",
	"directions": "Test Location"
}
```
Response Body Format:
```JSON
{
	"name": "Test Location",
	"address": "Test Location",
	"directions": "Test Location",
	"_id": "65d449a7e4d46703b642dd1e",
	"__v": 0
}
```
## /locations/:id - GET

Request Body format:
N/A
Response Body Format:

## /locations/:id - PUT

Request Body format:
N/A
Response Body Format:

## /locations/:id – DELETE

### Request Body format:

N/A

### Response Body Format:

N/A

### Response code:
 
204 No Content

