# API Endpoint

    POST /accounts/search/filter
    
Search user based on user's attributes. Can return multiple values.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Data Type | Required | Description
--- | --- | --- | ---
first_name | string | Y | First name
middle_name | string | N | Middle name
last_name | string |  Y | Last name
suffix_name | string | N | Suffix name (Sr., Jr., I, II, etc)
job_role | string | N | Work job role
department | string | N | Work department
email | string | Y | Email account which also used for login.
password | string | Y | User's password. Alphanumeric and minimum of 8 characters.
shift | string | N | Work shift ['GY', 'MID'].
type | string | N | User type ['Admin', 'HR', 'Team Lead', 'Manager', 'User'].
status | string | N | User account status ['Enabled', 'Disabled']. Default is 'Enabled'.


## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/accounts/search/filter

### Request Body
``` json
{
    "last_name" : "Ali"
}
```

### Response
``` json
[
    {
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
    }
]
```
