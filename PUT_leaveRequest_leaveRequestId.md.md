# API Endpoint

    PUT /leaveRequest/:leaveRequestId
    
Update user's leave request.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Description
--- | ---
:leaveRequestId | Leave request unique ID.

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

    http://portal.boldbusiness.com/api/v1/leave-request/5dd486949381642f30b87b1f

### Request Body
``` json
{
    "remarks" : "Not feeling well. Upset stomach."
}
```

### Response
``` json
{
    "status": [
        "Pending"
    ],
    "_id": "5e4aa3d8bb214d19ab25556d",
    "start_date": "2020-06-08T00:00:00.000Z",
    "end_date": "2020-06-13T00:00:00.000Z",
    "remarks": "Not feeling well. Upset stomach.",
    "total_count": 4,
    "created_date": "2020-02-17T14:31:52.569Z",
    "requestor_fullname": "juander pedro",
    "approver_fullname": "juander pedro",
    "leave_type_name": "Vacation Leave"
}
```
