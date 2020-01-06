# API Endpoint

    DELETE /ra/:raId
    
Delete a resource assignment.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

Field | Description
--- | ---
:raId | Resource Assignment ID

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/ra/5e135d9876427a58f0c2c8cf

### Response
``` json
{
    "message": "Resource assignment successfully deleted."
}
```
