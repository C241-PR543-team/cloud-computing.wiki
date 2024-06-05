## Users
This wiki page stores user-related APIs.
### 1. User Details
- Endpoint: `/user/:user_id`
- HTTP Method: `GET`
- Authentication: Required

Example Responses:
```json
Status Code: 200
{
	"status": "success",
	"message": "Login successful.",
	"data": {
		"email": "user@example.com",
		"phone": "userpassword",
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
- Endpoint: `/user/:user_id/history`
- HTTP Method: `GET`
- Authentication: Required
```
TBD
```
### 3. User Saved Plans
- Endpoint: `/user/:user_id/plan`
- HTTP Method: `GET`
- Authentication: Required
```
TBD
```
### 4. User Interests
- Endpoint: `/user/:user_id/interest`
- HTTP Method: `GET`
- Authentication: Required
```
TBD
```
### 5. Updating User Info
- Endpoint: `/user/:user_id`
- HTTP Method: `PUT`
- Authentication: Required
```
TBD
```
### 6. Reset Known User Password
- Endpoint: `/user/:user_id/password`
- HTTP Method: `PUT`
- Authentication: Required
```
TBD
```
### 7. Reset Unknown User Password
- Endpoint: `/user/password`
- HTTP Method: `POSt`
- Authentication: Not required
```
TBD
```