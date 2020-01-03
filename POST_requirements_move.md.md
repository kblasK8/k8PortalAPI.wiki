# API Endpoint

    POST /requirements/move
    
Move files and folders.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters

Field | Data Type | Required | Description
--- | --- | --- | ---
projectID | string | Y | Project ID
oldPath | array | Y | From old file or folder path.
newPath | array | Y | To new file or folder path.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/requirements/move

### Request Body
``` json
{
    "projectID" : "5dc9f266cd61513dcc320602",
    "oldPath" : ["/test.png", "test2.png", "/path/path2/movedsampleFolder"],
    "newPath" : ["/path/test.png", "/path/test2.png", "/path/movedsampleFolder"]
}
```

### Response
``` json
{
    "message": "Moved successfully."
}
```
