# API Endpoint

    POST /accounts
    
Create a user account.

## Header
Key | Value
--- | ---
Authorization | Bearer <token>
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

    http://portal.boldbusiness.com/api/v1/accounts

### Request Body
``` json
    {
        "first_name" : "Juan",
        "middle_name" : "Dalisay",
        "last_name" : "Balagtas",
        "suffix_name" : "Jr.",
        "job_role" : "Angular Developer",
        "department" : "Development",
        "email" : "test@k8appliedinnovation.ph",
        "password" : "testpassword123",
        "shift" : "GY",
        "type" : "User"
    }
```

### Response
``` json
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
        "_id": "5de69d1550ef6781c06f7acc",
        "first_name": "Juan",
        "middle_name": "Dalisay",
        "last_name": "Balagtas",
        "suffix_name": "Jr.",
        "job_role": "Angular Developer",
        "department": "Development",
        "email": "test@k8appliedinnovation.ph",
        "created_date": "2019-12-03T17:36:21.318Z"
    }
```
