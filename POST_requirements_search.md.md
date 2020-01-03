# API Endpoint

    POST /requirements/search
    
Search a file.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters

Field | Data Type | Required | Description
--- | --- | --- | ---
projectID | string | Y | Project ID
keyword | string | Y | Word that part or name of a Folder or filename.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/requirements/search

### Request Body
``` json
{
    "projectID" : "5dc9f266cd61513dcc320602",
    "keyword" : "path"
}
```

### Response
``` json
{
    "path": "/",
    "folders": [
        {
            "folder": "path",
            "path": "",
            "size": "224 b",
            "created_date": "2020-01-03T20:22:38.623Z"
        },
        {
            "folder": "path2",
            "path": "path",
            "size": "96 b",
            "created_date": "2020-01-03T20:22:38.623Z"
        }
    ],
    "files": [
        {
            "file": "path.png",
            "path": "path/movedsampleFolder",
            "size": "57.81 kb",
            "created_date": "2019-12-18T14:58:18.303Z"
        }
    ]
}
```
