# API Endpoint

    POST /requirements/folder
    
Create a folder.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters

Field | Data Type | Required | Description
--- | --- | --- | ---
projectID | string | Y | Project ID
path | string | Y | Folder path. Starting with a forward slash means from root project folder.
folderName | string | Y | Folder name

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/requirements/folder

### Request Body
``` json
{
    "projectID" : "5dc9f266cd61513dcc320602",
    "path": "/",
    "folderName": "sampleFolder"
}
```

### Response
``` json
{
    "message": "Directory created."
}
```
