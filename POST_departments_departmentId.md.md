# API Endpoint

    PUT /departments/:departmentId
    
Update / Rename a department.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Description
--- | --- | --- | ---
:departmentId | Department unique ID.

Field | Data Type | Required | Description
--- | --- | --- | ---
name | string | Y | Department name

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/departments/5da4f76b3c112c4620da6b59

### Request Body
``` json
{
    "name" : "Human Capital Management"
}
```

### Response
``` json
{
    "_id": "5da4f76b3c112c4620da6b59",
    "name": "Human Capital Management",
    "date_created": "2019-10-14T22:32:11.280Z"
}
```
