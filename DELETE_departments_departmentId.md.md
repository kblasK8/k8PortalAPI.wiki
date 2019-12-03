# API Endpoint

    DELETE /departments/:departmentId
    
Delete a department.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | --- | --- | ---
:departmentId | Department unique ID.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/departments/5de6dc76b6ecf782dba7d3f2

### Response
``` json
{
    "message": "Department successfully deleted."
}
```
