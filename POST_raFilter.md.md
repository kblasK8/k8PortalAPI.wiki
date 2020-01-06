# API Endpoint

    POST /raFilter
    
Search a resource assignment.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters

Field | Description
--- | ---
:raId | Resource Assignment ID

Field | Data Type | Required | Description
--- | --- | --- | ---
project_id | string | Y | Project ID
custom_populate | string | N | If the return is populated or not. Values are "true" or "false".
custom_fields | string | N | What account fields to be shown in query. Space separated. Refer to Accounts API for the field attributes.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/raFilter

### Request Body
``` json
{
    "project_id" : "5dc9f266cd61513dcc320602",
    "custom_populate" : "true",
    "custom_fields" : "first_name last_name job_role department shift"
}
```

### Response
``` json
[
    {
        "_id": "5dd86408f78bd1469099abbd",
        "project_id": "5dc9f266cd61513dcc320602",
        "resources": [
            {
                "_id": "5ddc3b1cee6916594c461057",
                "role_id": "5dc4855f0df12763081abc15",
                "role": "Primary",
                "shift": [
                    "GY"
                ],
                "account_id": "5da4f6923c112c4620da6b4d",
                "first_name": "Kenneth",
                "last_name": "Blas",
                "job_role": "Angular Developer",
                "department": "Development"
            },
            {
                "_id": "5ddc3b1cee6916594c461056",
                "role_id": "5dc485620df12763081abc16",
                "role": "Secondary",
                "shift": [
                    "MID"
                ],
                "account_id": "5db73b1c8b65046678cc510a",
                "first_name": "JL",
                "last_name": "Morilla",
                "job_role": "qa",
                "department": "Quality Assurance"
            },
            {
                "_id": "5ddc3b1cee6916594c461056",
                "role_id": "5dc485620df12763081abc16",
                "role": "Secondary",
                "shift": [
                    "MID"
                ],
                "account_id": "5da4f8653c112c4620da6b62",
                "first_name": "juander",
                "last_name": "pedro",
                "job_role": "Illustrator Artist",
                "department": "Graphics"
            }
        ]
    }
]
```
