# API Endpoint

    GET /accounts/me
    
Returns account information based on token.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

None

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/accounts/me

### Response
``` json
{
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
    "created_date": "2019-10-14T22:36:21.119Z",
    "profilePhoto": "uploads/12cf34a9ff0863fd59eb2ede016fd201e198d315484c031abaa1ab6875afbef2.png"
}
```
