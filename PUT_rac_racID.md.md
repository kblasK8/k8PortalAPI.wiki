# API Endpoint

    POST /rac/:racId
    
Update a resource assignment category record.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Description
--- | ---
:racId | Resource Assignment Category ID

Field | Data Type | Required | Description
--- | --- | --- | ---
name | string | Y | Category name

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/rac/5dc362bdcbe4463d1cb01e6e

### Request Body
``` json
{
    "name": "Innovation and Technology"
}
```

### Response
``` json
{
    "_id": "5dc362bdcbe4463d1cb01e6e",
    "name": "Innovation and Technology",
    "date_created": "2019-11-07T00:18:05.568Z"
}
```
