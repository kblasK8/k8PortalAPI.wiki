# API Endpoint

    PUT /rar/:rarId
    
Update a resource assignment role record.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Description
--- | ---
:rarId | Resource Assignment Role ID

Field | Data Type | Required | Description
--- | --- | --- | ---
name | string | Y | Role name

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/rar/5e13755ff4b68480699b685a

### Request Body
``` json
{
    "name": "Quality Tester"
}
```

### Response
``` json
{
    "_id": "5e13755ff4b68480699b685a",
    "name": "Quality Tester",
    "date_created": "2020-01-06T17:58:55.992Z"
}
```
