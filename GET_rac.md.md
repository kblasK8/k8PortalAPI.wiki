# API Endpoint

    GET  /rac
    
Show all resource assignment category.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

None

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/rac

### Response
``` json
[
    {
        "_id": "5dc343dd0b95a05a7586b610",
        "name": "Websites/Systems",
        "date_created": "2019-11-06T22:06:21.647Z"
    },
    {
        "_id": "5dc362bdcbe4463d1cb01e6e",
        "name": "Innovation",
        "date_created": "2019-11-07T00:18:05.568Z"
    },
    {
        "_id": "5dc44862d5fac63bcc1fea53",
        "name": "TEST1",
        "date_created": "2019-11-07T16:37:54.183Z"
    }
]
```
