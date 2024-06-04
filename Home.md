# Welcome to the cloud-computing wiki!
This is a wiki page of [Moove](https://github.com/C241-PR543-team)'s back-end RESTful API.
# Table of Contents
- [API Documentation](#api-documentation)
	- [Authentication](#authentication)
	- [Base URL](#base-url)
	- [Endpoints](#endpoints)
		- [1. Login](#login)
		- [2. Register](#register)
		- [3. Logout](#logout)
# API Documentation
The following is Moove API documentation. Below you'll find all the necessary information to integrate and use our API effectively.
## Authentication
To access the Moove API, you need to obtain an API key. Please ask the CC members for the API key.

Include your API key in the header of each API request, unless mentioned:
```
TBD
```
## Base URL

```
https://moove-c241-pr543.et.r.appspot.com/
```
## Endpoints
### 1. Login
- Endpoint: `/login`
- HTTP Method: `POST`
- Authentication: Not required

Example Request:
```json
{
	"email": "user@example.com",
	"password": "userpassword"
}
```
Example Responses:
```json
Status Code: 200
{
	"status": "success",
	"message": "Login successful."
}
```
```json
Status Code: 400
{
	"status": "fail",
	"message": "Invalid email or password."
}
```
```json
Status code: 500
{
	"status": "error",
	"message": "internal server error"
}
```
### 2. Register
- Endpoint: `/register`
- HTTP Method: `POST`
- Authentication: Not required
> Please use country code at the start of the phone number.
> i.e. `62895341517385` instead of `0895341517385`

Example Request:
```json
{
	"name": "John Doe",
	"phone": "6281234567890",
	"birthday": "2000-01-30",
	"email": "user@example.com",
	"password": "userpassword"
}
```
Example Responses:
```json
Status Code: 200
{
	"status": "success",
	"message": "Register successful."
}
```
```json
Status Code: 400
{
	"status": "fail",
	"message": "Register failed."
}
```
```json
Status code: 500
{
	"status": "error",
	"message": "internal server error."
}
```
### 3. Logout
- Endpoint: `/register`
- HTTP Method: `POST`
- Authentication: Required

Example Request:
```json
{
	"user_id": "4321",
	"session_token": "r4nd0mstr1ng"
}
```
Example Responses:
```json
Status Code: 200
{
	"status": "success",
	"message": "Logout successful."
}
```
```json
Status Code: 400
{
	"status": "fail",
	"message": "Logout failed."
}
```
```json
Status code: 500
{
	"status": "error",
	"message": "internal server error"
}
```