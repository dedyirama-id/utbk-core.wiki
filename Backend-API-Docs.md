## Base URL
``` javascript
http://localhost
```
Web service (backend) menggunakan server yang sama dengan front end sehingga untuk mengakses server backend dapat dilakukan secara langsung melalui url `http://localhost`. Jika suatu saat server backend dipisahkan dengan frontend maka **Base URL** akan berubah. Oleh karena itu disarankan **Base URL** disimpan pada global variable atau variabel environment.

## Register New Account
``` javascript
POST <BASE_URL>/api/register
```

``` javascript
Content-Type: application/json

{
  "username": string,
  "email": string,
  "password": string
}
```

### # Response 

``` javascript
{
    "success": true,
    "message": "User created successfully",
    "user": {
        "username": "test-user",
        "email": "test@test.com",
        "role": "user",
        "_id": "6687f454b9ba42a0ec26dd90",
        "createDate": "2024-07-05T13:25:40.800Z",
        "lastLoggedIn": "2024-07-05T13:25:40.801Z",
        "qmath": {
            "histories": [],
            "lastLoggedIn": "2024-07-05T13:25:40.804Z"
        },
        "__v": 0
    }
}
```

## Login
``` javascript
POST <BASE_URL>/api/login
```

``` javascript
Content-Type: application/json

{
  "email": string,
  "password": string"
}
```

### # Response 

``` javascript
{
    {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY2ODdmNDU0YjliYTQyYTBlYzI2ZGQ5MCIsInVzZXJuYW1lIjoidGVzdC11c2VyIiwiaWF0IjoxNzIwMTg2MDgxfQ.toWtdccxBP6L7AGfIYaiefzuXxEC6YlTwDnJpZjaPJs",
    "user": {
        "_id": "6687f454b9ba42a0ec26dd90",
        "username": "test-user",
        "email": "test@test.com",
        "role": "user",
        "createDate": "2024-07-05T13:25:40.800Z",
        "lastLoggedIn": "2024-07-05T13:25:40.801Z",
        "qmath": {
            "histories": [],
            "lastLoggedIn": "2024-07-05T13:25:40.804Z"
        },
        "__v": 0
    }
}
```


## Request New Access Token
``` javascript
POST <BASE_URL>/api/refresh-token
```

## Get User Profile
``` javascript
GET <BASE_URL>/api/profile
```

``` javascript
Authorization: Bearer <access-token>
```

### # Response 

``` javascript
{
    "_id": "6687f454b9ba42a0ec26dd90",
    "username": "test-user",
    "email": "test@test.com",
    "role": "user",
    "createDate": "2024-07-05T13:25:40.800Z",
    "lastLoggedIn": "2024-07-05T13:25:40.801Z",
    "qmath": {
        "histories": [],
        "lastLoggedIn": "2024-07-05T13:25:40.804Z"
    },
    "__v": 0
}
```

## Delete User Account
``` javascript
DELETE <BASE_URL>/account
```

``` javascript
Content-Type: application/json
Authorization: Bearer <access-token>

{
  "password": string
}
```

### # Response 

``` javascript
{
    "success": true,
    "message": "Goodbye! We will miss you"
}
```