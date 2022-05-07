# Overview
The service provided the authentication that allows users to rent the desired car.

## API URL
```
{HOST_NAME}/api/v1/{ENDPOINT}
```
## Common definition
### Request Header

| Parameter      | Value              |
|----------------|--------------------|
| Authentication | Bearer ```token``` |
| Content-Type   | application/json   |

### Response Status Code

| Status Code      | Description |
|------------------|-------------|
| 200 OK           | Successful HTTP requests |
| 201 Created      | Successful when creating a new resource |
| 400 Bad Request  | Server cannot process the request due to Client error |
| 401 Unauthorized | Users do not have permission to access data |
| 404 Not Found    | The requested resource could not be found |
| 500 Internal Server Error | Error when an unexpected condition | 

# API

## User API

### GET /users
Get all current users in the database.

#### Success Response
Return status code ```200``` with the list of the current users.
```js
{
  [
    {
      "id": 1,
      "firstname": "Shayan",
      "lastname": "Barr",
      "age": 20,
      "phone": "0830609241"
    },
    {
      "id": 2,
      "firstname": "Jenson",
      "lastname": "Potter",
      "age": 12,
      "phone": "0975454876"
    },
    ...
  ]
}
```


### GET /users/{userId}
Get a specific user with the user id.

#### Request Header
| Parameter | Type | Description        |
|-----------|------|--------------------| 
| userId    | Integer | The ID of the user |

#### Success Response
Return status code ```200``` with the data of the specific user.

```js
{
  "id": 1,
  "firstname": "Shayan",
  "lastname": "Barr",
  "age": 20,
  "phone": "0830609241"
}
```

### POST /users
Create a new user in the database.

#### Request Body
| Parameter | Type | Description                     |
|-----------|------|---------------------------------|
| username  | String | unique username of the user     |
| password  | String | password of the user            |
| firstname | String | first name of the user          |
| lastname  | String | last name of the user           |
| age       | Integer | age of the user                 |
| phone     | String | telephone number of the user    |

#### Success Response
Return status code ```201``` with the data of the new user.

```js
{
  "id": 51,
  "firstname": "Thanathip",
  "lastname": "Suwannakhot",
  "age": 20,
  "phone": "0951683442"
}
```

### POST /login
Create an access token for the user.

#### Request Body
| Parameter | Type | Description                     |
|-----------|------|---------------------------------|
| username  | String | username of the registered user |
| password  | String | password of the user            | 

#### Success Response
Return status code ```200``` with the data of the specific user and access token.

```js
{
  "id": 51,
  "firstname": "Thanathip",
  "lastname": "Suwannakhot",
  "age": 20,
  "phone": "0951683442",
  "accessToken": "XeTnrABPwgJrl1qpICnchBpnfI0bYbKb2HzZb4xoZ93Mt35EfWP7fcUAJUcRUmxu8lOm77NigXOucK5MU3oZfRcK5XgvwOAu"
}
```

## Car API

### GET /cars
Get all current cars in the database.

#### Success Response
Return status code ```200``` with the list of the current cars.
```js
{
  [
    {
      "id": 2,
      "brand": "TOYOTA",
      "model": "CAMRY YEAR (06-12)",
      "price": 1400
    },
    {
      "id": 2,
      "brand": "TOYOTA",
      "model": "YARIS YEAR (13-16)",
      "price": 1800
    },
    ...
  ]
}
```

### GET /cars/user/{userId}
Get a specific car with the user id.

#### Request Header
| Parameter | Type | Description        |
|-----------|------|--------------------| 
| userId    | Integer | The ID of the user |

#### Success Response
Return status code ```200``` with the data of the specific car and user id.

```js
{
  "id": 2,
  "brand": "TOYOTA",
  "model": "CAMRY YEAR (06-12)",
  "price": 1400,
  "userId": 21
}
```

### GET /cars/sort
Get the list of the current cars sorted by price from cheapest to the most expensive.

#### Success Response
Return status code ```200``` with the list of the current sorted cars.
```js
{
  [
    {
      "id": 20,
      "brand": "HONDA",
      "model": "ACCORD YEAR (03-07)",
      "price": 1100
    },
    {
      "id": 21,
      "brand": "HONDA",
      "model": "CITY YEAR (08-14)",
      "price": 1300
    },
    ...
  ]
}
```

### GET /cars/brand/{brandName}
Get the list of cars with the specific brand of car.

#### Request Header
| Parameter | Type | Description        |
|-----------|------|--------------------| 
| brandName | String | The name of car brand |

#### Success Response
Return status code ```200``` with the list of the current cars with a specific brand.
```js
{
  [
    {
      "id": 9,
      "brand": "ISUZU",
      "model": "D-MAX (12-15) HI LANDER",
      "price": 1600
    },
    {
      "id": 10,
      "brand": "ISUZU",
      "model": "D-MAX 2021",
      "price": 2200
    },
    ...
  ]
}
```

## Rental API

### POST /rent
Rental the desired car with the userId.

#### Request Body
| Parameter | Type | Description                     |
|-----------|------|---------------------------------|
| userId | Integer | ID of the user |

#### Success Response
Return status code ```201``` with the data of the desired car and user id.

```js
{
  "id": 51,
  "brand": "MCLAREN",
  "model": "720s",
  "price": 88000,
  "userId": 51
}
```
