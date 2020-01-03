# API Endpoint

    GET /projects/:projectId
    
Return a single project information.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

Field | Description
--- | ---
:projectId | Project ID

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/projects/5e0f6f6d5610af2cfb60b42f

### Response
``` json
[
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
]
```
