This wiki page stores plan & recommendation APIs.

This API was made by [machine learning](https://github.com/C241-PR543-team/machine-learning/tree/master/Model/Recommender) team using python and Flask API framework. **The base URL used for this API is different**, please ask the cloud computing team for more information.
### 1. Generate Plan
- Endpoint: `/plan`
- HTTP Method: `POST`
- Authentication: Not Required

Query Parameters:
- **city** (string): Name of the city with each word capitalized. (e.g., `Jakarta`, `New York`)
- **categories**:
    - `alam` (float): Rating for nature-related places, ranging from 0 to 5.
    - `belanja` (float): Rating for shopping-related places, ranging from 0 to 5.
    - `budaya` (float): Rating for culture-related places, ranging from 0 to 5.
    - `keluarga` (float): Rating for family-related places, ranging from 0 to 5.
    - `relaksasi` (float): Rating for relaxation-related places, ranging from 0 to 5.
    - `sejarah` (float): Rating for historical places, ranging from 0 to 5.
- **days** (integer): Number of days for which the recommendations are needed.

Example Request:
```
GET /plan?city=Jakarta&categories=alam:1,belanja:1,budaya:3,keluarga:4,relaksasi:5,sejarah:3&days=5 HTTP/1.1
```

Example Response:
```json
Status Code: 200
[
    {
        "day": 1,
        "places": [
            {
                "name": "Museum of Example",
                "latitude": 40.7128,
                "longitude": -74.0060
            },
            {
                "name": "Example Park",
                "latitude": 40.7306,
                "longitude": -73.9352
            }
        ]
    },
    {
        "day": 2,
        "places": [
            {
                "name": "Another Example Place",
                "latitude": 40.7580,
                "longitude": -73.9855
            }
        ]
    },
    {
        "day": 3,
        "places": [
            {
                "name": "Yet Another Example Place",
                "latitude": 40.7480,
                "longitude": -73.9870
            }
        ]
    }
]
```

### 2. Get Places Recommendation
- Endpoint: `/recommend`
- HTTP Method: `GET`
- Authentication: Not Required

Query Parameters:
- **city** (string): Name of the city with each word capitalized. (e.g., `Jakarta`, `New York`)
- **categories**:
    - `alam` (float): Rating for nature-related places, ranging from 0 to 5.
    - `belanja` (float): Rating for shopping-related places, ranging from 0 to 5.
    - `budaya` (float): Rating for culture-related places, ranging from 0 to 5.
    - `keluarga` (float): Rating for family-related places, ranging from 0 to 5.
    - `relaksasi` (float): Rating for relaxation-related places, ranging from 0 to 5.
    - `sejarah` (float): Rating for historical places, ranging from 0 to 5.
- **days** (integer): Number of days for which the recommendations are needed.

Example Request:
```
GET /recommend?city=Jakarta&categories=alam:1,belanja:1,budaya:3,keluarga:4,relaksasi:5,sejarah:3&days=5 HTTP/1.1
```

Example Response:
```json
Status Code: 200
[
    {
        "Category": "Budaya, Keluarga",
        "City": "Jakarta",
        "Coordinate": {"lat": -6.1753924, "lng": 106.8271528},
        "Place_Name": "Monumen Nasional",
        "Price": 20000.0
    },
    {
        "Category": "Budaya",
        "City": "Jakarta",
        "Coordinate": {"lat": -6.204630300000001, "lng": 106.8365324},
        "Place_Name": "Museum Sasmita Loka Ahmad Yani",
        "Price": 2000.0
    },
    {
        "Category": "Hiburan, Keluarga",
        "City": "Jakarta",
        "Coordinate": {"lat": -6.303904200000001, "lng": 106.8936219},
        "Place_Name": "Taman Legenda Keong Emas",
        "Price": 30000.0
    },
    {
        "Category": "Budaya",
        "City": "Jakarta",
        "Coordinate": {"lat": -6.2030468, "lng": 106.8466623},
        "Place_Name": "Tugu Proklamasi",
        "Price": 0.0
    },
    {
        "Category": "Budaya",
        "City": "Jakarta",
        "Coordinate": {"lat": -6.187963400000002, "lng": 106.8096081},
        "Place_Name": "Museum Tekstil",
        "Price": 5000.0
    },
    {
        "Category": "Budaya",
        "City": "Jakarta",
        "Coordinate": {"lat": -6.183838799999999, "lng": 106.8430507},
        "Place_Name": "Museum Sumpah Pemuda",
        "Price": 2000.0
    },
    {
        "Category": "Hiburan, Keluarga",
        "City": "Jakarta",
        "Coordinate": {"lat": -6.245229400000001, "lng": 106.7946655},
        "Place_Name": "Taman Ayodya",
        "Price": 0.0
    },
    {
        "Category": "Hiburan, Relaksasi",
        "City": "Jakarta",
        "Coordinate": {"lat": -6.170555, "lng": 106.8324629},
        "Place_Name": "Taman Lapangan Banteng",
        "Price": 0.0
    },
    {
        "Category": "Hiburan, Alam, Keluarga",
        "City": "Jakarta",
        "Coordinate": {"lat": -6.1194215, "lng": 106.8502435},
        "Place_Name": "Pantai Ancol",
        "Price": 25000.0
    },
    {
        "Category": "Budaya",
        "City": "Jakarta",
        "Coordinate": {"lat": -6.144473700000001, "lng": 106.8126018},
        "Place_Name": "Klenteng Jin De Yuan",
        "Price": 0.0
    }
]
```