# API Endpoint

    PUT /shift/:shiftId
    
Update a shift record.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Description
--- | ---
:shiftId | Shift ID

Field | Data Type | Required | Description
--- | --- | --- | ---
name | string | Y | Shift name
start_time | string | Y | Shift start time. Use Military time.
end_time | string | Y | Shift end time. Use Military time.
day_offs | array | Y | Day offs of employee. Use weekday index instead (Ex. 0 = Monday, 1 = Tuesday, etc.).

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/shift/5e45484e31f9090fdac45532

### Request Body
``` json
{
    "name": "GY 2"
}
```

### Response
``` json
{
    "day_offs": [
        0,
        6
    ],
    "_id": "5e45484e31f9090fdac45532",
    "name": "GY 2",
    "start_time": "04:00",
    "end_time": "13:00",
    "created_date": "2020-02-13T12:59:58.432Z",
    "updated_date": "2020-02-13T13:14:19.000Z"
}
```
