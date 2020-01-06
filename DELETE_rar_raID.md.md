# API Endpoint

    DELETE /rar/:rarId
    
Delete a resource assignment role.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | ---
:rarId | Resource Assignment Role ID

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/rar/5e13755ff4b68480699b685a

### Response
``` json
{
    "message": "Resource Assignment Role successfully deleted."
}
```
