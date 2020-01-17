# API Endpoint

    DELETE /projects/boards/:projectId/:boardId
    
Delete project board.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | ---
:projectId | Project ID
:boardId | Board ID

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/projects/boards/5ddc3d45ee6916594c461058/5e21fdce9b043c2e8a03cedb

### Response
``` json
{
    "boards": []
}
```
