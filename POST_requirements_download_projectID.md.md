# API Endpoint

    POST /requirements/download/:projectID
    
Download requirements file.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Description
--- | ---
:projectID | Project ID

Field | Data Type | Required | Description
--- | --- | --- | ---
path | string | Y | Download file path

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/requirements/download/5dc9f266cd61513dcc320602

### Request Body
``` json
{
    "path": "/path/test.png"
}
```

### Response
```
Image object render or doc file will be downloaded.
```
