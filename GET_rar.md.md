# API Endpoint

    GET /rar
    
Show all resource assignment role.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

None

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/rar

### Response
``` json
[
    {
        "_id": "5dc4855f0df12763081abc15",
        "name": "Primary",
        "date_created": "2019-11-07T20:58:07.095Z"
    },
    {
        "_id": "5dc485620df12763081abc16",
        "name": "Secondary",
        "date_created": "2019-11-07T20:58:10.590Z"
    }
]
```
