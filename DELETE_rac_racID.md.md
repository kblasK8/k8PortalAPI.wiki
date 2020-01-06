# API Endpoint

    DELETE /rac/:racId
    
Delete a resource assignment category.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | ---
:racId | Resource Assignment Category ID

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/rac/5e136a9e463bdf66600c86f4

### Response
``` json
{
    "message": "Resource Assignment Category successfully deleted."
}
```
