# API Endpoint

    POST /leaveRequest
    
Create a user leave request.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Data Type | Required | Description
--- | --- | --- | ---
start_date | string | Y | Leave start date
end_date | string | Y | Leave end date
leave_type_id | date |  Y | Leave type ID
remarks | string | Y | Reason or remarks
approver_id | string | Y | Account's Manager ID
requestor_id | string | Y | Account ID
status | string | N | Leave status ['Pending', 'Approved', 'Rejected']. Default is 'Pending'.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/leaveRequest

### Request Body
``` json
{
    "start_date" : "2020-12-22",
    "end_date" : "2020-12-25",
    "leave_type_id" : "5e41ab1b256dbd0667278706",
    "remarks" : "Family vacation",
    "approver_id" : "5da4f8653c112c4620da6b62",
    "requestor_id" : "5da4f8653c112c4620da6b62"
}
```

### Response
``` json
{
    "status": [
        "Pending"
    ],
    "_id": "5e4aa3f5bb214d19ab25556e",
    "start_date": "2020-12-22T00:00:00.000Z",
    "end_date": "2020-12-25T00:00:00.000Z",
    "leave_type_id": "5e41ab1b256dbd0667278706",
    "remarks": "Family vacation",
    "approver_id": "5da4f8653c112c4620da6b62",
    "requestor_id": "5da4f8653c112c4620da6b62",
    "total_count": 3,
    "created_date": "2020-02-17T14:32:21.708Z"
}
```
