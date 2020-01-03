# API Endpoint

    DELETE /requirements/upload
    
Delete a file.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters

Field | Data Type | Required | Description
--- | --- | --- | ---
projectID | string | Y | Project ID
path | string | Y | Path of a folder or file to be deleted.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/requirements/upload

### Request Body
``` json
{
    "projectID" : "5dc9f266cd61513dcc320602",
    "path": "/path/path2/sample_pdf.pdf"
}
```

### Response
``` json
{
    "message": "File deleted."
}
```
