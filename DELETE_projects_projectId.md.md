# API Endpoint

    DELETE /projects/:projectId
    
Delete a project.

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
{
    "message": "Project successfully deleted."
}
```
