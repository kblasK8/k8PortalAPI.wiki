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
    "end_date" : "2022-11-30 16:00:00.000Z"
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
    "created_date": "2020-01-03T16:44:29.591Z"
}
```
