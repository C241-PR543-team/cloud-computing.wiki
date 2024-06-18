This wiki page stores location (city) and place (destination) related APIs.
### 1. All Locations
- Endpoint: `/locations`
- HTTP Method: `GET`
- Authentication: Required

Example Responses:
```json
Status Code: 200
{
    "status": "success",
    "message": "Getting place successful.",
    "data": {
        
    }
}
```
```json
Status Code: 400
{
	"status": "fail",
	"message": "Error getting place."
}
```
```json
Status code: 500
{
	"status": "error",
	"message": "Internal server error."
}
```

### 2. Location Details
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

### 3. All Places on a Location
- Endpoint: `/locations/:location_id/places`
- HTTP Method: `GET`
- Authentication: Required

Example Responses:
```json
Status Code: 200
{
    "status": "success",
    "message": "Getting place successful.",
    "data": {
       
    }
}
```
```json
Status Code: 400
{
	"status": "fail",
	"message": "Error getting place."
}
```
```json
Status code: 500
{
	"status": "error",
	"message": "Internal server error."
}
```

### 4. Place Details
- Endpoint: `/places/:place_id`
- HTTP Method: `GET`
- Authentication: Required

Example Responses:
```json
Status Code: 200
{
    "status": "success",
    "message": "Getting place successful.",
    "data": {
        "name": "Monumen Nasional",
        "description": "Monumen Nasional atau yang populer disingkat dengan Monas atau Tugu Monas adalah monumen peringatan setinggi 132 meter (433 kaki) yang didirikan untuk mengenang perlawanan dan perjuangan rakyat Indonesia untuk merebut kemerdekaan dari pemerintahan kolonial Hindia Belanda. Pembangunan monumen ini dimulai pada tanggal 17 Agustus 1961 di bawah perintah presiden Soekarno dan dibuka untuk umum pada tanggal 12 Juli 1975. Tugu ini dimahkotai lidah api yang dilapisi lembaran emas yang melambangkan semangat perjuangan yang menyala-nyala. Monumen Nasional terletak tepat di tengah Lapangan Medan Merdeka, Jakarta Pusat.",
        "category": "Budaya",
        "location_id": 1,
        "location_name": "Jakarta",
        "maps": "https://www.google.com/maps/@-6.1753924,106.8271528,15z"
    }
}
```
```json
Status Code: 400
{
	"status": "fail",
	"message": "Error getting place."
}
```
```json
Status code: 500
{
	"status": "error",
	"message": "Internal server error."
}
```