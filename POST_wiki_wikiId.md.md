# API Endpoint

    POST /wiki/:wikiId
    
Update wiki or upload a file in wiki.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | multipart/form-data

## Parameters
Field | Description
--- | ---
:wikiId | Wiki ID

Field | Data Type | Required | Description
--- | --- | --- | ---
title | string | N | Title name
department | string | N | Department owner
author | string | N | Author or creator
contributors | string | N | Other content contributors. Object is<br /> { account_id : "value" }
type | string | N | Wiki type. Option values are ["parent", "child"].
content | string | N | Wiki contents
parentWiki | string | N | If child type, it's parent Wiki ID.
tags | string | N | Wiki tag labels
files | binary | N | Wiki image or document attachments. Can upload max of 5 files.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/wiki/

### Request Body
``` json
{
    "contributor": "5db73cc48b65046678cc5111",
    "content": "Test content. This is a paragraph. Additional content.",
    "files": \<Binary file\>
}
```

### Response
``` json
{
    "tags": [],
    "images": [
        {
            "fieldname": "files",
            "originalname": "sample_pdf.pdf",
            "encoding": "7bit",
            "mimetype": "application/pdf",
            "destination": "./uploads/",
            "filename": "180445c85a9c54b914a43d2c82fc8c86dedc4bd12dfa85270bebd8865ba3dbd1.pdf",
            "path": "uploads/180445c85a9c54b914a43d2c82fc8c86dedc4bd12dfa85270bebd8865ba3dbd1.pdf",
            "size": 3028
        }
    ],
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
    "content": "Test content. This is a paragraph. Additional content.",
    "type": "parent",
    "department": "Development",
    "contributors": [
        {
            "_id": "5e147f69138b0eb67626e7ef",
            "account_id": {
                "shift": [
                    "GY"
                ],
                "type": [
                    "User"
                ],
                "status": [
                    "Enabled"
                ],
                "_id": "5db73cc48b65046678cc5111",
                "first_name": "Ros",
                "last_name": "Ali",
                "job_role": "Graphics ",
                "department": "Graphics",
                "email": "ros",
                "created_date": "2019-10-28T19:08:52.298Z"
            },
            "updated_date": "2020-01-07T12:54:01.000Z"
        }
    ],
    "created_date": "2020-01-07T12:32:54.093Z",
    "updated_date": "2020-01-07T12:54:01.000Z"
}
```
