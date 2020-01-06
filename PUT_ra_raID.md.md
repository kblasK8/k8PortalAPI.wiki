# API Endpoint

    PUT /ra/:raId
    
Update a resource assignment record.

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
resources | array | Y | Resources assigned to a project. Object is<br/> { account_id : "value", role : "value" }

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/ra/5e135d9876427a58f0c2c8cf

### Request Body
``` json
{
    "project_id" : "5da4f6b33c112c4620da6b4e",
    "resources" : [
        { "account_id": "5da4f8653c112c4620da6b62", "role": "5dc4855f0df12763081abc15" },
        { "account_id": "5da4f6923c112c4620da6b4d", "role": "5dc485620df12763081abc16" },
        { "account_id": "5db73b1c8b65046678cc510a", "role": "5dc4855f0df12763081abc15" },
        { "account_id": "5db73cc48b65046678cc5111", "role": "5dc485620df12763081abc16" }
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
            "_id": "5e13647f84ae085dacb03c7d",
            "account_id": "5da4f8653c112c4620da6b62",
            "role": "5dc4855f0df12763081abc15"
        },
        {
            "_id": "5e13647f84ae085dacb03c7c",
            "account_id": "5da4f6923c112c4620da6b4d",
            "role": "5dc485620df12763081abc16"
        },
        {
            "_id": "5e13647f84ae085dacb03c7b",
            "account_id": "5db73b1c8b65046678cc510a",
            "role": "5dc4855f0df12763081abc15"
        },
        {
            "_id": "5e13647f84ae085dacb03c7a",
            "account_id": "5db73cc48b65046678cc5111",
            "role": "5dc485620df12763081abc16"
        }
    ],
    "date_created": "2020-01-06T16:17:28.445Z"
}
```
