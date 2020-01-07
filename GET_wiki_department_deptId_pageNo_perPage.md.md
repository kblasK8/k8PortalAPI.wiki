# API Endpoint

    GET /wiki/department/:deptId/:pageNo/:perPage
    
Show wikis of a department with pagination.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | ---
:deptId | Department name.
:pageNo | Page number
:perPage | Maximum data per page

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/wiki/department/Development/1/3

### Response
``` json
{
    "data": [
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
        }
    ],
    "page": 1,
    "pages": 4
}
```
