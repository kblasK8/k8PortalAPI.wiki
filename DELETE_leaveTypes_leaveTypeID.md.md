# API Endpoint

    DELETE /leaveTypes/:leaveTypeID
    
Delete a leave type record.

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
    "message": "Leave type successfully deleted."
}
```
