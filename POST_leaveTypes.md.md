# API Endpoint

    POST /leaveTypes
    
Create a leave type.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters

Field | Data Type | Required | Description
--- | --- | --- | ---
name | string | Y | Role name

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/leaveTypes

### Request Body
``` json
{
    "name": "Sick Leave"
}
```

### Response
``` json
{
    "_id": "5e41adf0256dbd0667278708",
    "name": "Sick Leave",
    "created_date": "2020-02-10T19:24:32.613Z"
}
```
