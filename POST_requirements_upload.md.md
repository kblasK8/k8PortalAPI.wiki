# API Endpoint

    POST /requirements/upload
    
Uploads a file.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | multipart/form-data

## Parameters

Field | Data Type | Required | Description
--- | --- | --- | ---
projectID | string | Y | Project ID
file | binary | Y | File to be uploaded. Single file upload only.
path | string | Y | Folder path that file to be uploaded.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/requirements/upload

### Request Body
``` json
{
    "projectID" : "5dc9f266cd61513dcc320602",
    "file" : \<Binary file\>,
    "path" : "/path/path2"
}
```

### Response
``` json
{
    "message": "File(s) uploaded."
}
```
