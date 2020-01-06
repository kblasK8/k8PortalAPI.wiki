# API Endpoint

    POST /rar
    
Create a resource assignment role.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters

Field | Data Type | Required | Description
--- | --- | --- | ---
name | string | Y | Role name

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/accounts/5da4f8653c112c4620da6b62

### Request Body
``` json
{
    "name": "Support"
}
```

### Response
``` json
{
    "_id": "5e13755ff4b68480699b685a",
    "name": "Support",
    "date_created": "2020-01-06T17:58:55.992Z"
}
```
