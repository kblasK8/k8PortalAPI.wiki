# API Endpoint

    GET /rar/:rarId
    
Show data of a specific resource assignment role.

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

    http://portal.boldbusiness.com/api/v1/rar/5dc4855f0df12763081abc15

### Response
``` json
{
    "_id": "5dc4855f0df12763081abc15",
    "name": "Primary",
    "date_created": "2019-11-07T20:58:07.095Z"
}
```
