# API Endpoint

    POST /projectsFilter
    
Search a project.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Data Type | Required | Description
--- | --- | --- | ---
name | string | Y | Project name
status | string | N | Project status ['Pending', 'On-Going', 'Closed', 'Done']. Default is 'Pending'.
department | string |  Y | Project's department name owner.
description | string | N | Project description
project_category | string | N | Resource Assignment Category ID.
child_projects | array | N | Sub projects. The object in this array should be:<br> { "project_id" : "value", "project_type" : "value" } <br> The project_type option values are: ['Enhancement', 'Subproject'].
client | string | N | Client name
owner | string | N | Owner name
lead | string | N | Project team lead
mid_lead | string | N | Project mid shift lead
gy_lead | string | N | Project graveyard shift lead
start_date | string | N | Project start date
end_date | string | N | Project end date

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/projectsFilter

### Request Body
``` json
{
    "department": "Graphics"
}
```

### Response
``` json
{
    "data": [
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
        }
    ],
    "page": null,
    "pages": null
}
```
