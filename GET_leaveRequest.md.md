# API Endpoint

    GET /leaveRequest
    
Get all leave requests.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

None

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/leaveRequest

### Response
``` json
[
    {
        "status": [
            "Pending"
        ],
        "_id": "5e4aa3d8bb214d19ab25556d",
        "start_date": "2020-06-08T00:00:00.000Z",
        "end_date": "2020-06-13T00:00:00.000Z",
        "remarks": "Not feeling well.",
        "total_count": 4,
        "created_date": "2020-02-17T14:31:52.569Z",
        "requestor_fullname": "juander pedro",
        "approver_fullname": "juander pedro",
        "leave_type_name": "Vacation Leave"
    },
    {
        "status": [
            "Pending"
        ],
        "_id": "5e4aa3f5bb214d19ab25556e",
        "start_date": "2020-12-22T00:00:00.000Z",
        "end_date": "2020-12-25T00:00:00.000Z",
        "remarks": "Family vacation",
        "total_count": 3,
        "created_date": "2020-02-17T14:32:21.708Z",
        "requestor_fullname": "juander pedro",
        "approver_fullname": "juander pedro",
        "leave_type_name": "Vacation Leave"
    }
]
```
