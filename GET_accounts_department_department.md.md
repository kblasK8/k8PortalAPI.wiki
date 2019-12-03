# API Endpoint

    DELETE /accounts/department/:department
    
Disable user account.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

Field | Description
--- | ---
:department | Department name. Can be multiple value separated by comma(,).

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/accounts/department/Development,Video,Graphics

### Response
``` json
[
    {
        "shift": [
            "GY"
        ],
        "type": [
            "Admin"
        ],
        "status": [
            "Enabled"
        ],
        "_id": "5da4f6923c112c4620da6b4d",
        "first_name": "Kenneth",
        "last_name": "Blas",
        "job_role": "Angular Developer",
        "department": "Development",
        "email": "1",
        "created_date": "2019-10-14T22:28:34.739Z",
        "profilePhoto": "uploads\\5bd58a3d0b450782d670dbabf85066ba4d76b335bd800aa6565b3fe71ca07dc1.png"
    },
    {
        "shift": [
            "GY"
        ],
        "type": [
            "User"
        ],
        "status": [
            "Enabled"
        ],
        "_id": "5db73cc48b65046678cc5111",
        "first_name": "Ros",
        "last_name": "Ali",
        "job_role": "Graphics ",
        "department": "Graphics",
        "email": "ros",
        "created_date": "2019-10-28T19:08:52.298Z"
    },
    {
        "shift": [
            "MID"
        ],
        "type": [
            "Admin"
        ],
        "status": [
            "Enabled"
        ],
        "_id": "5dcaffe67297f64b6c731b9a",
        "first_name": "sa",
        "last_name": "sa",
        "job_role": "sa",
        "department": "Development",
        "email": "sa",
        "created_date": "2019-11-12T18:54:30.575Z",
        "profilePhoto": "uploads\\cb812d3b97b822ef558297239257d4032427f53c9ad1b4c181758a47f6008a39.jpg"
    }
]
```
