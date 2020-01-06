# API Endpoint

    GET /ra
    
Show all resource assignment.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

None

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/ra

### Response
``` json
[
    {
        "_id": "5dd86408f78bd1469099abbd",
        "project_id": "5dc9f266cd61513dcc320602",
        "resources": [
            {
                "_id": "5ddc3b1cee6916594c461057",
                "account_id": {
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
                    "password": "1",
                    "created_date": "2019-10-14T22:28:34.739Z",
                    "__v": 0,
                    "profilePhoto": "uploads\\5bd58a3d0b450782d670dbabf85066ba4d76b335bd800aa6565b3fe71ca07dc1.png"
                },
                "role": {
                    "_id": "5dc4855f0df12763081abc15",
                    "name": "Primary"
                }
            },
            {
                "_id": "5ddc3b1cee6916594c461056",
                "account_id": {
                    "shift": [
                        "MID"
                    ],
                    "type": [
                        "User"
                    ],
                    "status": [
                        "Enabled"
                    ],
                    "_id": "5db73b1c8b65046678cc510a",
                    "first_name": "JL",
                    "last_name": "Morilla",
                    "job_role": "qa",
                    "department": "Quality Assurance",
                    "email": "qa",
                    "password": "qa",
                    "created_date": "2019-10-28T19:01:48.575Z",
                    "__v": 0
                },
                "role": {
                    "_id": "5dc485620df12763081abc16",
                    "name": "Secondary"
                }
            },
            {
                "_id": "5ddc3b1cee6916594c461056",
                "account_id": {
                    "shift": [
                        "MID"
                    ],
                    "type": [
                        "User"
                    ],
                    "status": [
                        "Enabled"
                    ],
                    "_id": "5da4f8653c112c4620da6b62",
                    "first_name": "juander",
                    "last_name": "pedro",
                    "job_role": "Illustrator Artist",
                    "department": "Graphics",
                    "email": "test",
                    "password": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
                    "created_date": "2019-10-14T22:36:21.119Z",
                    "__v": 0,
                    "profilePhoto": "uploads/12cf34a9ff0863fd59eb2ede016fd201e198d315484c031abaa1ab6875afbef2.png"
                },
                "role": {
                    "_id": "5dc485620df12763081abc16",
                    "name": "Secondary"
                }
            }
        ],
        "date_created": "2019-11-22T22:41:12.581Z",
        "__v": 0
    }
]
```
