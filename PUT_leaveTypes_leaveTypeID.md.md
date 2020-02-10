# API Endpoint

    PUT /leaveTypes/:leaveTypeID
    
Update a leave type record.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Description
--- | ---
:leaveTypeID | Leave type ID

Field | Data Type | Required | Description
--- | --- | --- | ---
name | string | Y | Role name

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/leaveTypes/5e41ab36256dbd0667278707

### Request Body
``` json
{
    "name": "Sickness leave"
}
```

### Response
``` json
{
    "_id": "5e41ab36256dbd0667278707",
    "name": "Sickness leave",
    "created_date": "2020-02-10T19:12:54.593Z"
}
```
