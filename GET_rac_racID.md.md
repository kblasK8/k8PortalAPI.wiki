# API Endpoint

    GET /rac/:racId
    
Show data of a specific resource assignment category.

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

    http://portal.boldbusiness.com/api/v1/rac/5dc362bdcbe4463d1cb01e6e

### Response
``` json
{
    "_id": "5dc362bdcbe4463d1cb01e6e",
    "name": "Innovation",
    "date_created": "2019-11-07T00:18:05.568Z"
}
```
