# API Endpoint

    POST /rac
    
Create a resource assignment category.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters

Field | Data Type | Required | Description
--- | --- | --- | ---
name | string | Y | Category name

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/rac

### Request Body
``` json
{
    "name" : "Websites/Systems"
}
```

### Response
``` json
{
    "_id": "5e136a9e463bdf66600c86f4",
    "name": "Websites/Systems",
    "date_created": "2020-01-06T17:13:02.885Z"
}
```
