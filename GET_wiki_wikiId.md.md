# API Endpoint

    GET /wiki/:wikiId
    
Show specific wiki information.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | ---
:wikiId | Wiki ID

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/wiki/5e147a76ba5d7eb2f6b1c334

### Response
``` json
{
    "tags": [],
    "images": [],
    "_id": "5e147a76ba5d7eb2f6b1c334",
    "title": "Wiki test",
    "author": {
        "shift": [
            "GY"
        ],
        "type": [
            "Admin"
        ],
        "status": [
            "Enabled"
        ],
        "_id": "5da4f6923c112c4620da6b4d",
        "first_name": "Kenneth",
        "last_name": "Blas",
        "job_role": "Angular Developer",
        "department": "Development",
        "email": "1",
        "created_date": "2019-10-14T22:28:34.739Z",
        "profilePhoto": "uploads\\5bd58a3d0b450782d670dbabf85066ba4d76b335bd800aa6565b3fe71ca07dc1.png"
    },
    "content": "Test content. This is a paragraph.",
    "type": "parent",
    "department": "Development",
    "contributors": [],
    "created_date": "2020-01-07T12:32:54.093Z"
}
```
