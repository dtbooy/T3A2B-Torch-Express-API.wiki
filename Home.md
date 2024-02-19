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
### Response Status
200, OK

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
## /users/:id - GET

Request Body format:
N/A
Response Body Format:

## /users/:id  - PUT

Request Body format:
N/A
Response Body Format:

## /users/:id – DELETE

### Request Body format:

N/A

### Response Body Format:

N/A

### Response code:
 
204 No Content


## /services/reservations - GET

Request Body format:
N/A
Response Body Format:

## /services/reservations - POST

Request Body format:
N/A
Response Body Format:

## /services/reservations/:id – GET

Request Body format:
N/A
Response Body Format:

## /services/reservations/:id – POST

Request Body format:
N/A
Response Body Format:

## /location - GET

Request Body format:
N/A
Response Body Format:

## /location - POST

Request Body format:
N/A
Response Body Format:

## /location:id - GET

Request Body format:
N/A
Response Body Format:

## /location:id - PUT

Request Body format:
N/A
Response Body Format:

## /location:id – DELETE

### Request Body format:

N/A

### Response Body Format:

N/A

### Response code:
 
204 No Content

