## Base URL
``` javascript
http://localhost
```
Web service (backend) menggunakan server yang sama dengan front end sehingga untuk mengakses server backend dapat dilakukan secara langsung melalui url `http://localhost`. Jika suatu saat server backend dipisahkan dengan frontend maka **Base URL** akan berubah. Oleh karena itu disarankan **Base URL** disimpan pada global variable atau variabel environment.

## Register New Account
``` javascript
POST <BASE_URL>/register
```

``` javascript
Content-Type: application/json

{
  "username": string,
  "email": string,
  "password": string
}
```

## Login
``` javascript
POST <BASE_URL>/login
```

``` javascript
Content-Type: application/json

{
  "email": string,
  "password": string"
}
```

## Request New Access Token
``` javascript
POST <BASE_URL>/refresh-token
```

## Get User Profile
``` javascript
GET <BASE_URL>/profile
```

``` javascript
Authorization: Bearer <access-token>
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
