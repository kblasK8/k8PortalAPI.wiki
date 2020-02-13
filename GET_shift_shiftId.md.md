# API Endpoint

    GET /shift/:shiftId

Returns a shift record.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

Field | Description
--- | ---
:shiftId | Shift ID

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/shift/5e45484e31f9090fdac45532

### Response
``` json
{
    "day_offs": [
        0,
        6
    ],
    "_id": "5e45484e31f9090fdac45532",
    "name": "GY",
    "start_time": "04:00",
    "end_time": "13:00",
    "created_date": "2020-02-13T12:59:58.432Z"
}
```
