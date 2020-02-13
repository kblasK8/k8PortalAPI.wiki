# API Endpoint

    GET /shift
    
Get all Shifts.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

None

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/shift

### Response
``` json
[
    {
        "day_offs": [
            5,
            6
        ],
        "_id": "5e454793fd98970fc686c0be",
        "name": "Mid",
        "start_time": "19:00",
        "end_time": "04:00",
        "created_date": "2020-02-13T12:56:51.454Z"
    },
    {
        "day_offs": [
            0,
            6
        ],
        "_id": "5e454bf031f9090fdac45533",
        "name": "GY",
        "start_time": "04:00",
        "end_time": "13:00",
        "created_date": "2020-02-13T13:15:28.172Z"
    }
]
```
