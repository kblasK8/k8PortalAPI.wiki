# API Endpoint

    POST /wikiFilter
    
Search a wiki.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Data Type | Required | Description
--- | --- | --- | ---
title | string | N | Title name
department | string | N | Department owner
author | string | N | Author or creator
contributors | string | N | Wiki content contributor or updated by.
type | string | N | Wiki type. Option values are ["parent", "child"].
content | string | N | Wiki contents
parentWiki | string | N | If child type, it's parent Wiki ID.
tags | string | N | Wiki tag labels
files | binary | N | Wiki image or document attachments. Can upload max of 5 files.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/wikiFilter

### Request Body
``` json
{
	"department" : "Development",
	"type" : "parent"
}
```

### Response
``` json
[
    {
        "tags": [],
        "images": [],
        "_id": "5dcc3201811e4b2c94dc79fb",
        "contributors": [
            {
                "_id": "5dcc3207811e4b2c94dc79fc",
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
                "updated_date": "2019-11-13T16:40:39.000Z"
            }
        ],
        "created_date": "2019-11-13T16:40:33.357Z",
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
        "content": "<p>test 1</p>",
        "department": "Development",
        "parentWiki": "",
        "title": "test 1",
        "type": "parent",
        "updated_date": "2019-11-13T16:40:39.000Z"
    },
    {
        "tags": [],
        "images": [],
        "_id": "5dcc320e811e4b2c94dc7a01",
        "contributors": [
            {
                "_id": "5dcc3216811e4b2c94dc7a02",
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
                "updated_date": "2019-11-13T16:40:54.000Z"
            }
        ],
        "created_date": "2019-11-13T16:40:46.861Z",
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
        "content": "<p>test 4</p>",
        "department": "Development",
        "parentWiki": "",
        "title": "test 4",
        "type": "parent",
        "updated_date": "2019-11-13T16:40:54.000Z"
    },
    {
        "tags": [],
        "images": [],
        "_id": "5dcc321f811e4b2c94dc7a07",
        "contributors": [
            {
                "_id": "5dcc3227811e4b2c94dc7a08",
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
                "updated_date": "2019-11-13T16:41:11.000Z"
            }
        ],
        "created_date": "2019-11-13T16:41:03.062Z",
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
        "content": "<p>Test 6</p>",
        "department": "Development",
        "parentWiki": "",
        "title": "Test 6",
        "type": "parent",
        "updated_date": "2019-11-13T16:41:11.000Z"
    },
    {
        "tags": [],
        "images": [],
        "_id": "5dcc3239811e4b2c94dc7a0d",
        "contributors": [
            {
                "_id": "5dcc3243811e4b2c94dc7a0e",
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
                "updated_date": "2019-11-13T16:41:39.000Z"
            }
        ],
        "created_date": "2019-11-13T16:41:29.352Z",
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
        "content": "<p>Test 8</p>",
        "department": "Development",
        "parentWiki": "",
        "title": "Test 8",
        "type": "parent",
        "updated_date": "2019-11-13T16:41:39.000Z"
    },
    {
        "tags": [],
        "images": [],
        "_id": "5dcc3251811e4b2c94dc7a13",
        "contributors": [
            {
                "_id": "5dcc3256811e4b2c94dc7a14",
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
                "updated_date": "2019-11-13T16:41:58.000Z"
            }
        ],
        "created_date": "2019-11-13T16:41:53.452Z",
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
        "content": "<p>Test 10</p>",
        "department": "Development",
        "parentWiki": "",
        "title": "Test 10",
        "type": "parent",
        "updated_date": "2019-11-13T16:41:58.000Z"
    },
    {
        "tags": [],
        "images": [
            {
                "fieldname": "files",
                "originalname": "entree.html",
                "encoding": "7bit",
                "mimetype": "text/html",
                "destination": "./uploads/",
                "filename": "08fef00f5ffc64526a5a47002b32528f27b377d46986953458cb6a3392428a72.html",
                "path": "uploads\\08fef00f5ffc64526a5a47002b32528f27b377d46986953458cb6a3392428a72.html",
                "size": 3392
            },
            {
                "fieldname": "files",
                "originalname": "profile__user__account__male__avatar-512.png",
                "encoding": "7bit",
                "mimetype": "image/png",
                "destination": "./uploads/",
                "filename": "2fe205a088a45445177ca6ffb6d944020d173ee6d93e8d4382108a4eb1b240c6.png",
                "path": "uploads\\2fe205a088a45445177ca6ffb6d944020d173ee6d93e8d4382108a4eb1b240c6.png",
                "size": 28728
            }
        ],
        "_id": "5dcb3587e3525f40a461b425",
        "contributors": [
            {
                "_id": "5dcb359be3525f40a461b42a",
                "account_id": {
                    "shift": [
                        "MID"
                    ],
                    "type": [
                        "Admin"
                    ],
                    "status": [
                        "Enabled"
                    ],
                    "_id": "5dcaffe67297f64b6c731b9a",
                    "first_name": "sa",
                    "last_name": "sa",
                    "job_role": "sa",
                    "department": "Development",
                    "email": "sa",
                    "created_date": "2019-11-12T18:54:30.575Z",
                    "profilePhoto": "uploads\\cb812d3b97b822ef558297239257d4032427f53c9ad1b4c181758a47f6008a39.jpg"
                },
                "updated_date": "2019-11-12T22:43:39.000Z"
            },
            {
                "_id": "5dd73c05d3bcfc488cdb6a1d",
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
                "updated_date": "2019-11-22T01:38:13.000Z"
            }
        ],
        "created_date": "2019-11-12T22:43:19.972Z",
        "author": {
            "shift": [
                "MID"
            ],
            "type": [
                "Admin"
            ],
            "status": [
                "Enabled"
            ],
            "_id": "5dcaffe67297f64b6c731b9a",
            "first_name": "sa",
            "last_name": "sa",
            "job_role": "sa",
            "department": "Development",
            "email": "sa",
            "created_date": "2019-11-12T18:54:30.575Z",
            "profilePhoto": "uploads\\cb812d3b97b822ef558297239257d4032427f53c9ad1b4c181758a47f6008a39.jpg"
        },
        "content": "<p>test</p><p><br></p><p><a href=\"http://localhost:3000/api/uploads\\08fef00f5ffc64526a5a47002b32528f27b377d46986953458cb6a3392428a72.html\" target=\"_blank\">entree.html</a></p><p><br></p><p><img src=\"http://localhost:3000/api/uploads\\2fe205a088a45445177ca6ffb6d944020d173ee6d93e8d4382108a4eb1b240c6.png\"></p>",
        "department": "Development",
        "parentWiki": "",
        "title": "demo 2",
        "type": "parent",
        "updated_date": "2019-11-22T01:38:13.000Z"
    },
    {
        "tags": [],
        "images": [],
        "_id": "5dcc3208811e4b2c94dc79fe",
        "contributors": [
            {
                "_id": "5dcc320d811e4b2c94dc79ff",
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
                "updated_date": "2019-11-13T16:40:45.000Z"
            }
        ],
        "created_date": "2019-11-13T16:40:40.281Z",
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
        "content": "<p>test 3</p>",
        "department": "Development",
        "parentWiki": "",
        "title": "test 3",
        "type": "parent",
        "updated_date": "2019-11-13T16:40:45.000Z"
    },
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
