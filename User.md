This wiki page stores user-related APIs.
### 1. User Details
- Endpoint: `/users/:user_id`
- HTTP Method: `GET`
- Authentication: Required

Example Responses:
```json
Status Code: 200
{
	"status": "success",
	"message": "Getting user successful.",
	"data": {
		"email": "user@example.com",
		"phone": "6281234567890",
		"name": "John Doe",
		"birthday": "1999-06-30"
	}	
}
```
```json
Status Code: 400
{
	"status": "fail",
	"message": "Error getting user."
}
```
```json
Status code: 500
{
	"status": "error",
	"message": "Internal server error."
}
```
### 2. User Trips History
- Endpoint: `/users/:user_id/history`
- HTTP Method: `GET`
- Authentication: Required
```
TBD
```
### 3. User Saved Plans
- Endpoint: `/userss/:user_id/plan`
- HTTP Method: `GET`
- Authentication: Required
```
TBD
```
### 4. User Interests
- Endpoint: `/users/:user_id/interest`
- HTTP Method: `GET`
- Authentication: Required
```
TBD
```
### 5. Updating User Details
- Endpoint: `/users/:user_id`
- HTTP Method: `PUT`
- Authentication: Required

Please use country code at the start of the phone number, e.g. `62895341517385` instead of `0895341517385`.

`email` and `phone` is unique, no more than one user can use the same credentials.

Example Request:
```json
{
	"email": "newuser@example.com",
	"phone": "62809887654321",
	"name": "John Dane",
	"birthday": "2000-07-29"
}	
```
Example Responses:
```json
Status Code: 200
{
	"status": "success",
	"message": "Update user successful.",
	"data": {
		"user_id": 4312,
		"email": "newuser@example.com"
	}	
}
```
```json
Status Code: 400
{
	"status": "fail",
	"message": "Update user failed."
}
```
```json
Status code: 500
{
	"status": "error",
	"message": "Internal server error."
}
```
### 6. Reset User Password
- Endpoint: `/users/:user_id/password`
- HTTP Method: `PUT`
- Authentication: Required
Example Request:
```json
{
	"passwordOld": "userpassword",
	"passwordNew": "newuserpassword",
}	
```
Example Responses:
```json
Status Code: 200
{
	"status": "success",
	"message": "Reset password successful.",
	"data": {
		"user_id": 4312,
		"email": "user@example.com"
	}	
}
```
```json
Status Code: 400
{
	"status": "fail",
	"message": "Invalid user_id or password."
}
```
```json
Status Code: 400
{
	"status": "fail",
	"message": "New password and old password matched."
}
```
```json
Status code: 500
{
	"status": "error",
	"message": "Internal server error."
}
```
### 7. Forget Password
- Endpoint: `/users/password`
- HTTP Method: `PUT`
- Authentication: Not required
```
TBD
```