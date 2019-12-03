# API Endpoint

    DELETE /accounts/:id
    
Disable user account.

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
    "message": "Account successfully disabled."
}
```
