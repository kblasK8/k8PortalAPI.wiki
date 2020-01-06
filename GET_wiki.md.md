# API Endpoint

    GET /wiki
    
Show all wikis.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

None

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/wiki

### Response
``` json
[
    {
        "tags": [],
        "images": [],
        "_id": "5dcc3217811e4b2c94dc7a04",
        "contributors": [
            {
                "_id": "5dcc321e811e4b2c94dc7a05",
                "account_id": {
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
                "updated_date": "2019-11-13T16:41:02.000Z"
            }
        ],
        "created_date": "2019-11-13T16:40:55.041Z",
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
        "content": "<p>test 5</p>",
        "department": "Development",
        "parentWiki": "",
        "title": "test 5",
        "type": "parent",
        "updated_date": "2019-11-13T16:41:02.000Z"
    },
    {
        "tags": [],
        "images": [],
        "_id": "5dcc3228811e4b2c94dc7a0a",
        "contributors": [
            {
                "_id": "5dcc3237811e4b2c94dc7a0b",
                "account_id": {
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
                "updated_date": "2019-11-13T16:41:27.000Z"
            }
        ],
        "created_date": "2019-11-13T16:41:12.615Z",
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
        "content": "<p>Test 7</p>",
        "department": "Development",
        "parentWiki": "",
        "title": "Test 7",
        "type": "parent",
        "updated_date": "2019-11-13T16:41:27.000Z"
    },
    {
        "tags": [],
        "images": [],
        "_id": "5dcc3248811e4b2c94dc7a10",
        "contributors": [
            {
                "_id": "5dcc3250811e4b2c94dc7a11",
                "account_id": {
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
                "updated_date": "2019-11-13T16:41:52.000Z"
            }
        ],
        "created_date": "2019-11-13T16:41:44.531Z",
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
        "content": "<p>Test 9</p>",
        "department": "Development",
        "parentWiki": "",
        "title": "Test 9",
        "type": "parent",
        "updated_date": "2019-11-13T16:41:52.000Z"
    },
    {
        "tags": [],
        "images": [],
        "_id": "5dcdd353a243d73cc86bd3ba",
        "contributors": [
            {
                "_id": "5dcdd35da243d73cc86bd3bb",
                "account_id": {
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
                "updated_date": "2019-11-14T22:21:17.000Z"
            }
        ],
        "created_date": "2019-11-14T22:21:07.581Z",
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
        "content": "<p>test 2</p>",
        "department": "Development",
        "parentWiki": "",
        "title": "test 2",
        "type": "parent",
        "updated_date": "2019-11-14T22:21:17.000Z"
    }
]
```
