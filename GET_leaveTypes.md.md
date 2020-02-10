# API Endpoint

    GET /leaveTypes
    
Get all leave types.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

None

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/leaveTypes

### Response
``` json
[
    {
        "_id": "5e41ab1b256dbd0667278706",
        "name": "Vacation Leave",
        "created_date": "2020-02-10T19:12:27.180Z"
    },
    {
        "_id": "5e41adf0256dbd0667278708",
        "name": "Sick Leave",
        "created_date": "2020-02-10T19:24:32.613Z"
    }
]
```
