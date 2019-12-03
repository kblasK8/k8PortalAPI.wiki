# API Endpoint

    GET /accounts/:id
    
Returns a single user information.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description 
--- | --- 
:id | User unique ID.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/accounts/5da4f8653c112c4620da6b62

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
        "job_role": "test",
        "department": "Video",
        "email": "testemail@k8appliedinnovation.ph",
        "created_date": "2019-10-14T22:36:21.119Z",
        "profilePhoto": "uploads/535e6198c53e6d6f758b41118e481ee898a184a27c7d740c0375431a4493d54d.jpg"
    }
```
