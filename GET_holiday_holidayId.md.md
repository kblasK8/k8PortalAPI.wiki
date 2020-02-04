# API Endpoint

    GET /holiday/:holidayId
    
Returns a single holiday record.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

Field | Description
--- | ---
:holidayId | Holiday ID

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/holiday/5e3966c0fb7d8a8069fec944

### Response
``` json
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
```
