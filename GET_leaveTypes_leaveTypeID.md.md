# API Endpoint

    GET /leaveTypes/:leaveTypeID
    
Returns a leave type record.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

Field | Description
--- | ---
:leaveTypeID | Leave type ID

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/leaveTypes/5e41ab36256dbd0667278707

### Response
``` json
{
    "_id": "5e41ab36256dbd0667278707",
    "name": "Sick Leave",
    "created_date": "2020-02-10T19:12:54.593Z"
}
```
