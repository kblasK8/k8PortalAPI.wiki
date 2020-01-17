# API Endpoint

    POST  /projects/boards/:projectId
    
Create project board.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Description
--- | ---
:projectId | Project ID

Field | Data Type | Required | Description
--- | --- | --- | ---
board_name | string | N | Board name
col_number | number | N | Middle name
col_names | array |  N | Column names. Number of names must match to the column number attribute.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/projects/boards/5ddc3d45ee6916594c461058

### Request Body
``` json
{
    "board_name": "test board",
    "col_number": 5,
    "col_names": [
        "backlog",
        "selected for development",
        "In progress",
        "QA",
        "Done"
    ]
}
```

### Response
``` json
{
    "boards": [
        {
            "col_names": [
                "backlog",
                "selected for development",
                "In progress",
                "QA",
                "Done"
            ],
            "date_added": "2020-01-17T18:19:02.735Z",
            "_id": "5e21fa962d3f202b150b6783",
            "board_name": "test board",
            "col_number": 5
        }
    ]
}
```
