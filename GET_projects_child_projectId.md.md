# API Endpoint

    GET /projects/child/:projectId
    
Returns all child projects of a specific project.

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

    http://portal.boldbusiness.com/api/v1/projects/child/5da4f6b33c112c4620da6b4e

### Response
``` json
{
    "_id": "5da4f6b33c112c4620da6b4e",
    "child_projects": [
        {
            "project_type": [
                "Enhancement"
            ],
            "date_added": "2019-11-25T18:37:19.704Z",
            "_id": "5ddc1f5f123539644f83da9e",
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
            "date_added": "2019-11-25T18:37:19.704Z",
            "_id": "5ddc1f5f123539644f83da9d",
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
