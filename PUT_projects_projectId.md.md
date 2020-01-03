# API Endpoint

    PUT /projects/:projectId
    
Update project information.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Description
--- | ---
:projectId | Project ID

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

    http://portal.boldbusiness.com/api/v1/projects/5e0f6f6d5610af2cfb60b42f

### Request Body
``` json
{
    "name" : "Bold Nuggets",
    "department" : "Development",
    "description" : "Learning Management System for companies",
    "project_category" : "5dc343dd0b95a05a7586b610",
    "client" : "Mike Strobo",
    "owner" : "Mike Strobo",
    "start_date" : "2020-02-01 16:00:00.000Z",
    "end_date" : "2022-11-30 16:00:00.000Z",
    "child_projects": [
        {
            "project_type": "Enhancement",
            "project_id": "5da4f6c03c112c4620da6b4f"
        },
        {
            "project_type": "Subproject",
            "project_id": "5da4f7df3c112c4620da6b5c"
        }
    ]
}
```

### Response
``` json
{
    "status": [
        "Pending"
    ],
    "_id": "5e0f6f6d5610af2cfb60b42f",
    "name": "Bold Nuggets",
    "department": "Development",
    "description": "Learning Management System for companies",
    "project_category": {
        "_id": "5dc343dd0b95a05a7586b610",
        "name": "Websites/Systems",
        "date_created": "2019-11-06T22:06:21.647Z"
    },
    "client": "Mike Strobo",
    "owner": "Mike Strobo",
    "start_date": "2020-02-01T16:00:00.000Z",
    "end_date": "2022-11-30T16:00:00.000Z",
    "child_projects": [
        {
            "project_type": [
                "Enhancement"
            ],
            "date_added": "2020-01-03T17:57:51.586Z",
            "_id": "5e0f809f62f2f6316c1b2e02",
            "project_id": "5da4f6c03c112c4620da6b4f"
        },
        {
            "project_type": [
                "Subproject"
            ],
            "date_added": "2020-01-03T17:57:51.586Z",
            "_id": "5e0f809f62f2f6316c1b2e01",
            "project_id": "5da4f7df3c112c4620da6b5c"
        }
    ],
    "created_date": "2020-01-03T16:44:29.591Z"
}
```
