# API Endpoint

    POST /tasks
    
Create a task.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters

Field | Data Type | Required | Description
--- | --- | --- | ---
project_id | string | Y | Project ID
name | string | Y | Task name
board_id | string | Y | Board ID
board_col_index | number | N | Board column index. Default value is 0.
priority | string | N | Task prioritization. Option values are ['Low', 'Medium', 'High'].
plan_start_date | string | N | Task plan start date
plan_end_date | string | N | Task plan end date
actual_start_date | string | N | Task actual start date
actual_end_date | string | N | Task actual end date
status | string | N | Task status. Option values are ['Pending', 'On-Going', 'Review', 'Done', 'QA', 'UAT', 'Closed'].
resource | array | N | Task resource assignment. Object should be<br /> { "name": { "first_name": "value", "last_name": "value" }, "id": "account_id_value" }
jira | string | N | Jira name
jira_url | string | N | Jira URL
remarks | string | N | Remarks or notes.
year | string | Y | Task scope year.
quarter | string | Y | Task quarter scope. Option values are ['1st', '2nd', '3rd', '4th'].

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/tasks

### Request Body
``` json
{
    "board_id": "5e21fa962d3f202b150b6783",
    "priority": "Medium",
    "status": "On-Going",
    "quarter": "3rd",
    "name": "S3 TASK 2",
    "plan_start_date": "2001-02-28T16:00:00.000Z",
    "plan_end_date": "2001-02-28T16:00:00.000Z",
    "actual_start_date": "2001-02-28T16:00:00.000Z",
    "actual_end_date": "2001-02-28T16:00:00.000Z",
    "resource": [
        {
            "name": {
                "first_name": "Ros",
                "last_name": "Ali"
            },
            "id": "5db73cc48b65046678cc5111"
        }
    ],
    "jira": "JIRAS3T2",
    "jira_url": "https://boldbusiness.atlassian.net/browse/SAMPLE-187",
    "remarks": "3",
    "year": "2019",
    "project_id": "5daf6dd81cb06c6810046ee0"
}
```

### Response
``` json
{
    "priority": [
        "Medium"
    ],
    "status": [
        "On-Going"
    ],
    "quarter": [
        "3rd"
    ],
    "_id": "5e1384558380aa8ecc98dd12",
    "name": "S3 TASK 2",
    "plan_start_date": "2001-02-28T16:00:00.000Z",
    "plan_end_date": "2001-02-28T16:00:00.000Z",
    "actual_start_date": "2001-02-28T16:00:00.000Z",
    "actual_end_date": "2001-02-28T16:00:00.000Z",
    "resource": [
        {
            "_id": "5e1384558380aa8ecc98dd13",
            "name": {
                "first_name": "Ros",
                "last_name": "Ali"
            },
            "id": "5db73cc48b65046678cc5111"
        }
    ],
    "jira": "JIRAS3T2",
    "jira_url": "https://boldbusiness.atlassian.net/browse/SAMPLE-187",
    "remarks": "3",
    "year": "2019",
    "board_id": "5e21fa962d3f202b150b6783",
    "board_col_index": 0,
    "project_id": "5daf6dd81cb06c6810046ee0",
    "created_date": "2020-01-06T19:02:45.223Z"
}
```
