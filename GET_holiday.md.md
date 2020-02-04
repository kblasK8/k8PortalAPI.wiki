# API Endpoint

    GET /holiday
    
Returns all holiday records.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

None

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/holiday

### Response
``` json
[
    {
        "type": [
            "Regular"
        ],
        "country": [
            "PH"
        ],
        "_id": "5e3820c2f10e8d120e51b06f",
        "name": "Independence day",
        "holiday_date": "2020-06-12",
        "year": "2020",
        "created_date": "2020-02-03T13:31:46.537Z"
    },
    {
        "type": [
            "Regular"
        ],
        "country": [
            "PH"
        ],
        "_id": "5e3966c0fb7d8a8069fec944",
        "name": "Christmas day",
        "holiday_date": "2020-12-25",
        "year": "2020",
        "created_date": "2020-02-04T12:42:40.103Z"
    }
]
```
