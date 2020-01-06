# API Endpoint

    GET /tasks
    
Show all tasks.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

None

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/tasks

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
        "project_id": "5daf6dbf1cb06c6810046ede",
        "__v": 0
    },
    {
        "priority": [
            "Low"
        ],
        "status": [
            "Pending"
        ],
        "quarter": [
            "2nd"
        ],
        "_id": "5db73b608b65046678cc510b",
        "name": "S2 TASK 1",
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
                "_id": "5db73b608b65046678cc510c",
                "id": "5db73b1c8b65046678cc510a"
            }
        ],
        "jira": "JIRAS2T1",
        "jira_url": "JIRA S1 TASK 1 URL",
        "remarks": "1",
        "year": "2019",
        "created_date": null,
        "project_id": "5daf6dca1cb06c6810046edf",
        "__v": 0
    },
    {
        "priority": [
            "High"
        ],
        "status": [
            "Done"
        ],
        "quarter": [
            "1st"
        ],
        "_id": "5db73c398b65046678cc510f",
        "name": "S2 TASK 3",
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
                "_id": "5db8aab5336a5340347295af",
                "id": "5db73b1c8b65046678cc510a"
            }
        ],
        "jira": "JIRAS2T3",
        "jira_url": "JIRA S1 TASK 3 URL",
        "remarks": "3",
        "year": "2019",
        "created_date": null,
        "project_id": "5daf6dca1cb06c6810046edf",
        "__v": 0
    },
    {
        "priority": [
            "Low"
        ],
        "status": [
            "Pending"
        ],
        "quarter": [
            "3rd"
        ],
        "_id": "5db73ce68b65046678cc5112",
        "name": "S3 TASK 1",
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
                "_id": "5db73ce68b65046678cc5113",
                "id": "5db73cc48b65046678cc5111"
            }
        ],
        "jira": "JIRAS3T1",
        "jira_url": "JIRA S3 TASK 1 URL",
        "remarks": "3",
        "year": "2019",
        "created_date": null,
        "project_id": "5daf6dd81cb06c6810046ee0",
        "__v": 0
    },
    {
        "priority": [
            "High"
        ],
        "status": [
            "Done"
        ],
        "quarter": [
            "3rd"
        ],
        "_id": "5db73d5d8b65046678cc5116",
        "name": "S3 TASK 3",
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
                "_id": "5db8ab06336a5340347295b0",
                "id": "5db73cc48b65046678cc5111"
            }
        ],
        "jira": "JIRAS3T3",
        "jira_url": "JIRA S3 TASK 3 URL",
        "remarks": "3",
        "year": "2019",
        "created_date": null,
        "project_id": "5daf6dd81cb06c6810046ee0",
        "__v": 0
    },
    {
        "priority": [
            "Low"
        ],
        "status": [
            "Pending"
        ],
        "quarter": [
            "1st"
        ],
        "_id": "5db737c48b65046678cc5100",
        "name": "S1 TASK 1",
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
                "_id": "5db8ad51336a5340347295b2",
                "id": "5da4f6923c112c4620da6b4d"
            }
        ],
        "jira": "JIRAS1T1",
        "jira_url": "JIRA S1 TASK 1 URL",
        "remarks": "1",
        "year": "2019",
        "created_date": null,
        "project_id": "5daf6dbf1cb06c6810046ede",
        "__v": 0
    },
    {
        "priority": [
            "High"
        ],
        "status": [
            "Done"
        ],
        "quarter": [
            "1st"
        ],
        "_id": "5db73aac8b65046678cc5108",
        "name": "S1 TASK 3",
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
                "_id": "5db73aac8b65046678cc5109",
                "id": "5da4f6923c112c4620da6b4d"
            }
        ],
        "jira": "JIRAS1T3",
        "jira_url": "JIRA S1 TASK 3 URL",
        "remarks": "3",
        "year": "2019",
        "created_date": null,
        "project_id": "5daf6dbf1cb06c6810046ede",
        "__v": 0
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
        "project_id": "5daf6dca1cb06c6810046edf",
        "__v": 0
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
        "project_id": "5daf6dd81cb06c6810046ee0",
        "__v": 0
    }
]
```
