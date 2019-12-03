# API Endpoint

    POST /departments
    
Create a department.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Data Type | Required | Description
--- | --- | --- | ---
name | string | Y | Department name

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/departments

### Request Body
``` json
{
    "name" : "Networking"
}
```

### Response
``` json
{
    "_id": "5de6dc76b6ecf782dba7d3f2",
    "name": "Networking",
    "date_created": "2019-12-03T22:06:46.736Z"
}
```
