# Overview
The service provided the authentication that allows users to rent the desired car.

## API URL
```
{HOST_NAME}/api/v1/{ENDPOINT}
```
## Common definition
### Request Headers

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
### GET /users/
Get all current users in the database.


### GET /users/{userId}
Get a specific user with the user id.

Request Headers
| Parameter | Description |
|-----------|-------------| 




