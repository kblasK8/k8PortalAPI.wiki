# API Endpoint

    GET /leaveRequest/:leaveRequestId
    
Returns all leave requests of a single user.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | ---
:leaveRequestId | Leave request unique ID.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/leaveRequest/5e4a916046442c189e60a01f

### Response
``` json
{
    "status": [
        "Pending"
    ],
    "_id": "5e4a916046442c189e60a01f",
    "start_date": "2020-06-08T00:00:00.000Z",
    "end_date": "2020-06-13T00:00:00.000Z",
    "remarks": "Tinatamad ako",
    "total_count": 4,
    "created_date": "2020-02-17T13:13:04.441Z",
    "requestor_fullname": "juander pedro",
    "approver_fullname": "juander pedro",
    "leave_type_name": "Vacation Leave"
}
```
