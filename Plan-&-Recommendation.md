This wiki page stores plan & recommendation APIs.

This API was made by [machine learning](https://github.com/C241-PR543-team/machine-learning/tree/master/Model/Recommender) team using python and Flask API framework. **The base URL used for this API is different**, please ask the cloud computing team for more information.

### 1. Recommendation
- Endpoint: `/recommendation`
- HTTP Method: `POST`
- Authentication: Not Required

Example Request:
```json
{
  "city": "Jakarta",
  "categories": {
    "alam": 1,
    "belanja": 1,
    "budaya": 3,
    "keluarga": 4,
    "relaksasi": 5,
    "sejarah": 3
  },
  "days": 2
}
```
Example Responses:
```json
Status Code: 200
[
    {
        "name": "Museum of Example",
        "category": "museum",
        "coordinate": "{\"lat\": 40.7128, \"lng\": -74.0060}"
    },
    {
        "name": "Example Park",
        "category": "park",
        "coordinate": "{\"lat\": 40.7306, \"lng\": -73.9352}"
    }
]

```
### 2. Plan
- Endpoint: `/plan`
- HTTP Method: `POST`
- Authentication: Not Required

Example Request:
```json
{
  "city": "Jakarta",
  "categories": {
    "alam": 1,
    "belanja": 1,
    "budaya": 3,
    "keluarga": 4,
    "relaksasi": 5,
    "sejarah": 3
  },
  "days": 2
}
```
Example Responses:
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