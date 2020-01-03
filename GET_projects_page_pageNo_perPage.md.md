# API Endpoint

    GET /projects/page/:pageNo/:perPage
    
Returns all project list with pagination.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

Field | Description
--- | ---
:pageNo | Page number
:perPage | Maximum data per page

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1//projects/page/1/5

### Response
``` json
{
    "data": [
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
        }
    ],
    "page": 1,
    "pages": 4
}
```
