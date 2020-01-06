# API Endpoint

    POST /ra
    
Create a resource assignment.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters

Field | Data Type | Required | Description
--- | --- | --- | ---
project_id | string | Y | Project ID
resources | array | Y | Resources assigned to a project. Object is<br/> { account_id : "value", role : "value" }

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/ra

### Request Body
``` json
{
	"project_id" : "5da4f6b33c112c4620da6b4e",
	"resources" : [
		{ "account_id": "5da4f8653c112c4620da6b62", "role": "5dc4855f0df12763081abc15" },
		{ "account_id": "5da4f6923c112c4620da6b4d", "role": "5dc485620df12763081abc16" }
	]
}
```

### Response
``` json
{
    "_id": "5e135d9876427a58f0c2c8cf",
    "project_id": "5da4f6b33c112c4620da6b4e",
    "resources": [
        {
            "_id": "5e13645184ae085dacb03c79",
            "account_id": {
                "shift": [
                    "MID"
                ],
                "type": [
                    "User"
                ],
                "status": [
                    "Enabled"
                ],
                "_id": "5da4f8653c112c4620da6b62",
                "first_name": "juander",
                "last_name": "pedro",
                "job_role": "Illustrator Artist",
                "department": "Graphics",
                "email": "test",
                "password": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
                "created_date": "2019-10-14T22:36:21.119Z",
                "__v": 0,
                "profilePhoto": "uploads/12cf34a9ff0863fd59eb2ede016fd201e198d315484c031abaa1ab6875afbef2.png"
            },
            "role": {
                "_id": "5dc4855f0df12763081abc15",
                "name": "Primary"
            }
        },
        {
            "_id": "5e13645184ae085dacb03c78",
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
                "password": "1",
                "created_date": "2019-10-14T22:28:34.739Z",
                "__v": 0,
                "profilePhoto": "uploads\\5bd58a3d0b450782d670dbabf85066ba4d76b335bd800aa6565b3fe71ca07dc1.png"
            },
            "role": {
                "_id": "5dc485620df12763081abc16",
                "name": "Secondary"
            }
        }
    ],
    "date_created": "2020-01-06T16:46:09.298Z"
}
```
