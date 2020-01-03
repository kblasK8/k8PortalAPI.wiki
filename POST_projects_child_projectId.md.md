# API Endpoint

    POST /projects/child/:projectId
    
Create a child project of a specific project.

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
project_id | string | Y | Project ID
project_type | string | Y | Project type option values are ['Enhancement','Subproject'].

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/projects/child/5ddc3d45ee6916594c461058

### Request Body
``` json
{
    "child_projects": [
        {
            "project_id": "5da4f6c03c112c4620da6b4f",
            "project_type": "Enhancement"
        },
        {
            "project_id": "5da4f7df3c112c4620da6b5c",
            "project_type": "Subproject"
        }
    ]
}
```

### Response
``` json
{
    "_id": "5ddc3d45ee6916594c461058",
    "child_projects": [
        {
            "project_type": [
                "Enhancement"
            ],
            "date_added": "2020-01-03T19:08:45.726Z",
            "_id": "5e0f913d62f2f6316c1b2e04",
            "project_id": {
                "status": [
                    "On-Going"
                ],
                "_id": "5da4f6c03c112c4620da6b4f",
                "name": "TEST 2"
            }
        },
        {
            "project_type": [
                "Subproject"
            ],
            "date_added": "2020-01-03T19:08:45.726Z",
            "_id": "5e0f913d62f2f6316c1b2e03",
            "project_id": {
                "status": [
                    "Pending"
                ],
                "_id": "5da4f7df3c112c4620da6b5c",
                "name": "TEST 3"
            }
        }
    ]
}
```
