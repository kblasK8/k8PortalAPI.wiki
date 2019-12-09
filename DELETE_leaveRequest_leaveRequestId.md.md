# API Endpoint

    DELETE /leave-request/:leaveRequestId
    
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

    http://portal.boldbusiness.com/api/v1/leave-request/5dd486949381642f30b87b1f

### Response
``` json
{
    "message":"Leave Request successfully deleted."
}
```
