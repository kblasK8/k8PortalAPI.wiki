# API Endpoint

    POST /shift
    
Create a shift.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters

Field | Data Type | Required | Description
--- | --- | --- | ---
name | string | Y | Shift name
start_time | string | Y | Shift start time. Use Military time.
end_time | string | Y | Shift end time. Use Military time.
day_offs | array | Y | Day offs of employee. Use weekday index instead (Ex. 0 = Monday, 1 = Tuesday, etc.).

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/shift

### Request Body
``` json
{
    "name" : "GY",
    "start_time" : "04:00",
    "end_time" : "13:00",
    "day_offs" : [0, 6]
}
```

### Response
``` json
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
```
