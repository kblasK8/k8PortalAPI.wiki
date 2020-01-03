# API Endpoint

    GET /projects
    
Returns all project list.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

None

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/projects

### Response
``` json
[
    {
        "status": [
            "On-Going"
        ],
        "_id": "5da4f6c03c112c4620da6b4f",
        "name": "TEST 2",
        "department": "Quality Assurance",
        "description": "2",
        "client": "2",
        "owner": "2",
        "lead": "2",
        "mid_lead": "2",
        "gy_lead": "2",
        "start_date": "2001-01-31T16:00:00.000Z",
        "end_date": "2001-01-31T16:00:00.000Z",
        "created_date": "2019-10-14T22:29:20.900Z",
        "child_projects": []
    },
    {
        "status": [
            "Done"
        ],
        "_id": "5da4f7eb3c112c4620da6b5d",
        "name": "TEST 4",
        "department": "Graphics",
        "description": "4",
        "client": "4",
        "owner": "4",
        "lead": "4",
        "mid_lead": "4",
        "gy_lead": "4",
        "start_date": "2001-03-31T16:00:00.000Z",
        "end_date": "2001-03-31T16:00:00.000Z",
        "created_date": "2019-10-14T22:34:19.356Z",
        "child_projects": []
    },
    {
        "status": [
            "Closed"
        ],
        "_id": "5da4f8073c112c4620da6b5f",
        "name": "TEST 6",
        "department": "Infrastructure",
        "description": "6",
        "client": "6",
        "owner": "6",
        "lead": "6",
        "mid_lead": "6",
        "gy_lead": "6",
        "start_date": "2001-05-31T16:00:00.000Z",
        "end_date": "1965-12-31T16:00:00.000Z",
        "created_date": "2019-10-14T22:34:47.702Z",
        "child_projects": []
    },
    {
        "status": [
            "Pending"
        ],
        "_id": "5da4f8363c112c4620da6b61",
        "name": "TEST 8",
        "department": "Infrastructure",
        "description": "8",
        "client": "8",
        "owner": "8",
        "lead": "8",
        "mid_lead": "8",
        "gy_lead": "8",
        "start_date": "2001-07-31T16:00:00.000Z",
        "end_date": "1987-12-31T16:00:00.000Z",
        "created_date": "2019-10-14T22:35:34.263Z",
        "child_projects": []
    },
    {
        "status": [
            "Pending"
        ],
        "_id": "5daf6dbf1cb06c6810046ede",
        "name": "SAMPLE 1",
        "department": "Development",
        "description": "1",
        "client": "1",
        "owner": "1",
        "lead": "1",
        "mid_lead": "1",
        "gy_lead": "1",
        "start_date": "2000-12-31T16:00:00.000Z",
        "end_date": null,
        "created_date": "2019-10-22T20:59:43.062Z",
        "progress": 66,
        "project_category": {
            "_id": "5dc343dd0b95a05a7586b610",
            "name": "Websites/Systems",
            "date_created": "2019-11-06T22:06:21.647Z"
        },
        "child_projects": []
    },
    {
        "status": [
            "On-Going"
        ],
        "_id": "5daf6dd81cb06c6810046ee0",
        "name": "SAMPLE 3",
        "department": "Graphics",
        "description": "3",
        "client": "3",
        "owner": "3",
        "lead": "3",
        "mid_lead": "3",
        "gy_lead": "3",
        "start_date": "2001-02-28T16:00:00.000Z",
        "end_date": "2001-02-28T16:00:00.000Z",
        "created_date": "2019-10-22T21:00:08.278Z",
        "progress": 33,
        "child_projects": []
    },
    {
        "status": [
            "Closed"
        ],
        "_id": "5daf6ded1cb06c6810046ee2",
        "name": "SAMPLE 5",
        "department": "Video",
        "description": "5",
        "client": "5",
        "owner": "5",
        "lead": "5",
        "mid_lead": "5",
        "gy_lead": "5",
        "start_date": "2001-04-30T16:00:00.000Z",
        "end_date": "2001-04-30T16:00:00.000Z",
        "created_date": "2019-10-22T21:00:29.161Z",
        "child_projects": []
    },
    {
        "status": [
            "On-Going"
        ],
        "_id": "5daf6e091cb06c6810046ee4",
        "name": "SAMPLE 7",
        "department": "PPC",
        "description": "7",
        "client": "7",
        "owner": "7",
        "lead": "7",
        "mid_lead": "7",
        "gy_lead": "77",
        "start_date": "2001-06-30T16:00:00.000Z",
        "end_date": "2001-06-30T16:00:00.000Z",
        "created_date": "2019-10-22T21:00:57.390Z",
        "child_projects": []
    },
    {
        "status": [
            "Closed"
        ],
        "_id": "5daf6e2c1cb06c6810046ee6",
        "name": "SAMPLE 9",
        "department": "Writers",
        "description": "9",
        "client": "9",
        "owner": "9",
        "lead": "9",
        "mid_lead": "9",
        "gy_lead": "9",
        "start_date": "2001-08-31T16:00:00.000Z",
        "end_date": "2001-08-31T16:00:00.000Z",
        "created_date": "2019-10-22T21:01:32.434Z",
        "child_projects": []
    },
    {
        "status": [
            "Pending"
        ],
        "_id": "5dc9f266cd61513dcc320602",
        "name": "DEMO 1",
        "department": "Development",
        "description": "",
        "project_category": {
            "_id": "5dc343dd0b95a05a7586b610",
            "name": "Websites/Systems",
            "date_created": "2019-11-06T22:06:21.647Z"
        },
        "client": "",
        "owner": "",
        "lead": "",
        "mid_lead": "",
        "gy_lead": "",
        "start_date": null,
        "end_date": null,
        "created_date": "2019-11-11T23:44:38.153Z",
        "child_projects": []
    },
    {
        "status": [
            "Pending"
        ],
        "_id": "5da4f6b33c112c4620da6b4e",
        "name": "TEST 1",
        "department": "Development",
        "description": "1",
        "client": "1",
        "owner": "1",
        "lead": "1",
        "mid_lead": "1",
        "gy_lead": "1",
        "start_date": "2000-12-31T16:00:00.000Z",
        "end_date": "2000-12-31T16:00:00.000Z",
        "created_date": "2019-10-14T22:29:07.887Z",
        "child_projects": [
            {
                "project_type": [
                    "Enhancement"
                ],
                "date_added": "2019-11-25T18:37:19.704Z",
                "_id": "5ddc1f5f123539644f83da9e",
                "project_id": "5da4f6c03c112c4620da6b4f"
            },
            {
                "project_type": [
                    "Subproject"
                ],
                "date_added": "2019-11-25T18:37:19.704Z",
                "_id": "5ddc1f5f123539644f83da9d",
                "project_id": "5da4f7df3c112c4620da6b5c"
            }
        ]
    },
    {
        "status": [
            "Pending"
        ],
        "_id": "5da4f7df3c112c4620da6b5c",
        "name": "TEST 3",
        "department": "Quality Assurance",
        "description": "3",
        "client": "3",
        "owner": "3",
        "lead": "3",
        "mid_lead": "3",
        "gy_lead": "3",
        "start_date": "2001-02-28T16:00:00.000Z",
        "end_date": "2001-02-28T16:00:00.000Z",
        "created_date": "2019-10-14T22:34:07.228Z",
        "child_projects": []
    },
    {
        "status": [
            "Done"
        ],
        "_id": "5da4f7f93c112c4620da6b5e",
        "name": "TEST 5",
        "department": "Graphics",
        "description": "5",
        "client": "5",
        "owner": "5",
        "lead": "5",
        "mid_lead": "5",
        "gy_lead": "5",
        "start_date": "2001-04-30T16:00:00.000Z",
        "end_date": "2001-04-30T16:00:00.000Z",
        "created_date": "2019-10-14T22:34:33.370Z",
        "child_projects": []
    },
    {
        "status": [
            "Closed"
        ],
        "_id": "5da4f8203c112c4620da6b60",
        "name": "TEST 7",
        "department": "SEO",
        "description": "7",
        "client": "7",
        "owner": "7",
        "lead": "7",
        "mid_lead": "7",
        "gy_lead": "7",
        "start_date": "2001-06-30T16:00:00.000Z",
        "end_date": "2001-06-30T16:00:00.000Z",
        "created_date": "2019-10-14T22:35:12.951Z",
        "child_projects": []
    },
    {
        "status": [
            "Pending"
        ],
        "_id": "5dae2dc5d79ee1098c39bbf2",
        "name": "TEST 9",
        "department": "Development",
        "description": "9",
        "client": "9",
        "owner": "9",
        "lead": "9",
        "mid_lead": "9",
        "gy_lead": "9",
        "start_date": "2001-08-31T16:00:00.000Z",
        "end_date": "1998-12-31T16:00:00.000Z",
        "created_date": "2019-10-21T22:14:29.967Z",
        "child_projects": []
    },
    {
        "status": [
            "Pending"
        ],
        "_id": "5daf6dca1cb06c6810046edf",
        "name": "SAMPLE 2",
        "department": "Quality Assurance",
        "description": "2",
        "client": "2",
        "owner": "2",
        "lead": "2",
        "mid_lead": "2",
        "gy_lead": "2",
        "start_date": "2001-01-31T16:00:00.000Z",
        "end_date": "2001-01-31T16:00:00.000Z",
        "created_date": "2019-10-22T20:59:54.100Z",
        "progress": 66,
        "child_projects": []
    },
    {
        "status": [
            "Done"
        ],
        "_id": "5daf6de21cb06c6810046ee1",
        "name": "SAMPLE 4",
        "department": "Illustrator",
        "description": "4",
        "client": "4",
        "owner": "4",
        "lead": "4",
        "mid_lead": "4",
        "gy_lead": "4",
        "start_date": "2001-03-31T16:00:00.000Z",
        "end_date": "2001-03-31T16:00:00.000Z",
        "created_date": "2019-10-22T21:00:18.011Z",
        "child_projects": []
    },
    {
        "status": [
            "Pending"
        ],
        "_id": "5daf6dfb1cb06c6810046ee3",
        "name": "SAMPLE 6",
        "department": "SEO",
        "description": "6",
        "client": "6",
        "owner": "6",
        "lead": "6",
        "mid_lead": "6",
        "gy_lead": "6",
        "start_date": "2001-05-31T16:00:00.000Z",
        "end_date": "2001-05-31T16:00:00.000Z",
        "created_date": "2019-10-22T21:00:43.127Z",
        "child_projects": []
    },
    {
        "status": [
            "Done"
        ],
        "_id": "5daf6e1a1cb06c6810046ee5",
        "name": "SAMPLE 8",
        "department": "Social Media",
        "description": "8",
        "client": "8",
        "owner": "8",
        "lead": "8",
        "mid_lead": "8",
        "gy_lead": "8",
        "start_date": "2001-07-31T16:00:00.000Z",
        "end_date": "2001-07-31T16:00:00.000Z",
        "created_date": "2019-10-22T21:01:14.337Z",
        "child_projects": []
    },
    {
        "status": [
            "Pending"
        ],
        "_id": "5ddc3d45ee6916594c461058",
        "name": "DEMO 1",
        "department": "Graphics",
        "description": "",
        "project_category": {
            "_id": "5dc343dd0b95a05a7586b610",
            "name": "Websites/Systems",
            "date_created": "2019-11-06T22:06:21.647Z"
        },
        "client": "",
        "owner": "",
        "lead": "",
        "mid_lead": "",
        "gy_lead": "",
        "start_date": null,
        "end_date": null,
        "created_date": "2019-11-25T20:44:53.442Z",
        "child_projects": []
    }
]
```
