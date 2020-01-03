# API Endpoint

    POST /projects
    
Create a project.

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
client | string | N | Client name
owner | string | N | Owner name
lead | string | N | Project team lead
mid_lead | string | N | Project mid shift lead
gy_lead | string | N | Project graveyard shift lead
start_date | string | N | Project start date
end_date | string | N | Project end date

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/projects

### Request Body
``` json
{
    "name" : "Nuggets",
    "department" : "Development",
    "description" : "Learning Management System",
    "project_category" : "5dc343dd0b95a05a7586b610",
    "client" : "Joan Kadibhai",
    "owner" : "Joan Kadibhai",
    "start_date" : "2020-01-06 16:00:00.000Z",
    "end_date" : "2021-12-31 16:00:00.000Z"
}
```

### Response
``` json
{
    "status": [
        "Pending"
    ],
    "_id": "5e0f6f6d5610af2cfb60b42f",
    "name": "Nuggets",
    "department": "Development",
    "description": "Learning Management System",
    "project_category": {
        "_id": "5dc343dd0b95a05a7586b610",
        "name": "Websites/Systems",
        "date_created": "2019-11-06T22:06:21.647Z"
    },
    "client": "Joan Kadibhai",
    "owner": "Joan Kadibhai",
    "start_date": "2020-01-06T16:00:00.000Z",
    "end_date": "2021-12-31T16:00:00.000Z",
    "child_projects": [],
    "created_date": "2020-01-03T16:44:29.591Z"
}
```
