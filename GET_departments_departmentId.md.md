# API Endpoint

    GET  /departments/:departmentId
    
Returns a single department information.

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

    http://portal.boldbusiness.com/api/v1/departments/5da4f76b3c112c4620da6b59

### Response
``` json
{
    "_id": "5da4f76b3c112c4620da6b59",
    "name": "Human Resources",
    "date_created": "2019-10-14T22:32:11.280Z"
}
```
