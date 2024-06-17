This wiki page stores user-related APIs.
### 1. Location Details
- Endpoint: `/locations/:location_id`
- HTTP Method: `GET`
- Authentication: Required

Example Responses:
```json
Status Code: 200
{
    "status": "success",
    "message": "Getting location successful.",
    "data": {
        "name": "Jakarta",
        "description": "Jakarta, secara resmi bernama Daerah Khusus Ibukota Jakarta (DKI Jakarta), adalah ibu kota Indonesia dan sekaligus daerah otonom setingkat provinsi. Sebelumnya dikenal sebagai Batavia.",
        "photo": "https://images.unsplash.com/photo-1590930754517-64d5fffa06ac?q=80&w=1887&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D"
    }
}
```
```json
Status Code: 400
{
	"status": "fail",
	"message": "Error getting location."
}
```
```json
Status code: 500
{
	"status": "error",
	"message": "Internal server error."
}
```