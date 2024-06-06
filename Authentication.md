This wiki page stores authenticataion-related APIs.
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
	"message": "Login successful.",
	"body": {
		"id": "4312",
		"name": "John Doe",
		"email": "user@example.com",
		"token": "R4nd0mlY.g3nEr4TeD.t0KeN"
	}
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

Please use country code at the start of the phone number, e.g. `62895341517385` instead of `0895341517385`.

`email` and `phone` is unique, no more than one user can use the same credentials.

Example Request:
```json
{
	"name": "John Doe",
	"phone": "6281234567890",
	"birthday": "2000-01-30",
	"email": "user@example.com",
	"password": "userpassword",
}
```
Example Responses:
```json
Status Code: 200
{
	"status": "success",
	"message": "Register successful.",
	"body": {
		"id": "4312",
		"email": "user@example.com",
		"token": "R4nd0mlY.g3nEr4TeD.t0KeN"
	}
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
- Endpoint: `/logout`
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
	"message": "Logout successful.",
	"body": {
		"id": "4312",
		"token": ""
	}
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
