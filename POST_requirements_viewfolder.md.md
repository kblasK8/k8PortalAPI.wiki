# API Endpoint

    POST /requirements/viewfolder
    
Show all files of a target folder.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters

Field | Data Type | Required | Description
--- | --- | --- | ---
projectID | string | Y | Project ID
folderPath | string | Y | Folder path. Starting with a forward slash means from root projecct folder.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/requirements/viewfolder

### Request Body
``` json
{
    "projectID" : "5dc9f266cd61513dcc320602",
    "folderPath" : "/path/path2"
}
```

### Response
``` json
{
    "path": "/path/path2",
    "folders": [
        {
            "folder": "movedsampleFolder",
            "size": "128 b",
            "created_date": "2019-12-18T14:58:18.303Z"
        }
    ],
    "files": [
        {
            "file": "test2.png",
            "size": "9.42 kb",
            "created_date": "2020-01-03T20:00:49.688Z"
        },
        {
            "file": "test.png",
            "size": "9.42 kb",
            "created_date": "2020-01-03T20:00:49.685Z"
        }
    ]
}
```
