# API Endpoint

    DELETE /idp/:idpId
    
Delete user's IDP record.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | ---
:idpId | IDP unique ID.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/idp/5da4f6923c112c4620da6b4d

### Response
``` json
{
    "message":"IDP successfully deleted."
}
```
