# API Endpoint

    PUT /leave-request/:leaveRequestId
    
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
type | string | Y | Leave type<br>['Vacation Leave', 'Sick Leave', 'Half Day (AM)', 'Half Day (PM)', 'Emergency Leave', 'Emergency Leave (AM)'']
start_date | date | Y | Leave start date
end_date | date |  Y | Leave end date
time_off | string | Y | Leave time off<br>['Unpaid', 'Paid']
remarks | string | Y | Leave description or remarks
approver | string | Y | User's leave approver name
approver_id | string | Y | User's leave approver ID
requestor | string | Y | User's requestor name
requestor_id | string | Y | User's unique ID
status | string | Y | Leave status name<br>['Pending', 'Approved', 'Declined', 'Voided']

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/leave-request/5dd486949381642f30b87b1f

### Request Body
``` json

```

### Response
``` json

```
