# API Endpoint

    POST /tasksFilter
    
Search a task.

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

    http://portal.boldbusiness.com/api/v1/tasksFilter

### Request Body
``` json
{
    "priority" : "Medium"
}
```

### Response
``` json
[
    {
        "priority": [
            "Medium"
        ],
        "status": [
            "Done"
        ],
        "quarter": [
            "1st"
        ],
        "_id": "5db738298b65046678cc5102",
        "name": "S1 TASK 2",
        "plan_start_date": "2000-12-31T16:00:00.000Z",
        "plan_end_date": "2000-12-31T16:00:00.000Z",
        "actual_start_date": "2000-12-31T16:00:00.000Z",
        "actual_end_date": "2000-12-31T16:00:00.000Z",
        "resource": [
            {
                "name": {
                    "first_name": "Kenneth",
                    "last_name": "Blas"
                },
                "_id": "5db8ab1e336a5340347295b1",
                "id": "5da4f6923c112c4620da6b4d"
            }
        ],
        "jira": "JIRAS1T2",
        "jira_url": "JIRA S1 TASK 2 URL",
        "remarks": "2",
        "year": "2019",
        "created_date": null,
        "project_id": "5daf6dbf1cb06c6810046ede"
    },
    {
        "priority": [
            "Medium"
        ],
        "status": [
            "Done"
        ],
        "quarter": [
            "1st"
        ],
        "_id": "5db73bef8b65046678cc510d",
        "name": "S2 TASK 2",
        "plan_start_date": "2001-01-31T16:00:00.000Z",
        "plan_end_date": "2001-01-31T16:00:00.000Z",
        "actual_start_date": "2001-01-31T16:00:00.000Z",
        "actual_end_date": "2001-01-31T16:00:00.000Z",
        "resource": [
            {
                "name": {
                    "first_name": "JL",
                    "last_name": "Morilla"
                },
                "_id": "5dc2f25f58ccb51b6c2c31ca",
                "id": "5db73b1c8b65046678cc510a"
            }
        ],
        "jira": "JIRAS2T2",
        "jira_url": "JIRA S1 TASK 2 URL",
        "remarks": "2",
        "year": "2019",
        "created_date": null,
        "project_id": "5daf6dca1cb06c6810046edf"
    },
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
        "_id": "5db73d3a8b65046678cc5114",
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
                "_id": "5db73d3a8b65046678cc5115",
                "id": "5db73cc48b65046678cc5111"
            }
        ],
        "jira": "JIRAS3T2",
        "jira_url": "JIRA S3 TASK 2 URL",
        "remarks": "3",
        "year": "2019",
        "created_date": null,
        "project_id": "5daf6dd81cb06c6810046ee0"
    }
]
```
