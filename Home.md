Welcome to the T3A2B-Torch-Express-API wiki!

# API Routes

## /trips – GET
Request Body format:
N/A
Response Body Format:


## /trips - POST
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


## /trips/:id - GET

Request Body format:


N/A


Response Body Format:


## /trips/:id - PUT

Request Body format:
N/A
Response Body Format:

## /trips/:id – DELETE

### Request Body format:

N/A

### Response Body Format:

N/A

### Response code:
 
204 No Content

## /users - GET

Request Body format:
N/A
Response Body Format:

## /users - POST

Request Body format:
N/A
Response Body Format:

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


## /trips/reservations - GET

Request Body format:
N/A
Response Body Format:

## /trips/reservations - POST

Request Body format:
N/A
Response Body Format:

## /trips/reservations/:id – GET

Request Body format:
N/A
Response Body Format:

## /trips/reservations/:id – POST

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

