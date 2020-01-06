# API Endpoint

    DELETE /tasks/:taskId
    
Delete a task.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Description
--- | ---
:taskId | Task ID

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/tasks/5daf6dd81cb06c6810046ee0

### Response
``` json
{
    "message": "Task successfully deleted."
}
```
