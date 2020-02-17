# API Endpoint

    DELETE /leaveRequest/:leaveRequestId
    
Delete user's leave request.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | ---
:leaveRequestId | Leave request unique ID.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/leaveRequest/5e4a916046442c189e60a01f

### Response
``` json
{
    "message":"Leave Request successfully deleted."
}
```
